# 19. NVR ingest over GB28181 and time sync without edge SEI

## Purpose

This document designs the phase 1 camera connection: video reaches the video management system (VMS, built on ZLMediaKit) from the site NVR over GB28181, and the edge AI unit no longer relays video. It describes the starting point, the ingest path, how boxes stay matched to frames when the video carries no capture-time SEI from the edge, how other NVR and camera vendors are supported through data instead of code, the measurements needed on a real NVR and camera, and the resulting decisions.

It is written for the engineers who build the edge, platform, SDK, web and VMS parts. It uses the terms of [00. Solution overview](00-solution-overview.md), [02. Edge AI unit](02-edge-ai-unit.md) and [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md). Every value that no document fixes is marked **PROPOSED**. Key words as in [15. Edge and platform contracts](15-edge-platform-contracts.md): "must" is a requirement, "may" is allowed and optional.

## 1. Purpose and decisions

**Decisions.** They replace the earlier rule that every camera with AI goes through the edge AI unit.

1. The edge AI unit does not relay video to the VMS. Video reaches the VMS (ZLMediaKit) from the site NVR over GB28181. Phase 1 NVRs are of one vendor, but the design must support other vendors without code per vendor where possible. Vendor-proprietary cloud registration stays unsupported.
2. The edge AI unit still pulls video on the site network for AI (the camera sub-stream at F_inf, [02](02-edge-ai-unit.md) section 2.1 and [11](11-edge-ai-solution.md)) and keeps the main-stream ring buffer for evidence clips. Its relay code stays built and is switched off.
3. Box and video sync without edge SEI. Option 1: map the stream's own timestamps (PTS or RTP) to edge capture time. The edge measures, per camera, the offset and drift between its capture clock and the stream timestamps it sees, and publishes that mapping; viewers convert each displayed frame's timestamp to `ts_capture` with it. Option 2 (fallback, already built): a client-side delay estimate shown as degraded. Option 1 must be measured on a real NVR before it is trusted.

**What this document adds to decision 3.** Section 4.2 shows from the ZLMediaKit source that no viewer receives the stream timestamps the edge sees: the NVR writes its own PS timestamps, and ZLMediaKit rebases the timeline of every output. The edge's mapping can still be used, but each reader must first bind its own timestamps to the edge's. This design does it with a frame anchor: for every keyframe the edge publishes a short fingerprint of the encoded picture together with its `ts_capture`, and the reader matches the fingerprint in the frames it receives (section 4.4). The anchor needs no clock in the VMS and no change to ZLMediaKit, and it works for live view, recordings, the SDK and the AI server. It holds only if the NVR passes the camera's encoded pictures unchanged; that is measurement M-03 (section 6). This method is approved.

**Scope.** In scope: phase 1 cameras on sites with an NVR; the GB28181 path into the VMS; time sync for live, playback, the SDK and the AI server; vendor profiles; the commissioning check. Out of scope: vendor-proprietary registration; playback of the NVR's own recordings; PTZ, audio, alarms from the NVR; H.265.

## 2. Starting point

- **VMS.** The VMS has a GB28181 SIP server and stream controller, off by default. Device ids are issued by the centre; channel ids are the device's own, read from its catalog; a channel becomes a camera only when an administrator links it. Live video is started per channel by INVITE with an SDP offer `PS/90000`, which has no standard field to select the main or sub-stream. Recording is fragmented MP4; playback of GB cameras is from central recordings only. The GB route had not yet run against a real device.
- **Edge AI unit.** `ts_capture` is computed per frame from a per-stream anchor, `anchor_wallclock + (rtp_ts - anchor_rtp_ts) / clock_rate - camera_offset`, with the 32-bit RTP wrap extended to 64 bits. The clock service already keeps, per anchor-check window, the least-delayed frame and resets the anchor above a threshold; it does not report a drift rate. The capture-time SEI is inserted by the forwarder only, and the edge has no ONVIF client.
- **Viewers and SDK.** The players take the capture time of a frame from the SEI; otherwise they use a client delay estimate that learns only from frames that carried SEI, so without SEI no box is drawn. The SDK overlay buffer takes `t_frame` from the application and parses no SEI.
- **Measured so far.** SEI pass-through was measured for ZLMediaKit and SRS with RTMP, MPEG-TS over RTP/TCP and RTSP ingest, not with GB28181 PS-over-RTP ingest and not in a browser. Nothing in this document has run against a GB28181 device.

## 3. Ingest path: NVR to GB28181 to ZLMediaKit

```mermaid
flowchart LR
    subgraph SITE["Construction site"]
        CAM["Cameras"]
        NVR["Site NVR"]
        EDGE["Edge AI unit<br/>(relay off)"]
        ALR["Site alert devices"]
    end
    subgraph DC["Data centre"]
        SIP["VMS SIP server and stream controller"]
        ZLM["ZLMediaKit media server<br/>(recording, fMP4, RTSP for the AI server)"]
        PLAT["Event and metadata platform"]
    end
    CAM -->|"recorded on site"| NVR
    NVR -->|"GB28181 SIP: register, keepalive, catalog"| SIP
    SIP -->|"INVITE per channel"| NVR
    NVR -->|"PS over RTP, every camera"| ZLM
    CAM -->|"RTSP sub-stream for AI, main stream for the ring buffer"| EDGE
    NVR -.->|"or RTSP from the NVR channel"| EDGE
    EDGE -->|"detections, events, evidence, time mappings"| PLAT
    EDGE --> ALR
```

### 3.1 Registration and channel ids

- The administrator adds the NVR to the VMS as one GB device (kind `nvr`). The VMS issues the device id (domain + type `118` + sequence) and a password shown once. The installer types them into the NVR's GB28181 page together with the SIP server id, domain, address and port, register expiry, keepalive 30 s and transport TCP.
- The NVR registers outbound through the site NAT; requests from the centre go back on the same TCP connection. TCP signalling is the default for 4G sites.
- After registration the VMS queries the catalog; every channel the NVR lists is stored with its own 20-digit channel id. The channel id is set on the NVR: on many NVRs the installer can edit it per channel. This design requires a fixed scheme per site (vendor profile field `channel_id_scheme`, section 5.1) so that a replaced NVR lists the same ids.
- The administrator links each channel to a camera. In this design every camera of a site with an NVR is linked, with or without AI. The VMS camera keeps its existing stream name, so viewers, recording and the integration API do not change.
- One camera, one publisher: an AI camera is not also forwarded by the edge, because the VMS accepts one publisher per stream. The edge's forwarding is off (section 3.5).

### 3.2 Main and sub-streams

- GB28181 sends one stream per INVITE, and which encoder stream the NVR sends is vendor dependent. A site NVR usually records the main stream of each camera.
- **Recording needs the main stream** for evidence-grade video, as the edge route recorded it. The always-send rule "sub only" of the VMS must be revised for GB cameras on sites with AI: always-send main, recorded continuously.
- **Stream selection** is data, not code: the vendor profile names the SDP extension the device understands, as an attribute name and the values for main and sub (section 5.1). The VMS adds it to the INVITE offer when the profile defines it. No extension is assumed to be known here; each one is taken from the vendor's documentation and confirmed by M-02.
- **Grid views** keep using the main stream at first. A sub-stream for grids through GB28181 needs a second INVITE per camera and a second stream name; it is not in phase 1.

### 3.3 Recording

- ZLMediaKit records the always-send GB stream as fragmented MP4 files of `mp4_max_second`, as for every other mode. Files carry no source timestamp and no capture time: each file restarts at time 0 and its start time is the server clock in whole seconds.
- The NVR keeps its own recording on site. Playback from the NVR's storage stays out of scope. After an uplink outage the central recording has a gap; the edge's evidence clips of events in the gap reach the centre through store-and-forward as today ([02](02-edge-ai-unit.md) section 8). Backfill of central recordings from the NVR is not designed here (open point).
- Continuous main-stream recording raises the always-send counts and bitrate limits of the VMS.

### 3.4 Playback

Playback is of central recordings through the VMS, as before. Boxes in playback use the anchors stored by the platform (section 4.5); without anchors they use the degraded timeline (section 4.6).

### 3.5 The edge AI unit on an NVR site

- Pulls, per AI camera, the sub-stream at F_inf for inference and the main stream for the pre-event ring buffer, from the camera itself or from the NVR's RTSP channel, chosen per site.
- Forwards nothing: a per-camera switch `forward: off` keeps the forwarder, SEI inserter and media WebSocket built and tested but not started. The VMS control connection is not needed while no camera forwards; it becomes optional.
- Publishes detections, events, health and evidence as before, and in addition the time mapping of section 4.4 for each pulled stream.
- Still drives the site alert devices without the uplink (P7). Nothing in this document is on the alert path.

### 3.6 The AI server at the data centre is unaffected

The AI server reads RTSP from the media server that holds the camera, with per-session credentials. A GB camera is held by the same media server under the same stream name, so the reading path does not change. What changes is that the picture carries no SEI: the overlay renderer, verification and central inference get `t_frame` from the time mapping (section 4.5), like any other reader.

## 4. Time mapping design

### 4.1 What a viewer needs

A viewer needs `t_frame`, the capture time in UTC milliseconds of each displayed frame, to pick the detection message with the largest `ts_capture` not later than it ([04](04-detection-metadata-and-overlay.md) section 8.1). On the edge route `t_frame` came from the SEI. On the NVR route the frame carries only the timestamps that each hop gives it.

### 4.2 Where the timestamp chain breaks

Evidence is cited from the public ZLMediaKit source, written `zlm:path:line`.

| Hop | What happens to the timestamps | Evidence |
|-----|-------------------------------|----------|
| Camera encoder | Stamps each frame with its own clock, 90 kHz in RTP. Whether the camera clock follows NTP is per model. | [02](02-edge-ai-unit.md) section 4.1 |
| Camera to NVR | Vendor protocol or RTSP; not described here. Whether the NVR keeps the camera's frame timing or stamps on arrival is unknown. | - |
| NVR to ZLMediaKit, PS over RTP | The NVR writes PTS and DTS in the PES headers of its PS stream (90 kHz). ZLMediaKit uses the RTP timestamp only to group packets into PS chunks; the frame times come from the PES headers, divided by 90 into milliseconds. | `zlm:src/Extension/CommonRtp.cpp:36-52`; `zlm:src/Rtp/Decoder.cpp:114-116`; `zlm:src/Rtp/GB28181Process.cpp:187-205` |
| ZLMediaKit stream timeline (`modify_stamp`) | `0` keeps the source timestamps. `1` replaces them by the server's receive clock. `2` (the default) makes them relative from 0, keeps each delta, but replaces a forward jump above 300 ms by the previous delta and clamps a backward step. | `zlm:src/Common/MediaSource.h:197-201`; `zlm:src/Common/MultiMediaSourceMuxer.cpp:868-877`; `zlm:src/Common/Stamp.cpp:45-80`, `:211-220` |
| ZLMediaKit fMP4 (live) and MP4 (recording) | The MP4 muxer re-stamps every track from 0 with the same relative rule, whatever `modify_stamp` is. With `fmp4_demand=1` frames enter the fMP4 muxer only while a viewer reads, so a later viewer session continues the old timeline with the pause squeezed to one frame interval. | `zlm:src/Record/MP4Muxer.cpp:136-147`; `zlm:src/FMP4/FMP4MediaSourceMuxer.h:46-61` |
| ZLMediaKit RTSP out (read by the AI server) and its WebRTC | RTP timestamp = frame PTS in ms x 90. The RTCP sender report carries the server's wall clock at muxer start plus the elapsed stream time, not the capture time. | `zlm:src/Rtsp/RtpCodec.cpp:49`; `zlm:ext-codec/H264Rtp.cpp:375-381`; `zlm:src/Rtsp/RtspMuxer.cpp:20-33`, `:59` |
| ZLMediaKit RTMP to SRS, then WebRTC | RTMP timestamp = frame DTS in ms. How SRS turns it into RTP timestamps and sender reports was not read. | `zlm:ext-codec/H264Rtmp.cpp:74-77` |
| Browser | `requestVideoFrameCallback` gives `mediaTime` (fMP4) or `rtpTimestamp` (WebRTC) of the displayed frame. | - |

Consequences:

1. **No viewer sees the timestamps the edge sees.** The edge reads RTP timestamps of its own RTSP session; the VMS receives the NVR's PS timestamps; every ZLMediaKit output rebases them again, per muxer and, for fMP4 on demand, per viewer session. An offset measured by the edge between its clock and its RTP timestamps cannot be applied to a viewer's timestamps as it is.
2. **Frame spacing can survive.** Between two frames, the viewer's timestamps differ by the same amount as the edge's when the NVR keeps the camera's frame timing and no frame is lost (ZLMediaKit keeps deltas up to 300 ms in modes 0 and 2 and in its MP4 muxer).
3. **The RTCP sender report fallback of doc 04 gives the media server's clock**, not capture time. On the NVR route `captureTime` in the WebRTC player is at best the server's receive time plus the stream time: a degraded value, as the player already labels it.

### 4.3 When the edge sees the same time domain as the VMS

The edge reads the camera directly or the NVR's RTSP channel; the VMS gets the NVR's GB28181 stream. The edge's mapping can be carried to a viewer only when these conditions hold:

| ID | Condition | Holds when | Checked by |
|----|-----------|------------|------------|
| TD-1 | Same pictures | The NVR sends the camera's encoded pictures to GB28181 without decoding and re-encoding, and the edge reads the same encoder stream (main for main, sub for sub). Then the picture bytes (slice NAL units) are identical on both paths, even if the NVR adds or removes its own SEI or parameter sets. | M-03: fingerprint match rate per camera |
| TD-2 | Same frame timing | The NVR's PS PTS advances by the same amount per frame as the RTP timestamps the edge receives, because both come from the camera's encoder clock. If the NVR stamps frames on arrival, its jitter enters the viewer's timeline between anchors. | M-04: per-frame delta difference |
| TD-3 | Same absolute value | Never, on any viewer path of the current VMS (section 4.2, consequence 1). RTSP sessions also start at a timestamp chosen by the sender. | Source reading; M-04 confirms |
| TD-4 | Continuous viewer timeline | Between frame losses above 300 ms and backward steps; ZLMediaKit squeezes those (section 4.2). | M-05 |

So option 1 works when TD-1 and TD-2 hold, with one constant per reader session found by matching a frame (TD-3), and re-found after each break (TD-4). The frame anchor of section 4.4 does both.

### 4.4 What the edge measures and publishes

**Per stream, the edge measures**, in the clock service that already computes `ts_capture` (section 2):

- `offset`: the edge's current mapping `ts_capture = base_ts_capture + (ticks - base_ticks) / 90 kHz x (1 + drift)`, where `ticks` are the extended RTP timestamps of the stream it pulls. This is the existing anchor of EDGE-TM-02 with `camera_offset` applied.
- `drift`: the rate difference between the camera's stream clock and the NTP-disciplined edge clock, in parts per million, from a line fitted to the least-delayed frame of each anchor-check window (the window minimum that the clock service already keeps). **PROPOSED** fit length 10 minutes.
- `jitter`: 95th percentile of `arrival - predicted` per window, in milliseconds.
- `stability`: change of the fitted offset over the fit length, in milliseconds.
- Anchor resets, stream reconnects and clock steps, as today.

`ts_capture` itself is computed as today (EDGE-TM-02); the drift is reported, not applied, so detection messages do not change.

**Per keyframe, the edge computes a fingerprint**:

- Input: the slice NAL units of the IDR access unit (NAL type 5) in decode order, without start codes or length prefixes, emulation prevention bytes included, and nothing else. SEI, AUD, SPS and PPS are excluded, so an NVR that adds its own SEI or repeats parameter sets does not change the fingerprint.
- Fingerprint: the first 8 bytes of SHA-256 over the 4-byte big-endian total length of that input followed by its first 4096 bytes (**PROPOSED**).
- Cost: one hash of at most 4 KiB per keyframe per stream, a keyframe every 1 to 2 s. Readers compute the same function; the SDK ships it with conformance vectors.
- Slice headers carry `idr_pic_id`, frame number and picture order count, so two keyframes of a still scene are unlikely to be byte-identical; readers still check consistency between anchors (section 4.5).

**The mapping message**. New message `sitesafety.v1.TimeMapping`, one per camera and stream, on the new topic `site/{site_id}/cam/{camera_id}/timemap` (**PROPOSED**):

| Field | Type | Meaning |
|-------|------|---------|
| `camera_id` | string | As in detections. |
| `stream` | enum `MAIN`, `SUB` | Which encoder stream the edge pulled. |
| `source` | enum `CAMERA`, `NVR` | Whether the edge read the camera or the NVR channel. |
| `session_id` | uint64 | Changes at every edge anchor reset, reconnect or clock step; a reader drops anchors of an older session when it sees a newer one. |
| `seq` | uint64 | Increases per message within a session. |
| `base_ts_capture` | uint64 | UTC epoch ms at `base_ticks`. |
| `base_ticks` | uint64 | Extended stream ticks (90 kHz) at the base. |
| `drift_ppm` | sint32 | Measured drift, 0 until the fit has enough data. |
| `valid_from` | uint64 | `ts_capture` from which this mapping applies (the session's first frame). |
| `anchors` | repeated `FrameAnchor` | Keyframes since the previous message, oldest first. |
| `quality` | `TimeQuality` | Jitter p95 ms, stability ms, resets in the last hour, `clock_synced`, B-frames seen, and `trusted` (copied from device management, section 5.3). |

`FrameAnchor`: `fingerprint` (bytes, 8), `ts_capture` (uint64, the same value the edge gives that frame in detections), `ticks` (uint64), `size` (uint32, total slice bytes).

Publishing: every `timemap_period_ms` (**PROPOSED** 5000), at QoS 1 with the retained flag, so a new subscriber gets the latest message at once. The edge sends the mapping from memory, not through the durable outbox: only the latest message per camera and stream matters (latest wins on the retained topic), and each message resends the anchors still held in the edge's anchor ring, so a message lost during an uplink outage is covered by the next one. Anchors that left the ring during a long outage are not sent; readers bind at a later keyframe (section 4.5). The edge store opens with `NoFreelistSync` (bbolt: the free page list is not written at each commit and is rebuilt when the store opens), which lowers the write cost of the outbox that events and log records still use. Rate per camera and stream: one message of about 30 bytes plus 32 bytes per anchor every 5 s. The metadata store keeps the anchors for as long as the video, because playback needs them. The broker's retained delivery for per-camera subscriptions must be verified on the platform's broker; without it the client asks the store for the latest anchors.

Subscribing: the SDK subscribes to the `timemap` topic with Retain Handling 0 (the broker sends the retained message at every subscribe), so a new subscriber gets the latest mapping at once.

Topic rules follow [04](04-detection-metadata-and-overlay.md) section 2: the edge publishes only for its own cameras; consumers with `detections` rights on a camera may subscribe; detections and events do not change, so old clients keep working.

### 4.5 How readers use it

All readers follow one procedure, implemented once in the SDK and in the web player:

1. **Collect anchors** for the camera: the retained `TimeMapping` and later messages (live), or a range request to the metadata store (playback, overlay renderer catching up). Anchors of both streams are kept; the reader does not need to know which stream the NVR sends, because only the matching stream's fingerprints match.
2. **Fingerprint keyframes** in the encoded frames the reader already sees before decoding: the fMP4 samples the player parses before appending to Media Source Extensions; the encoded frames of the WebRTC receiver transform; the samples of a recorded MP4 file; the RTP payload the AI server receives.
3. **Bind.** When a keyframe with media time `V_a` matches an anchor with `ts_capture` `T_a`, the reader sets, for every later frame with media time `V_f`: `t_frame = T_a + (V_f - V_a) x (1 + drift_ppm / 10^6)`, with media times in milliseconds. Earlier frames of the same group of pictures use the same anchor.
4. **Check.** At the next matched keyframe `b`, the predicted `T_a + (V_b - V_a)(1 + drift)` is compared with `T_b`. A difference above one frame interval (**PROPOSED**) counts as a timeline break (TD-4); the reader re-binds at `b` and lowers its quality state. Two consecutive keyframes whose spacing in the reader's timeline differs from the edge's by more than one frame interval are not used to bind (protects against a wrong match).
5. **Fall back** (section 4.6) when no keyframe has matched for `anchor_timeout_ms` (**PROPOSED** 3 x `timemap_period_ms`), when the mapping is marked not trusted, or when the reader cannot see encoded frames.

Order of sources per displayed frame: SEI (edge route, if a camera's forwarding is ever switched on) > time mapping > delay estimate (degraded) > none. The source is shown per tile, as today.

| Reader | Where the fingerprint is taken | Media time used |
|--------|-------------------------------|-----------------|
| Web, fMP4 live | Samples parsed before appending | Sample presentation time, then `mediaTime` |
| Web, WebRTC | Receiver transform worker (where the browser has it) | RTP timestamp, then `rtpTimestamp` |
| Web, playback | Samples of the recorded file (`readMp4FileTimes`); every file starts with an IDR | Sample presentation time |
| SDK (external consumers) | Application passes encoded frames and media times to `FrameTimeMapper` | As given |
| Burned-in overlay renderer, verification, central inference | RTP payload from ZLMediaKit RTSP before decoding | RTP timestamp |

**Playback.** The client lists the recording files for the range, widened by P, reads each file, fingerprints its IDRs and asks the metadata store for anchors of the camera in the widened range. One matched IDR binds a file; the check of step 4 runs inside the file. Files are 300 s long and each starts with an IDR, so a file whose first anchors were lost (for example during an uplink outage longer than the edge buffer) still binds at a later keyframe.

**ZLMediaKit configuration.** The mapping needs the frame spacing kept (TD-2, TD-4), not the absolute values:

- GB streams must not use `modify_stamp=1`, which replaces frame spacing by the server's receive time.
- **PROPOSED**: `modify_stamp=0` for GB streams, set per stream in the `on_publish` hook answer from a new VMS setting, the same mechanism already used for push cameras. It keeps the NVR's own spacing, including gaps, on the RTSP output the AI server reads and on the RTMP output to SRS. The fMP4 and MP4 outputs re-stamp anyway (section 4.2) and keep spacing up to 300 ms gaps; the reader re-binds after a gap.
- Risks of `0`, to be measured in M-05: the NVR's PTS wraps after 2^33 ticks (about 26.5 hours) and a timestamp step of the NVR reaches RTSP and RTMP readers unsmoothed. If M-05 shows a problem, keep `2` (today's behaviour); the mapping still works through re-binding.

### 4.6 Automatic fallback to option 2, with diagnostics

Fallback is per tile and automatic, never a failure of the video:

| State | Entered when | `t_frame` | Shown |
|-------|-------------|-----------|-------|
| Mapping | A keyframe matched and the mapping is `trusted` | Section 4.5 step 3 | Normal |
| Mapping, weak | Breaks counted in the last minute, or jitter above the vendor profile's limit | Section 4.5 step 3 | "Sync degraded" badge |
| Estimate | No match for `anchor_timeout_ms`, or the mapping is not `trusted`, or the reader cannot see encoded frames | Client time minus a delay (below) | "Sync degraded" badge |
| None | No delay known | None: boxes hidden, alert banners still shown | "No sync" note |

**The delay for option 2.** Today the estimator learns only from SEI frames (section 2), so on an NVR stream it would never draw. The delay comes, in this order: from the last mapping-bound frames of the same tile session (display time minus mapped `t_frame`); otherwise from the view delay measured at commissioning for the camera and protocol (`view_delay_ms` for fMP4 and WebRTC, section 5.3); otherwise none. Playback in the estimate state uses the recording index start time minus the measured ingest delay (server clock, accurate to about the ingest delay plus 1 s).

**Diagnostics** per tile (web) and per reader (SDK): source of `t_frame`, anchor match rate, age of the last matched anchor, last check difference, breaks, quality fields of the latest `TimeMapping`, `trusted`. Operations monitoring gets per-camera counts of tiles in the estimate state.

### 4.7 Burned-in overlay and evidence

- The overlay renderer draws boxes on frames whose `t_frame` comes from the mapping; when it falls back, it marks the burned-in stream as degraded in its session status ([05](05-burned-in-streams-and-gpu-server.md)).
- Evidence snapshots and clips are cut on the edge from its own ring buffer, with `ts_capture` from its own clock, as today: they do not depend on the mapping.

## 5. Multi-vendor support

### 5.1 Vendor profile

A vendor profile is data kept in device management for one NVR or camera model and firmware range. Commissioning binds each NVR and camera to a profile. Supporting a new vendor means writing and measuring a profile, not code, as long as the device speaks GB28181 (NVR) and RTSP with H.264 (camera or NVR channel).

| Field | Content | Example (phase 1 vendor; every value to be confirmed by M-01 to M-04) |
|-------|---------|-----------|
| `vendor`, `model_pattern`, `firmware_range`, `kind` | Identification; `kind` is `nvr` or `camera` | Vendor name, model and firmware from the site (unknown today) |
| `gb.transport` | Signalling and media transport the device supports | TCP signalling, TCP passive media |
| `gb.channel_id_scheme` | How channel ids are set: `device_assigned` or `installer_assigned`, with the pattern the site uses | `installer_assigned`, pattern agreed per site |
| `gb.stream_select` | SDP attribute name and values that select main or sub-stream, or `none` | To be taken from vendor documentation and measured (M-02) |
| `gb.stream_sent_default` | Stream the device sends with no selection | Measured (M-02) |
| `rtsp.url_template` | RTSP path for main and sub-stream of a channel, or `onvif` to read it from ONVIF | The vendor's path pattern with the channel number, one for main and one for sub |
| `onvif.profile_s` | Whether ONVIF Profile S answers stream URIs | Measured |
| `encoder.b_frames` | Must be off; how to switch it off | Measured from the bitstream |
| `encoder.gop`, `encoder.sub_fps` | Keyframe interval and sub-stream rate needed (F_inf, same field of view) | Per site |
| `time.pass_through` | Result of TD-1 and TD-2 for this model: `yes`, `no`, `unknown` | `unknown` until M-03 and M-04 |
| `time.jitter_limit_ms` | Jitter above which the mapping is marked weak | **PROPOSED** 20 |
| `time.ntp` | Whether the device follows NTP and how it is set | Measured |
| `limits.rtsp_sessions` | RTSP sessions the NVR serves per channel (when the edge reads the NVR) | Measured |
| `status` | `draft`, `measured`, `approved` | `draft` |

Profiles are versioned and approved like other device management items. A camera may override single fields, for example its own channel id. A profile whose `time.pass_through` is `no` makes its cameras run in the estimate state (section 4.6) with a clear reason.

No model of any other brand has been checked for GB28181. No profile is written for a brand until a device is measured.

### 5.2 ONVIF as the vendor-neutral path for the edge

The edge needs the RTSP address of each camera's main and sub-stream. Two ways, both kept:

- **Template** from the vendor profile, filled with the channel number.
- **ONVIF Profile S**: the edge asks the camera (or NVR) for its media profiles and the stream URI of each, a capability the VMS edge agent already has. Profile T is not needed for H.264. ONVIF also reports the device clock (GetSystemDateAndTime), used by the commissioning check.

The edge has no ONVIF code yet (section 2); a Profile S client is added to the edge agent. The URI found is written into the camera configuration by device management after approval; the unit does not change its own configuration (signed configuration, [15](15-edge-platform-contracts.md) section 5).

### 5.3 Commissioning check

A tool that measures, per camera and stream, whether the mapping can be trusted, and stores the result in device management. It runs at commissioning, after any camera, NVR or firmware change, and on request.

**Edge side**, run by the edge agent on a command from device management or from the unit's command line, for `check_duration_s` (**PROPOSED** 600):

| Measure | How | Pass (**PROPOSED**) |
|---------|-----|---------------------|
| Stream URIs | Template or ONVIF; both if both are defined, and compared | URIs open; main and sub found |
| Codec and shape | H.264 profile, resolution, frame rate, keyframe interval from the bitstream | Matches the profile's `encoder` fields |
| B-frames | Picture order count against decode order | None |
| Timestamp regularity | Delta between consecutive RTP timestamps against the nominal frame interval | 99.9 % within 1 ms of nominal (cameras stamp from the encoder) |
| Jitter | `arrival - predicted` p50, p95, p99 per window | p95 below `time.jitter_limit_ms` |
| Offset stability and drift | Fit of section 4.4 over the check | Drift below 100 ppm; stability below 5 ms |
| Camera clock | ONVIF device time against the edge clock | Reported; not a pass criterion |
| Anchors | Fingerprints of every keyframe, kept with the result | At least one per `encoder.gop` |

**Data centre side**, run by a platform job while the edge check runs: it opens a video session for the camera through the integration API, reads the GB stream for the same period, fingerprints every keyframe and matches the edge's anchors:

| Measure | Pass (**PROPOSED**) |
|---------|---------------------|
| Fingerprint match rate (TD-1) | 99 % of the VMS keyframes match an edge anchor |
| Spacing agreement (TD-2): difference between the VMS timeline delta and the edge delta for consecutive matched keyframes | p99 below 1 frame interval |
| Breaks (TD-4) during the check | None without a known cause (logged loss) |
| Stream sent | Main or sub as expected by the profile |

**Result record**, in device management per camera and stream: profile and version, check time, all measures, verdict `mapping_trusted` or `estimate_only`, reason, and the measured `view_delay_ms` per protocol if the filmed-clock run of M-07 was done. Device management sends the verdict to the unit in its signed camera configuration (`time_mapping: trusted` or `untrusted`), and the unit copies it into `TimeQuality.trusted`; viewers use the mapping only when it is `trusted` (section 4.6). Operators see the results per camera.

## 6. Measurements on a real NVR and camera

Set-up: one NVR and at least one camera of the phase 1 models, an edge AI unit on the same network, a VMS test instance with GB28181 on, reached over the site uplink type (4G where used), a screen and a camera filming a high-resolution clock. Results go into a measurement report and the vendor profile.

| ID | What | Procedure | Pass criterion |
|----|------|-----------|----------------|
| M-01 | Registration and live | Add the NVR in the VMS, type the SIP settings, link two channels, open live view, run 24 h with always-send on one channel | Registers within 60 s; catalog lists the channels with stable ids; live within 5 s of request; 24 h without dialog loss except logged uplink cuts; re-registers after an NVR reboot |
| M-02 | Which stream is sent | INVITE without extension, then with each candidate selection attribute from the vendor documentation; read resolution and bitrate at ZLMediaKit | Stream sent without extension known; a working selection attribute found or recorded as none |
| M-03 | Same pictures (TD-1) | Edge reads the camera direct and the NVR channel; data-centre job reads the GB stream; compare keyframe fingerprints for 1 h, main and sub | 99 % of VMS keyframes match an edge anchor, for direct and for NVR reading |
| M-04 | Same frame timing (TD-2, TD-3) | Same capture as M-03; compare per-frame deltas of edge RTP timestamps and VMS PS timestamps (dumped with ZLMediaKit `dump_dir`), and their offsets | p99 delta difference below 1 frame interval; offset constant within a session |
| M-05 | ZLMediaKit outputs | `modify_stamp` 0 and 2 for the GB stream; read fMP4 live, MP4 recording, RTSP out, and SRS WebRTC; cut 1 s and 5 s of uplink | Deltas kept within 1 ms except at cuts; each cut produces at most one break, re-bound at the next keyframe; no wrong PTS order |
| M-06 | Drift | 24 h fit of camera stream clock against the NTP edge clock | Drift reported; below 100 ppm or the anchor reset rate stays below 1 per hour |
| M-07 | End-to-end sync | Doc 04 section 8.4 run with the filmed clock: fMP4 and WebRTC in the target browsers, and playback; record `view_delay_ms` per protocol | p95 mapping error ≤ T_sync (**PROPOSED** 40 ms, one frame at 25 fps) |
| M-08 | Fallback | Block `timemap` messages; mark the mapping untrusted; use a browser without encoded transforms | Tile moves to the estimate state within `anchor_timeout_ms`, badge shown, boxes within the estimate's error; recovers on the next anchor |
| M-09 | Disturbances | Reboot camera, reboot NVR, restart edge, NTP step on the edge | Mapping re-bound within two keyframes after video returns; no box drawn from an older session |
| M-10 | NVR load | Edge reads main and sub of all channels from the NVR while it records and serves GB28181 | No dropped frames on any path; NVR RTSP session limit recorded |
| M-11 | B-frames | Camera with B-frames on, then off | Commissioning check flags B-frames; with B-frames off all checks pass |
| M-12 | Cost | Edge CPU for fingerprints, browser CPU for fingerprints on 16 tiles | Edge below 1 % of one core per 10 cameras; browser below 2 % per tile (**PROPOSED**) |

Until M-03, M-04 and M-07 pass for a model, its cameras run in the estimate state.

## 7. Decisions

**Phase 1 camera connection.** Every camera on a site with an NVR, with or without AI analysis, reaches the VMS through the site NVR over GB28181. The edge AI unit does not relay video: it pulls each AI camera's sub-stream for inference and its main stream for the evidence ring buffer, from the camera or from the NVR, and its relay stays built and switched off per camera. Vendor-proprietary cloud registration through a gateway is not used. Phase 1 NVRs are of one vendor; other vendors are added through vendor profiles (section 5). Where this differs from docs 02, 11 and 16, which describe the edge forwarding the video, this document applies.

**Boxes matched to frames without edge SEI.** The time mapping of section 4 is used for each camera whose commissioning check passed on the real NVR and camera model (sections 5.3 and 6), with automatic fallback to the client delay estimate, shown as degraded, when no anchor matches, the mapping is not trusted or the reader cannot see encoded frames. Inserting SEI at the data centre is not used, because it would add a second media path for every camera. The capture-time SEI of docs 02 and 04 stays valid for any camera whose forwarding is switched on; for those the SEI comes first and the mapping is not used.

## Open points

- All values marked PROPOSED, above all the fingerprint input length, `timemap_period_ms`, `anchor_timeout_ms`, the commissioning pass criteria and T_sync.
- Whether the phase 1 NVR passes the camera's pictures and timing unchanged (M-03, M-04): the design's main unknown.
- How SRS turns RTMP timestamps into WebRTC RTP timestamps and sender reports (not read).
- Browser support of encoded-frame access for WebRTC (`RTCRtpScriptTransform`), already open for the SEI ([04](04-detection-metadata-and-overlay.md) section 8.2).
- Backfill of central recordings from the NVR after an uplink outage.
- The GB28181 stream selection attribute per vendor (M-02).
- Retained message delivery for per-camera `timemap` subscriptions on the platform's broker.

## Related documents

- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md)
- [11. Edge AI solution](11-edge-ai-solution.md)
- [12. Consumer interface specification](12-consumer-interface-specification.md)
- [15. Edge and platform contracts](15-edge-platform-contracts.md)
- [16. Architecture overview](16-architecture-overview.md)
