# 04. Detection metadata and overlay

## Purpose

This document is the authoritative definition of the data contracts that carry detection results and alerts: the topic layout on the metadata bus, the detection message, the violation event (including its site alert record) and the health message. It also defines how metadata travels from the edge AI unit to the metadata store and the viewer client, how the viewer client keeps boxes in step with the video using the capture timestamp that each frame carries in the video as SEI, how boxes and alerts are rendered in live view and playback, and how the parts behave when something fails. Other documents refer to these contracts and do not redefine them.

## 1. Why boxes travel as data

Detection boxes are sent as small data messages, not drawn into the video pixels (P3). The viewer client draws them on a canvas over the clean video, matched by the capture timestamp of their frame. The edge AI unit carries the capture timestamp of every frame inside the video as SEI, so the client knows exactly which capture time it is displaying (section 8). In recorded video the SEI of the first frame of each file is missing, and the client derives that frame's time from the next frame (section 8.2).

- **Cost.** Drawing into pixels means decode, draw and encode; doing it per viewer makes GPU load follow the audience. A data message is produced once per camera and serves every viewer (P1, P6).
- **Quality and latency.** Clean video is relayed without re-encoding (P2), so it keeps the camera's quality and adds no encode delay.
- **Evidence.** The recorder stores clean video (P5). The same metadata is stored in the metadata store and drawn again during playback, so the overlay can be shown or hidden without touching the evidence.
- **Flexibility.** Each viewer can hide the overlay, filter or show labels with no server change. External consumers get the same data in machine-readable form ([06](06-integration-interfaces.md)).

Burned-in streams exist only for consumers that cannot draw an overlay (P4, [05](05-burned-in-streams-and-gpu-server.md)). They consume the same detection messages.

## 2. Topic layout

| Topic | Publisher | Subscribers | Content and rate |
|-------|-----------|-------------|------------------|
| `site/{site_id}/cam/{camera_id}/detections` | Edge AI unit, or central inference for its cameras | Viewer client, external consumer, overlay renderer, metadata store | One detection message per inferred frame, F_inf per camera |
| `site/{site_id}/cam/{camera_id}/detections/backfill` | Edge AI unit | Metadata store only | Detection messages buffered during an uplink outage, published after recovery at a limited rate |
| `site/{site_id}/cam/{camera_id}/events` | Event service only | Viewer client, external consumer, verification service | Merged violation events with the event service's `rev` (section 4), on start, update, end, alert change, verification result. When the policy selects `alert.action` `none`, the event carries no `alert` object. |
| `site/{site_id}/cam/{camera_id}/events/edge` | Edge AI unit, or central inference for its cameras | Event service only | Violation events as raised on the edge, with the edge's own `rev` counter, through the outbox. Never read by viewer clients or external consumers. |
| `site/{site_id}/edge/{edge_id}/health` | Edge AI unit | Operations monitoring; event service (unit reachability only, section 4.2) | Health message at a fixed period (to be set) and on state change |
| `site/{site_id}/edge/{edge_id}/log` | Edge AI unit | Event service only | Edge log records (section 5.1), for example each alert device test; QoS 1 through the outbox |
| `site/{site_id}/edge/{edge_id}/commands` | Event service | That edge AI unit only | Alert acknowledgements made in the application (section 4.2) |

Rules:

- `site_id`, `camera_id`, `edge_id`, alert device ids and site button ids are stable identifiers assigned at provisioning, made of lowercase letters, digits, `-` and `_`. `camera_id` is unique across the deployment; `site_id` in the topic serves routing and authorization.
- An edge AI unit publishes only under its own `site_id` and for its own cameras, publishes violation events only on `events/edge`, and subscribes only to its own `commands` topic. The broker enforces this with per-device credentials and topic access rules.
- Live clients never subscribe to `detections/backfill`. The broker denies it to every identity except the metadata store writer, so a reconnecting site cannot flood live viewers with old boxes.
- Only the event service publishes on `events`: it merges the edge publications from `events/edge` with the fields it owns and publishes the result with its own `rev` (section 4). Central inference publishes like an edge AI unit, for the cameras assigned to it ([05](05-burned-in-streams-and-gpu-server.md), section 1).
- Subscribers select cameras by topic: a client watching two cameras receives those two cameras' detections only.

## 3. Detection message

One message per inferred frame. Protocol Buffers (section 6), schema version 1.

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `v` | integer | yes | Schema version, `1`. |
| `site_id` | string | yes | Site of the camera, as in the topic. |
| `camera_id` | string | yes | Camera that produced the frame, as in the topic. |
| `ts_capture` | integer | yes | UTC epoch milliseconds when the frame was captured. The join key between metadata and video (section 7.1). |
| `frame_seq` | integer | yes | Inferred-frame counter for this camera, +1 per message, reset when the edge pipeline restarts. Detects gaps and reordering; a consumer that needs every message reads a gap from the metadata store (section 11). |
| `w` | integer | yes | Width in pixels of the source frame. |
| `h` | integer | yes | Height in pixels of the source frame. |
| `objects` | array | yes | Detected objects. An empty array means "nothing detected" and tells the client to clear the boxes. |
| `objects[].track_id` | integer | yes | Tracker identity, stable across frames while tracked, unique per camera until the edge pipeline restarts. |
| `objects[].cls` | string | yes | Class from the model's class list, for example `person`. The list is versioned with the model. |
| `objects[].conf` | number | yes | Confidence, 0..1. |
| `objects[].bbox` | array of 4 numbers | yes | `[x, y, w, h]` normalized 0..1 to the full source frame, origin top-left; `x, y` is the top-left corner. On the wire, normalised 16-bit integers are proposed (section 6). |
| `objects[].flags` | array of strings | yes | Violation codes for this object in this frame, for example `NO_HELMET`; empty when compliant. Same vocabulary as `rule` in events. |

Rules: a message is sent for every inferred frame, including empty ones, so the client can tell "nothing there" from "no data". Coordinates refer to the full camera frame; if the edge infers on a resized or cropped image it converts them back before publishing. One MQTT publish carries one message.

Example, rendered as JSON for reading; the wire format is Protocol Buffers (section 6). Identifiers, codes and values in all examples are illustrative:

```json
{
  "v": 1,
  "site_id": "site-017", "camera_id": "site-017-cam-04",
  "ts_capture": 1767225600123, "frame_seq": 482910,
  "w": 1920, "h": 1080,
  "objects": [
    { "track_id": 311, "cls": "person", "conf": 0.91, "bbox": [0.412, 0.188, 0.071, 0.302], "flags": ["NO_HELMET"] },
    { "track_id": 312, "cls": "person", "conf": 0.86, "bbox": [0.655, 0.240, 0.064, 0.281], "flags": [] }
  ]
}
```

## 4. Violation event

One violation by one or more tracked objects over a period of time. The edge AI unit creates it when a rule holds for the rule's minimum persistence, evaluates and raises the site alert at the same moment according to the alert policy (P7, [02](02-edge-ai-unit.md)), and updates it as the violation and the alert change. The event service then stores it, links evidence, notifies supervisors and records the verification result ([05](05-burned-in-streams-and-gpu-server.md), section 8).

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `v` | integer | yes | Schema version, `1`. |
| `event_id` | string | yes | Globally unique id generated on the edge (for example a UUID), so events can be created offline. |
| `rev` | integer | yes | Revision, incremented on every publication of the same `event_id`. Consumers keep the highest `rev`. On `events/edge` it is the edge's counter; on `events` it is the event service's counter (section 2). |
| `site_id` | string | yes | Site of the camera. |
| `camera_id` | string | yes | Camera on which the violation was seen. |
| `rule` | string | yes | Violation code, for example `NO_HELMET`, `NO_HARNESS`, `RESTRICTED_ZONE`. Same vocabulary as `flags`. |
| `severity` | string | yes | Proposed values `low`, `medium`, `high`; final set to be confirmed with the safety team. |
| `ts_start` | integer | yes | `ts_capture` of the first frame in which the rule condition held on the track (the start of the persistence count). |
| `ts_end` | integer or null | yes | `ts_capture` of the last frame of the violation; `null` while ongoing. |
| `track_ids` | array of integers | yes | Tracks involved, as in detection messages of the same camera. |
| `zone_id` | string | no | Zone of the rule that fired, as configured on the edge AI unit; absent for rules without a zone. Set by the edge AI unit. |
| `model_version` | string | yes | The detection model and class list version that produced the event; same value as `model_version` in health. Set by the edge AI unit. |
| `snapshot_ref` | string or null | yes | Reference to the snapshot uploaded by the edge, resolved through the event service. Set by the event service after it has stored the upload; the edge always sends `null`. |
| `clip_ref` | string or null | yes | Reference to the clip uploaded by the edge (or a recorder interval as fallback). Set by the event service after it has stored the upload; the edge always sends `null`. |
| `verification` | string | yes | `pending`, `confirmed`, `rejected` or `not_required`. The edge sends `pending` for rules on the verification list and `not_required` for the others. Only the verification service, through the event service, sets `confirmed` or `rejected`. |
| `alert` | object or absent | no | Site alert record. Absent when the alert policy selects action `none` for this rule and severity. |
| `alert.raised` | boolean | yes, in `alert` | Whether a site alert device was actually driven. `false` when an action was selected but suppressed (for example cooldown or schedule). |
| `alert.ts_alert` | integer or null | yes, in `alert` | UTC epoch milliseconds when the edge AI unit commanded the site alert device; `null` when `raised` is false. `ts_alert − ts_start` is the edge part of T_alert and therefore includes the minimum persistence. |
| `alert.action` | string | yes, in `alert` | Action from the alert policy: `light`, `siren`, `voice`, or a combination code defined with the alert device choice. |
| `alert.devices` | array of strings | yes, in `alert` | Ids of the site alert devices driven; empty when `raised` is false. |
| `alert.ack` | object or null | yes, in `alert` | `null` until acknowledged; then `{ "ts": UTC epoch ms, "by": "site-button:{button_id}" or a user id }`, where `button_id` is the button's stable id, assigned at provisioning and listed in the alert policy device mapping. |
| `alert.ts_stop` | integer | no | UTC epoch milliseconds when the device was switched off; absent while the alert is active. |
| `alert.stop_reason` | string | no | Why the device stopped: `ack`, `timeout` or `restart`. Set together with `alert.ts_stop`. |
| `alert.suppressed_by` | string | no | Why a selected action was not driven, when `raised` is false: `cooldown`, `schedule`, `already_active` or `no_device`. |

Rules:

- Every publication carries the full event, not a delta. Publications happen at least on creation and on end, and on every change of `alert`, references or `verification`.
- **Field ownership and `rev`.** The edge AI unit owns every field except `snapshot_ref` and `clip_ref` (set by the event service after it has stored the uploads; the edge sends `null`), `verification` results and the acknowledgement made in the application. The edge AI unit publishes on `events/edge` with its own `rev` counter. The event service alone publishes on `events`: it merges by ownership and publishes the merged event with its own `rev`, incremented on every publication, so viewer clients and external consumers see one canonical sequence. An edge publication with a `rev` not higher than the last one the event service has seen from the edge is a duplicate and is ignored.
- When the alert policy selects `alert.action` `none`, the event carries no `alert` object; otherwise `alert` is present, with `raised` false if the action was suppressed.
- Events must not be lost (section 7.2).

### 4.1 Example

As published by the event service after verification and after acknowledgement at the site:

```json
{
  "v": 1,
  "event_id": "0f6c2a7e-6a51-4d0b-9a4e-3c1d2b7f9e10",
  "rev": 5,
  "site_id": "site-017", "camera_id": "site-017-cam-04",
  "rule": "NO_HELMET", "severity": "high",
  "ts_start": 1767225598040, "ts_end": 1767225631870,
  "track_ids": [311], "model_version": "ppe-det-2026.11",
  "snapshot_ref": "evt/0f6c2a7e-6a51-4d0b-9a4e-3c1d2b7f9e10/snapshot.jpg",
  "clip_ref": "evt/0f6c2a7e-6a51-4d0b-9a4e-3c1d2b7f9e10/clip.mp4",
  "verification": "confirmed",
  "alert": { "raised": true, "ts_alert": 1767225598410, "action": "siren", "devices": ["site-017-siren-02"],
             "ack": { "ts": 1767225612200, "by": "site-button:site-017-btn-01" }, "ts_stop": 1767225612200, "stop_reason": "ack" }
}
```

### 4.2 Acknowledgement from the application

An acknowledgement made on site (a button wired to the edge AI unit) is handled locally: the edge stops the device and publishes the event with `alert.ack` set. An acknowledgement made by a supervisor in the application must travel back to the site. Two paths were considered:

| Path | How | Assessment |
|------|-----|------------|
| Metadata bus command (chosen) | The event service checks the user's permission, logs the action and publishes the command message (fields `v`, `cmd` = `alert_ack`, `event_id`, `by`, `ts`; Protocol Buffers, section 6) with QoS 1 on the edge's `commands` topic. The edge AI unit is already connected and subscribed, stops the device and republishes the event with `alert.ack`. | Low latency over the existing outbound connection; nothing new on site. |
| Device management service | The acknowledgement is queued as a management action and delivered with configuration. | Built for configuration with staged rollout, not for runtime actions; latency depends on its delivery cycle. |

Decision: the metadata bus command. The device management service keeps alert policy, rules and models. The command is idempotent by `event_id` and carries an expiry: the MQTT message expiry interval, and the unit discards a command whose `ts` is older than a maximum age (to be set). The unit ignores an `alert_ack` whose alert is no longer active and then does not set `alert.ack`. The event service reports the acknowledgement as successful only when the republished event with `alert.ack` arrives within a timeout (to be set), otherwise as "not delivered"; it treats a unit as unreachable from its last-will message or stale health (central services, the event service and operations monitoring, may read edge health and last-will; viewer clients never do) and then reports "not delivered" at once. If the uplink is down, the command is not delivered and the site alert stops by its automatic timeout or the site button. External consumers cannot publish commands in the first version.

## 5. Health message

Published by each edge AI unit at a fixed period and on state change, for operations monitoring. The viewer client does not read health; it takes the camera state (live, offline, live without detections) from "List cameras" ([06](06-integration-interfaces.md), section 5).

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `v` | integer | yes | Schema version, `1`. |
| `edge_id` | string | yes | Edge AI unit. |
| `site_id` | string | yes | Site of the edge AI unit. |
| `ts` | integer | yes | UTC epoch milliseconds when produced. |
| `cameras` | array | yes | One entry per camera assigned to this unit. |
| `cameras[].camera_id` | string | yes | Camera. |
| `cameras[].stream_state` | string | yes | `ok` (frames arriving and forwarded), `degraded` (errors or gaps), `down` (no frames). |
| `cameras[].inference_fps` | number | yes | Measured inference rate over the last period; compare with F_inf. |
| `cameras[].last_frame_ts` | integer or null | yes | `ts_capture` of the last frame received from the camera; `null` before the first frame. |
| `cameras[].dropped_frames` | integer | no | Frames dropped for this camera over the last period. |
| `alert_devices` | array | yes | One entry per site alert device driven by this unit; empty if none. |
| `alert_devices[].id` | string | yes | Alert device id. |
| `alert_devices[].state` | string | yes | `ok`, `unreachable` or `fault`. |
| `alert_devices[].last_test_ts` | integer or null | yes | UTC epoch milliseconds of the last successful periodic alert test; `null` if never tested. |
| `temperature_c` | number | yes | Module temperature, degrees Celsius, as reported by the device. |
| `cpu_pct` | number | no | CPU use over the last period, percent. |
| `gpu_pct` | number | no | GPU use over the last period, percent. |
| `mem_pct` | number | no | Memory use (shared CPU and GPU), percent. |
| `disk_free_bytes` | integer | no | Free space on the buffer disk, bytes. |
| `throttled` | boolean | no | Whether the module is throttling for temperature or power. |
| `buffer_backlog_s` | number | yes | Seconds of video and metadata buffered and not yet delivered; 0 when the uplink keeps up. |
| `buffer_backlog_bytes` | integer | no | Bytes in the local buffer not yet delivered. |
| `buffer_oldest_age_s` | number | no | Age in seconds of the oldest undelivered item in the local buffer. |
| `uplink_state` | string | yes | State of the unit's site uplink: `connected`; `degraded` (capacity short, or one channel, MQTT or video push, down while the other works, with the data of the down channel buffered); `down` (both channels down, store-and-forward); or `recovering` (the buffered backlog of a channel being sent). |
| `last_outage` | object or null | yes | Summary of the most recent uplink outage; `null` if there has been none since the unit started. |
| `last_outage.ts_start` | integer | yes, in `last_outage` | UTC epoch milliseconds when the outage started. |
| `last_outage.ts_end` | integer | yes, in `last_outage` | UTC epoch milliseconds when the uplink was restored. |
| `last_outage.bytes_buffered` | integer | yes, in `last_outage` | Bytes written to the local buffer during the outage. |
| `last_outage.bytes_dropped` | integer | yes, in `last_outage` | Bytes dropped from the local buffer when it was full (02 section 8 drop order). |
| `clock_synced` | boolean | yes | Whether the NTP client reports the clock as synchronised. |
| `clock_offset_ms` | number | no | Estimated offset of the edge clock from the NTP source, milliseconds. |
| `sw_version` | string | yes | Edge software release. |
| `model_version` | string | yes | Detection model and class list version. |
| `alert_policy_version` | string | yes | Version of the alert policy active on the unit, as distributed by the device management service. |
| `alarms` | array of strings | no | Active alarm codes, open vocabulary (section 6); absent or empty when none is active. Minimum codes: `NO_VALID_ALERT_POLICY`, `ALERT_DEVICE_UNEXPECTED_ACTIVATION`, `ANCHOR_RESET`, `DISK_FULL_CLASS_A`, `DISK_NEAR_FULL`, `SEI_INSERTION_FAILED`, `LOAD_SHEDDING_ACTIVE`, `ROLLBACK_DONE`. |

Example:

```json
{
  "v": 1,
  "edge_id": "site-017-edge-02", "site_id": "site-017", "ts": 1767225600000,
  "cameras": [
    { "camera_id": "site-017-cam-03", "stream_state": "ok", "inference_fps": 4.9, "last_frame_ts": 1767225599960 },
    { "camera_id": "site-017-cam-04", "stream_state": "degraded", "inference_fps": 3.1, "last_frame_ts": 1767225599870 }
  ],
  "alert_devices": [
    { "id": "site-017-siren-02", "state": "ok", "last_test_ts": 1767139200000 },
    { "id": "site-017-speaker-01", "state": "unreachable", "last_test_ts": 1767139200000 }
  ],
  "temperature_c": 61.5, "buffer_backlog_s": 0, "clock_synced": true, "uplink_state": "connected",
  "last_outage": { "ts_start": 1767171600000, "ts_end": 1767173400000, "bytes_buffered": 2150000000, "bytes_dropped": 0 },
  "sw_version": "1.4.2", "model_version": "ppe-det-2026.11", "alert_policy_version": "site-017-ap-12"
}
```

An `alert_devices[].state` other than `ok` raises a maintenance alarm at the center.

### 5.1 Edge log record

Published by the edge AI unit on `site/{site_id}/edge/{edge_id}/log` for records the center keeps in the audit log. QoS 1 through the same persistent outbox as events (buffer class A, [02](02-edge-ai-unit.md), section 8). The event service stores each record and deduplicates by `edge_id`, `kind`, `device_id` and `ts`. Version 1 defines one kind, `alert_test`.

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `v` | integer | yes | Schema version, `1`. |
| `edge_id` | string | yes | Edge AI unit. |
| `ts` | integer | yes | UTC epoch milliseconds of the recorded action; for `alert_test`, the test time. |
| `kind` | string | yes | Record kind, open vocabulary; `alert_test` in version 1. |
| `device_id` | string | yes, for `alert_test` | Alert device tested. |
| `result` | string | yes, for `alert_test` | `pass` or `fail`. |
| `trigger` | string | yes, for `alert_test` | `schedule` or `on_site`. |

## 6. Encoding and schema versioning

**Decision.** Every message on the metadata bus (detection, event, health, command, edge log record, and the request and response for stored detections in section 11) is encoded with Protocol Buffers; no message on the metadata path is JSON. Transport is MQTT 5 over TCP with TLS, and MQTT 5 over WebSocket with TLS for browsers; HTTP appears only in the WebSocket handshake. The field tables in this document are the logical contract: field names, required or optional status and meaning do not change with the encoding, and the JSON examples are a readable rendering of the same messages, not a wire format. Bounding boxes are proposed on the wire as normalised 16-bit integers (0 to 65535 for 0..1); the final encoding is fixed in the interface specification. Detection messages stay QoS 0 for every consumer, including backend consumers, and violation events stay QoS 1 (section 7.2). The size saving over JSON is an estimate to be measured in the prototype; S_det keeps its definition as the measured stored size.

Rules for all message types (detection, event, health, command, edge log record):

1. Every message carries `v`; consumers read it first.
2. **Additive changes keep the version:** a new optional field, or a new value in an open vocabulary (`cls`, `flags`, `rule`, `alert.action`, `alarms`, `kind`). Schema version 1 is not released yet; its field set, including the required fields `rev`, `alert_devices`, `model_version`, `uplink_state` and `last_outage`, is fixed at the first release. After the first release, a new field may only be optional, and it gets a new field number; field numbers are never reused.
3. **Breaking changes increase the version:** removing or renaming a field, changing a type, unit, meaning or field number, or making an optional field required.
4. **Consumers ignore unknown fields** and never reject a message for containing one.
5. **Unknown codes are treated as generic:** an unknown `flags` or `rule` is drawn as a violation labelled with the raw code; an unknown `cls` as a neutral box.
6. **Unknown major versions are skipped** and counted in a metric, not guessed.
7. **Breaking changes are dual-published** (by the edge or a central translator) until all consumers have moved.
8. Schemas live as Protocol Buffers `.proto` files in the edge software repository, with a field number for every field of the tables in this document; the edge test suite validates sample messages against them.

## 7. Metadata path

```mermaid
flowchart LR
    CAM["Camera"] -->|"RTSP, site LAN"| EDGE["Edge AI unit"]
    EDGE -->|"relay output or site LAN"| SAD["Site alert device"]
    EDGE -->|"MQTT 5 over site uplink, outbound"| BUS["Metadata bus"]
    EDGE -.->|"during outage"| BUF["Local buffer on edge AI unit"]
    BUF -.->|"detections/backfill after recovery"| BUS
    BUS -->|"detections, backfill"| STORE["Metadata store"]
    BUS -->|"events"| EVT["Event service"]
    EVT -->|"commands"| BUS
    BUS -->|"health"| OPS["Operations monitoring"]
    BUS -->|"WebSocket, per-camera subscription"| VC["Viewer client"]
    BUS -->|"per-camera subscription"| EXT["External consumer"]
    BUS -->|"detections of rendered cameras"| OVR["Overlay renderer"]
    SAS["Stream access service"] -.->|"token with camera scope"| VC
    STORE -->|"MQTT 5 request and response by camera and range, through the bus"| VC
```

The site alert is decided and raised on the edge before anything leaves the site (P7); the rest of this path only records and displays it.

### 7.1 Time base (agreed dependencies)

Synchronisation and playback rely on these requirements, owned by other documents:

- The edge AI unit stamps `ts_capture` and the forwarded video from one clock and one per-stream anchor, NTP-synchronised ([02](02-edge-ai-unit.md), section 4).
- The stream relay and its HLS packaging keep capture-time timing and do not substitute their own clock.
- Every hop from the edge to the player passes the timestamp SEI unchanged, except that the recorder loses the SEI of the first frame of each recorded file; the reader rule of section 8.2 covers it (section 8.2; measured in an SEI pass-through test).
- The recorder exposes its timeline as wall-clock time for playback.
- The stream relay reports viewer session start and end to the stream access service ([05](05-burned-in-streams-and-gpu-server.md)).
- The edge AI unit connects outbound to the metadata bus over MQTT 5 with TLS, with Protocol Buffers payloads (section 6); no inbound connection to the site is needed.

### 7.2 Delivery guarantees

| Message | Guarantee | Mechanism |
|---------|-----------|-----------|
| Detection, live | Best effort for every consumer, including backend consumers; may be dropped under pressure. | MQTT QoS 0. Small bounded send queue on the edge, oldest dropped when full. Live boxes older than a few seconds are useless. A consumer that needs every message detects gaps in `frame_seq` per camera and reads the missing range from the metadata store (section 11); it does not rely on MQTT redelivery. |
| Detection, backfill | Kept during uplink outages within the local buffer's capacity. | Buffered locally, published in order on `detections/backfill` after recovery, rate-limited behind live video and events ([02](02-edge-ai-unit.md), section 8). |
| Violation event | Must not be lost. At least once, deduplicated by `event_id` and `rev`. | Written to a persistent outbox on the edge before publishing, QoS 1, removed only after broker acknowledgement. Consumers upsert by `event_id`, keeping the highest `rev`. |
| Command | At least once while the uplink is up and before the command expires; idempotent. | QoS 1 to a persistent session of the edge AI unit, with an MQTT message expiry interval (to be set); the unit also discards a command older than its maximum age against `ts` (section 4.2). |
| Edge log record | Must not be lost. At least once, deduplicated by `edge_id`, `kind`, `device_id` and `ts`. | Written to the same persistent outbox as events, QoS 1 (section 5.1). |
| Health | Best effort; latest value matters. | QoS 0 with the retained flag, so a new subscriber gets the last value at once. |
| Time mapping | Best effort; latest value matters. A lost message is covered by the next one. | QoS 1 with the retained flag on `site/{site_id}/cam/{camera_id}/timemap`, sent from memory, not through the outbox: the latest message wins, and each message resends the anchors still in the edge's anchor ring. Readers subscribe with Retain Handling 0, so a new subscriber gets the latest mapping at once ([19](19-nvr-ingest-and-time-sync.md), section 4.4). |

Two topics carry the retained flag: health and the camera `timemap` topic. Every other message is published without it.

Order of sacrifice under pressure: on the uplink the unit sheds backfill first, then sub-streams, then reduces F_inf to the configured floor, then sheds the lowest-priority cameras (the single order of [02](02-edge-ai-unit.md), section 5.1); events and detection messages keep priority over live video. Live detections lose only their oldest queued messages when the bounded send queue overflows; events are never dropped. On the edge, the site alert path has priority over all publishing and uploading.

### 7.3 Per-camera subscription for viewer clients

- The viewer client gets a short-lived metadata token from the stream access service. One token lists the cameras the user may read and is presented once, when the connection is opened ([12](12-consumer-interface-specification.md), section 5).
- It opens one WebSocket to the browser-facing endpoint of the metadata bus and subscribes per camera when a tile becomes visible, unsubscribing when it closes or is hidden. A grid of 16 tiles receives 16 cameras' detections, not the whole site.
- The endpoint checks every subscription against the token of the connection, refuses cameras that are not in the token, and never grants the backfill topic. It ends the connection when the token expires; the client gets a new token and reconnects.
- The endpoint is MQTT 5 over WebSocket with TLS, on the broker or on a thin fan-out service in front of it (open). Message content and encoding are the same as on the bus.
- Queues per client are bounded: a slow client loses its older detections, no one else does.

## 8. Overlay synchronisation

### 8.1 Method: capture timestamp in the video, detections on a side channel

Video (WebRTC or HLS, through the stream relay) and detections (WebSocket, through the metadata bus) travel different paths with different delays. Drawing each detection on arrival would put boxes where the object was at another moment. The edge AI unit therefore puts the capture timestamp of every frame inside the video as SEI (8.2), and the detection messages travel on the metadata bus keyed by the same `ts_capture`. Per camera tile, the client:

1. **Buffers metadata** by `ts_capture` in a bounded window (to be set; longer than the largest expected video delay).
2. **Finds `t_frame`**, the capture time in UTC milliseconds of each newly displayed frame, read from the SEI of that frame (8.2).
3. **Picks** the message with the largest `ts_capture` not later than `t_frame`. A later message is never drawn at its own position, but it may be the end point of an interpolation (step 5).
4. **Draws** its objects (section 9).
5. **Interpolates.** If a message with `ts_capture` later than `t_frame` has already arrived for the same `track_id`, the client interpolates the box between the two messages, because F_inf may be below the video frame rate.
6. **Extrapolates, then hides.** If no later message has arrived, the client extrapolates the box along the track's recent motion, bounded by the staleness timeout; it holds the box only for a track too new to have a motion estimate. It hides the boxes when `t_frame − ts_capture` exceeds the staleness timeout (to be set; above 1 / F_inf, short enough that a box never follows a person who has left).

**Boxes match frames.** Messages are small and travel one hop, while video passes the uplink transport buffer, the ingest gateway, the stream relay and a jitter buffer, so in normal conditions the message is already in the client's buffer when the frame is displayed, and the edge does not hold the video. If the prototype shows that the capture-to-message latency exceeds the video path delay, the edge AI unit holds the forwarded video for the shortfall ([02](02-edge-ai-unit.md), section 3), because extrapolation cannot draw a box for an object that has no track yet. When the network delays metadata, extrapolation (step 6) covers the gap. The remaining error is to be measured in the prototype. The SEI timestamp (8.2) tells the client exactly when the displayed frame was captured; this mechanism covers detection messages that arrive late and frames that are not inferred.

### 8.2 Capture timestamp in SEI and how the client reads it

**SEI content.** The edge AI unit inserts into each access unit of the forwarded H.264 stream one SEI message of type "user data unregistered" (payload type 5). Proposed payload layout, final in the interface specification:

| Field | Size | Meaning |
|-------|------|---------|
| UUID | 16 bytes | Identifies this project's SEI; value to be assigned. Readers ignore user-data SEI with another UUID. |
| Version | 1 byte | Payload layout version, `1`. |
| `ts_capture` | 8 bytes | Capture time of this frame, unsigned 64-bit UTC epoch milliseconds, big-endian. Same value as in the detection message for this frame. |

**Insertion rules.**

- One SEI on every frame, inferred or not, so every displayed frame has its capture time.
- No decoding or re-encoding. The edge parses the stream to access-unit boundaries and adds the SEI unit; picture data is untouched ([02](02-edge-ai-unit.md), section 3).
- The edge stamps the SEI and the detection messages from the same edge clock and the same per-stream anchor ([02](02-edge-ai-unit.md), section 4), so both carry the same `ts_capture` for the same frame.
- Detection boxes are not carried in SEI (8.3).

**Pass-through.** Every hop must pass the SEI unchanged: uplink transport, ingest gateway, recorder, stream relay (including its WebRTC packetisation) and HLS packaging. This was measured for ZLMediaKit and SRS as configured in the existing VMS: live fragmented MP4 keeps the SEI on every frame; the MP4 recording loses the SEI of the first frame of every recorded file, and no configuration option fixes it; with RTMP ingest the first two frames of a session are shifted unless ZLMediaKit `modify_stamp=0` is set; WebRTC through SRS is correct without B-frames and needs SRS `keep_bframe on` (PROPOSED) when the camera sends B-frames. Recorded files restart at time 0 with a start time in whole server seconds, so in recordings the capture time comes only from the SEI. Not yet measured: the real WebSocket uplink hop, GB28181 ingest, HLS packaging, browsers, an abrupt publisher drop and 300 s segments. A product that strips SEI on a hop that cannot be configured cannot fill that role.

**Reading `t_frame` in the viewer client.** The video element does not expose SEI to page scripts, so the client reads it from the encoded stream before decoding. Browser support for both methods is to be verified in the prototype on the target browsers.

| Protocol | Method |
|----------|--------|
| WebRTC | A transform on the receiver's encoded frames reads the SEI of each encoded frame together with its RTP timestamp before decoding, and keeps a short map from RTP timestamp to `ts_capture`. For each presented frame, `requestVideoFrameCallback` reports the RTP timestamp; the client looks it up in the map to get `t_frame`. The client matches an SEI to its picture by access unit and tolerates an access unit with no SEI or with several. |
| HLS / low-latency HLS | A player built on Media Source Extensions parses the SEI from the segments before appending them, and maps each `ts_capture` by presentation timestamp. For each presented frame, the client looks up its presentation time to get `t_frame`. |

**Fallbacks.** Where the SEI cannot be read (for example native HLS playback without Media Source Extensions, or a browser without encoded-frame transforms), the client uses these methods in order. Both are degraded modes shown in client diagnostics.

| Order | Protocol | Method | What must hold end to end |
|-------|----------|--------|---------------------------|
| 1 | WebRTC | `requestVideoFrameCallback` reports per-frame metadata for presented frames; the RTP timestamp is mapped to the sender's wall clock with the RTCP sender report time base. Which fields target browsers populate is to be verified in the prototype. | The stream relay keeps RTP timing tied to the edge capture time base (7.1). |
| 1 | HLS / low-latency HLS | Program date time in the playlist gives the wall-clock time of each segment start; the position inside the segment gives the offset. | Packaging writes program date time from the capture time base (7.1). |
| 2 | Both | `t_frame` = client time minus a per-stream delay measured by the client. Approximate. | None beyond the client's own clock. |

**Other readers.** The overlay renderer ([05](05-burned-in-streams-and-gpu-server.md)) and external consumers ([06](06-integration-interfaces.md)) read the same SEI to know the capture time of a frame. Recorded video contains the SEI except on the first frame of each recorded file, which takes the next frame's capture time minus the frame interval (reader rule, PROPOSED), so playback matches boxes the same way (section 10). Because picture data is untouched, recorded video stays clean (P5).

**Cost.** Roughly 30 bytes per frame, about 6 kbit/s per camera at 25 frames per second; an estimate to be confirmed. The edge must parse each stream to access-unit boundaries; the CPU cost is to be measured in the edge benchmark ([02](02-edge-ai-unit.md), section 6.1).

### 8.3 Alternatives considered

Three ways to tie boxes to frames were compared:

- **A. Timestamp in SEI, detections on the side channel** (chosen): described in 8.1 and 8.2.
- **B. Side channel only**, with `t_frame` mapped from RTCP sender reports (WebRTC) or program date time (HLS): the former default, now the fallback (8.2).
- **C. Detections themselves in SEI**: the edge would insert the boxes of each frame into the H.264 stream. Not chosen: the result for a frame does not exist yet when the frame is forwarded, not every frame is inferred, and it would change the message contract, the metadata store and the ability to show or hide the overlay.

| Aspect | A. Timestamp in SEI (chosen) | B. Side channel only | C. Detections in SEI |
|--------|------------------------------|----------------------|----------------------|
| Sync accuracy | Exact capture time per displayed frame when the client reads the SEI. | Depends on the frame-time mapping, to be verified per browser. | Exact per frame for inferred frames. |
| Browser support | Needs access to the encoded stream (encoded-frame transforms for WebRTC, a Media Source Extensions player for HLS); to be verified per browser. B is the fallback where it is missing. | Standard player events; mapping to be verified. | Same access as A, and no boxes at all where the SEI cannot be read. |
| Hops from edge to player | Every hop must pass SEI unchanged and keep timing; to be verified per product. | Must preserve timing only. | Same as A, with larger SEI payloads. |
| Edge AI unit load | Parses each stream to access-unit boundaries and adds about 30 bytes per frame, no re-encode; publishes small messages. | Publishes small messages. | Must hold each frame until its result exists, or attach results to later frames; per-frame bitstream rewriting. |
| Recording | Bitstream carries the added SEI units, except on the first frame of each recorded file; picture data is the camera's own (P5). | Recorded bitstream is the camera's own. | Recording carries the boxes; picture data unchanged, but detections are fixed into the evidence file. |
| Per-camera subscription | Unchanged: detections on one topic per camera. | Natural: one topic per camera. | Metadata always travels with video; no separate access control. |
| Playback | Metadata store queried by time range; `t_frame` from the SEI in the recording (first frame of each file from the next frame). | Metadata store queried by time range; `t_frame` from the recorder's timeline. | Comes with the recording; re-applying changed rules to old data means rewriting video. |
| External consumers | Clean video plus a separate feed; the SEI gives the exact frame time. | Clean video plus a separate feed. | Must parse SEI. |
| Inference slower than video | Every frame carries its timestamp; the client interpolates, extrapolates, then hides the box as stale; if the measured shortfall is persistent, a forwarding hold at the edge covers it. | Same as A, with `t_frame` from the mapping. | Frames between inferred ones carry nothing or a repeat. |
| Show or hide the overlay | Per viewer, by subscription (section 9). | Per viewer, by subscription. | The client must ignore data that always arrives. |

**Decision.** Method A. The capture timestamp of every frame travels inside the video as SEI; detections stay on the side channel keyed by `ts_capture`. Method B remains as the fallback where the SEI cannot be read. Method C is not used.

### 8.4 Acceptance criterion for synchronisation

A test camera films a moving target the model detects (for example a person walking a marked path at a steady pace) with a high-resolution clock in the frame. In each target browser and each live protocol, the viewer client logs `t_frame` and the drawn message's `ts_capture` per displayed frame, while the screen is recorded.

- **Timestamp error:** `t_frame − ts_capture` of the drawn message; expected between 0 and 1 / F_inf when the mapping works.
- **Mapping error:** `t_frame` minus the clock visible in the displayed frame, read from the screen recording.
- **Spatial error:** displayed-pixel distance between the box centre and the target centre.

Pass: 95th percentile of mapping error ≤ T_sync and of spatial error ≤ S_sync, over a run of agreed length, per browser and protocol. **T_sync and S_sync are to be set** after the first prototype run.

## 9. Rendering rules in the viewer client

**Coordinate mapping.** The canvas covers the video element. With `video_width`, `video_height` the intrinsic size of the decoded video:

- `scale = min(element_width / video_width, element_height / video_height)`
- `offset_x = (element_width − video_width × scale) / 2`, `offset_y = (element_height − video_height × scale) / 2` (letterbox or pillarbox)
- box `[x, y, w, h]` is drawn at `offset_x + x × video_width × scale`, `offset_y + y × video_height × scale`, size `w × video_width × scale` by `h × video_height × scale`.

Normalized coordinates make the message's `w`, `h` independent of the displayed resolution, provided the aspect ratio matches and nothing is cropped; a mismatch is a configuration error, logged, and the overlay is hidden rather than misplaced. The canvas backing size follows the device pixel ratio.

**Box state.** A box is matched to an event when the camera is the same, its `track_id` is in `track_ids`, and `t_frame` lies within the event.

| State | Condition | Style |
|-------|-----------|-------|
| Compliant | `flags` empty | Neutral colour, thin outline |
| Violation | `flags` not empty; no matching event, or `verification` is `pending` or `not_required` | Warning colour, thick outline, code label; "not verified" in the event panel |
| Confirmed | Matching event `confirmed` | Alarm colour, thick outline, code label |
| Rejected | Matching event `rejected` | Neutral colour, dashed outline |

**Alert state.** Shown on the tile and in the event panel, in addition to the box state:

| State | Condition | Display |
|-------|-----------|---------|
| Alert raised | `alert.raised` true, `alert.ack` null | Tile banner naming the action and devices, kept until `alert.ts_stop` is set; box drawn with an extra marker. Users with the right see an "Acknowledge" control. |
| Acknowledged | `alert.ack` set | Banner changes to a plain notice with who and when; the extra marker is removed. |
| Alert suppressed | `alert.raised` false | Event panel only, with the reason from `alert.suppressed_by`. |

Colour is never the only signal: violation and alert states also carry text. Exact colours follow the frontend design system.

- **Toggles.** Per tile, remembered per user: overlay on or off, labels on or off, violations only. Hiding the overlay unsubscribes from that camera's detections; the alert banner stays, because alerts are not part of the overlay toggle.
- **Resize.** The displayed rectangle is recomputed whenever the element or intrinsic video size changes (layout change, full-screen, resolution switch), and the canvas is redrawn at once.
- **Pause.** Boxes stay as drawn for the paused frame; `t_frame` does not advance, so the staleness timeout does not fire.
- **Seek.** The client clears canvas and buffer, loads metadata for the new position (section 10) and draws nothing until a message satisfies step 3 within the staleness timeout.

## 10. Playback overlay

Recorded video is clean (P5) and carries the same timestamp SEI as live video, except on the first frame of each recorded file, because the SEI is part of the forwarded stream the recorder stores (8.2). During playback:

1. The client requests one camera and a `ts_capture` range from the metadata store through MQTT 5 request and response on its metadata connection (section 11), from slightly before the playhead to a look-ahead window (to be set); results come ordered by `ts_capture` and paged, and the next window is prefetched.
2. `t_frame` is read from the SEI of the displayed frame, as in live view (8.2); for the first frame of each recorded file, which has no SEI, it is the next frame's capture time minus the frame interval. The recorder's file clock restarts at 0 in every file and its start time has whole-second resolution, so the recorder's wall-clock timeline (7.1) is only the fallback.
3. Steps 3 to 6 of 8.1 and all of section 9 apply unchanged: live and playback share one rendering code path; only the message source differs. Playback at other speeds works the same, because selection is by time.
4. Events for the range, with their alert records, come from the event service and are shown on the timeline.

## 11. Metadata store

**Role.** Detection messages time-indexed per camera, for playback overlay and search (for example "all frames with `NO_HARNESS` on camera X last Tuesday"). Events are owned and stored by the event service in the same database cluster, so joint queries need no copy in the metadata store.

**Layout.** Key `(camera_id, ts_capture)`, partitioned by time (for example per day) so retention drops whole partitions, plus an index on violation codes.

**Technology.** Violation events, whether raised by the edge AI unit or updated by the verification service, are kept by the event service in one set of ordinary relational tables in PostgreSQL: the volume is low and the records are updated in place (verification result, acknowledgement) and joined with cameras, sites and users. Detection messages are kept in the same PostgreSQL cluster in a TimescaleDB hypertable with the key above, one chunk per day and compression enabled, because they are written continuously, never updated, read by time range and dropped by whole chunks at the end of retention. Snapshots and evidence clips are files in object storage; the database holds only their references. The alternative considered, compressed per-camera chunks in object storage with a small index, is not chosen. If the system grows to several thousand cameras with heavy analytical search over detections, a column-oriented store for detections is to be evaluated then, on measured load; events stay in PostgreSQL.

**Not on the live path.** Live overlay never reads from the metadata store. Detections go from the metadata bus to the viewer client and, in parallel, to the store writer (section 7), so a slow or unavailable store cannot delay or stop the boxes in live view. The store is read only for playback (section 10), search and filling `frame_seq` gaps.

**Ingestion.** A writer subscribes to all `detections` and `detections/backfill` topics, batches per camera, writes in bulk and upserts by `(camera_id, ts_capture)`, so a message seen on both topics is stored once. The writer keeps its own bounded on-disk queue between the bus and the database (section 12).

**Reads over the metadata bus.** A consumer reads a range of stored detection messages, for playback, search or to fill a `frame_seq` gap, through MQTT 5 request and response on its existing connection: it publishes a request naming `camera_id` and a `ts_capture` or `frame_seq` range on a request topic, with the Response Topic and Correlation Data properties set, and the metadata store answers on that response topic with detection messages in Protocol Buffers, paged. No HTTP interface serves detection metadata. The same camera scope applies as for live subscriptions. The live overlay still never reads from the store. The exact request and response messages and topic names are fixed in the interface specification.

**Retention.** Detection metadata is kept for R_meta. Recommendation: R_meta = R_video, so every recorded minute replays with its overlay and no metadata outlives its video. Events, snapshots and clips are kept longer, as set by the safety and legal teams.

**Volume.** With S_det the average stored size of one detection message (symbol defined in [doc 01](01-requirements-and-assumptions.md), section 6; to be measured on busy scenes, after any compression):

- Messages per second, whole system: `N_cam × F_inf`
- Ingest rate: `N_cam × F_inf × S_det` bytes per second
- Stored volume: `N_cam × F_inf × S_det × R_meta` (R_meta in seconds), plus index overhead (to be measured)
- Site uplink per edge AI unit, detections only: `C_edge × F_inf × S_det`, expected small next to `C_edge × B`, to be confirmed against U_site.

## 12. Failure behaviour

| Failure | What the viewer sees | System behaviour |
|---------|---------------------|------------------|
| Metadata channel down while video plays | Video continues; boxes vanish after the staleness timeout; tile shows "detections unavailable". | Client reconnects with backoff and resubscribes; never draws boxes older than the timeout. Health (or its absence) shows whether the edge is the cause. Site alerts are unaffected (P7). |
| Video stalls while metadata flows | Frozen frame with its boxes. | `t_frame` does not advance; buffer stays bounded; selection resumes with the video. |
| Metadata later than video | Boxes drawn at an extrapolated position, then hidden as stale. | Client metric: share of frames without a message within the timeout. Persistent lateness is an edge inference or uplink issue. |
| Metadata store slow or down | Live view unchanged, with boxes. Playback shows video without boxes for the affected period. | The store writer keeps its own bounded on-disk queue fed from the bus and retries from it, so a database outage loses no detections within the queue's capacity (to be set); a writer outage loses the live detections published meanwhile (QoS 0), and the gap shows in `frame_seq`. The outage is alerted. Live clients do not depend on the store (section 11). |
| Edge clock drift | Shared clock: overlay aligned, absolute times wrong. Separate clocks: boxes misaligned. | NTP on every unit; `clock_synced` in health; the metadata store writer alerts when `ts_capture` versus receive time leaves an expected band (to be set). |
| Uplink down during an alert | Alert not visible at the center until recovery. | Site alert already raised locally; event delivered from the outbox on recovery; application acknowledgement cannot reach the site, so the alert stops by timeout or site button. |
| Gap in `frame_seq` | Short absence of boxes. | Counted as dropped detections; expected under pressure. A consumer that needs every message reads the missing range from the metadata store (section 11). A `frame_seq` reset after a pipeline restart is not a gap. |
| Unknown schema version | No boxes for that camera. | Skipped and counted (section 6). |
| SEI missing or unreadable in the player | Boxes still drawn, with degraded sync accuracy. | Client falls back per 8.2 and reports the degraded mode in client diagnostics. A hop that strips SEI on frames other than the first frame of a recorded file is an operations alarm. |

## Open points

- SEI pass-through on every hop (uplink transport, ingest gateway, recorder, stream relay including WebRTC packetisation, HLS packaging): measured for ZLMediaKit and SRS as configured in the existing VMS; still to be verified: the real WebSocket hop, GB28181 ingest, HLS packaging, browsers, an abrupt publisher drop and 300 s segments.
- Reading the SEI in the target browsers, for WebRTC (encoded-frame transforms with `requestVideoFrameCallback`) and HLS (Media Source Extensions player): to be verified in the prototype; the fallback mappings (8.2) are verified at the same time.
- SEI UUID and final payload layout: to be fixed in the interface specification.
- SEI size per frame and edge CPU cost of parsing to access-unit boundaries: to be measured in the edge benchmark.
- T_sync, S_sync, staleness timeout, metadata buffer window, playback look-ahead window, health period, clock drift band: to be set.
- Final `severity` values, violation code vocabulary and `alert.action` codes (with the alert device choice): to be confirmed.
- Size of the Protocol Buffers messages against the JSON rendering (an estimate so far), S_det and index overhead: to be measured on busy scenes.
- Browser-facing endpoint for MQTT 5 over WebSocket: on the broker or on a fan-out service in front of it.
- Metadata store: ingest rate, compression ratio and query time on real detection data, to be measured in the prototype.
- Accuracy of interpolation and extrapolation, and the share of frames drawn from an extrapolated box: to be measured in the prototype.
- Video path delay from the edge to the displayed frame, against the capture-to-message latency: to be measured in the prototype.

## Related documents

- [00. Solution overview](00-solution-overview.md)
- [01. Requirements and assumptions](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [05. Burned-in streams and GPU server](05-burned-in-streams-and-gpu-server.md)
- [06. Integration interfaces](06-integration-interfaces.md)
- [11. Edge AI solution](11-edge-ai-solution.md)
- [12. Consumer interface specification](12-consumer-interface-specification.md)
