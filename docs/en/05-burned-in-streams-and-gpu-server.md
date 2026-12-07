# 05. Burned-in streams and GPU server

## Purpose

This document defines what the GPU server at the data center does and what it does not do. It covers the overlay renderer that produces burned-in streams for consumers that cannot draw an overlay (P4), where those streams are produced, their on-demand lifecycle, the cap on how many run at once, the cost model, the benchmark needed to set the cap, and the verification service that confirms or rejects violations flagged at the edge. It states that site alerts never wait for the GPU server (P7). It ends with resource sharing on the GPU server and failure behaviour. The detection message and violation event used here are defined in [04](04-detection-metadata-and-overlay.md).

## 1. The jobs of the GPU server

| Job | Service | Trigger | Load scales with |
|-----|---------|---------|------------------|
| Confirm or reject violations flagged by the edge | Verification service | A violation event that needs second-stage verification | Rate of such events |
| Produce burned-in streams | Overlay renderer | A consumer that cannot draw an overlay requests a camera | Number of distinct cameras in burned-in mode, at most K |
| Run detection for cameras whose video reaches the center but is not inferred on site | Central inference (exception path) | Continuous, per camera, configured | Number of such cameras × F_inf |

Central inference is an exception for cameras whose video still reaches the center but is not inferred on site: a camera moved to another edge AI unit that forwards it without inference, or a camera whose inference was shed under overload (doc 02, section 5.1). A failed edge AI unit with no other forwarder leaves its cameras with no video and no detection at the center, so central inference cannot cover it. Central inference pulls the camera's clean stream from the stream relay, runs the same model as the edge, and publishes detection messages and violation events with the same contracts on the topics an edge AI unit uses ([04](04-detection-metadata-and-overlay.md), section 2), so every consumer is unaware of where inference ran. It still runs once per camera (P1 is kept in spirit: once per camera, never per viewer), but it moves video decode and inference load to the center and should be temporary. It also has no site alert path: P7 requires alerts to be decided and raised on site by the edge AI unit, so cameras on central inference produce events and supervisor notifications but no local alarm. This is a safety gap to be stated to the site and closed by restoring inference on an edge AI unit.

### What the GPU server does not do

- **No per-viewer processing.** No decode, draw, encode or inference is ever started because a viewer opened a camera. A viewer watching the normal live view costs the GPU server nothing.
- **No repackaging for viewers.** Conversion from the camera's H.264 to WebRTC, HLS or RTSP is done by the stream relay without re-encoding (P2), on CPU.
- **No recording.** The recorder stores clean video (P5). Burned-in streams are never recorded as evidence.
- **No part in the site alert.** The site alert device is driven by the edge AI unit before any event reaches the center (P7). Nothing on the GPU server can delay, suppress or trigger it.
- **No second copy of edge inference.** Cameras that have an edge AI unit are not inferred again at the center, except on clips or frames selected by a violation event for verification.

## 2. Overlay renderer pipeline

One pipeline instance per camera in burned-in mode. The same instance serves every subscriber of that camera.

```mermaid
flowchart LR
    RELAY_IN["Stream relay, clean stream of camera X"] -->|"H.264, no re-encode"| DEC["Decode, hardware decode engine"]
    BUS["Metadata bus, detections of camera X"] --> MBUF["Metadata buffer, ordered by ts_capture"]
    DEC -->|"frame with capture time t_frame"| DRAW["Draw boxes"]
    MBUF -->|"newest message not later than t_frame"| DRAW
    DRAW --> ENC["Encode once, hardware encode engine"]
    ENC -->|"H.264, no B-frames"| RELAY_OUT["Stream relay, burned-in stream of camera X"]
    RELAY_OUT --> C1["Consumer 1"]
    RELAY_OUT --> C2["Consumer 2"]
    RELAY_OUT --> CN["Consumer n"]
```

Steps:

1. **Take the clean stream.** The overlay renderer subscribes to the camera's clean stream on the stream relay, like any other consumer. It does not pull from the site; the site uplink carries each camera once.
2. **Decode.** Hardware decode on the GPU's decode engine.
3. **Match metadata.** The renderer subscribes to `site/{site_id}/cam/{camera_id}/detections` and buffers messages by `ts_capture`. For each decoded frame it reads the frame's capture time, `ts_capture`, from the SEI message of that frame in the clean stream (layout in [04](04-detection-metadata-and-overlay.md), section 8.2; same time base requirement as in [04](04-detection-metadata-and-overlay.md), section 7.1) and applies the selection, interpolation and extrapolation rules of [04](04-detection-metadata-and-overlay.md), section 8.1: it interpolates between messages, extrapolates when the next message is late, and hides boxes after the staleness timeout. These are the same rules the viewer client uses, so live view and burned-in stream show the same boxes.
4. **Draw.** Boxes, labels and colours follow the rendering rules in [04](04-detection-metadata-and-overlay.md), section 9, so a burned-in frame looks like the client overlay. Verification state comes from the events topic of the camera.
5. **Encode once.** Hardware encode, H.264 without B-frames so the stream relay can pass it to WebRTC without re-encoding. Output resolution and frame rate are configurable per deployment; a lower output resolution than the source reduces encode load and is a lever for K. Audio is dropped.
6. **Publish.** The renderer pushes the result back to the stream relay as a separate stream, named so that it cannot be confused with the clean stream. The output keeps the input timestamps, so the burned-in stream and the clean stream of a camera share one timeline.
7. **Fan out.** The stream relay delivers the burned-in stream to all its subscribers over the same protocols as clean streams. Adding a subscriber is relay work, not GPU work.

Metadata normally arrives before the matching frame (see [04](04-detection-metadata-and-overlay.md), section 8.1). The renderer may hold each frame for a short, configurable wait to give late metadata a chance; this trades added latency for fewer missing boxes. The value is to be set from the benchmark.

## 3. Where burned-in streams are produced

| Aspect | A. GPU server, on demand (recommended) | B. Edge AI unit, second stream | C. GPU server, always on for every camera |
|--------|----------------------------------------|--------------------------------|-------------------------------------------|
| GPU cost | Proportional to cameras in burned-in mode, at most K. Zero when nobody needs one. | None at the center. | Proportional to N_cam at all times, whether watched or not. |
| Site uplink cost | None added. Each camera crosses the uplink once. | One extra stream per burned-in camera, of the order of B each; must fit in U_site next to the clean streams. | None added. |
| Edge load | None added. | Draw and encode on the edge AI unit next to inference. The Jetson Orin Nano has no hardware video encoder, so encoding would run in software on its CPU; the original Jetson Nano has an encoder but an end-of-life software stack (doc 02, section 6). | None added. |
| Added latency | Decode, draw and encode at the center, plus the optional metadata wait. To be measured. | Draw and encode at the edge; no extra hop at the center. To be measured. | Same as A once running. |
| Start-up time | Time from request to first frame (connect, first keyframe, encoder start). To be measured. | Needs a control path to the edge to start the stream on demand, then the uplink. To be measured. | None; always running. |
| Behaviour during uplink outage | Same as clean stream: no live video. | Same. | Same. |
| Operations | One central service to deploy and monitor. | Feature in every edge AI unit, across hardware generations. | One central service, but sized for every camera. |

**Recommendation.** Option A. It keeps the site uplink and the edge AI unit untouched, keeps GPU cost bounded by K and independent of viewers (P4, P6), and does not depend on the open edge hardware choice. Option B is reconsidered only if the GPU server cannot be sized for K or if a site needs burned-in video locally without the center. Option C contradicts P4 and P6.

## 4. On-demand lifecycle

### 4.1 State machine

One state machine per camera, owned by the stream access service.

```mermaid
flowchart LR
    IDLE["Idle"] -->|"first authorized request, active count below K"| STARTING["Starting"]
    IDLE -->|"request, active count at K"| REFUSED["Refused, reason returned"]
    REFUSED --> IDLE
    STARTING -->|"renderer reports first frame published"| RUNNING["Running, subscribers 1 or more"]
    STARTING -->|"start timeout or renderer error"| FAILED["Failed"]
    FAILED -->|"error returned to waiting requesters"| IDLE
    RUNNING -->|"subscriber joins or leaves, count stays above 0"| RUNNING
    RUNNING -->|"last subscriber leaves"| GRACE["Grace period"]
    GRACE -->|"subscriber joins before timer ends"| RUNNING
    GRACE -->|"grace timer ends"| STOPPING["Stopping"]
    RUNNING -->|"renderer crash"| FAILED
    STOPPING -->|"renderer stopped, slot released"| IDLE
```

Rules:

- A camera in `Starting`, `Running`, `Grace` or `Stopping` occupies one of the K slots. The slot is released only on return to `Idle`.
- A request for a camera that is already `Starting`, `Running` or `Grace` never starts a second pipeline. The requester joins the existing stream. In `Starting` it waits for the same readiness signal; in `Grace` the timer is cancelled.
- The grace period T_grace (to be set) avoids stopping and restarting a pipeline when a consumer reconnects or a user switches tiles back and forth.
- Subscriber counts come from the stream relay's own session start and end reports for the burned-in stream, not from client self-reporting, so a client that disappears without closing still leaves the count. The exact reporting mechanism depends on the chosen relay and is to be confirmed.
- On restart, the stream access service rebuilds its state from the list of running pipelines reported by the overlay renderer and the session list of the stream relay.

### 4.2 Sequence

```mermaid
sequenceDiagram
    participant C1 as First requester
    participant C2 as Second requester
    participant SAS as Stream access service
    participant OR as Overlay renderer
    participant SR as Stream relay
    C1->>SAS: Request burned-in stream of camera X
    SAS->>SAS: Check authorization for camera X
    SAS->>SAS: Camera X idle, active count below K, reserve slot
    SAS->>OR: Start pipeline for camera X
    OR->>SR: Subscribe to clean stream of camera X
    OR->>SR: Publish burned-in stream of camera X
    OR->>SAS: Ready, first frame published
    SAS->>C1: Short-lived stream token and stream address
    C1->>SR: Play burned-in stream with token
    SR->>SAS: Session started, count 1
    C2->>SAS: Request burned-in stream of camera X
    SAS->>SAS: Check authorization, camera X already running
    SAS->>C2: Token and address of the existing stream
    C2->>SR: Play burned-in stream with token
    SR->>SAS: Session started, count 2
    C1->>SR: Stop
    SR->>SAS: Session ended, count 1
    C2->>SR: Stop
    SR->>SAS: Session ended, count 0
    SAS->>SAS: Start grace timer T_grace
    SAS->>OR: Grace ended, stop pipeline for camera X
    OR->>SAS: Stopped
    SAS->>SAS: Release slot
```

The second requester gets the existing stream. No new decode or encode is started, and the GPU server load does not change.

## 5. Cap K and behaviour when exceeded

K is the maximum number of cameras in burned-in mode at the same time, across all consumers. It protects the GPU server, and through it the verification service and central inference, from demand for burned-in streams.

**Setting K by benchmark.** K is the largest number of concurrent pipelines that:

1. run at the target output resolution and frame rate without dropped frames for the length of the benchmark run, and
2. stay within the encode session limit of the chosen card (some card families enforce one; check the limit for the chosen card), and
3. leave the reserved capacity for the verification service and central inference untouched (section 8), and
4. keep added latency of the burned-in path within the target (to be set).

K is then reduced by a safety margin (to be set) and recorded in configuration. It is re-measured whenever the card, driver, output resolution or frame rate changes.

**Behaviour when exceeded (recommended).** A request for a camera that is not already running, when K slots are in use, is refused at once with a clear, machine-readable reason (for example "burned-in capacity reached"), the current limit, and a hint: use a client that draws the overlay, or the clean stream plus the metadata feed (see [06](06-integration-interfaces.md)). A request for a camera that is already running is never refused for capacity, because it costs nothing.

Alternatives considered:

| Option | How it works | Benefit | Cost |
|--------|--------------|---------|------|
| Refuse (recommended) | Immediate refusal with reason. | Simple, predictable, no hidden waiting. | A consumer may be refused during peaks. |
| Queue | Request waits until a slot frees, with its queue position returned. | No retry logic needed in consumers. | Slots free only after T_grace; waits can be long and unpredictable; consumers must handle long waits. |
| Pre-emption by priority | Each consumer has a priority; a higher-priority request stops the lowest-priority running camera, whose subscribers get a notice. | Important uses (for example an incident room) always get a stream. | Needs a priority policy and owner; pre-empted consumers see interruptions. |

Per-consumer quotas (for example at most a set number of burned-in cameras per external system) can be added to any option so that one consumer cannot use all K slots.

## 6. Cost model

Symbols used here in addition to the sizing parameters: M is the number of distinct cameras in burned-in mode at a given moment; L_cam is the GPU load of one overlay pipeline at the chosen output resolution and frame rate; L_ver is the GPU load of verifying one event; E_ver is the rate of events sent for verification; N_cen is the number of cameras on central inference; L_inf is the GPU load of inferring one frame. All L values are to be measured.

- Overlay rendering: `GPU_overlay = M × L_cam`, with `M ≤ min(K, N_cam)`.
- Verification: `GPU_ver = E_ver × L_ver`.
- Central inference: `GPU_cen = N_cen × F_inf × L_inf`.
- Total: `GPU_total = GPU_overlay + GPU_ver + GPU_cen`, which must stay below the card's capacity with the margin set in section 5.

V does not appear in any GPU term. Viewers affect only the stream relay and the network:

- Relay egress for clean streams: about `V × B`, where V counts viewer streams (a grid of n tiles is n streams, doc 01 section 6).
- Relay egress for burned-in streams: number of burned-in subscribers × output bitrate of the burned-in stream.

Because L_cam is split between decode, draw and encode, and decode and encode engines are separate from the compute used for inference, the binding limit for overlay rendering may be the encode engine or session limit rather than compute. The benchmark determines which.

## 7. Benchmark plan

Run on the chosen card, driver and software versions, with real camera streams at the production source resolution and bitrate B, and with detection messages at F_inf replayed from a real site.

| No. | What to measure | Method | Pass or record |
|-----|-----------------|--------|----------------|
| 1 | Concurrent burned-in streams at target resolution and frame rate before frames drop | Increase pipelines one by one; at each step run for a fixed period and count dropped or late output frames | Largest count with zero drops |
| 2 | Encode session limit of the chosen card | Check vendor documentation for the card and driver, then confirm by starting encode sessions until refusal | Limit |
| 3 | Decode load per stream | Decode engine utilisation per pipeline, at source resolution | Utilisation per stream |
| 4 | Encode load per stream | Encode engine utilisation per pipeline, at each candidate output resolution | Utilisation per stream |
| 5 | Draw cost and CPU use per stream | Compute and CPU time per frame for drawing and colour conversion | Per stream |
| 6 | GPU memory per pipeline | Memory in use with 1, half of max and max pipelines | Per stream |
| 7 | Added latency of the burned-in path | Glass-to-glass: camera films a clock; compare clean stream and burned-in stream in the same player | Median and 95th percentile difference |
| 8 | Start-up time | Request to first frame at the consumer, from Idle | Median and 95th percentile |
| 9 | Interference with verification | Run a fixed verification workload alone, then with 1 to max pipelines; record verification throughput and latency | Degradation per pipeline |
| 10 | Interference with central inference | Same as 9 with central inference cameras | Degradation per pipeline |
| 11 | Behaviour at K + 1 | Request one more camera than K | Refused with the correct reason, no effect on running streams |

Results (to be filled with measured values):

| Card and driver | Output resolution and frame rate | Max streams without drops | Encode session limit | Decode per stream | Encode per stream | Memory per stream | Added latency p50 / p95 | Start-up p50 / p95 | Verification degradation at max | Proposed K |
|-----------------|----------------------------------|---------------------------|----------------------|-------------------|-------------------|-------------------|-------------------------|--------------------|---------------------------------|------------|
| | | | | | | | | | | |
| | | | | | | | | | | |

## 8. Verification service

**Recommendation.** Run second-stage verification on the GPU server, event-driven, for high-severity rules. The rules and severities that are verified are a configuration list owned by the safety team. The edge AI unit marks events for listed rules `pending` and all others `not_required`; the verification service only handles `pending` events.

**Verification never gates the site alert (P7).** The edge AI unit raises the site alert as soon as the rule's minimum persistence is met, before the event leaves the site. Verification runs afterwards and only updates the record. A `rejected` result does not retract an alarm that has already sounded; it marks it as a false alarm.

**Input.** The verification service subscribes to violation events (through the event service). For each `pending` event it fetches the evidence the edge AI unit uploaded: the clip at `clip_ref` and the snapshot at `snapshot_ref` (frames sampled from the clip at a rate to be set). The recorder is a fallback only: when the clip is missing, or when more context before or after the clip is needed, frames are sampled from the recorded interval. Both sources are clean video, so verification sees the camera's original pixels. The detection messages for the same tracks, from the metadata store, give the regions to examine.

**Processing.** Second-stage models, larger or more specific than the edge model (for example a dedicated helmet or harness classifier on crops of the flagged person), decide whether the violation is present. Model choice and accuracy targets are to be set with the safety team.

**Output.** The service reports `confirmed` or `rejected` to the event service, which updates `verification`, increments `rev` and republishes the full event on `site/{site_id}/cam/{camera_id}/events` (see [04](04-detection-metadata-and-overlay.md), section 4). Score and model version are stored by the event service as additional fields. Verification is idempotent: verifying the same `event_id` twice gives the same stored result.

**Queueing and priority.**

- Work items are ordered by severity, then by age.
- The queue is bounded. When it is full, the oldest items of the lowest severity are dropped from the queue and their events stay `pending`.
- Each item has a timeout (to be set). An item not verified within it stays `pending`, so a backlog never hides an event.
- An event updated (for example `ts_end` set) while queued is verified once, using the latest version.

**Alerting and notification.**

- **Site alert:** immediate and local, raised by the edge AI unit, independent of the site uplink, the data center and verification (P7). It cannot be configured to wait for verification.
- **Notification to supervisors** (the secondary path through the event service, which depends on the uplink): per rule, either sent at once on the edge event, with verification adding a later update, or held until verification. For held rules, a fallback timeout (to be set) sends the notification as unverified if no result arrives, so a GPU problem never suppresses a supervisor notification. Rules marked `not_required` are always notified at once.

**False-alarm rate.** Every `rejected` result is counted against the rule, camera, zone and model version of the event. The event service reports the rejected ratio (rejected divided by verified events) per rule and per camera over a rolling window (to be set), and the share of raised site alerts that were later rejected. Operations monitors these against a threshold (to be set) to detect alarm fatigue. Rejected events with their clips are the input for tuning rule persistence, zones and models, which the device management service then distributes to the edge AI units. The ratio covers verified rules only; for `not_required` rules the false-alarm rate needs sampled human review.

**When the GPU server is down.** Events stay `pending`. Site alerts are unaffected. Edge detection continues, events are stored and notifications follow the fallback above. When the GPU server returns, the queue is rebuilt from pending events that are still within their timeout.

## 9. Resource sharing on the GPU server

Priority order, highest first:

1. **Central inference**, for cameras on the exception path. It is the only source of detection for those cameras.
2. **Verification service.** Safety relevant; a reserved minimum share of compute and memory.
3. **Overlay renderer.** A convenience for consumers that cannot draw an overlay; bounded by K.

Mechanisms:

- **K** bounds overlay load absolutely. It is set so that the reserved shares for 1 and 2 stay free at full overlay load (benchmark items 9 and 10).
- **Separate processes** with their own GPU memory limits, so a leak or spike in one does not starve the others.
- **Engine separation.** Overlay pipelines mostly use the decode and encode engines; verification and central inference mostly use compute. The decode engine is shared (verification and central inference decode video too) and is measured as a possible bottleneck.
- **Card-level partitioning or scheduling features** exist on some data-center cards. Whether the chosen card supports them, and whether they help here, is to be confirmed.
- **Monitoring** of compute, memory, decode and encode utilisation, verification queue length and age, and K slots in use, with alerts.

If load must be shed, overlay rendering is shed first: no new burned-in starts (temporary lower effective K), then, if still needed, stopping the lowest-priority running pipelines. Verification is degraded only after that, by verifying only the highest severity.

## 10. Failure behaviour

| Failure | Effect | Behaviour |
|---------|--------|-----------|
| Overlay renderer pipeline crash | Burned-in stream of that camera stops; its subscribers see an interruption. | The renderer restarts the pipeline once automatically if subscribers remain, and consumers reconnect to the same stream address. If the restart fails, the stream access service moves the camera to `Failed`, returns an error to consumers and releases the slot. Clean streams and client overlays are unaffected. |
| Whole overlay renderer down | All burned-in streams stop; new requests are refused with an "unavailable" reason. | Slots are released after the renderer is confirmed down. Clean streams, client overlays, recording and events are unaffected. |
| Detection metadata missing for a camera being rendered | Video continues without boxes. | The renderer applies the staleness timeout like the viewer client and draws a visible status text in the frame ("detections unavailable") so a consumer does not read the absence of boxes as "no violations". |
| Clean stream of the camera unavailable (site uplink down) | Burned-in stream has no input. | The pipeline stays in `Running` without output for a limited time (to be set), then stops; consumers get the same "camera offline" state as for clean streams. |
| Stream access service down | No new burned-in starts or tokens. | Running pipelines and existing sessions continue; new sessions cannot start until the service returns. On restart the service rebuilds state (section 4.1). |
| GPU server outage | No burned-in streams, no verification, no central inference. | Clean streams, client overlays and recording are unaffected because they never touch the GPU server. Site alerts are unaffected (P7). Events stay `pending` and supervisor notifications follow the fallback timeout. Cameras on central inference have no detection until it returns; this is the main reason central inference should be temporary. |

## Open points

- Output resolution and frame rate of burned-in streams.
- Metadata wait in the overlay renderer: to be set from the benchmark.
- T_grace, start timeout, and the no-input timeout of a pipeline: to be set.
- Encode session limit of the chosen card: check the limit for the chosen card.
- All benchmark results and the resulting K and safety margin: to be measured.
- Refuse, queue or pre-emption when the cap is reached, and the priority policy if pre-emption is chosen.
- Per-consumer quotas for burned-in streams.
- How the stream relay reports session start and end to the stream access service: depends on the chosen relay.
- Verified rules and severities, second-stage models, sampling rate and accuracy targets for verification.
- Rolling window and alarm-fatigue threshold for the rejected ratio; review sampling for `not_required` rules.
- Verification queue size and item timeout; notification fallback timeout per rule.
- Whether the chosen card supports partitioning or scheduling features useful here.
- Whether the GPU server needs a standby for central inference cameras.

## Related documents

- [00. Solution overview](00-solution-overview.md)
- [01. Requirements and assumptions](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md)
- [06. Integration interfaces](06-integration-interfaces.md)
