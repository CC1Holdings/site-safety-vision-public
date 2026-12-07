# 00. Solution overview

## Purpose

This document describes the solution at the level of roles and responsibilities. It explains the problem, the principles the design follows, the building blocks, the main flows, how the solution scales and how it stays up. It is meant for decision makers and for anyone who needs the whole picture before reading the technical detail. Technologies, interfaces and open choices are covered in the detail documents linked at the end.

## 1. The problem

The company runs AI safety monitoring on its construction sites. Cameras on each site watch work areas, and small AI devices on site detect safety violations such as a worker without a helmet, a worker at height without a harness, or a person entering a restricted zone. The data center already records the video and has a GPU server.

The solution has two jobs:

- **Warn people on site in real time**, so that an accident can be stopped before it happens. When a violation is detected, a siren, a strobe light or a spoken message on site goes off within moments. This is a core function.
- **Show the sites**: live and recorded video, with the detection boxes drawn on it, for the company's web frontend (used by safety officers, site managers and supervisors) and for other systems that want the video, the detections, or both.

### The GPU-per-viewer trap

The obvious way to build the viewing part is to have the GPU server decode each stream, run detection, draw the boxes and encode a new video for every person who opens it. That design works in a demonstration and fails in operation:

- If 100 people watch, the GPU server processes 100 streams, even when they all watch the same camera.
- GPU capacity, and cost, then follows the audience, which nobody can predict or control. A site incident, when everyone opens the same camera at once, is exactly when the system would run out of capacity.
- Every encode adds delay and lowers picture quality.
- The same detection is computed again and again, although the result is the same for every viewer.

The design in this document avoids the trap. Detection is done once per camera, on site. Video is copied to viewers, not re-made for them. The boxes travel as small data messages and each viewer's screen draws them. Viewer count then affects only network and relay capacity, which is cheap and easy to add.

### Why alerts are decided on site

A warning that has to travel to the data center and back depends on the site's internet connection and on central systems. Either can be slow or down at the moment it matters. The decision to warn is therefore made on site, by the same device that detects the violation, and the warning device is driven over the site's own network.

## 2. Principles

| No. | Principle | What it means in practice |
|-----|-----------|---------------------------|
| P1 | Inference runs once per camera, at the edge. Never once per viewer. | The edge AI unit on site analyses each camera once. Nothing at the center repeats that work per viewer. |
| P2 | Video is relayed to viewers without re-encoding. | The center copies and repackages the camera's own video. Relaying is processor and network work, not GPU work. |
| P3 | Detection boxes are data. | Boxes are sent as small messages with the moment the frame was captured. The viewer client draws them over the clean video, matched by that capture time. |
| P4 | A burned-in stream exists only for consumers that cannot draw an overlay. | It is produced once per camera, on demand. It starts with the first subscriber, stops after the last one leaves, and the number running at once is capped. |
| P5 | Recorded video stays clean. | Recordings contain no boxes, so they remain usable as evidence. Detection data is stored next to the video and drawn again during playback. |
| P6 | Cost scales with the number of cameras, not the number of viewers. | Adding cameras adds edge, recording and relay capacity. Adding viewers adds only relay and network capacity. |
| P7 | Safety alerts are decided and raised on site by the edge AI unit. | Alerts do not depend on the site uplink, the data center or second-stage verification. On the edge, the alert path has priority over forwarding video and uploads. |

The solution assists site safety supervision. It does not replace supervision by people, physical protection, or certified safety interlocks.

## 3. Building blocks

| Building block | Where | Responsible for |
|----------------|-------|-----------------|
| Camera | Site | Producing video of a work area. |
| Edge AI unit | Site | Pulling camera video on the site network, running detection, deciding and raising site alerts, emitting detection metadata and violation events, uploading evidence, forwarding video to the center, buffering during uplink outages. |
| Site alert device | Site | Warning people on site: a siren, a strobe light or a loudspeaker, driven only by the edge AI unit over the site network or a switched output. |
| Site uplink | Site | The site's internet connection. Every connection is opened outbound from the site; nothing at the center connects into a site. |
| Ingest gateway | Center | Single entry point for video pushed from sites. Hands each camera's video to the recorder and the stream relay. |
| Recorder | Center | Recording every camera continuously, clean, for the retention period. Serving recorded video for playback and evidence. |
| Stream relay | Center | Repackaging each camera's video for viewers without re-encoding and fanning it out to any number of viewers. |
| Metadata bus | Center | Carrying detection metadata, violation events and health messages from the edge to the center and on to subscribers. |
| Metadata store | Center | Keeping detection metadata, indexed by camera and time, for playback overlay and search. |
| Event service | Center | Owning violation events, their evidence snapshots and clips, and notifications and escalation to supervisors. |
| Device management service | Center | Enrolling edge AI units and distributing configuration, models, rules and alert policy to them, with staged rollout and rollback. |
| Verification service | GPU server | Confirming or rejecting violations flagged by the edge, using second-stage models on the clip and snapshot the edge uploaded. Runs per event, not per viewer. |
| Overlay renderer | GPU server | Producing burned-in streams: decode, draw boxes, encode, once per camera, only while someone needs it. |
| Stream access service | Center | Signing users and systems in, deciding who may see which camera, issuing short-lived stream tokens, counting subscribers, starting and stopping burned-in streams, and enforcing their cap. |
| Viewer client | User's browser | Playing the video and drawing the boxes over it, live and in playback. |
| External consumer | Other system | Taking video and/or metadata for its own use. |

## 4. Main diagram

```mermaid
flowchart LR
    subgraph SITE["Construction site"]
        CAM["Camera"]
        EDGE["Edge AI unit"]
        ALR["Site alert device"]
        CAM -->|"video, site network"| EDGE
        EDGE -->|"alert, site network"| ALR
    end

    UPL["Site uplink, outbound only"]
    EDGE -->|"clean video"| UPL
    EDGE -->|"detections, events, health"| UPL
    EDGE -->|"snapshots and clips"| UPL

    subgraph CENTER["Data center"]
        ING["Ingest gateway"]
        REC["Recorder"]
        REL["Stream relay"]
        BUS["Metadata bus"]
        MST["Metadata store"]
        EVT["Event service"]
        DMS["Device management service"]
        SAS["Stream access service"]
        subgraph GPU["GPU server"]
            VER["Verification service"]
            OVR["Overlay renderer"]
        end
    end

    UPL --> ING
    UPL --> BUS
    UPL -->|"evidence upload"| EVT
    DMS -.->|"configuration, models, rules, alert policy"| UPL
    ING -->|"clean video"| REC
    ING -->|"clean video"| REL
    BUS --> MST
    BUS --> EVT
    EVT -->|"flagged event with uploaded clip"| VER
    VER -->|"confirmed or rejected"| EVT
    REC -.->|"extra context, fallback"| VER
    REL -->|"one copy per camera, on demand"| OVR
    BUS -->|"boxes"| OVR
    OVR -->|"burned-in video"| REL

    VC["Viewer client"]
    EXT["External consumer"]
    REL -->|"clean video"| VC
    BUS -->|"boxes"| VC
    REC -->|"playback"| VC
    MST -->|"boxes for playback"| VC
    REL -->|"clean or burned-in video"| EXT
    BUS -->|"metadata feed"| EXT
    SAS -.->|"tokens, cap, start and stop"| REL
    VC -.->|"sign in, request token"| SAS
    EXT -.->|"sign in, request token"| SAS
```

Dashed lines are control traffic or fallback paths. Configuration from the device management service reaches the edge AI unit over a connection the site opens outbound. The alert path from the edge AI unit to the site alert device stays inside the site and uses nothing at the center. Everything to the right of the ingest gateway and the metadata bus works on data that was computed once per camera on site.

## 5. Main flows

### 5.1 Real-time alert on site

1. The edge AI unit analyses each camera and checks the configured rules for each tracked person or object.
2. When a rule has held for its minimum persistence (set per rule, to limit false alarms), the edge AI unit opens the violation event and, at the same moment, looks up in the alert policy the alert action for that rule and severity (none, light, siren or voice message) and the site alert devices mapped to that camera and zone.
3. Unless a cooldown for that track or zone, or a schedule, suppresses it, the edge AI unit drives the site alert devices at once. The alert stops automatically after a timeout, or earlier when someone acknowledges it with a button on site or a supervisor acknowledges it in the application.
4. The edge AI unit records the alert in the violation event: whether it was raised, when, which action and devices, and the acknowledgement. When the uplink is up, the event reaches the event service, which escalates to supervisors. Escalation is a secondary path and does depend on the uplink.

```mermaid
sequenceDiagram
    participant CAM as Camera
    participant EDGE as Edge AI unit
    participant ALR as Site alert device
    participant EVT as Event service
    CAM->>EDGE: Video frames
    Note over EDGE: Rule held for minimum persistence, no cooldown active
    EDGE->>ALR: Alert action from alert policy
    EDGE-->>EVT: Violation event with alert record, when the uplink is up
    Note over EVT: Escalate to supervisors
    ALR-->>EDGE: Acknowledged on site, or stopped after timeout
```

Only the message to the event service needs the site uplink; detection, the alert decision and the alert itself happen on site. The time from a violation becoming visible to the camera until the site alert device acts is a key measure of the solution; its target is to be set and its value is to be measured in the first prototype.

The alert is raised before second-stage verification. Verification later updates the event record only. Alerts that verification rejects are used to tune the rules, and the false-alarm rate is monitored, because too many false alarms teach people to ignore the warnings.

The alert policy is configured centrally, distributed by the device management service, and stored and executed on the edge AI unit, so it keeps working when the site is cut off.

### 5.2 Live viewing with overlay

1. A user opens a camera in the viewer client. The client asks the stream access service for access. The service checks the user's rights for that site and camera and returns a short-lived video token for the camera.
2. The client uses the token to receive the camera's clean video from the stream relay. If other people already watch that camera, the relay sends one more copy of the same video; nothing is decoded or encoded again.
3. In parallel, the client subscribes to the camera's detection messages on its connection to the metadata bus, which it opened with a separate short-lived metadata token that lists the cameras the user may read. Each message carries the capture time of the frame it describes.
4. For each frame it shows, the client reads that frame's capture time from a small timestamp carried inside the video itself and draws the boxes from the message with the matching capture time. Because detection may run at a lower frame rate than the video, the client interpolates the boxes between messages, extrapolates them when the next message is late, and hides them if no message arrives within a staleness timeout (doc 04, section 8.1).

```mermaid
sequenceDiagram
    participant VC as Viewer client
    participant SAS as Stream access service
    participant REL as Stream relay
    participant BUS as Metadata bus
    VC->>SAS: Request access to camera
    SAS-->>VC: Short-lived video token
    VC->>REL: Open clean video with token
    REL-->>VC: Video frames, same copy as other viewers
    VC->>BUS: Subscribe to camera detections on the metadata connection
    BUS-->>VC: Boxes with capture time
    Note over VC: Draw boxes over the frame with the matching capture time
```

What this costs: one more copy on the relay and one more metadata subscription. Nothing on the GPU server.

### 5.3 Playback with overlay

1. A user picks a camera and a time range. The stream access service checks the user's rights, as for live viewing.
2. The viewer client plays the clean recording from the recorder, which presents its timeline as wall-clock time.
3. The client fetches the detection metadata for the same camera and time range from the metadata store. This includes detections that were held on site during an uplink outage and sent afterwards.
4. The client draws the boxes over the recording exactly as it does live, matched by capture time. The user can switch the overlay off and see the original evidence.

```mermaid
sequenceDiagram
    participant VC as Viewer client
    participant REC as Recorder
    participant MST as Metadata store
    VC->>REC: Play camera, time range
    REC-->>VC: Clean recorded video
    VC->>MST: Detections for camera, time range
    MST-->>VC: Boxes with capture time
    Note over VC: Same drawing logic as live
```

### 5.4 Violation event, from detection to verified evidence

1. The edge AI unit sees a rule broken over several frames for the same tracked person, raises the site alert if the alert policy says so (flow 5.1), and publishes a violation event with its rule, severity, time span, tracked objects and alert record.
2. The edge AI unit uploads a clean snapshot and a short clean clip of the violation to the event service. The event service stores the event and its evidence and notifies the people who handle that site.
3. For rules where a wrong alarm is costly, the event service asks the verification service to check the event. The verification service runs second-stage models on the clip and snapshot uploaded by the edge. It reads the recording only as a fallback or for extra context. It returns "confirmed" or "rejected". Rules that are not sent to verification are marked as not requiring it.
4. The event service records the outcome. Users see the event with its verification status, the clean clip, and the boxes drawn over it from stored metadata. Rejected events feed rule tuning.

```mermaid
sequenceDiagram
    participant EDGE as Edge AI unit
    participant BUS as Metadata bus
    participant EVT as Event service
    participant VER as Verification service
    participant REC as Recorder
    EDGE->>BUS: Violation event, pending, with alert record
    BUS->>EVT: Violation event
    EDGE->>EVT: Upload snapshot and clip
    EVT->>VER: Check event with uploaded clip
    VER-->>REC: Extra context, only if needed
    VER-->>EVT: Confirmed or rejected
    Note over EVT: Notify people, keep event and evidence
```

GPU work in this flow follows the number of events, not the number of viewers.

### 5.5 Burned-in stream for an external consumer

Some external systems can only show a video and cannot draw boxes themselves. For them:

1. The external consumer asks the stream access service for the burned-in version of a camera.
2. If a burned-in stream for that camera already runs, the service just counts one more subscriber. If not, and the cap on burned-in cameras is not reached, it asks the overlay renderer to start one. If the cap is reached, the request is refused with a clear message.
3. The overlay renderer takes one copy of the camera's video and its detection messages, draws the boxes into the pixels, encodes the result once, and hands it to the stream relay.
4. The stream relay fans the burned-in stream out to every subscriber of it.
5. When the last subscriber leaves, the stream access service tells the overlay renderer to stop.

```mermaid
sequenceDiagram
    participant EXT as External consumer
    participant SAS as Stream access service
    participant OVR as Overlay renderer
    participant REL as Stream relay
    EXT->>SAS: Request burned-in camera
    alt Already running
        SAS-->>EXT: Token, subscriber count plus one
    else Not running and under the cap
        SAS->>OVR: Start for this camera
        OVR->>REL: Burned-in video, one encode
        SAS-->>EXT: Token
    else Cap reached
        SAS-->>EXT: Refused, cap reached
    end
    EXT->>REL: Open burned-in video with token
    Note over SAS,OVR: Last subscriber leaves, renderer stops
```

GPU work here is at most one encode per camera and never more than the cap, however many consumers watch. External consumers cannot trigger site alerts.

## 6. How it scales

| Grows with the number of cameras | Grows with the number of viewers | Grows with neither |
|----------------------------------|----------------------------------|--------------------|
| Edge AI units on site | Stream relay copies and outbound network from the center | GPU work for live viewing (there is none per viewer) |
| Site alert devices (with the number of zones covered) | Metadata subscriptions to viewers | Detection itself (done once per camera on site) |
| Site uplink capacity | Stream access requests and tokens | Alert decisions and alert delay (made on site, unaffected by center load) |
| Ingest gateway capacity | | Burned-in streams beyond the fixed cap |
| Recorder storage and write capacity | | |
| Metadata bus volume from sites and metadata store size | | |
| Burned-in streams, up to the cap | | |

Viewers are counted as viewer streams: a screen showing a grid of several cameras counts as several streams.

Verification work on the GPU server grows with the number of flagged violations, which in turn depends on cameras and site activity, not on viewers.

The two expensive resources, edge AI units and the GPU server, are therefore sized from the camera count and the event rate. The resource that follows the audience, the stream relay, does only copying, and more relay capacity can be added in parallel when the audience grows. Alerting adds nothing at the center: each site carries its own alert decisions.

## 7. How it stays up

| Failure | What happens | What users see |
|---------|--------------|----------------|
| Site uplink outage | Detection and site alerts continue unchanged, because they are decided on site. The edge AI unit keeps a short local buffer of video, detections, events and evidence and sends it when the uplink returns: the buffered events first, with live video resuming at once alongside them, then evidence, then the buffered detections and video, so recording, playback overlay and event history can be filled in. | Live video and boxes for that site stop and the cameras show as offline. Escalation to supervisors and events raised during the outage arrive late, with their original times. |
| Site alert device unreachable or faulty | The edge AI unit reports the device state in its health messages, and the center raises a maintenance alarm. Each device is tested periodically, and the last test time is reported. | Operations see the faulty device. Alerts for the zones it covers are not heard or seen on site until it is repaired. |
| Edge AI unit failure | The cameras on that unit have no detection, **no site alerts**, and no forwarding. This is a safety gap. Mitigations: a watchdog restarts the unit automatically; the center raises an alarm when its health messages stop; a spare unit, prepared centrally with the current software, models and alert policy, replaces it. As temporary options, its cameras can be moved to another unit on site, and if that unit forwards their video without inference, the GPU server can run detection for them centrally until the replacement is in place. A failed unit with no other forwarder leaves its cameras with no video and no detection at the center. Neither option restores on-site alerts unless an edge AI unit drives the site alert devices. | Those cameras show as offline or without detections until the unit is restarted or replaced. Site supervisors must be told that automatic alerts are off for the affected zones. Other cameras and sites are not affected. |
| GPU server failure | Live viewing, overlay in the viewer client, recording, playback and site alerts continue, because none of them needs the GPU server. Events stay "pending"; notifications are not held back waiting for verification. When the server returns, pending events still within their time limit are checked. Burned-in streams stop, and any temporary central detection stops too. | Viewers in the web frontend notice nothing. Events show as not yet verified. External consumers on burned-in streams lose them and can fall back to clean video plus metadata. |
| Stream relay failure | The stream relay runs on several nodes with spare capacity. Viewers on a failed node reconnect to another node through the same access flow. If the central part of the relay fails, a standby takes over and all live viewers see a short interruption. Recording does not depend on the relay. | A short interruption, then the video resumes. No recordings are lost. |

The design keeps four paths apart: the alert path (on site only), the evidence path (edge, ingest gateway, recorder, metadata store, event service), the viewing path (stream relay, viewer client), and the GPU server. A fault in viewing or in the GPU server does not lose evidence, and nothing at the center can stop a site alert.

## 8. Technical detail

| No. | Document | Covers |
|-----|----------|--------|
| 01 | [Requirements and assumptions](01-requirements-and-assumptions.md) | Users, requirements, scope, assumptions, sizing parameters, glossary. |
| 02 | [Edge AI unit](02-edge-ai-unit.md) | Hardware, detection pipeline, site alerts, forwarding, buffering, health, remote management. |
| 04 | [Detection metadata and overlay](04-detection-metadata-and-overlay.md) | Message contracts, metadata bus and store, overlay timing. |
| 05 | [Burned-in streams and GPU server](05-burned-in-streams-and-gpu-server.md) | Overlay renderer, cap and lifecycle, verification service. |
| 06 | [Integration interfaces](06-integration-interfaces.md) | Interfaces for the web frontend and external consumers. |
| 11 | [Edge AI solution](11-edge-ai-solution.md) | Build-facing edge requirements, state machines and acceptance tests. |

## Open points

- Which edge device model is installed on the sites is not confirmed. It affects whether the edge can forward video without extra load and how long the device can stay in service.
- Which alert devices already exist or are planned at each site, and how they are driven, is not known.
- The target for the time from a violation becoming visible until the site alert device acts is to be set, and the value is to be measured in the first prototype.
- The capacity of each site uplink is not known. It decides how many cameras per site can be forwarded live.
- How precisely a browser can tell the capture time of the frame on screen is to be verified in a prototype. It decides how closely boxes line up with moving people.
- The cap on burned-in streams depends on the GPU server model and is to be set after a benchmark.
- Privacy rules for showing workers' video to parties outside the company need a legal review.

## Related documents

- [01. Requirements and assumptions](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
