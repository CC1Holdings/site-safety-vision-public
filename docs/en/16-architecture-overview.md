# 16. Architecture overview

## Purpose

This document redraws the whole architecture of the site safety system at the level of roles. It covers the problem, the building blocks of each system, how the systems connect, the main flows, how the solution grows from phase 1 to phase 2 and how it stays up. It uses the terms of [00. Solution overview](00-solution-overview.md). Products, interfaces, ports and settings are left to the specifications linked at the end.

Where this document differs from document 00, it follows the later design.

## 1. The problem

The company watches its construction sites with cameras and wants two things from them:

- **Warn people on site at once** when a safety rule is broken, for example a worker without a helmet or a person in a restricted zone. The warning is a siren, a light or a spoken message on site.
- **Show the sites** to safety officers, site managers and other systems: live and recorded video, with the detection boxes drawn over it, and a record of every violation with its evidence.

The amount of work at the centre must follow the number of cameras, not the number of people watching. Detection therefore runs once per camera on site, video is copied to viewers without being re-made, and the boxes travel as small messages that each screen draws.

The design is sized in two phases: a first phase of a few sites and a few tens of cameras, and a second phase of a few hundred cameras connected at once. Every camera is recorded all the time.

## 2. Systems

The solution is six systems.

| System | Where | What it is for |
|--------|-------|----------------|
| Site | Construction site | Cameras, an optional site video recorder, the isolated camera network, site alert devices and the site's internet line. |
| Edge AI unit | Construction site | Detects violations, warns people on site, sends video, detections, events, evidence and health to the centre, and keeps them while the line is down. |
| Video management system (VMS) | Data centre | The existing video system: receives camera video, records it, serves live and recorded video to viewers and controls who may watch. |
| Event and metadata platform | Data centre | Carries and stores detections, owns violation events and their evidence, manages the edge AI units, hands out access to the detection feed, and runs verification and burned-in streams on the GPU server. |
| Consumers | Users' browsers, other companies' systems | The operator web app, the consumer SDK and external systems that use video, detections or events. |
| Operations | Data centre | Servers, network entry points, certificates, secrets, monitoring, backups and the local test environment. |

## 3. Building blocks

```mermaid
flowchart LR
    subgraph SITE["Construction site"]
        CAM["Cameras"]
        NVR["Site video recorder<br/>(optional)"]
        EDGE["Edge AI unit"]
        ALR["Site alert devices"]
        CAM --> EDGE
        CAM -.-> NVR
        EDGE --> ALR
    end

    subgraph VMS["Video management system"]
        IN["Media servers:<br/>ingest and recording"]
        RST["Recording store"]
        LIVE["Live distribution tier"]
        VCTL["Video access and<br/>camera control"]
        IN --> RST
        IN --> LIVE
        VCTL -.-> IN
    end

    subgraph PLAT["Event and metadata platform"]
        BUS["Message broker"]
        MST["Metadata store"]
        EVT["Event service and<br/>evidence store"]
        DMS["Device management"]
        FEED["Consumer feed and<br/>feed access"]
        subgraph GPU["GPU server"]
            VER["Verification"]
            OVR["Burned-in streams"]
        end
        BUS --> MST
        BUS --> EVT
        BUS --> FEED
        EVT --> VER
    end

    subgraph CONS["Consumers"]
        WEB["Operator web app"]
        SDK["Consumer SDK and<br/>external systems"]
    end

    EDGE -->|"clean video"| IN
    NVR -.->|"clean video, route a"| IN
    EDGE -->|"detections, events, health"| BUS
    EDGE -->|"evidence"| EVT
    DMS -.->|"configuration, models, alert policy"| EDGE
    LIVE -->|"live video"| WEB
    RST -->|"playback"| WEB
    FEED -->|"boxes and events"| WEB
    FEED -->|"boxes and events"| SDK
    EVT -->|"events"| SDK
    OVR -.->|"burned-in video"| LIVE
    FEED -.->|"viewer rights"| VCTL
```

Rendered: [diagrams/16-building-blocks.svg](diagrams/16-building-blocks.svg)

Solid lines carry data. Dashed lines are control traffic or optional paths. Every connection from a site is opened from the site outwards.

| Building block | System | Responsible for |
|----------------|--------|-----------------|
| Camera | Site | Producing plain video of a work area. |
| Site video recorder | Site | Optional. Records the site's cameras locally and, in camera route (a) of phase 1, registers upward to the video management system and sends it the cameras' video. |
| Site camera network | Site | A separate network that holds only the cameras, the alert devices and the edge AI unit, with no route to the internet. |
| Site alert device | Site | Siren, light or loudspeaker, driven only by the edge AI unit. |
| Site uplink | Site | The site's internet line. Outbound only. |
| Edge AI unit | Edge | Four cooperating parts: a video part (reads the cameras, stamps each frame with its capture time, sends video to the centre, keeps a short buffer and cuts evidence clips), a detection part (decodes, detects and tracks), a safety part (applies the rules and drives the alert devices, with priority over everything else) and a coordinating part (talks to the centre, keeps events and evidence until delivered, applies configuration, reports health). |
| Media servers | VMS | Receive each camera's video, record it continuously and serve it live to viewers in a plain web format. |
| Recording store | VMS | Holds the clean recordings for the retention period. |
| Live distribution tier | VMS | Low-delay live video to browsers, added when that mode is switched on. Copies video; never re-encodes it. |
| Video access and camera control | VMS | Sign-in, rights per site and camera, short-lived video tokens, the camera list, the register of edge units and site recorders, and the decision which media server takes which camera. |
| Message broker | Platform | Carries detections, events, health and commands between the edge AI units and the platform services. |
| Metadata store | Platform | Keeps detections by camera and time for playback and search. |
| Event service and evidence store | Platform | Owns violation events, their snapshots and clips, acknowledgements, notifications to other systems and the event history. |
| Device management | Platform | Enrols edge AI units, issues their certificates, and distributes signed configuration, models and alert policy with staged rollout and rollback. |
| Consumer feed and feed access | Platform | Gives viewers and external systems the live detections and events of the cameras they may see, and issues the short-lived tokens for that feed. |
| Verification | Platform, GPU server | Checks flagged violations again with a second model. Runs per event, not per viewer. |
| Burned-in streams | Platform, GPU server | Draws the boxes into the video for consumers that cannot draw them, once per camera, on demand, up to a fixed cap. |
| Operations bridge | Platform | Turns edge health into monitoring figures and alarms. |
| Operator web app | Consumers | Live grid, single camera, playback, events and evidence, acknowledgement. Draws the boxes itself. |
| Consumer SDK | Consumers | Library that other companies' systems and the web app use to receive detections and events and to keep the boxes in step with the video. |
| Application backend | Consumers | Joins the web app to the video management system and the platform under one sign-in. |
| Monitoring, certificates, secrets, backups | Operations | Shared services every system relies on. |

The analysis at the data centre (central detection, verification and burned-in streams) reads each camera's live video from the media servers under a short-lived video session granted by the video management system.

## 4. Phase 1 camera connection

In phase 1 a camera reaches the centre by one of two routes:

- **Route (a), through a site video recorder, only for cameras without AI analysis.** The cameras record to a video recorder on site, and that recorder registers upward to the video management system over the internet. The centre asks for a camera's video when it needs it, and the recorder sends it. Nothing new is installed on site; these cameras are recorded and watched, but with no detection, no site alert and no capture-time stamp, so no boxes are kept in step with their video.
- **Route (b), through the edge AI unit, for every camera with AI analysis.** The edge AI unit reads the camera on the site network, either from the camera itself or from the site video recorder, runs detection and alerts, stamps the capture time into the video and sends it to the centre. Only the edge AI unit writes that stamp, and the stamp is what keeps the boxes in step with the video on every way of watching: low-delay live, plain web live and playback. This is the route that carries the full safety function.

The vendor's own cloud-registration method for cameras is not supported in phase 1. A gateway for it is a possible later item and is not planned.

```mermaid
flowchart LR
    subgraph SITE["Construction site"]
        CAM["Cameras"]
        NVR["Site video recorder"]
        EDGE["Edge AI unit"]
        ALR["Site alert devices"]
    end
    subgraph DC["Data centre"]
        VMS["Video management system"]
        PLAT["Event and metadata platform"]
    end
    CAM -->|"recorded on site"| NVR
    NVR -->|"route a: cameras without AI,<br/>registers upward, video on request"| VMS
    CAM -->|"route b: cameras with AI,<br/>read on site"| EDGE
    NVR -.->|"route b: or read<br/>from the recorder"| EDGE
    EDGE -->|"video with capture time"| VMS
    EDGE -->|"detections, events, evidence"| PLAT
    EDGE --> ALR
```

Rendered: [diagrams/16-phase1-camera-routes.svg](diagrams/16-phase1-camera-routes.svg)

A camera uses one route only. Where a site keeps its recorder and also gets an edge AI unit, the edge AI unit carries the video of every camera with AI analysis, reading it from the camera or from the recorder, and the recorder sends to the centre only the cameras without AI analysis. Which of the two the edge AI unit reads is decided per site.

## 5. Main flows

### 5.1 Alert on site

The edge AI unit detects a broken rule, waits for the rule's minimum persistence, drives the alert devices at once, and only then records the event. Nothing at the centre takes part in the decision. The event, the snapshot and the clip reach the centre when the line is up; until then the unit keeps them.

### 5.2 Live viewing with boxes

```mermaid
sequenceDiagram
    participant W as Operator web app
    participant B as Application backend
    participant V as Video management system
    participant F as Consumer feed
    W->>B: Open camera
    B->>V: Check rights, open video session
    V-->>B: Short-lived video token
    B-->>W: Video token and feed token
    W->>V: Live video with token
    W->>F: Subscribe to the camera's detections
    F-->>W: Boxes with capture time
    Note over W: Draw boxes on the frame with the same capture time
```

Rendered: [diagrams/16-flow-live.svg](diagrams/16-flow-live.svg)

### 5.3 Playback with boxes

The web app plays the clean recording from the video management system and asks the metadata store, through the consumer feed, for the detections of the same camera and time range. It draws them with the same logic as live.

### 5.4 Violation event and evidence

```mermaid
sequenceDiagram
    participant E as Edge AI unit
    participant M as Message broker
    participant S as Event service
    participant G as Verification
    participant C as Consumers
    E->>M: Violation event with alert record
    M->>S: Event
    E->>S: Snapshot and clip
    S->>G: Check high-severity event
    G-->>S: Confirmed or rejected
    S->>C: Event feed, event list, notifications to other systems
```

Rendered: [diagrams/16-flow-event.svg](diagrams/16-flow-event.svg)

### 5.5 Edge unit management

A new edge AI unit makes its own key, is approved by an operator and receives its certificate before it ships. On site it asks device management for its configuration, model and alert policy, checks the signature of each, switches to the new version and returns to the previous one if its self-check fails.

## 6. How it grows from phase 1 to phase 2

| Part | Phase 1 | Phase 2 |
|------|----------------------|-----------------------|
| Edge AI units | One per site assumed; size per unit not chosen | One or more per site, by cameras per unit |
| Media servers | A small redundant set | More servers, added with the camera count |
| Recording store | Disk on each media server | A central recording store; a short buffer stays on the media servers |
| Live distribution tier | A small fixed set of servers | Moves into a pool of servers that grows and shrinks with viewers |
| Platform services | A small fixed deployment | Move into the same pool and run as several copies |
| Message broker | A cluster from the start | The same cluster, larger |
| Databases | Primary and standby | Same, larger |
| GPU server | 1, or none in the lean option | 1 |
| Centre internet line | Sized for the phase 1 cameras | Upgraded for the phase 2 camera count |

What grows with cameras: edge units, site uplinks, media servers, recording store, broker volume and metadata store. What grows with viewers: only the live distribution tier and the outbound line. GPU work grows with events and with the capped number of burned-in streams, not with viewers.

Two points matter for phase 2: the largest sites need more uplink than the capacity assumed per site, and the platform services must run as several copies.

## 7. How it stays up

| Failure | Effect | What keeps working |
|---------|--------|--------------------|
| Site uplink down | No live video or boxes from that site | Detection and site alerts. The edge unit keeps events, evidence, detections and video and sends them, events first, when the line returns. |
| Edge AI unit down | No detection and **no site alerts** for its cameras; route (a) cameras keep their video | A watchdog restarts the unit; the centre raises an alarm when its health stops; a spare unit replaces it. |
| Site video recorder down | Route (a) cameras lose video at the centre | Route (b) cameras, alerts. |
| One media server down | Its cameras move to the other media server | Recording continues there; viewers reconnect. |
| Video management application server down | A standby takes over; edge units and recorders reconnect | Recording on the media servers. |
| Message broker member down | The other members carry on | Everything. |
| A database primary down | The standby takes over | The edge units keep their data until the platform is back. |
| GPU server down | Events stay unverified; burned-in streams stop | Live, playback, events and site alerts. |

Four paths are kept apart: the alert path (on site only), the evidence path (edge, event service, evidence store), the viewing path (media servers, live distribution, web app) and the GPU work. A fault in viewing or in the GPU server loses no evidence, and nothing at the centre can stop a site alert.

## Technical detail

- [00. Solution overview](00-solution-overview.md), [01. Requirements and assumptions](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md), [11. Edge AI solution](11-edge-ai-solution.md), [18. Modular models, labels and rules](18-modular-models-labels-rules.md)
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md)
- [05. Burned-in streams and GPU server](05-burned-in-streams-and-gpu-server.md)
- [06. Integration interfaces](06-integration-interfaces.md), [12. Consumer interface specification](12-consumer-interface-specification.md), [13. SDK design](13-sdk-design.md)
- [15. Edge and platform contracts](15-edge-platform-contracts.md), [19. NVR ingest over GB28181 and time sync without edge SEI](19-nvr-ingest-and-time-sync.md)
