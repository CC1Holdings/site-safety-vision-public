# 02. Edge AI unit

## Purpose

This document defines the edge AI unit: the Jetson-class device on each construction site that pulls camera streams, runs detection, applies violation rules, raises real-time alerts on site, emits detection metadata and violation events, and forwards the camera video to the center. It covers the internal pipeline, capture timestamps, real-time alerting (P7), hardware choice, evidence handling, store-and-forward during uplink outages, health reporting, remote management and failure behaviour, in enough detail for an engineering team to start detailed design and the hardware benchmark.

Two principles are implemented here. P1: inference runs once per camera, at the edge, never once per viewer; nothing a viewer does at the center changes the work done on the edge. P7: safety alerts are decided and raised on site by the edge AI unit, and do not depend on the site uplink, the data center or verification.

## 1. Responsibilities

| # | Responsibility | Output |
|---|----------------|--------|
| R1 | Pull the main stream of each assigned camera over RTSP on the site LAN, and the sub-stream where it is used for inference or forwarded (section 2.1) | Encoded H.264 packets in memory |
| R2 | Forward the camera's original encoded stream to the ingest gateway, outbound from the site | One video stream per camera on the site uplink |
| R3 | Decode the inference stream (the camera's sub-stream, sent by the camera at F_inf, section 2.1) and run detection at F_inf frames per second per camera | Detected objects per inferred frame |
| R4 | Track objects across frames | Stable `track_id` per person or object |
| R5 | Apply violation rules (missing helmet, missing harness, restricted zone entry, others per site) | Violation flags per object, violation events |
| R6 | Raise real-time alerts on site through the site alert devices, per the alert policy | Siren, strobe or voice message; `alert` block in the violation event |
| R7 | Publish detection messages, violation events and edge log records on the metadata bus over MQTT 5 with Protocol Buffers payloads, and subscribe only to its own commands topic on the same outbound connection | `.../detections`, `.../events/edge` topics; `site/{site_id}/edge/{edge_id}/log`; `site/{site_id}/edge/{edge_id}/commands` |
| R8 | Produce evidence for each violation event: snapshot and short clip | Snapshot and clip uploads; the event service sets `snapshot_ref` and `clip_ref` |
| R9 | Buffer events, evidence, metadata and video while the uplink is down; upload on recovery | Local buffer on disk |
| R10 | Report health, including the state of the site alert devices | `site/{site_id}/edge/{edge_id}/health` |
| R11 | Accept configuration, models, rules and alert policy from the device management service, with rollback | Versioned configuration on device |

The edge AI unit does not re-encode video (section 3), does not draw boxes into video (burned-in streams are produced at the center, doc 05), does not serve viewers, and accepts no inbound connections from the internet: every connection is opened outbound from the site, which is behind NAT.

## 2. Internal pipeline

```mermaid
flowchart LR
    CAM["Camera (H.264 main stream and sub-stream)"] -->|"RTSP pull on site LAN"| RX["Stream receiver"]
    RX -->|"encoded packets, frames untouched"| FWD["Video forwarder"]
    RX -->|"encoded packets"| RING["Pre-event ring buffer (encoded)"]
    RX -->|"sub-stream packets at F_inf, main keyframe for a snapshot"| DEC["Hardware decoder"]
    DEC -->|"frames at F_inf, scaled to the model input"| DET["Detector (batched across cameras)"]
    DET --> TRK["Tracker"]
    TRK --> RULES["Violation rule engine"]
    RULES --> ALERT["Alert controller (priority path)"]
    ALERT -->|"site LAN or relay output"| SAD["Site alert device"]
    RULES --> META["Detection message builder"]
    RULES --> EVT["Event builder"]
    ALERT -->|"alert record"| EVT
    RING --> EVID["Evidence builder (snapshot, clip)"]
    EVT --> EVID
    FWD -->|"outbound push"| SUP["Site uplink"]
    META -->|"MQTT"| SUP
    EVT -->|"MQTT"| SUP
    EVID -->|"upload"| SUP
    FWD -.->|"uplink down"| BUF["Store-and-forward buffer (disk)"]
    META -.->|"uplink down"| BUF
    EVT -.->|"uplink down"| BUF
    EVID -.->|"uplink down"| BUF
    SUP --> CENTER["Ingest gateway and metadata bus at the center"]
```

Steps, per camera:

1. **Pull.** One RTSP session to the camera's main stream, so the camera is not asked for a second copy. For inference, one RTSP session to the camera's sub-stream, which the camera sends at F_inf (section 2.1). If the camera's sub-stream is also used for grid views, it is forwarded as a separate stream, not decoded or re-encoded, with SEI inserted from its own anchor.
2. **Split.** The encoded packets of the main stream go to the video forwarder and the pre-event ring buffer unchanged; the main stream is not decoded on the frame path. The encoded packets of the sub-stream go to the decoder (and to its forwarder where the sub-stream is forwarded).
3. **Decode and sample.** The hardware decoder of the module decodes every sub-stream frame (the camera already sends it at F_inf) and scales it to the model input size in hardware; the frames are passed to the detector at F_inf. The detector runs on batches of frames from several cameras (section 2.1).
4. **Detect and track.** The detector returns class, confidence and box; the tracker assigns a `track_id` that stays stable while the object is visible, so one person without a helmet for a long period produces one event, not one per frame.
5. **Rules.** Per-site rules (zones, required equipment, minimum persistence, confidence thresholds) set violation codes in each object's `flags`. A rule fires when its condition has held on a track for the rule's minimum persistence.
6. **Alert.** When a rule fires, the alert controller applies the alert policy and drives the site alert device (section 5). This happens before any message leaves the site.
7. **Emit.** One detection message per inferred frame on the detections topic; violation events on the edge events topic `.../events/edge`, from which the event service publishes the merged event (section 7).
8. **Forward.** The video forwarder inserts the SEI message with `ts_capture` into each access unit (section 3), then pushes the encoded stream to the ingest gateway, after the forwarding hold time if one is configured (section 3; 0 by default).

Message formats are defined in [doc 04](04-detection-metadata-and-overlay.md): schema version 1, Protocol Buffers (doc 04, section 6). Boxes are normalized 0..1, origin top-left, relative to the source frame size `w` x `h` (on the wire, normalised 16-bit integers are proposed).

### 2.1 Inference on the sub-stream

To raise the number of cameras one unit can analyse, inference reads the camera's sub-stream at a low frame rate instead of decoding the main stream. Every camera with AI goes through the edge AI unit.

- **Camera setting.** The camera sends its sub-stream at F_inf frames per second (for example 5), with the same field of view as the main stream (no crop), set at commissioning. Normalised boxes (doc 04, section 3) therefore apply to the main stream as well as to the sub-stream.
- **Main stream unchanged.** The main stream is forwarded to the data center exactly as today: not decoded, not re-encoded, with the SEI carrying its own `ts_capture` (section 3). The pre-event ring buffer and the clips keep using the main stream.
- **Hardware decode.** The unit decodes the sub-streams on the module's hardware video decoder and scales the frames to the model input in hardware, so the CPU does not touch full frames.
- **Batched inference.** The detector runs on batches of frames from several cameras. A frame waits for a batch no longer than a configured deadline (below 1 / F_inf); each camera contributes at most one frame per batch, so no camera is starved.
- **Timestamps.** Detection messages carry the `ts_capture` of the inferred sub-stream frame, on the same edge clock as the main stream (section 4.1). Viewer clients match them to the displayed main-stream frame by `ts_capture` as before (doc 04, section 8.1: largest `ts_capture` not later than the frame, with interpolation). The difference between main and sub-stream capture times is measured on the board.
- **Snapshot.** The snapshot is made by decoding, on demand, the main-stream keyframe nearest `ts_start`; where configured, the decoded sub-stream frame nearest `ts_start` is used instead (section 7.2).
- **Shedding.** Shedding sub-streams (section 5.1) stops only their forwarding; a sub-stream used for inference is still pulled and decoded, and its inference is reduced only by the later steps (F_inf floor, lowest-priority cameras).
- **Capacity.** The number of cameras per unit with this design is not assumed: it is measured on the board with the benchmark of section 6.1.

## 3. Forwarded video is the camera's original stream

Rule: **the video forwarded to the center is the camera's original encoded H.264 stream. The edge AI unit does not decode-and-re-encode it.**

- Packets are copied from receiver to forwarder. Changing the container (for example RTP to MPEG-TS for SRT) is allowed because it does not touch encoded frames.
- No boxes, text or masks are drawn into the forwarded video, so recorded video stays clean (P5).
- Encoder settings (resolution, bitrate B, keyframe interval, B-frames, audio) are set on the camera. The stream relay needs, in particular, no B-frames for WebRTC pass-through; with SRS `keep_bframe on` (PROPOSED) a camera with B-frames also keeps its SEI on the WebRTC path.

| Reason | Detail |
|--------|--------|
| Cost | Re-encoding on the edge would take encoder or CPU capacity that inference needs, and reduce C_edge. |
| Hardware | The Jetson Orin Nano has no hardware video encoder (section 6). A design that needs edge encoding would not run on it at useful scale. |
| Quality | Each re-encode loses quality; evidence should be as close to the camera output as possible. |
| Simplicity | Pass-through has fewer failure modes and fewer per-site settings. |

The only new encoded data the edge produces are evidence snapshots (section 7) and the SEI timestamps. The edge inserts into each access unit of the forwarded stream one SEI message of type "user data unregistered" (payload type 5) that carries a project UUID and the `ts_capture` of that frame. The proposed payload layout is a 16-byte UUID (to be assigned), 1 version byte, and `ts_capture` as an unsigned 64-bit UTC millisecond value, big-endian; the final layout is in the interface specification (doc 04, section 8.2). The message is inserted on every frame, inferred or not, without decoding or re-encoding: it adds a data unit to the bitstream and the picture data is untouched, so the rule above still holds and recorded video stays clean (P5). Detections are not carried in SEI; they stay on the metadata bus keyed by `ts_capture`. The cost is roughly 30 bytes per frame, about 6 kbit/s per camera at 25 frames per second (an estimate, to be confirmed). The edge must parse the stream to access-unit boundaries to insert the message; the CPU cost is to be measured in the benchmark (section 6.1).

**Forwarding hold.** The forwarding hold is optional and is 0 by default: the video forwarder pushes the encoded packets of each camera to the ingest gateway without delay, so live latency is the lowest possible. It is normally not needed, because the video path already delays the video (transport buffer on the uplink, stream relay, jitter buffer in the browser) while the detection message travels one hop, so the message normally reaches the client first. The hold is enabled only if the prototype measures a capture-to-message latency under full load (section 6.1) that is larger than the delay of the video path from the edge to the displayed frame, and then only for the shortfall between the two. When enabled, the forwarder holds the encoded packets of each camera for that fixed time, configured per unit. Packets are only delayed, never decoded or re-encoded, so the rule of this section still holds. `ts_capture` and the timing carried in the video are unchanged, because they describe capture time. The hold is a fixed delay, not a gate: the forwarder never waits for a particular detection message, and video never stalls because of inference. The site alert path does not pass through the forwarder (P7), so alerts are not delayed. When enabled, the hold costs extra memory per camera of about `B x hold time`.

## 4. Capture timestamps and clock synchronisation

`ts_capture` is the UTC epoch time in milliseconds at which a frame was captured. The viewer client matches boxes to video frames with it (P3, doc 04); the recorder and metadata store index by it; events use it for `ts_start` and `ts_end`.

**Requirement: the edge AI unit stamps `ts_capture` in the metadata and the timing of the forwarded video from one clock, the edge clock.** Downstream components keep this time base: the stream relay and its HLS packaging do not substitute their own clock, and the recorder exposes its timeline as wall-clock time for playback.

### 4.1 How ts_capture is assigned

| Source | How | Condition | Weakness |
|--------|-----|-----------|----------|
| A. Camera clock | Map each frame's RTP timestamp to wall-clock time using the camera's RTCP sender reports | Camera NTP-synchronised; sender reports carry valid wall-clock time | Depends on camera firmware; to be verified per model. Introduces a second clock |
| B. Edge clock (default) | Anchor per stream on the edge clock, frame spacing from RTP timestamps | Edge NTP-synchronised | Camera encode and LAN delay must be removed by an offset, to be measured per camera model |

Default B, computed from a per-stream anchor rather than per-packet arrival:

- At stream start and after every reconnect, record the anchor (RTP timestamp of the first frame, edge wall-clock time).
- Each frame: `ts_capture = anchor_wallclock + (rtp_ts - anchor_rtp_ts) / clock_rate - camera_offset`. Frame spacing comes from the camera's own clock; network jitter does not enter.
- The anchor is compared periodically with the edge clock; beyond a threshold (to be set) it is reset and `ANCHOR_RESET` is reported in `alarms` in health.
- The forwarded video carries the per-frame `ts_capture` as SEI (section 3), so the viewer client reads the capture time of the displayed frame from the video itself, except on the first frame of each recorded file, whose SEI the recorder loses and whose time the client derives from the next frame (doc 04, section 8.2). The stream timing also keeps the same time base, so the fallbacks stay possible where a player cannot read SEI: the RTCP sender report time base for WebRTC, program date time for HLS, then client time minus a measured delay (doc 04, section 8). Reading SEI in the target browsers is to be verified in the prototype.

### 4.2 Clock synchronisation and clock errors

Each edge AI unit runs an NTP client; cameras use the same source where they support NTP. The source (center-hosted server, public pool, or site-local source) is to be decided. The edge reports `clock_synced` and its estimated offset, `clock_offset_ms`, in health (section 9). Before the first synchronisation after boot, the edge either waits or publishes (choice in detailed design). A per-message time-uncertainty flag is not in schema version 1; the unit-level state is `clock_synced` in health. Alerts never wait for clock synchronisation: they do not depend on absolute time.

| Situation | Effect | Behaviour |
|-----------|--------|-----------|
| Small offset | Absolute times slightly wrong | Accepted; measured in the prototype |
| Offset above threshold (to be set) | Event times and search wrong in playback | `clock_synced` false; alarm to operations; events still created |
| Clock step (NTP corrects a large error at once) | Discontinuity in `ts_capture` | Reset anchors on all streams; log step size; do not reorder sent messages |
| Camera clock wrong, edge clock correct | Affects source A only | One reason to default to B |

Because video and metadata share one edge clock and one anchor, a uniform edge clock error shifts both together: the overlay stays aligned and only absolute times are wrong.

## 5. Real-time alerting on site

### 5.1 Why alerting runs entirely on the edge

The purpose of the alert is to stop an accident before it happens, so it must act within seconds and must work when the site is cut off. Under P7 the whole decision runs on the edge AI unit: rule evaluation, alert policy, and actuation of the site alert device over the site LAN or a relay output. No step waits for the site uplink, the ingest gateway, the metadata bus, the event service or the verification service.

Inside the unit, the alert path has priority over video forwarding and uploads:

- The alert controller runs as its own process (or high-priority thread) with a reserved CPU share; it is never queued behind MQTT publishing, evidence upload, video forwarding or backfill.
- Actuation commands are sent before the violation event is built and published. Recording the alert into the event follows the actuation.
- Under overload of compute, heat or the site uplink (section 11), the unit sheds in this single order: backfill, sub-streams, F_inf reduction to the configured floor, then inference on the lowest-priority cameras (video still forwarded), never the alert path of cameras that are still inferred. Shedding sub-streams stops their forwarding only; a sub-stream used for inference is still pulled and decoded (section 2.1).

The alert is raised before verification. Verification (doc 05) later updates the event record only; it never delays or cancels an alert already raised. Rejected events feed rule tuning and the false-alarm rate (section 5.8).

### 5.2 Alert path

```mermaid
flowchart TD
    FIRE["Rule condition on a track"] --> PERS{"Persistence reached?"}
    PERS -->|"no"| WAIT["Keep counting on next inferred frame"]
    PERS -->|"yes"| POL{"Alert policy check: schedule, cooldown per track and zone, already active"}
    POL -->|"suppressed"| EVONLY["Event only, alert.raised false"]
    POL -->|"allowed"| SEL["Select action and devices from rule, severity, camera, zone"]
    SEL --> ACT["Drive site alert device"]
    ACT --> STOP["Run until acknowledgement or automatic stop timeout"]
    ACT --> REC["Record alert block in the violation event"]
    REC --> PUB["Publish event (outbox, buffered if uplink down)"]
    PUB -.->|"secondary path, needs uplink"| ESC["Event service escalates to supervisors"]
```

### 5.3 Alert policy

The alert policy is configured centrally, stored and executed on the edge.

| Field | Meaning |
|-------|---------|
| Action per rule and severity | `light`, `siren`, `voice` (with the voice message identifier), or a combination code defined with the alert device choice (section 5.4), as in `alert.action` (doc 04). `none` means no alert: the event then carries no `alert` object |
| Device mapping | Which site alert devices serve each camera and each zone |
| Minimum persistence | Not set by the policy. It belongs to the rule (section 2, step 5): when the condition has held on a track for the rule's minimum persistence, the violation event opens and the policy is evaluated at the same moment. It limits false alarms and is part of T_alert |
| Cooldown | Per track and per zone: no new alert for the same rule within the cooldown |
| Schedules | When alerting is active per zone or rule (for example working hours, shifts); outside them, events are still created. Also the schedule of the automatic alert device test (section 5.9) |
| Automatic stop | Maximum alert duration, after which the device is switched off even without acknowledgement |
| Acknowledgement | Which acknowledgement sources are accepted: site button, supervisor in the application |
| Escalation | Whether and to whom the event service escalates if not acknowledged (secondary path, depends on uplink) |
| Policy version | Reported in health as `alert_policy_version`, so an alert can be traced to the policy active at that time |

Delivery and offline operation:

- The device management service distributes the policy like rules and models (section 10): versioned, signed, staged, reversible.
- The edge stores the active policy and the previous one on local disk and loads them at boot without contacting the center. Alerting therefore works through uplink outages and after a reboot during an outage.
- A new policy is validated on the edge (references to existing cameras, zones and devices) before activation; an invalid policy is rejected and the current one stays active.
- A unit with no valid policy raises no alerts and reports the alarm code `NO_VALID_ALERT_POLICY` in the health field `alarms`. This state must be visible at the center.

### 5.4 Site alert devices

A site alert device is a siren, strobe light or loudspeaker at the site, driven only by the edge AI unit over the isolated site network or a relay output.

| Option | Wiring | Failure detection | For | Against |
|--------|--------|-------------------|-----|---------|
| Relay output from the unit's own output pins through a relay board | Unit GPIO to relay board to siren and strobe power circuit; cable length limited by site layout | No feedback by default: a broken lamp or cut wire is not detected. Needs a feedback input (current sense or contact) to detect faults | Simple; no network dependency; works if the site LAN switch fails | Device must be near the unit; one cable run per device; electrical work on site |
| Network relay module | Site LAN to relay module to siren and strobe | Module answers status requests, so "unreachable" is detected; output circuit faults still need feedback input | Devices can be anywhere on the site LAN; several units can share one module | Depends on site LAN and module power; one more networked device to secure |
| Network loudspeaker with recorded voice messages | Site LAN (possibly powered over the network cable) | Speaker answers status requests; playback confirmation depends on the device's interface (to be confirmed) | Spoken instruction ("put on your helmet", "leave the zone") tells workers what to do, not only that something is wrong | Noise on site may mask speech; needs message recording per language; more configuration |
| Both (relay siren and strobe plus loudspeaker) | Both of the above | Both of the above | Strobe and siren for urgency, voice where instruction helps | Cost and installation of two device types |
| Personal wearable alerts (later) | Radio link to devices worn by workers | To be designed | Reaches the person concerned, also in noise | Needs worker identification and a radio network; not in the first version |

Recommendation: relay-driven siren and strobe as the baseline (through a network relay module where the device is not next to the unit), plus a network loudspeaker where a spoken instruction helps. First confirm which alert devices already exist or are planned at each site. Feedback inputs for fault detection are recommended for relay-driven devices.

### 5.5 T_alert and how to measure it

T_alert is the time from the violation becoming visible to the camera until the site alert device acts. Target: to be set. Value: to be measured.

| Stage | Depends on | Value | Measurement method |
|-------|-----------|-------|--------------------|
| 1. Camera capture and encode | Camera model and encoder settings | To be measured | Display a running clock in front of the camera; compare the clock in the received frame with edge receive time |
| 2. Pull and decode on the edge | LAN, decoder, keyframe interval | To be measured | Edge logs per frame: packet receive time, decode done time |
| 3. Wait for the next inferred frame | F_inf: up to one inference interval (1 / F_inf) | To be measured | Edge log: decode done to inference start |
| 4. Inference and rule persistence | Model, C_edge load; the rule's minimum persistence | To be measured; persistence is a configured share | Edge log: inference start, inference done, rule fired |
| 5. Actuation | Relay or network device response | To be measured | Edge log of command sent; device response observed externally |

End-to-end method: stage a violation in front of the camera (for example a person entering a marked zone) while an independent high-frame-rate camera films both the scene and the site alert device. T_alert is the time between the violation in that recording and the device acting. Repeat at C_edge load and at the chosen F_inf. Per-stage edge logs explain the total. The Phase 1 prototype measures T_alert on one site.

### 5.6 Acknowledgement and automatic stop

- **Site button.** A physical button wired to an input of the unit or relay module, with its own stable id assigned at provisioning and listed in the alert policy device mapping. Works without the uplink. Stops the active alert for the zone and records `alert.ack.ts` and `alert.ack.by` as `site-button:{button_id}`.
- **Supervisor in the application.** The event service checks the user's permission, logs the action and publishes an `alert_ack` command with QoS 1 on `site/{site_id}/edge/{edge_id}/commands` ([doc 04, section 4.2](04-detection-metadata-and-overlay.md)). The edge AI unit, subscribed only to its own commands topic over its existing outbound MQTT connection, stops the device and republishes the event with `alert.ack`; `alert.ack.by` is the user id. The command is idempotent by `event_id`. It depends on the uplink: if the uplink is down, the alert stops by the site button or the automatic stop. The command carries an expiry; the edge ignores it when it has expired or the alert is no longer active, and the event service reports the acknowledgement as delivered only when the event with `alert.ack` comes back (doc 04, section 4.2).
- **Automatic stop.** If not acknowledged, the device is switched off after the policy timeout; the event keeps `alert.ack` null and sets `alert.ts_stop` with `alert.stop_reason` `timeout`, so that unacknowledged alerts can be reported.
- Acknowledgements are logged on the edge and in the event. An acknowledgement stops the device; it does not close the violation event, which closes when the condition clears.

### 5.7 Alert record in the violation event

The violation event carries an optional `alert` block (authoritative definition in doc 04): `raised`, `ts_alert` (UTC epoch milliseconds when the device was driven), `action`, `devices` (list of alert device identifiers), `ack` (`ts`, `by`) or null, and the optional `ts_stop`, `stop_reason` (`ack`, `timeout`, `restart`) and `suppressed_by` (`cooldown`, `schedule`, `already_active`, `no_device`); when `raised` is false, `ts_alert` is null and `devices` is empty. The edge republishes the event with a higher `rev` when the alert is acknowledged or stopped.

### 5.8 Alarm fatigue controls

Frequent false alarms train workers to ignore sirens. Controls:

- Minimum persistence per rule (section 2) and cooldown per track and per zone (section 5.3).
- Schedules, so zones are not alerted outside working periods.
- Alerting limited to rules and severities where an on-site reaction is useful; other rules create events only.
- Monitoring at the center: alerts per zone per day, and the share of alerted events later rejected by the verification service. Thresholds that trigger a rule review are to be set.
- Rejected events are used to tune rules and models; changes go out through staged rollout (section 10).

### 5.9 Self-test and device state

- Each site alert device is tested automatically by the unit on the schedule in the alert policy (interval to be set; an audible test needs a schedule agreed with the site). A manual test, for example after a repair, is started only on site, with a button or maintenance input on the unit or relay module. There is no remote test command (FR-36). The unit publishes each result with its trigger (`schedule` or `on_site`) as an edge log record on `site/{site_id}/edge/{edge_id}/log` (doc 04, section 5.1) and records the time of the last successful test as `last_test_ts`.
- Network devices are polled for status; relay outputs with a feedback input are checked when driven and during tests.
- Device state reaches the center in the health message as `alert_devices` (section 9): `ok`, `unreachable` or `fault`. A device not `ok` raises a maintenance alarm at the center.

### 5.10 Safety gap and scope of the system

- **Safety gap.** If an edge AI unit is down, its cameras produce no alerts. Mitigations: watchdog restart of the pipeline and of the unit; heartbeat alarm at the center when health messages stop (this needs the uplink); a spare unit kept per site or region so a failed unit can be replaced quickly. Site supervisors must be told when alerting is unavailable for their area.
- **Scope.** This system assists site safety supervision. It does not replace supervision, physical protection or certified safety interlocks, and it must not be used as a safety interlock.

## 6. Hardware considerations

Known facts:

- The original Jetson Nano (4 GB) has a hardware H.264/H.265 encoder and decoder; its software stack is end-of-life.
- The Jetson Orin Nano has no hardware video encoder.
- The module installed on the sites is not confirmed.
- On Jetson modules, memory is shared between CPU and GPU: model, tracker, decoder buffers, ring buffers and operating system compete for it.

Because the edge neither re-encodes video nor produces burned-in streams, a hardware video encoder is not needed for the main path. Inference uses the hardware video decoder (sub-streams at F_inf and main keyframes for snapshots, section 2.1) and batched inference on the GPU (and on the deep learning accelerators where the module has them and the model runs on them). The module needs: decode of C_edge streams at bitrate B (decode capability to be confirmed per module); GPU compute for the model at F_inf on C_edge cameras with headroom for the alert path; shared memory for C_edge pipelines and ring buffers; local storage rated for continuous writes for the buffer (section 8); thermal headroom for site enclosures; I/O for relay outputs and acknowledgement inputs if wired directly (section 5.4); and a supported software stack for the operating life.

| Hardware option | For | Against |
|-----------|-----|---------|
| Keep the original Jetson Nano where installed | No purchase; has hardware encoder and decoder | End-of-life stack: no security updates, limits on newer model runtimes; 4 GB shared memory limits C_edge |
| Newer-generation module (for example Orin Nano) for new purchases | Supported stack; more compute expected | No hardware encoder (acceptable here); cost; models re-validated |
| Mixed fleet | Uses installed base | Two images, two benchmark sets, two rollout tracks |

Recommendation: confirm the installed module per site; buy current-generation modules, because the original Nano stack is end-of-life. Original Nanos kept in service form a separate hardware class with their own C_edge, image and planned replacement date.

### 6.1 Establishing C_edge by benchmark

C_edge is not assumed. It is set per hardware class and model version by benchmark on the real module with real site camera streams: fix camera settings (including the sub-stream resolution and frame rate, section 2.1), model and input size, F_inf, batch size and batch deadline, tracker and rules; add cameras one at a time; at each step run to thermal steady state in the target enclosure (duration to be decided). C_edge is the largest count at which all criteria hold, minus a safety margin (to be decided). The benchmark tool of the edge software reports, per step, cameras per unit, achieved inference rate per camera, CPU, GPU, deep learning accelerator and hardware decoder use, memory, temperature and the on-unit part of the alert latency.

| Measurement | Why |
|-------------|-----|
| Achieved inference rate per camera versus F_inf | Detection must not silently fall behind |
| Capture-to-message latency, and T_alert stages 2 to 4 | Sets overlay staleness timeout and, compared with the video path delay, whether a forwarding hold is needed; alerting must stay within its target under full load |
| GPU, CPU, memory use, peak and steady | Headroom for model updates |
| Hardware decoder utilisation (sub-streams and snapshot keyframes) | Decode may be the limit before compute |
| Batch size and wait for a batch | Batching raises throughput but must not stretch the alert path beyond the batch deadline |
| Temperature and throttling events | Site enclosures are hot |
| Dropped or late frames in forwarded video | Forwarding must not suffer from inference load |
| CPU cost of SEI insertion (stream parsing to access-unit boundaries) at C_edge streams | Insertion runs on every frame of every stream and competes with inference and decode for CPU |
| Disk write rate with store-and-forward active | Buffer must not starve the pipeline |
| Detection accuracy on site footage at the chosen F_inf | Lower F_inf saves compute but may miss short violations and lengthens T_alert |

Any model update that changes model or input size re-runs the benchmark before rollout.

## 7. Violation events and evidence

### 7.1 Event lifecycle

A violation event (format in doc 04) is created when a rule condition holds on a tracked object for the rule's minimum persistence. The site alert is evaluated at the same moment (section 5.2).

```mermaid
sequenceDiagram
    participant R as Rule engine
    participant A as Alert controller
    participant E as Event builder
    participant V as Evidence builder
    participant B as Metadata bus
    participant S as Event service
    R->>A: rule fired (track, rule, zone)
    A->>A: policy check, drive site alert device
    R->>E: open event
    A->>E: alert record
    E->>V: request snapshot and clip around ts_start
    E->>B: publish event rev 1, ts_end null
    V->>S: upload snapshot, then clip
    R->>E: condition cleared or track lost
    E->>B: publish event with ts_end, higher rev
    Note over S: links refs, requests verification for rules that need it
```

- **Open.** `event_id` is generated on the edge (for example a UUID) so events can be created offline. `ts_start` is the `ts_capture` of the first frame in which the condition held. For a rule with a zone, `zone_id` names the zone of the rule that fired. `verification` is `pending` for rules sent to verification and `not_required` for the others.
- **Update.** Every publication carries the full event with `rev` incremented; consumers keep the highest `rev` per `event_id`. Updates happen on `ts_end`, change of `track_ids`, and alert acknowledgement or stop.
- **Delivery.** Each event is written to a persistent outbox before publishing and removed only after the broker acknowledges (doc 04, section 7.2). Consumers deduplicate by `event_id` and `rev`.
- **Close.** `ts_end` is set when the condition stops for a hold-off period (per rule) or the track is lost.
- **Suppression.** The same rule on the same track does not open a new event within a cooldown (per rule).
- **Verification.** The edge never sets `confirmed` or `rejected`; the verification service does, through the event service (doc 05).

### 7.2 Snapshot and clip

- **Snapshot.** One clean still image (no boxes, P5) at or near `ts_start`, from the main-stream keyframe nearest `ts_start` decoded on demand (or, where configured, the decoded sub-stream frame nearest `ts_start`, section 2.1), encoded as JPEG on the edge (encode cost to be measured), hashed on the edge with a cryptographic hash sent with the upload, uploaded to the event service, which verifies the hash, stores it and sets `snapshot_ref`.
- **Clip.** From `ts_start - pre` to `ts_start + post` (per rule, values to be decided), cut from the encoded stream without re-encoding, hashed on the edge in the same way, uploaded to the event service, which verifies the hash, stores it and sets `clip_ref`. The edge always publishes `snapshot_ref` and `clip_ref` as `null` (doc 04, section 4). The ring buffer holds at least `pre` plus one keyframe interval so the clip starts on a keyframe; its memory per camera is about `B x (pre + keyframe interval)`, included in the benchmark.
- The verification service takes its input from the uploaded clip and snapshot (`clip_ref`, `snapshot_ref`). The recorder is only a fallback source for extra context (doc 05).

## 8. Store-and-forward during uplink outage

During an outage the unit keeps running detection, rules and alerts, and buffers what it would have sent.

| Class | Content | Order on recovery | Drop order when buffer is full |
|-------|---------|-------------------|-------------------------------|
| A | Violation events, including alert records and acknowledgements, and edge log records | First | Never dropped by policy; if the disk fills with class A, critical health alarm |
| B | Evidence snapshots | Second | After E, D and C |
| C | Evidence clips | Third | After E and D |
| D | Detection messages | Fourth | Oldest first, after E |
| E | Continuous video not covered by an event clip | Last, background | First, oldest first |

On recovery:

1. Re-establish the MQTT session and publish buffered class A events from the outbox first, in `ts_start` order, so the event service learns about alerts raised during the outage.
2. Resume the live video push and live detection messages at once, in parallel with step 1.
3. Upload class B and C evidence, oldest event first.
4. Publish class D detection messages, oldest first, on `site/{site_id}/cam/{camera_id}/detections/backfill`. Only the metadata store consumes this topic; live clients never subscribe to it.
5. Backfill class E video for the gap, oldest first, for the recorder, as a separate backfill stream per camera.

Backfill is rate-limited per unit: the device management service sets each unit's limit so that the sum over the units of a site stays within the spare uplink capacity of U_site (a static share in version 1). When uplink capacity is short, events and detection messages keep priority over live video and the unit sheds in the order of section 5.1 (section 11). Health history is not buffered; only the current state and an outage summary are sent, in the health fields `uplink_state` and `last_outage` (start, end, bytes buffered, bytes dropped; doc 04, section 5). Video buffer duration is about `disk_available_for_video / (C_edge x B)`; the outage duration to cover is to be decided by the owner and sets the disk size.

## 9. Health reporting

The edge publishes on `site/{site_id}/edge/{edge_id}/health` at a fixed period and on state change. Doc 04 is authoritative for the schema; the content from this unit includes:

| Group | Content (doc 04 field names where defined) |
|-------|---------------------------------------------|
| Identity and versions | `edge_id`, `site_id`, `sw_version`, `model_version`, `alert_policy_version`; proposed: hardware class, rule set and configuration versions |
| Time | `ts`, `clock_synced`, `clock_offset_ms` |
| Per camera | `cameras[]`: `camera_id`, `stream_state`, `inference_fps`, `last_frame_ts`, `dropped_frames`; proposed: forwarder state |
| Resources and uplink | `temperature_c`, `cpu_pct`, `gpu_pct`, `mem_pct`, `disk_free_bytes`, `throttled`, `buffer_backlog_s`, `buffer_backlog_bytes`, `buffer_oldest_age_s`, `uplink_state`, `last_outage` |
| Site alert devices | `alert_devices[]`: `id`, `state` (`ok`, `unreachable`, `fault`), `last_test_ts` |
| Alarms | `alarms`: active alarm codes (section 11; list in doc 04, section 5), including `NO_VALID_ALERT_POLICY` |

The MQTT connection uses a last-will message so the center learns of unclean disconnects; the center raises "edge unreachable" when health stops for a timeout (to be set).

## 10. Remote management

The device management service at the center enrols edge AI units and distributes configuration, models, rules and alert policy with staged rollout and rollback. All management traffic is initiated outbound from the site.

| Item | Examples |
|------|----------|
| Configuration | Camera list and RTSP URLs, credential references, sub-stream forwarded always or never per camera (no on-demand control in version 1), inference stream and snapshot source per camera (section 2.1), F_inf, batch size and batch deadline, transport settings, rate limits |
| Rules | Zones per camera, required equipment, thresholds, minimum persistence, clip `pre` and `post` |
| Alert policy | Section 5.3 |
| Model | Detection model file and input settings; the inference engine is built per hardware class on the module |
| Software image | Operating system, runtime, pipeline software |

Every item is versioned; active versions are reported in health, so a detection or alert can be traced to what produced it.

Rollout:

1. **Package.** Signed, versioned package; the edge verifies the signature before installing.
2. **Bench.** Model and software updates pass the benchmark (section 6.1) per hardware class.
3. **Pilot.** One unit at one site; compare inference rate, temperature, event rate, alert rate and verification rejection rate with the previous version over an observation period (to be set).
4. **Waves.** A subset of sites, then all, each gated on the same metrics.
5. **Install.** The previous version stays on disk. After switching, a self-check runs: streams connected, inference rate within tolerance, alert policy loaded, site alert devices reachable, MQTT connected.
6. **Rollback.** On a failed self-check the unit reverts locally and automatically, without needing the uplink, and reports it. Operators can also order a rollback.

Threshold, zone and alert policy changes may follow a shorter path (pilot camera or zone, then the site), still versioned and reversible.

## 11. Failure modes

| Failure | Detection | Behaviour |
|---------|-----------|-----------|
| Camera offline | RTSP fails or no frames within a timeout; `stream_state` `down` | Reconnect with backoff; health alarm; no detections or alerts for that camera; viewer client hides stale boxes; other cameras unaffected |
| Edge AI unit down (crash, power, hardware) | Health stops; MQTT last-will; video push stops | **No alerts for its cameras (safety gap, section 5.10).** Watchdog restart; on boot load local policy and resume alerting at once; center alarms "edge unreachable" and notifies site supervisors; spare unit replaces failed hardware |
| Edge AI unit overheating | `temperature_c`, throttling; `inference_fps` below F_inf | Alarm; shed in order: backfill, sub-streams, F_inf reduction to a configured floor, inference on lowest-priority cameras (video still forwarded). Alert path of inferred cameras is kept |
| Site alert device unreachable or faulty | Status poll, feedback input or self-test; `alert_devices[].state` | Maintenance alarm at the center; alerts for affected zones go to remaining mapped devices if any; events record the devices actually driven |
| Site uplink down | Push and MQTT fail | Detection, rules and alerts continue; buffer per section 8; supervisor escalation and application acknowledgement unavailable until recovery; center alarms on missing health |
| Site uplink degraded | Retransmissions, send queue growth | SRT recovers loss within its latency window; if capacity is short, events and detection messages keep priority over live video, and the unit sheds in the order of section 5.1 (backfill, then sub-streams, then F_inf reduction, then the lowest-priority cameras); alarm `LOAD_SHEDDING_ACTIVE` |
| SEI insertion fails on a stream (parse error, unexpected stream structure) | Insertion error counter; `stream_state` or forwarder state in health | Video is still forwarded without SEI; viewers fall back to degraded sync (doc 04, section 8); alarm `SEI_INSERTION_FAILED`; detections and alerts unaffected |
| Clock drift or no NTP sync | `clock_synced`, offset, anchor check | Section 4.2; alerts unaffected |
| Disk full | Disk free; write errors | Drop per section 8 (class E first); alarm `DISK_NEAR_FULL` before full (threshold to be set); never block the live pipeline or the alert path on disk writes |
| Update fails self-check | Self-check | Automatic local rollback; alarm `ROLLBACK_DONE` |
| Memory exhaustion | Memory use; process killed | Watchdog restart; alarm; C_edge or model size too high; re-run benchmark |

## Open points

- Installed Jetson module per site; decode capability of installed and candidate modules for C_edge streams at B.
- C_edge per hardware class and model version; F_inf per rule and detection accuracy at that rate: to be measured.
- With inference on the sub-stream (section 2.1): sub-stream resolution and frame rate per camera model, detection accuracy at that resolution, difference between main and sub-stream capture times, batch size and batch deadline, and cameras per unit: to be measured on the board.
- Source of `ts_capture` per camera model and camera latency offset: to be verified in the prototype.
- SEI project UUID and payload layout, final in the interface specification (doc 04).
- CPU cost of SEI insertion at C_edge streams, and the SEI size per frame: to be measured.
- NTP source; offset threshold; whether the edge waits for the first sync or publishes before it.
- Per-rule minimum persistence, hold-off, cooldown, clip `pre` and `post`.
- JPEG encode cost on the module: to be measured.
- Outage duration to cover, which sets the edge disk size; whether the recorder accepts backfilled video.
- Health period and the proposed health fields not yet in doc 04.
- Alert devices existing or planned per site (owner input) and the alert device choice.
- T_alert target: to be set; T_alert per stage: to be measured on the Phase 1 site.
- Alert policy values: cooldowns, schedules, automatic stop timeout, self-test interval and schedule.
- Behaviour of a unit with no valid alert policy beyond the alarm (for example a default policy): to be decided.
- Thresholds on alerts per zone per day and on the rejected ratio that trigger a rule review.
- Spare unit policy (per site or per region) and replacement time.
- Observation periods and acceptance thresholds for staged rollout.
- Forwarding hold time: 0 by default; enabled only if the measured capture-to-message latency under full load exceeds the measured video path delay.

## Related documents

- [00. Solution overview](00-solution-overview.md)
- [01. Requirements and assumptions](01-requirements-and-assumptions.md)
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md)
- [05. Burned-in streams and GPU server](05-burned-in-streams-and-gpu-server.md)
- [06. Integration interfaces](06-integration-interfaces.md)
- [11. Edge AI solution](11-edge-ai-solution.md)
