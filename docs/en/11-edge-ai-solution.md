# 11. Edge AI solution

## Purpose

This document is the build-facing design of the edge AI unit: the Jetson-class device on each construction site. It states exactly what the unit does, its interfaces, its internal modules, the per-frame sequence, the outputs, the state machines, site alerting, configuration, resource limits, failure behaviour and the acceptance tests an edge build must pass before a site rollout. It is written for the edge engineering team and for the testers who accept an edge build.

Relation to other documents:

- [02. Edge AI unit](02-edge-ai-unit.md) explains the edge at architecture level and gives the reasons. This document does not repeat the reasons; it turns them into testable requirements and links back.
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md) owns every message contract: topics, the detection message, the violation event, the health message, the command, QoS and the SEI layout. This document lists only what an implementer needs at a glance. **On a conflict about a contract, doc 04 wins.**
- Symbols (N_cam, n_s, C_edge, B, U_site, F_inf, T_alert, S_det ...) and requirement ids (FR-n, QR-n, A-n, C-n) are defined in [01. Requirements and assumptions](01-requirements-and-assumptions.md). Principles P1 to P7 are in [00. Solution overview](00-solution-overview.md).

Requirements in this document have ids EDGE-xx-nn and use "must". Groups: IN inputs, VD video, TM time, DT detection, AL alerting, EV events and evidence, SF store-and-forward, HL health, MG management, SC security, RS resources. Each requirement cites its source where that source is part of this document set. Items this document adds beyond the source documents are listed in section 16.

## 1. Scope

| The edge AI unit does | The edge AI unit does not do |
|-----------------------|------------------------------|
| Pull the main stream (and the sub-stream where used for inference or forwarded) of each assigned camera over RTSP on the site LAN | Re-encode video (02 section 3) |
| Forward each camera's original encoded H.264 stream to the ingest gateway, outbound | Draw boxes, text or masks into video; burned-in streams are made at the center |
| Insert one SEI message with `ts_capture` into every access unit of the forwarded stream | Carry detections in SEI (doc 04 section 8.3, method C not used) |
| Decode the inference stream (the sub-stream, sent by the camera at F_inf; 02 section 2.1) on the hardware decoder, detect at F_inf with batched inference, track, apply violation rules | Serve viewers or external consumers directly |
| Decide and raise site alerts through the site alert devices, without the uplink (P7) | Wait for the uplink, the data center or verification before alerting |
| Create violation events with the alert record, and produce a clean snapshot and clip | Set `verification` to `confirmed` or `rejected` |
| Publish detection messages, events and health over MQTT; receive `alert_ack` commands | Accept inbound connections from the internet; every connection is outbound (C-2) |
| Buffer events, evidence, detections and video during uplink outages, and backfill on recovery | Record long term; the recorder at the center is the system of record |
| Accept configuration, rules, alert policy, models and software from the device management service, with local rollback | Let the center, an external consumer or a command trigger a site alert device (FR-36) |
| Report health, including the state of each site alert device | Replace supervision, physical protection or certified safety interlocks (C-10) |

## 2. Context and external interfaces

```mermaid
flowchart LR
    subgraph SITE["Site LAN, isolated segment"]
        CAM["Camera"]
        SAD["Site alert device"]
        BTN["Site acknowledgement button"]
        EDGE["Edge AI unit"]
    end
    subgraph DC["Data center, ingest zone"]
        ING["Ingest gateway"]
        BUS["Metadata bus, edge endpoint"]
        EVU["Event service, evidence upload endpoint"]
        DMS["Device management service, edge endpoint"]
    end
    NTP["Time source, to be decided"]
    CAM -->|"RTSP pull, main stream and optional sub-stream"| EDGE
    EDGE -->|"relay output or site LAN command"| SAD
    SAD -.->|"status poll or feedback input"| EDGE
    BTN -->|"input on unit or relay module"| EDGE
    EDGE -->|"video push, outbound"| ING
    EDGE -->|"MQTT 5 over TLS, Protocol Buffers, detections, backfill, events/edge, health, log"| BUS
    BUS -->|"commands topic, alert_ack, same connection"| EDGE
    EDGE -->|"snapshot and clip upload, mutual TLS"| EVU
    EDGE -->|"pull configuration, rules, policy, models, software"| DMS
    EDGE -->|"NTP client"| NTP
```

| Peer | Direction | Protocol | Content | Who opens the connection | When the peer is unavailable |
|------|-----------|----------|---------|--------------------------|------------------------------|
| Camera | Camera to edge | RTSP, per-site camera credentials | Main stream H.264; sub-stream for inference, sent by the camera at F_inf with the same field of view (02 section 2.1), and for grid views where forwarded | Edge | `stream_state` `down`; reconnect with backoff; no detections or alerts for that camera; other cameras unaffected (02 section 11) |
| Site alert device | Edge to device; status back | Relay output (unit GPIO through a relay board), network relay module, or network loudspeaker (open) | Actuation commands; status and feedback | Edge | Device state `unreachable` or `fault` in health; alert goes to the remaining mapped devices if any; the event records the devices actually driven (02 section 11) |
| Site acknowledgement button | Button to edge | Input on the unit or on the relay module | Acknowledgement of the active alert of a zone | Not a connection | Alert stops by automatic stop or application acknowledgement |
| Ingest gateway | Edge to center | SRT push, edge as caller (recommended); RTMP over TLS as fallback | One stream per camera, original H.264 with SEI, MPEG-TS over SRT; after an outage, a separate backfill stream per camera with its time range | Edge | Video goes to the store-and-forward buffer (class E); reconnect with backoff, to the same or another address |
| Metadata bus | Both ways on one connection | MQTT 5 over TLS, mutual authentication; Protocol Buffers payloads | Publish detections, backfill, edge events, health, log records; subscribe to own commands topic | Edge | Events and log records stay in the outbox; detections and video buffered; health not buffered (02 section 8) |
| Event service, evidence upload endpoint | Edge to center | Mutual TLS; upload protocol to be set in the interface specification; endpoint in the ingest zone | Snapshot (JPEG) and clip per event | Edge | Snapshots (class B) and clips (class C) buffered and uploaded on recovery |
| Device management service | Edge pulls from center | Mutual TLS | Signed configuration, rules, alert policy, models, software images | Edge | Unit keeps running the last applied versions |
| Time source | Edge to source | NTP | Time | Edge | `clock_synced` false; alerts unaffected (02 section 4.2) |

| ID | Requirement | Source |
|----|-------------|--------|
| EDGE-IN-01 | The unit must pull the main stream of each assigned camera with one RTSP session on the site LAN, so the camera is not asked for a second copy. | 02 section 1 R1, section 2 step 1 |
| EDGE-IN-02 | Where a camera's configuration sets its sub-stream as forwarded, the unit must pull it and forward it continuously as a separate stream, not decoded or re-encoded, with SEI inserted as for the main stream (EDGE-VD-03, TM-02). In version 1 forwarding is always or never per camera; there is no on-demand control message. Where a camera's configuration sets inference on the sub-stream, the unit must pull the sub-stream continuously and feed it to the decoder, whether or not it is forwarded. | 02 sections 2 step 1, 2.1, 10 |
| EDGE-IN-03 | The unit must set a camera's `stream_state` to `down` when RTSP fails or no frames arrive within a timeout (to be set), reconnect with backoff, and keep all other cameras running. | 02 section 11 |
| EDGE-IN-04 | The same encoded packets of the main stream must feed the video forwarder and the pre-event ring buffer, unchanged. The decoder must take the inference stream (the sub-stream, or the main stream where a camera is configured so) and, for snapshots, main-stream keyframes; the main stream is not decoded on the frame path when inference runs on the sub-stream. | 02 sections 2 step 2, 2.1 |
| EDGE-IN-05 | The unit must accept an acknowledgement from a site button wired to an input of the unit or of a relay module, with no dependency on the uplink. | 02 section 5.6; FR-31 |

## 3. Internal modules

Module names follow doc 02 section 2 where it names them. Names doc 02 does not use (clock service, health reporter, management agent, watchdog, MQTT session) are part of the design (section 16).

```mermaid
flowchart LR
    CAM["Camera"] --> RX["Stream receiver"]
    CLK["Clock service"] -.->|"anchor, ts_capture"| RX
    RX --> FWD["Video forwarder with SEI inserter and optional hold"]
    RX --> RING["Pre-event ring buffer"]
    RX --> DEC["Decoder"]
    DEC -->|"frames at F_inf"| DET["Detector"]
    DET --> TRK["Tracker"]
    TRK --> RULES["Violation rule engine"]
    RULES --> ALERT["Alert controller"]
    ALERT --> SAD["Site alert devices"]
    RULES --> META["Detection message builder"]
    RULES --> EVT["Event builder with outbox"]
    ALERT -->|"alert record"| EVT
    EVT --> EVID["Evidence builder"]
    RING --> EVID
    DEC -->|"decoded main keyframe for snapshot"| EVID
    META --> MQ["MQTT session"]
    EVT --> MQ
    HLTH["Health reporter"] --> MQ
    MQ -->|"alert_ack"| ALERT
    FWD --> UP["Site uplink"]
    MQ --> UP
    EVID --> UP
    FWD -.-> SF["Store-and-forward buffer"]
    MQ -.-> SF
    EVID -.-> SF
    MGMT["Management agent"] -.->|"config, rules, policy, model"| RULES
    WD["Watchdog"] -.-> RX
```

| Module | Responsibility | Inputs | Outputs | Priority | State kept | On failure |
|--------|----------------|--------|---------|----------|------------|------------|
| Stream receiver | One RTSP session per stream; splits packets to forwarder, ring buffer and decoder | RTSP from camera | Encoded packets with `ts_capture` from the clock service | High (feeds the alert path) | Session state, `stream_state`, last frame time | Reconnect with backoff; `down` in health; anchor reset on reconnect |
| Video forwarder (SEI inserter, optional forwarding hold) | Parse to access-unit boundaries, insert SEI, change container if needed, push to the ingest gateway, hold by a fixed time if configured | Encoded packets, `ts_capture` | Outbound stream per camera; class E data to the buffer when the uplink is down | Below the alert path; above inference of low-priority cameras (02 section 11) | Push session, insertion error counter, hold queue (size about `B x hold time`) | SEI failure: forward without SEI, alarm; push failure: buffer, reconnect |
| Pre-event ring buffer | Keep the last `pre` plus one keyframe interval of encoded packets per camera | Encoded packets | Packets for clips | Normal | Ring per camera, about `B x (pre + keyframe interval)` | Clip not produced; event still published |
| Decoder | Decode the inference stream on the hardware decoder and scale frames to the model input in hardware; hand frames to the detector at F_inf; decode a main-stream keyframe on demand for a snapshot (02 section 2.1) | Encoded packets of the inference stream; main keyframes | Decoded frames | High for inferred cameras | Decoder context per inference stream | Restart stream decode; inference rate drops show in `inference_fps` |
| Detector | Run the model on batches of frames from several cameras, each frame waiting no longer than the batch deadline; class, confidence and box | Decoded frames | Objects per inferred frame | High; reduced first by F_inf floor, then per low-priority camera under overload | Loaded model engine and class list | Watchdog restart; memory exhaustion alarm |
| Tracker | Assign `track_id` stable while visible | Objects | Tracked objects | High | Tracks per camera; reset on pipeline restart | Restart resets tracks; open events close as track lost (section 16) |
| Violation rule engine | Apply zones, required equipment, confidence thresholds, minimum persistence; set `flags`; fire rules | Tracked objects, rules | Flags per object; rule fired, cleared | High | Persistence counters per track and rule; hold-off timers | Restart resets counters |
| Alert controller | Apply the alert policy, drive site alert devices, handle acknowledgement and automatic stop, run self-tests, poll device state | Rule fired, policy, button input, `alert_ack` | Actuation; alert record; device state | Highest; own process or high-priority thread with a reserved CPU share (02 section 5.1) | Active alerts, cooldowns per track and zone, active and previous policy, device states, `last_test_ts`, local acknowledgement log | Watchdog restart; outputs set to off at start (section 16) |
| Detection message builder | Build one detection message per inferred frame; convert boxes to the full source frame | Tracked objects with flags | Detection message to the MQTT session; class D to the buffer when down | Above live video; bounded queue drops oldest (04 section 7.2) | `frame_seq` per camera; small bounded send queue | Drop oldest when the queue is full |
| Event builder with outbox | Open, update, close violation events; write each publication to the persistent outbox before publishing | Rule fired and cleared, alert record, acknowledgement | Event publications on `events/edge` (class A), evidence requests | Above all publishing except the alert path; events are never sacrificed | Open events, `rev`, outbox on disk | Outbox survives restart; publish resumes from it |
| Evidence builder | Snapshot from the main-stream keyframe nearest `ts_start`, decoded on demand, or the sub-stream frame where configured (JPEG); clip from `ts_start - pre` to `ts_start + post` from the ring buffer, no re-encoding | Evidence request, ring buffer, decoded frame | Snapshot and clip uploads; classes B and C to the buffer | Normal | Pending uploads | Retry; buffer on uplink loss |
| MQTT session | One outbound MQTT 5 over TLS connection with last-will; publish detections, backfill, edge events, health, log records; subscribe only to own commands topic | Messages | Publications; `alert_ack` to the alert controller | Serves the priority of each sender | Persistent session for commands | Reconnect with backoff; events wait in the outbox |
| Store-and-forward buffer | Hold classes A to E on disk during outages; drop by class order when full; drive recovery order and backfill rate | Data that could not be sent | Recovery publications and uploads | Lowest (backfill is shed first) | Buffered items, outage summary | Disk full: drop per class order, alarm; never block the live pipeline or alert path |
| Health reporter | Publish health at a fixed period and on state change | State of all modules | Health message | Normal | Last published state, active alarms | Missing health raises "edge unreachable" at the center |
| Management agent | Pull, verify signature, validate, stage, activate and roll back configuration, rules, policy, models and software | Packages from the device management service | Active versions; self-check result | Normal | Active and previous version of each item | Failed self-check: automatic local rollback |
| Clock service | NTP client; per-stream anchors; `ts_capture`; anchor checks; clock step handling | NTP, RTP timestamps | `ts_capture`, `clock_synced`, offset | High (every frame) | Anchors per stream, offset | `clock_synced` false; alerts unaffected |
| Watchdog | Restart the pipeline and the unit when they stop | Liveness of modules | Restarts, alarm | Independent | Restart counts | Hardware watchdog restarts the unit |

## 4. Per-frame processing

```mermaid
sequenceDiagram
    participant CAM as Camera
    participant RX as Stream receiver
    participant CLK as Clock service
    participant FWD as Video forwarder
    participant DEC as Decoder
    participant DET as Detector and tracker
    participant RUL as Rule engine
    participant ALR as Alert controller
    participant MSG as Detection message builder
    participant EVT as Event builder
    participant ING as Ingest gateway
    participant BUS as Metadata bus
    CAM->>RX: RTP packets of one access unit
    RX->>CLK: rtp_ts
    CLK-->>RX: ts_capture from the stream anchor
    RX->>FWD: packets and ts_capture
    FWD->>FWD: insert SEI with ts_capture, hold if configured
    FWD->>ING: push access unit, outbound
    RX->>DEC: packets of the inference stream (sub-stream at F_inf)
    opt Frame selected at F_inf
        DEC->>DET: decoded frame
        DET->>RUL: tracked objects
        opt Rule held for minimum persistence
            RUL->>ALR: rule fired, track, rule, zone
            ALR->>ALR: policy check, drive site alert device
        end
        RUL->>MSG: objects with flags
        MSG->>BUS: detection message, QoS 0
        opt Rule fired, cleared, or alert changed
            RUL->>EVT: open or update event
            ALR->>EVT: alert record
            EVT->>EVT: write to outbox
            EVT->>BUS: event on events/edge, QoS 1
        end
    end
```

| Step | Every frame | Inferred frames only |
|------|-------------|----------------------|
| Receive packets, assign `ts_capture` | Yes | |
| Copy packets to the ring buffer | Yes | |
| Insert SEI, forward (or buffer as class E) | Yes | |
| Decode | Inference stream: every frame on the hardware decoder (the camera sends the sub-stream at F_inf, 02 section 2.1). Main stream: not decoded, except one keyframe per snapshot | Yes |
| Detect, track, evaluate rules | | Yes |
| Publish detection message | | Yes, including empty ones |
| Alert, open or update event | | Only when a rule fires, clears, or the alert changes |

| ID | Requirement | Source |
|----|-------------|--------|
| EDGE-VD-01 | The forwarded video must be the camera's original encoded H.264 stream. The unit must not decode and re-encode it. Changing the container (for example RTP to MPEG-TS for SRT) is allowed. | 02 section 3; P2 |
| EDGE-VD-02 | The unit must not draw boxes, text or masks into the forwarded video. | 02 section 3; P5 |
| EDGE-VD-03 | The unit must insert into each access unit of every forwarded stream, main stream and forwarded sub-stream, inferred or not, one SEI message of type user data unregistered (payload type 5) carrying the `ts_capture` of that frame; on the inferred stream it is the same value as in the detection message for that frame. When inference runs on the sub-stream, the detection message carries the sub-stream frame's `ts_capture` on the same edge clock, and clients match it to main-stream frames by `ts_capture` (04 section 8.1). | 02 sections 2.1, 3; 04 section 8.2 |
| EDGE-VD-04 | The unit must push each stream outbound to the ingest gateway with the chosen transport, using its own device-bound credential. | 02 section 2 step 8 |
| EDGE-VD-05 | The forwarding hold must be 0 by default. When configured, it must be one fixed delay per unit, must never wait for a detection message, and must not delay the alert path. | 02 section 3 |
| EDGE-VD-06 | If SEI insertion fails on a stream, the unit must still forward the video without SEI, count the error and raise an alarm; detections and alerts must be unaffected. | 02 section 11 |
| EDGE-VD-07 | Inference load must not cause dropped or late frames in the forwarded video beyond the benchmark limit (to be set). | 02 section 6.1 |
| EDGE-DT-01 | The unit must decode the inference stream (by default the camera's sub-stream, sent by the camera at F_inf) and run detection at F_inf per camera, and report the achieved rate as `inference_fps`. | 02 section 1 R3, section 2.1; 04 section 5 |
| EDGE-DT-02 | The tracker must keep `track_id` stable while an object is visible and unique per camera until the pipeline restarts. | 02 section 1 R4; 04 section 3 |
| EDGE-DT-03 | The unit must publish one detection message per inferred frame, including frames with no objects, one message per MQTT publish, QoS 0, on `site/{site_id}/cam/{camera_id}/detections`. | 04 sections 2, 3, 7.2 |
| EDGE-DT-04 | Boxes must be normalized 0..1 to the full source frame, origin top-left; if inference runs on a resized or cropped image, the unit must convert boxes back before publishing. On the wire, boxes are encoded as defined in 04 section 6 (normalised 16-bit integers proposed). When inference runs on the sub-stream, the sub-stream must show the same field of view as the main stream (checked at commissioning), so the boxes apply to both. | 04 section 3; 02 section 2.1 |
| EDGE-DT-05 | `frame_seq` must increase by 1 per message per camera and reset when the pipeline restarts. | 04 section 3 |
| EDGE-DT-06 | Live detections must use a small bounded send queue that drops the oldest message when full. | 04 section 7.2 |
| EDGE-DT-07 | The unit must decode the inference streams on the module's hardware video decoder and may run the detector on batches of frames from several cameras; a frame must not wait for a batch longer than the configured batch deadline (to be set, below 1 / F_inf), and each camera contributes at most one frame per batch. | 02 sections 2.1, 6 |
| EDGE-DT-07 | Nothing a viewer or consumer does at the center may change the work done on the unit. | P1 |

## 5. Time

**One-clock rule.** The unit stamps `ts_capture` in the detection messages, in the SEI and in the timing of the forwarded video from one clock, the edge clock, and one anchor per stream (02 section 4, QR-12). A uniform edge clock error then shifts video and metadata together: the overlay stays aligned and only absolute times are wrong.

**Assignment (source B, default).** At stream start and after every reconnect the clock service records the anchor (RTP timestamp of the first frame, edge wall-clock time). For each frame: `ts_capture = anchor_wallclock + (rtp_ts - anchor_rtp_ts) / clock_rate - camera_offset`. `camera_offset` removes camera encode and LAN delay and is to be measured per camera model. Source A (camera clock through RTCP sender reports) is to be verified per camera model in the prototype (02 section 4.1).

**SEI.** Layout in [doc 04, section 8.2](04-detection-metadata-and-overlay.md): UUID (16 bytes, value to be assigned), version (1 byte, `1`), `ts_capture` (8 bytes, unsigned 64-bit UTC epoch milliseconds, big-endian). The final layout is fixed in the interface specification.

**Clock errors.**

| Situation | Unit behaviour |
|-----------|----------------|
| Small offset | Accepted |
| Offset above threshold (to be set) | `clock_synced` false in health; events still created |
| Clock step (NTP corrects a large error at once) | Reset anchors on all streams; log the step size; do not reorder messages already sent |
| Anchor drifts from the edge clock beyond threshold (to be set) | Reset the anchor; health warning |
| Before the first synchronisation after boot | Wait or publish: choice in detailed design (open, section 15) |

| ID | Requirement | Source |
|----|-------------|--------|
| EDGE-TM-01 | `ts_capture` in detection messages, events (`ts_start`, `ts_end`), SEI and the forwarded video timing must come from one edge clock and one anchor per stream. | 02 section 4; 04 section 8.2; QR-12 |
| EDGE-TM-02 | The default assignment must be source B with a per-stream anchor recorded at stream start and after every reconnect; frame spacing must come from RTP timestamps, not packet arrival. A forwarded sub-stream has its own anchor on the same edge clock; the difference between main and sub-stream capture times is measured in the prototype. | 02 section 4.1 |
| EDGE-TM-03 | The unit must compare each anchor periodically with the edge clock and reset it beyond a threshold (to be set), reporting `ANCHOR_RESET` in `alarms` in health. | 02 section 4.1 |
| EDGE-TM-04 | On a clock step the unit must reset anchors on all streams, log the step size and not reorder sent messages. | 02 section 4.2 |
| EDGE-TM-05 | The unit must run an NTP client and report `clock_synced` in health. | 02 section 4.2; 04 section 5 |
| EDGE-TM-06 | Alerts must never wait for clock synchronisation. | 02 section 4.2 |

## 6. Outputs

| Output | When produced | Rate | Delivery guarantee | Topic or channel | Defined in |
|--------|---------------|------|--------------------|------------------|------------|
| Detection message | Every inferred frame | F_inf per camera | Best effort, QoS 0, bounded queue | `site/{site_id}/cam/{camera_id}/detections` | 04 section 3 |
| Backfill detection message | After an outage, from class D | Rate-limited per unit (EDGE-SF-05) | Kept within buffer capacity | `site/{site_id}/cam/{camera_id}/detections/backfill` | 04 sections 2, 7.2; 02 section 8 |
| Violation event | On creation, on end, on every change of `alert` or `track_ids` | Event rate | Must not be lost; outbox, QoS 1, removed after broker acknowledgement | `site/{site_id}/cam/{camera_id}/events/edge` | 04 sections 2, 4, 7.2 |
| Health message | Fixed period (to be set) and on state change | One per period | Best effort, QoS 0, retained; last-will on the connection | `site/{site_id}/edge/{edge_id}/health` | 04 section 5; 02 section 9 |
| Edge log record | Each alert device test, scheduled or started on site | Test rate | Must not be lost; outbox, QoS 1 | `site/{site_id}/edge/{edge_id}/log` | 04 section 5.1 |
| SEI | Every access unit of every forwarded stream | Frame rate; about 30 bytes per frame, about 6 kbit/s per camera at 25 frames per second (estimate) | Travels with the video | Inside the forwarded H.264 | 04 section 8.2 |
| Snapshot | Once per event, at or near `ts_start` | Event rate | Buffered as class B until uploaded | Evidence upload endpoint of the event service | 02 section 7.2 |
| Clip | Once per event, `ts_start - pre` to `ts_start + post` | Event rate | Buffered as class C until uploaded | Evidence upload endpoint of the event service | 02 section 7.2 |
| Forwarded video | Continuously per camera | B per camera, plus sub-stream where forwarded | Live push; class E backfill for gaps as a separate backfill stream per camera | Push to the ingest gateway | 02 section 3 |

Input from the center: the `alert_ack` command (fields `v`, `cmd`, `event_id`, `by`, `ts`; Protocol Buffers, 04 section 6), QoS 1 with a message expiry, on `site/{site_id}/edge/{edge_id}/commands` (04 section 4.2).

Fields the edge must fill (types, ranges and rules in doc 04):

- **Detection message:** `v`, `site_id`, `camera_id`, `ts_capture`, `frame_seq`, `w`, `h`, `objects[]` with `track_id`, `cls`, `conf`, `bbox`, `flags`.
- **Violation event:** `v`, `event_id`, `rev`, `site_id`, `camera_id`, `rule`, `severity`, `ts_start`, `ts_end`, `track_ids`, `zone_id` (for rules with a zone), `model_version`, `snapshot_ref` and `clip_ref` (always `null` from the unit; the event service sets them after storing the uploads), `verification` (`pending` or `not_required` only), and `alert` with `raised`, `ts_alert`, `action`, `devices`, `ack` (`ts`, `by`) and, where they apply, `ts_stop`, `stop_reason`, `suppressed_by`, or no `alert` object when the policy selects `none`.
- **Health message:** `v`, `edge_id`, `site_id`, `ts`, `cameras[]` with `camera_id`, `stream_state`, `inference_fps`, `last_frame_ts`; `alert_devices[]` with `id`, `state`, `last_test_ts`; `temperature_c`, `buffer_backlog_s`, `uplink_state`, `last_outage` (`ts_start`, `ts_end`, `bytes_buffered`, `bytes_dropped`, or `null`), `clock_synced`, `sw_version`, `model_version`, `alert_policy_version`; where available the optional `clock_offset_ms`, `cpu_pct`, `gpu_pct`, `mem_pct`, `disk_free_bytes`, `throttled`, `buffer_backlog_bytes`, `buffer_oldest_age_s`, `cameras[].dropped_frames`, and `alarms` with the active alarm codes (04 section 5). Doc 02 section 9 proposes more fields (hardware class, rule set and configuration versions, forwarder state); they are not in schema version 1 and are added only through doc 04 (additive change, 04 section 6).
- **Edge log record:** `v`, `edge_id`, `ts`, `kind` (`alert_test`), `device_id`, `result`, `trigger` (04 section 5.1).

| ID | Requirement | Source |
|----|-------------|--------|
| EDGE-EV-01 | The unit must open a violation event when a rule condition holds on a tracked object for the rule's minimum persistence, the same moment at which the alert is evaluated, with `event_id` generated on the unit and `ts_start` equal to the `ts_capture` of the first frame in which the condition held. | 02 section 7.1; 04 section 4 |
| EDGE-EV-02 | Every publication must carry the full event with `rev` incremented; publications must happen at least on creation and on end, and on every change of `alert` or `track_ids`. | 04 section 4; 02 section 7.1 |
| EDGE-EV-03 | Each event publication must be written to a persistent outbox before publishing with QoS 1 and removed only after the broker acknowledges. | 04 section 7.2 |
| EDGE-EV-04 | The unit must set `verification` to `pending` for rules on the verification list and `not_required` for the others, and must never set `confirmed` or `rejected`. | 04 section 4; 05 section 8 |
| EDGE-EV-05 | When the policy selects action `none`, the event must carry no `alert` object; when an action is selected but suppressed, `alert.raised` must be `false`, `ts_alert` null, `devices` empty and `alert.suppressed_by` set. | 04 section 4 |
| EDGE-EV-06 | The unit must set `ts_end` when the condition stops for the rule's hold-off period or the track is lost. | 02 section 7.1 |
| EDGE-EV-07 | The unit must not open a new event for the same rule on the same track within the rule's cooldown. | 02 section 7.1 |
| EDGE-EV-08 | The unit must produce one clean snapshot (no boxes) at or near `ts_start` from the main-stream keyframe nearest `ts_start`, decoded on demand (or, where configured, the decoded sub-stream frame nearest `ts_start`), encoded as JPEG, compute its cryptographic hash on the unit and upload both to the event service. | 02 section 7.2; FR-12 |
| EDGE-EV-09 | The unit must cut the clip from `ts_start - pre` to `ts_start + post` from the encoded stream without re-encoding, starting on a keyframe, compute its cryptographic hash on the unit and upload both to the event service. | 02 section 7.2; FR-12 |
| EDGE-EV-10 | Every event publication must carry `model_version`, the detection model and class list version that produced the event, and must carry `snapshot_ref` and `clip_ref` as `null`. | 04 section 4 |
| EDGE-HL-01 | The unit must publish health on its health topic at a fixed period (to be set) and on state change, QoS 0 with the retained flag. | 02 section 9; 04 sections 5, 7.2 |
| EDGE-HL-02 | Every health message must contain all fields that doc 04 section 5 marks as required, including `uplink_state` and `last_outage`. | 04 section 5; FR-25 |
| EDGE-HL-03 | The MQTT connection must carry a last-will message so the center learns of unclean disconnects. | 02 section 9 |
| EDGE-HL-04 | Every site alert device driven by the unit must appear in `alert_devices` with `state` `ok`, `unreachable` or `fault` and `last_test_ts`. | 02 section 5.9; FR-34; FR-35 |

## 7. State machines

### 7.1 Camera stream state

States are the values of `stream_state` (04 section 5).

```mermaid
stateDiagram-v2
    state "down" as DOWN
    state "ok" as OK
    state "degraded" as DEG
    [*] --> DOWN
    DOWN --> OK: RTSP session up, frames arriving, anchor set
    OK --> DEG: errors or gaps
    DEG --> OK: errors and gaps cleared
    OK --> DOWN: RTSP fails or no frames within timeout
    DEG --> DOWN: RTSP fails or no frames within timeout
    DOWN --> DOWN: reconnect with backoff
```

While a camera is `down` it produces no detections and no alerts. On every entry to `ok` from `down` the anchor is recorded again (EDGE-TM-02).

### 7.2 Violation event lifecycle

```mermaid
stateDiagram-v2
    state "Candidate, counting persistence" as CAND
    state "Open, ts_end null" as OPEN
    state "Closed, ts_end set" as CLOSED
    state "Suppressed by event cooldown" as COOL
    [*] --> CAND: rule condition on a track
    CAND --> [*]: condition clears before minimum persistence
    CAND --> OPEN: minimum persistence reached, alert evaluated, publish rev 1
    CAND --> COOL: same rule and track within cooldown
    COOL --> [*]
    OPEN --> OPEN: track_ids, alert or ack change, publish rev plus 1
    OPEN --> CLOSED: condition stopped for hold-off, or track lost, publish rev plus 1
    CLOSED --> [*]
```

The unit always publishes `snapshot_ref` and `clip_ref` as `null`; the event service sets them after it has stored the uploads (04 section 4). Verification results are written by the event service, never by the unit.

### 7.3 Site alert state

Per alert raised for a rule on a track in a zone (02 sections 5.2, 5.6).

```mermaid
stateDiagram-v2
    state "Idle" as IDLE
    state "Active, devices driven" as ACTIVE
    state "Stopped by acknowledgement" as ACKED
    state "Stopped by automatic stop" as TIMEOUT
    state "Cooldown per track and zone" as COOLDOWN
    [*] --> IDLE
    IDLE --> ACTIVE: persistence reached, policy allows, schedule active
    IDLE --> IDLE: suppressed, event only, alert.raised false
    ACTIVE --> ACKED: site button or alert_ack command
    ACTIVE --> TIMEOUT: policy timeout, ack stays null
    ACKED --> COOLDOWN
    TIMEOUT --> COOLDOWN
    COOLDOWN --> IDLE: cooldown expired
```

Each transition out of the active state republishes the event with a higher `rev`, with `alert.ts_stop` and `alert.stop_reason` set. An acknowledgement stops the device; it does not close the event.

### 7.4 Uplink state

States are the values of `uplink_state` in health (04 section 5): `connected`, `degraded`, `down`, `recovering`. The behaviour in each state is from doc 02 sections 8 and 11. Partial cases: when only one channel (MQTT or the video push) is down, the unit reports `degraded` and buffers the classes carried by that channel; when that channel returns, it reports `recovering` while the channel's backlog drains, and the recovery order of EDGE-SF-03 applies per channel.

```mermaid
stateDiagram-v2
    state "connected" as CONN
    state "degraded" as DEGR
    state "down, store-and-forward" as DOWNSF
    state "recovering, backfill" as RECOV
    [*] --> DOWNSF
    CONN --> DEGR: retransmissions, send queue growth, or one channel down
    DEGR --> CONN: queues drained
    CONN --> DOWNSF: push and MQTT fail
    DEGR --> DOWNSF: push and MQTT fail
    DEGR --> RECOV: failed channel re-established, backlog to send
    DOWNSF --> RECOV: MQTT and video push re-established
    RECOV --> CONN: buffer_backlog_s is 0
    RECOV --> DOWNSF: push and MQTT fail
```

| State | Live video | Detections | Events | Evidence | Alerting |
|-------|-----------|------------|--------|----------|----------|
| `connected` | Pushed live | Live topic | Outbox, published | Uploaded | Unchanged |
| `degraded` | SRT recovers loss within its latency window; if capacity is short, the unit sheds in the order of 02 section 5.1 (backfill, then sub-streams, then F_inf reduction, then the lowest-priority cameras), keeping events and detection messages ahead of live video; alarm | Live, ahead of live video; oldest dropped from the queue | Published, ahead of live video | Uploaded | Unchanged |
| `down` | Class E to buffer | Class D to buffer | Class A in outbox | Classes B and C to buffer | Unchanged; application acknowledgement and escalation unavailable |
| `recovering` | Live resumes at once, in parallel with class A; class E backfill last, rate-limited | Live resumes at once; class D on the backfill topic after classes B and C | Class A first, in `ts_start` order, as soon as the MQTT session is up | Classes B then C, oldest event first, after class A | Unchanged |

## 8. Site alerting

**Path.** Rule fired on a track, persistence check, policy check (schedule, cooldown per track and zone, already active), select action and devices from rule, severity, camera and zone, drive the devices, run until acknowledgement or automatic stop, record the alert block, publish the event through the outbox (02 section 5.2). Escalation to supervisors is done by the event service and depends on the uplink; it is a secondary path. **Alerting never depends on the uplink, the data center, the GPU server or verification (P7, QR-18).** Verification later updates the event record only (FR-33).

**Alert policy content** (02 section 5.3): action per rule and severity (`light`, `siren`, `voice` with message identifier, a combination code defined with the alert device choice, or `none`); device mapping per camera and zone; cooldown per track and per zone; schedules per zone or rule, and the schedule of the automatic alert device test; automatic stop timeout; accepted acknowledgement sources; escalation (used by the event service, not by the unit); policy version, reported as `alert_policy_version`. The policy does not redefine persistence: the policy is evaluated when the rule's minimum persistence is reached, at the moment the event opens (EDGE-EV-01).

**Storage.** The policy is configured centrally, signed after approval by a second person, distributed by the device management service, and stored on local disk as the active and the previous version (02 section 5.3). The unit loads it at boot without contacting the center.

**No valid policy.** The unit raises no alerts and reports `NO_VALID_ALERT_POLICY` in `alarms` in health; this must be visible at the center. Whether a default policy applies instead is open (02 open points).

**Acknowledgement paths.**

| Path | Needs uplink | Edge action | `alert.ack.by` |
|------|-------------|-------------|----------------|
| Site button | No | Stop the active alert for the zone; log; republish event | `site-button:{button_id}` |
| Supervisor in the application | Yes | On `alert_ack` for an `event_id` with an active alert, within the command's expiry: stop the device, log, republish the event; an expired command, a command for an alert no longer active, or a repeated command has no effect and sets no `alert.ack` | User id |
| Automatic stop | No | Switch the device off after the policy timeout; `alert.ack` stays `null` | Not set |

**Alarm-fatigue controls on the unit:** minimum persistence per rule, cooldowns per track and per zone, schedules, action `none` for rules where an on-site reaction is not useful. Monitoring of alerts per zone per day and of the rejected ratio is done at the center (02 section 5.8).

**Self-test and device state.** The unit tests each device automatically on the schedule in the alert policy (interval to be set; an audible test needs a schedule agreed with the site). A manual test, for example after a repair, is started only on site, with a button or maintenance input on the unit or relay module. There is no remote test command: `alert_ack` stays the only command (FR-36), and operators schedule and review tests but do not trigger them (02 section 5.9). Network devices are polled for status; relay outputs with a feedback input are checked when driven and during tests. Results are reported in `alert_devices`; each result is published with its trigger (`schedule` or `on_site`) as an edge log record on the log topic, for the audit log (04 section 5.1).

**T_alert stages** (02 section 5.5): 1 camera capture and encode; 2 pull and decode on the edge; 3 wait for the next inferred frame (up to 1 / F_inf); 4 inference and rule persistence; 5 actuation. Stages 2 to 5 are logged on the unit per frame and per alert (packet receive, decode done, inference start and done, rule fired, command sent). `ts_alert - ts_start` in the event is the edge part of T_alert (04 section 4). Target: to be set. Value: to be measured.

| ID | Requirement | Source |
|----|-------------|--------|
| EDGE-AL-01 | The unit must decide and raise site alerts locally, with the same behaviour and T_alert when the site uplink, the data center or the GPU server is down. | P7; FR-26; QR-18; C-9 |
| EDGE-AL-02 | Actuation commands must be sent before the violation event is built and published. | 02 section 5.1 |
| EDGE-AL-03 | The alert controller must run as its own process or high-priority thread with a reserved CPU share and must never be queued behind MQTT publishing, evidence upload, video forwarding or backfill. | 02 section 5.1; QR-17 |
| EDGE-AL-04 | The unit must evaluate the alert when the rule's minimum persistence is reached, at the moment the event opens (EDGE-EV-01), apply schedules, cooldown per track and per zone, and the already-active check, and select action and devices by rule, severity, camera and zone. | 02 sections 5.2, 5.3; FR-27; FR-28; FR-29 |
| EDGE-AL-05 | An unacknowledged alert must be switched off after the policy's automatic stop timeout, leaving `alert.ack` null. | 02 section 5.6; FR-29 |
| EDGE-AL-06 | A site button acknowledgement must stop the active alert for the zone without the uplink and record `alert.ack.ts` and `alert.ack.by` as `site-button:{button_id}`, the button's id from the alert policy device mapping. | 02 section 5.6; FR-31 |
| EDGE-AL-07 | The unit must act on `alert_ack` from its own commands topic, idempotently by `event_id`, stop the device and republish the event with `alert.ack`; it must discard a command past its expiry and must ignore an `alert_ack` whose alert is no longer active, without setting `alert.ack`. | 04 section 4.2 |
| EDGE-AL-08 | An acknowledgement must stop the device and must not close the violation event. | 02 section 5.6 |
| EDGE-AL-09 | The unit must store the active and previous alert policy on local disk and load the active one at boot without contacting the center. | 02 section 5.3; FR-30 |
| EDGE-AL-10 | The unit must apply only signed policies, validate references to cameras, zones and devices before activation, and keep the current policy when a new one fails. | 02 section 5.3 |
| EDGE-AL-11 | With no valid policy the unit must raise no alerts and report `NO_VALID_ALERT_POLICY` in `alarms` in health. | 02 section 5.3 |
| EDGE-AL-12 | The unit must test each mapped site alert device automatically on the schedule in the alert policy and when a test is started on site (button or maintenance input on the unit or relay module), must accept no remote test trigger, must publish each result as an edge log record with its trigger (04 section 5.1), and must record the time of the last successful test as `last_test_ts`. | 02 section 5.9; FR-34; FR-36 |
| EDGE-AL-13 | The unit must poll network devices, check relay feedback inputs where fitted, and report `ok`, `unreachable` or `fault`. | 02 section 5.9; FR-35 |
| EDGE-AL-14 | When a mapped device is not `ok`, the unit must drive the remaining mapped devices for the zone, if any, and list in `alert.devices` only the devices actually driven. | 02 section 11 |
| EDGE-AL-15 | No interface on the unit may allow the center, a command or a consumer to trigger a site alert device; `alert_ack` may only stop an active alert. | FR-36 |
| EDGE-AL-16 | Acknowledgement must be logged on the unit and recorded in the event. | 02 section 5.6; FR-31 |
| EDGE-AL-17 | Unexpected activations of a site alert device must be reported in health as `ALERT_DEVICE_UNEXPECTED_ACTIVATION` in `alarms`. | - |

## 9. Store-and-forward and recovery

Buffer classes and drop order are defined in doc 02 section 8: A events (never dropped by policy), B snapshots, C clips, D detection messages, E continuous video; drop order when full is E, D, C, B. Video buffer duration is about `disk_available_for_video / (C_edge x B)`; the outage duration to cover is an owner input and sets the disk size.

| ID | Requirement | Source |
|----|-------------|--------|
| EDGE-SF-01 | During an uplink outage the unit must keep running detection, rules and alerts and buffer classes A to E. | 02 section 8; FR-10 |
| EDGE-SF-02 | When the buffer is full the unit must drop in the order E (oldest first), D (oldest first), C, B, never A by policy, and report `DISK_FULL_CLASS_A` in `alarms` if the disk fills with class A. | 02 section 8 |
| EDGE-SF-03 | On recovery the unit must first re-establish the MQTT session and publish class A from the outbox in `ts_start` order, while resuming live video and live detections at once in parallel; then upload B and C, oldest event first; then publish D oldest first; then backfill E oldest first. | 02 section 8 |
| EDGE-SF-04 | Buffered detection messages must be published only on `site/{site_id}/cam/{camera_id}/detections/backfill`, never on the live topic. | 02 section 8; 04 section 2; FR-10 |
| EDGE-SF-05 | Backfill must be rate-limited per unit, with the limit set by the device management service so that the sum over the units of a site stays within the spare uplink capacity of U_site (a static share in version 1). | 02 section 8 |
| EDGE-SF-06 | Disk writes must never block the live pipeline or the alert path; the unit must report `DISK_NEAR_FULL` in `alarms` before the disk is full (threshold to be set). | 02 section 11 |
| EDGE-SF-07 | The local buffer must be encrypted at rest and overwritten in rotation. | - |
| EDGE-SF-08 | Health history must not be buffered; after an outage the unit must report the current state in `uplink_state` and the outage summary in `last_outage` (`ts_start`, `ts_end`, `bytes_buffered`, `bytes_dropped`) in its health message. | 02 section 8; 04 section 5 |

## 10. Configuration

Source of truth is the device management service for every item below except where noted; every item is versioned and reported in health where a field exists (02 section 10).

| Scope | Parameter | Source of truth | Default | Source doc |
|-------|-----------|-----------------|---------|-----------|
| Unit | `edge_id`, `site_id` | Assigned at provisioning and enrolment | None | 04 section 2 |
| Unit | Camera list, RTSP URLs, credential references | Device management service | To be set per site | 02 section 10 |
| Unit | Transport settings, including SRT latency window and ingest gateway addresses (more than one) | Device management service | To be set | 02 section 10 |
| Unit | Rate limits, including the backfill rate (per unit, a static share of the site's spare uplink capacity) | Device management service | To be set | 02 sections 8, 10 |
| Unit | Forwarding hold time | Device management service | 0 | 02 section 3 |
| Unit | NTP source | Device management service | To be decided | 02 section 4.2 |
| Unit | Clock offset threshold; anchor reset threshold | Device management service | To be set | 02 sections 4.1, 4.2 |
| Unit | Wait for first NTP sync before publishing, or publish | Software design | To be decided | 02 section 4.2 |
| Unit | Health period | Device management service | To be set | 04 section 2 |
| Unit | Disk alarm threshold | Device management service | To be set | 02 section 11 |
| Unit | Live detection send queue size | Software design | To be set ("small") | 04 section 7.2 |
| Unit | F_inf floor under overload | Device management service | To be set | 02 section 11 |
| Camera | F_inf | Device management service | To be set (A-12) | 02 section 10 |
| Camera | Shedding priority (low-priority cameras shed first) | Device management service | To be set | 02 sections 5.1, 11 |
| Camera | Sub-stream forwarded always or never (no on-demand control in version 1) | Device management service | To be set per camera | 02 section 10 |
| Camera | Inference stream: sub-stream or main stream | Device management service | Sub-stream for every camera with AI (section 17) | 02 section 2.1 |
| Camera | Snapshot source: main-stream keyframe or sub-stream frame | Device management service | Main-stream keyframe | 02 sections 2.1, 7.2 |
| Camera | `camera_offset` per camera model | Device management service | To be measured | 02 section 4.1 |
| Camera | No-frame timeout; reconnect backoff | Software design | To be set | 02 section 11 |
| Camera | Encoder settings: B, keyframe interval, no B-frames, audio off; sub-stream at F_inf frames per second with the same field of view as the main stream | The camera, at commissioning (not set by the unit) | To be set per model | 02 sections 2.1, 3 |
| Unit | Detector batch size and batch deadline | Device management service | To be set from the benchmark | 02 sections 2.1, 6.1 |
| Rule | Zones per camera, required equipment, confidence thresholds, minimum persistence | Device management service | To be set | 02 sections 2, 10 |
| Rule | Hold-off, event cooldown, clip `pre` and `post` | Device management service | To be set | 02 sections 7.1, 7.2 |
| Rule | Severity values | Safety team | Proposed `low`, `medium`, `high` | 04 section 4 |
| Rule | On the verification list or not | Safety team list (05 section 8); delivery to the unit with the rules (section 16) | To be set | 04 section 4; 05 section 8 |
| Alert policy | Action per rule and severity; device mapping; cooldown per track and zone; schedules; automatic stop; acknowledgement sources; escalation; version | Device management service, signed | To be set | 02 section 5.3 |
| Alert policy | Self-test interval and schedule | Device management service | To be set | 02 section 5.9 |
| Model | Model file, input settings, class list version; inference engine built per hardware class on the module | Device management service | To be set | 02 section 10; 04 section 3 |
| Software | Operating system, runtime, pipeline software | Device management service | Per hardware class | 02 section 10 |

**How updates arrive and are applied** (02 section 10): the management agent pulls packages over outbound mutual TLS; verifies the signature before installing; validates (the alert policy against cameras, zones and devices); keeps the previous version on disk; switches; runs the self-check (streams connected, inference rate within tolerance, alert policy loaded, site alert devices reachable, MQTT connected); on failure rolls back locally and automatically without the uplink and reports it. Operators can also order a rollback. Model and software updates pass the benchmark per hardware class before rollout; threshold, zone and policy changes may follow a shorter staged path.

| ID | Requirement | Source |
|----|-------------|--------|
| EDGE-MG-01 | All management traffic must be pulled by the unit over outbound mutual TLS. | 02 section 10 |
| EDGE-MG-02 | The unit must install only validly signed packages and verify the signature before installing. | 02 section 10 |
| EDGE-MG-03 | The unit must keep the previous version of every item on disk and run the self-check after every switch. | 02 section 10 |
| EDGE-MG-04 | On a failed self-check the unit must roll back automatically and locally, without the uplink, and report it; it must also roll back on operator order. | 02 section 10 |
| EDGE-MG-05 | Active versions must be reported in health so each detection or alert can be traced to what produced it. | 02 section 10 |
| EDGE-MG-06 | When the device management service is unavailable, the unit must keep running the last applied versions. | - |

## 11. Resource budget and limits

| Resource | Consumers on the unit | Formula or size | Fixed by |
|----------|----------------------|-----------------|----------|
| GPU (and deep learning accelerators where used) | Batched detector for C_edge cameras at F_inf | To be measured | C_edge benchmark (02 section 6.1) |
| Hardware decoder | C_edge sub-streams at F_inf, plus one main keyframe per snapshot (02 section 2.1) | To be measured; decode may limit before compute | Benchmark, decoder utilisation |
| CPU | RTSP, SEI insertion (parse to access-unit boundaries on every frame), container change, tracker, rules, JPEG encode, MQTT, alert controller reserved share | To be measured | Benchmark: SEI insertion CPU cost, JPEG encode cost |
| Memory (shared CPU and GPU) | Model, tracker, decoder buffers, ring buffers, hold queues, operating system | Ring buffer per camera about `B x (pre + keyframe interval)`; hold per camera about `B x hold time` (B in bit/s gives bits) | Benchmark, peak and steady memory |
| Disk | Store-and-forward buffer, outbox, active and previous versions | Video buffer duration about `disk_available_for_video / (C_edge x B)`; disk rated for continuous writes | Owner input on outage duration; benchmark disk write rate with store-and-forward active |
| Uplink, per unit | Video, SEI, detections, events, evidence, backfill | Video about `C_edge x B` plus sub-streams; SEI about 6 kbit/s per camera at 25 frames per second; detections `C_edge x F_inf x S_det` | U_site measurement; S_det measured on busy scenes |
| Uplink, per site | All units of the site | `n_s x B` plus metadata, evidence and backfill allowance, below U_site with headroom h | - |
| Units per site | | `ceil(n_s / C_edge)`; a unit does not serve two sites | - |
| Thermal | All of the above in the site enclosure | Temperature and throttling events | Benchmark at thermal steady state |

**Load shedding** (02 sections 5.1 and 11):

- Compute or thermal overload: shed backfill, then sub-streams, then reduce F_inf to the configured floor, then stop inference on the lowest-priority cameras while still forwarding their video. The alert path of cameras still inferred is never shed.
- Shedding sub-streams stops their forwarding only. A sub-stream used for inference is still pulled and decoded; its inference is reduced only by the later steps (F_inf floor, lowest-priority cameras) (02 section 2.1).
- Uplink capacity short: the same order (02 section 5.1): shed backfill, then sub-streams, then reduce F_inf to the configured floor, then the lowest-priority cameras; events and detection messages keep priority over live video; alarm. Within the metadata queues, live detections lose only their oldest queued messages when the bounded send queue overflows, and events are never dropped (04 section 7.2).

| ID | Requirement | Source |
|----|-------------|--------|
| EDGE-RS-01 | Under compute or thermal overload the unit must shed in the order backfill, sub-streams, F_inf reduction to the configured floor, inference on the lowest-priority cameras, keeping video forwarded and the alert path of inferred cameras. | 02 sections 5.1, 11 |
| EDGE-RS-02 | When uplink capacity is short the unit must keep events and detection messages ahead of live video, shed in the order of EDGE-RS-01 (backfill, sub-streams, F_inf reduction, lowest-priority cameras) and report `LOAD_SHEDDING_ACTIVE` in `alarms`. | 02 sections 8, 11 |
| EDGE-RS-03 | C_edge must be set per hardware class and model version by the benchmark; a model update that changes the model or input size must re-run the benchmark before rollout. | 02 section 6.1 |
| EDGE-RS-04 | A watchdog must restart the pipeline and the unit when they stop. | 02 sections 5.10, 11 |
| EDGE-RS-05 | The number of cameras assigned to a unit must not exceed C_edge for its hardware class. | - |

## 12. Failure behaviour

| Failure | Detection | Unit behaviour | Viewers see | Site sees |
|---------|-----------|----------------|-------------|-----------|
| Camera offline | RTSP fails or no frames within timeout | `down`; reconnect with backoff; alarm | Camera offline; stale boxes hidden | No alerts for that camera |
| Unit down (crash, power, hardware) | Center: health stops, last-will, video stops | Watchdog restart; on boot load local policy and resume alerting at once | Cameras offline | **No alerts for its cameras (safety gap)**; supervisors told by the center |
| Overheating | `temperature_c`, throttling, `inference_fps` below F_inf | Alarm; shed per EDGE-RS-01 | Boxes on some cameras less frequent or absent | Alerts kept for inferred cameras |
| Site alert device unreachable or faulty | Status poll, feedback input, self-test | State in health; drive remaining mapped devices | Maintenance alarm (operators) | That device silent until repaired |
| Uplink down | Push and MQTT fail | Store-and-forward; alerting unchanged | Site offline; events arrive late with original times | Alerts unchanged; application acknowledgement unavailable |
| Uplink degraded | Retransmissions, send queue growth | SRT recovers within latency window; shed per EDGE-RS-02; alarm | Short artefacts; delay bounded by the SRT latency | Unchanged |
| SEI insertion fails | Insertion error counter | Forward without SEI; alarm `SEI_INSERTION_FAILED` | Degraded sync, shown in client diagnostics | Unchanged |
| Clock drift or no NTP sync | `clock_synced`, offset, anchor check | Section 5 | Overlay aligned, absolute times wrong | Unchanged |
| Disk full | Disk free, write errors | Drop per class order; alarm before full | Gaps after recovery | Unchanged |
| Update fails self-check | Self-check | Automatic local rollback; alarm `ROLLBACK_DONE` | None | Unchanged after rollback |
| Memory exhaustion | Memory use, process killed | Watchdog restart; alarm; re-run benchmark | Short gap | Short gap in alerting for affected cameras during restart |
| No valid alert policy | Validation at boot or update | No alerts; `NO_VALID_ALERT_POLICY` in health | None | **No alerts**; must be visible at the center |

**Startup order** (section 16). Following P7 and the rule that the policy loads at boot without the center (02 section 5.3):

1. Start the watchdog and the clock service (NTP client).
2. Load the active configuration, rules, model and alert policy from local disk; validate the policy; if none is valid, set the alarm `NO_VALID_ALERT_POLICY`.
3. Start the alert controller; set all alert outputs to off; poll device states.
4. Start stream receivers, decoders, detector, tracker and rule engine; alerting is active from the first inferred frame, whether or not the clock is synchronised.
5. Open the MQTT session, the video push and the management connection when the uplink allows; publish the outbox first, with live video and live detections starting at once in parallel, then follow the recovery order of EDGE-SF-03.

**Restart behaviour.** On pipeline restart `frame_seq` and `track_id` reset (04 section 3). Outbox entries not acknowledged before the restart are published again; consumers deduplicate by `event_id` and `rev`. Events still open at restart are closed because their tracks are lost (EDGE-EV-06), with `ts_end` set to the last `ts_capture` the unit recorded for them. An alert active at restart is not resumed; outputs start in the off state and the rule alerts again if the violation persists (section 16).

## 13. Security on the device

The security specification (not part of this subset) is authoritative. Summary for the build:

- **Identity and enrolment**: own private key generated on the device, never leaves it; hardware-backed storage where the module offers it; certificate from the company certificate authority naming `edge_id` and `site_id`; enrolment in a controlled place before shipping; identities never reused; revocation refuses the unit at the metadata bus, ingest gateway, device management service and evidence upload endpoint.
- **Credentials:** own device key and own site's secrets only, delivered by the device management service; per-site camera and alert device credentials.
- **Site network**: site-side interface on the isolated segment with cameras and alert devices only; uplink interface outbound only to data center endpoints.
- **Connections**: MQTT 5 over TLS with mutual authentication; SRT with per-device passphrase or key (or RTMP over TLS) for live and backfill streams; mutual TLS to the device management service and the evidence upload endpoint.
- **Update and policy integrity**: only signed packages and signed policies; previous version kept; rollback; the policy copy on the unit is read-only and cannot be pushed back.

| ID | Requirement | Source |
|----|-------------|--------|
| EDGE-SC-01 | The device private key must be generated on the unit and must not leave it; hardware-backed key storage must be used where the module offers it. | - |
| EDGE-SC-02 | The unit must accept no inbound connection from the internet; every connection must be opened outbound by the unit. | C-2; A-8 |
| EDGE-SC-03 | The unit must publish only under its own `site_id`, `camera_id`s and `edge_id`, and subscribe only to its own commands topic. | 04 section 2 |
| EDGE-SC-04 | The site-side interface must be on the isolated segment and the uplink interface must allow only outbound connections to data center endpoints. | - |
| EDGE-SC-05 | Every channel from the unit over the uplink must be encrypted. | QR-14 |
| EDGE-SC-06 | The unit must hold only its own device key and its own site's secrets. | - |

## 14. Acceptance tests

An edge build passes all tests below on the target hardware class before a site rollout. Pass criteria marked "to be set" are agreed with the quality targets in doc 01. EDGE-DT-07 is checked by design inspection.

| Test | Method | Requirements | Measurement relied on | Pass criterion |
|------|--------|--------------|----------------------|----------------|
| AT-01 Local alert, uplink connected and disconnected | Stage a violation in front of a camera with a reference clock; film scene and device with an independent high-frame-rate camera; repeat with the uplink disconnected; compare the time of the actuation command with the time of the event publication in the edge logs | EDGE-AL-01, AL-02 | T_alert (02 section 5.5) | T_alert within target (to be set); no difference with the uplink disconnected; actuation command sent before the event is published |
| AT-02 T_alert under full load | AT-01 at C_edge cameras, chosen F_inf, with forwarding and backfill active; read per-stage edge logs | EDGE-AL-03 | T_alert stages 2 to 4 (02 section 6.1) | Within target (to be set) |
| AT-03 C_edge benchmark | Add cameras one at a time to thermal steady state in the target enclosure, with forwarding, buffering and alert path active | EDGE-RS-03, RS-05, DT-01, DT-02, VD-07, IN-01, IN-04 | All measurements of 02 section 6.1 | Sustained F_inf, maximum temperature, maximum dropped frames: to be set; one RTSP session per main stream, its packets feeding forwarder, ring buffer and decoder; `track_id` stable for a tracked object; cameras assigned to the unit not more than the C_edge found |
| AT-04 SEI on every frame | Capture the forwarded main stream and a forwarded sub-stream; check one SEI per access unit with the project UUID, version and `ts_capture`; compare with detection messages of inferred frames; compare picture data with the camera stream | EDGE-VD-01, VD-02, VD-03, VD-04, TM-01, IN-02 | SEI insertion CPU cost and size per frame (02 section 6.1) | Every access unit carries it; values equal; picture data unchanged; sub-stream forwarded continuously with SEI; both streams received at the ingest gateway as pushed by the unit with its own credential |
| AT-05 Overlay sync, edge part | Run the doc 04 section 8.4 test with the build | EDGE-TM-01, TM-02 | Overlay sync accuracy | T_sync and S_sync: to be set |
| AT-06 Message contracts | Validate sample and recorded detection, event, health and edge log messages against the `.proto` files | EDGE-DT-03, DT-04, DT-05, EV-02, EV-04, EV-10, HL-01, HL-02 | 04 section 6 rule 8 | All messages valid; one detection message per inferred frame, frames with no objects included, QoS 0, on the camera's detections topic, `frame_seq` rising by 1, boxes relative to the full source frame; event `rev` incremented on every publication, with publications at creation, at end and on every change of `alert` or `track_ids`; `verification` `pending` or `not_required` as per the verification list; `model_version` set, `snapshot_ref` and `clip_ref` null; health arrives at the configured period and on state change, QoS 0, retained |
| AT-07 Uplink cut and recovery | Cut the uplink for a set period during activity; restore | EDGE-SF-01, SF-03, SF-04, SF-05, SF-08, EV-03, DT-06 | Uplink loss behaviour; QR-9 | No event lost; recovery order as specified; backfill only on the backfill topic; live plus backfill within U_site; live send queue stays bounded and drops oldest; `uplink_state` and `last_outage` reported in health after recovery |
| AT-08 Disk full | Fill the buffer during an outage | EDGE-SF-02, SF-06 | Disk write rate (02 section 6.1) | Drop order E, D, C, B; A kept; alarm before full; alerts and live pipeline unaffected |
| AT-09 Acknowledgement | Site button with uplink down; `alert_ack` with uplink up; repeat the same command; leave one alert unacknowledged until the automatic stop | EDGE-AL-05 to AL-08, AL-16, IN-05 | None | Device stops; `alert.ack` set as specified; repeat has no effect; event stays open; unacknowledged alert: device off, `alert.ack` null |
| AT-10 Alert policy handling | Push an unsigned policy, an invalid policy, then remove all valid policies; reboot during an outage | EDGE-AL-09, AL-10, AL-11 | None | Invalid and unsigned rejected; no alerts and alarm without a valid policy; local policy active after reboot |
| AT-11 Alert device faults and self-test | Disconnect a network device and a relay feedback circuit; let the scheduled test run; start a test on site with the button or maintenance input; try to start a test through the commands topic; force an activation of a device from outside the unit | EDGE-AL-12, AL-13, AL-14, AL-15, AL-17, HL-04 | None | State `unreachable` or `fault` in health; remaining devices driven; `last_test_ts` updated; each result received at the center as an edge log record on the log topic with `trigger` `schedule` or `on_site`, including a failed test; no test starts from the commands topic; the forced activation reported as `ALERT_DEVICE_UNEXPECTED_ACTIVATION` |
| AT-12 Policy rules | Staged violations against persistence, hold-off, cooldowns, schedule and action `none` | EDGE-AL-04, EV-01, EV-05, EV-06, EV-07 | None | Alerts and events as configured; `ts_end` set after the hold-off; action `none` gives no `alert` object; a suppressed alert gives `alert.raised` `false` with `alert.suppressed_by` set |
| AT-13 Clock | Block NTP; force a clock step; let a stream's anchor drift beyond the reset threshold (to be set); disconnect and reconnect a camera | EDGE-TM-02 to TM-06, IN-03 | Clock offset (QR-12) | `clock_synced` false; anchors reset; `ANCHOR_RESET` in `alarms` after the drift; `stream_state` `down` while the camera is disconnected and other cameras running; alerts unaffected |
| AT-14 Update and rollback | Install a signed update that fails the self-check with the uplink down; make the device management service unavailable; offer an unsigned package; order a rollback as operator | EDGE-MG-01 to MG-06 | None | Automatic local rollback; reported on reconnect; unsigned package not installed; rollback on operator order; active versions in health match the running ones after each change; management traffic pulled by the unit over outbound mutual TLS; unit keeps running the last applied versions while the device management service is unavailable |
| AT-15 Overload | Raise load or temperature beyond C_edge conditions | EDGE-RS-01 | Benchmark | Shedding in the specified order; alert path kept |
| AT-16 Restart | Kill the pipeline and power-cycle the unit during an alert and with outbox entries pending | EDGE-RS-04, EV-03, HL-01, HL-03 | None | Restart by watchdog; outbox delivered; `frame_seq` and `track_id` reset; events open at restart closed as track lost with `ts_end` set; alert active at restart not resumed, outputs off at start; last-will received and health published again |
| AT-17 SEI failure | Feed a stream that breaks access-unit parsing | EDGE-VD-06 | None | Video still forwarded; alarm; detections and alerts unaffected |
| AT-18 Forwarding hold | Run with hold 0 and with a configured hold | EDGE-VD-05 | Capture-to-message latency and video path delay | Video delayed by the hold only; alert timing unchanged |
| AT-19 Evidence | Staged violations; inspect uploads | EDGE-EV-08, EV-09 | JPEG encode cost (02 section 6.1) | Clean snapshot; clip from `ts_start - pre` to `ts_start + post`, starting on a keyframe, not re-encoded |
| AT-20 Security | Port scan of the uplink interface; publish under another site; subscribe to another unit's commands; check every channel for encryption; inspect the local buffer for encryption at rest; inspect key storage and the secrets held on the unit; inspect that the site-side interface is on the isolated segment; try to trigger a site alert device from the center through the commands topic | EDGE-SC-01 to SC-06, AL-15, SF-07 | Security go-live checklist | No listening service on the uplink; refusals; all channels encrypted; local buffer encrypted; private key generated on the unit, not exportable, in hardware-backed storage where the module offers it; only the unit's own device key and its own site's secrets held; site-side interface on the isolated segment only; the trigger of a site alert device refused |
| AT-21 Degraded uplink | Limit the uplink bandwidth below the site's need during activity | EDGE-RS-02 | Uplink loss behaviour | Shedding in the order of EDGE-RS-01; events and detection messages ahead of live video; `LOAD_SHEDDING_ACTIVE` reported; alerts unaffected |

## 15. Open values

| Value | Owner | Tracked in |
|-------|-------|-----------|
| Installed module per site and hardware classes | Owner input | - |
| C_edge per hardware class and model version; safety margin; thermal run duration | Prototype measurement | 02 section 6.1 |
| With inference on the sub-stream: sub-stream resolution and frame rate per camera model, detection accuracy at that resolution, main and sub-stream capture time difference, batch size and batch deadline, cameras per unit | Measurement on the board with the benchmark tool | 02 sections 2.1, 6.1 |
| F_inf per camera or rule; detection accuracy at that F_inf; F_inf floor | Prototype measurement, AI and model team | 02 open points |
| B, keyframe interval, camera settings per model | Owner input | - |
| U_site per site; uplink headroom h | Owner input, measurement | - |
| Outage duration to cover (sets disk size) | Owner input | 02 section 8 |
| T_alert target; T_alert per stage | Owner input (safety team); prototype measurement | QR-17; 02 section 5.5 |
| Alert devices per site; alert device choice | Owner input | - |
| Alert policy values: cooldowns, schedules, automatic stop, self-test interval and schedule | Owner input (safety team) | 02 section 5.3 |
| Behaviour with no valid policy beyond the alarm | Owner decision | 02 open points |
| Rule values: minimum persistence, hold-off, cooldown, clip `pre` and `post`, confidence thresholds | AI and model team | 02 open points |
| Final `severity` values, violation codes, `alert.action` codes | Interface specification with the safety team | 04 open points |
| SEI UUID and final payload layout | Interface specification | 04 section 8.2 |
| SEI insertion CPU cost and size per frame; JPEG encode cost | Prototype measurement | 02 section 6.1 |
| `ts_capture` source per camera model; `camera_offset` | Prototype measurement | 02 section 4.1 |
| NTP source; offset and anchor thresholds; wait or publish before first sync | Detailed design | 02 section 4.2 |
| Health period; proposed health fields | Interface specification | 04 section 5; 02 section 9 |
| Camera no-frame timeout; reconnect backoff; disk alarm threshold; send queue size | Detailed design | 02 section 11 |
| Forwarding hold time (0 unless measurements require it) | Prototype measurement | 04 section 8.1 |
| S_det | Prototype measurement | 01 section 6; 04 section 11 |
| Evidence upload protocol | Interface specification | - |
| Video transport and SRT latency window | Prototype measurement, owner | - |
| Observation periods and thresholds for staged rollout and rollback | Owner input | 02 section 10 |
| Certificate validity; hardware-backed key storage | Security specification | - |

## 16. Added in this document

The seven items below go beyond the source documents. They are part of the design.

1. Module names not used in doc 02: clock service, health reporter, management agent, watchdog, MQTT session (section 3).
2. The priority column of the module table as a ranking (section 3), derived from 02 sections 5.1 and 11 and 04 section 7.2.
3. The transitions between the `uplink_state` values and the condition `buffer_backlog_s` equal to 0 for leaving `recovering` (section 7.4). The state names themselves are settled: they are the `uplink_state` values of doc 04 section 5.
4. Startup order in section 12, including setting all alert outputs to off at start.
5. On restart: events still open are closed as track lost with `ts_end` set to the last recorded `ts_capture`; an alert active at restart is not resumed (section 12).
6. Delivery of the verification list membership per rule to the unit together with the rules (section 10).
7. Acceptance test methods AT-04 (picture data compared with the camera stream), AT-16, AT-17 and AT-20 (section 14), which are not described in the source documents.

## 17. Inference on the sub-stream

The changes below raise the number of cameras one unit can analyse (02 section 2.1). They are part of the design.

1. Inference reads the camera's sub-stream, which the camera sends at F_inf; the main stream is still forwarded to the data center unchanged and not decoded, with its capture-time SEI. Every camera with AI goes through the edge AI unit.
2. The unit decodes the inference streams on the module's hardware decoder and scales frames in hardware; the development decoder stays for development and tests only.
3. The detector runs batched inference across cameras on the module's inference runtime, with reduced precision and the deep learning accelerators as options chosen by benchmark.
4. The snapshot comes from the main-stream keyframe nearest `ts_start`, decoded on demand, or the sub-stream frame where configured.
5. Cameras per unit are measured on the board with a benchmark tool that reports cameras per unit, inference rate per camera, CPU, GPU, accelerator and decoder use, memory, temperature and alert latency. No capacity figure is assumed before that measurement.

## Related documents

- [00. Solution overview](00-solution-overview.md)
- [01. Requirements and assumptions](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md)
- [05. Burned-in streams and GPU server](05-burned-in-streams-and-gpu-server.md)
