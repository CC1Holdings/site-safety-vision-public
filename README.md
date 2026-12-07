# Site Safety Vision: solution architecture

> **Notice.** This repository is a public subset of an internal architecture. It holds the design documents and message contracts that can be shared. Documents about security operations, capacity and sizing, data-centre configuration, budgets, planning and internal decisions are not included, and references to them have been removed. Host names, repository paths and package scopes are replaced by placeholders such as `example.com` where a value is needed, and deployment sizes and equipment vendors are given in general terms. Where the text names a security specification, an API specification, an interface specification or a measurement report, these are separate documents that are not part of this subset.

## What the project is

Site Safety Vision is the solution architecture for AI safety monitoring on construction sites. It describes how violations of safety rules (for example a missing helmet, a missing harness, or entry into a restricted zone) are detected on site, how people on site are warned in real time, and how live and recorded video of the sites, with detection boxes, reaches a web frontend and other systems. The repository holds documents and the message contract files (`proto/`), and no implementation code.

## Solution in one paragraph

Each site has IP cameras, usually behind a site video recorder (NVR), and an edge AI unit. The site video recorder sends every camera's video to the video management system (VMS) at the data centre, which records it and serves it live and as playback. The edge AI unit relays no video: it pulls the camera sub-streams on the site network for detection, runs detection once per camera, and keeps a main-stream ring buffer on site to cut evidence clips. When a rule is broken, the edge AI unit itself drives a siren, strobe light or loudspeaker on site at once, following an alert policy configured centrally and stored on the unit, so the warning does not depend on the site's internet connection or the data centre. The edge AI unit sends detections, violation events, health, time mappings and evidence to the event and metadata platform over a message broker (MQTT 5) and HTTPS. The time mappings let each viewer match detections to video frames. The viewer client draws the boxes over the video itself and falls back to a client-side delay estimate, shown as degraded, when no mapping can be trusted. An optional GPU server is used only for work that depends on the number of cameras or events, never on the number of viewers: second-stage verification of flagged violations, and a capped number of burned-in streams (boxes drawn into the pixels) for consumers that cannot draw an overlay. Cost therefore grows with the number of cameras, not with the number of people watching.

## Reading guide

| Question | Read | What it covers |
|----------|------|----------------|
| What is the whole system and how do the parts connect? | [00](docs/en/00-solution-overview.md), then [16](docs/en/16-architecture-overview.md) | 00: the problem, principles, building blocks and main flows. 16: the six systems, building blocks, main flows, growth from phase 1 to phase 2, fault handling. |
| What is required and assumed? | [01](docs/en/01-requirements-and-assumptions.md) | Users, functional and quality requirements, scope, assumptions, sizing symbols, glossary. |
| How does video get from the cameras to viewers, and how do boxes stay in step with it? | [19](docs/en/19-nvr-ingest-and-time-sync.md) | The site NVR sends all video to the VMS over GB28181; vendor profiles; time mapping with keyframe anchors instead of an edge-inserted timestamp. |
| What does the edge AI unit do and how are detections made? | [02](docs/en/02-edge-ai-unit.md), [11](docs/en/11-edge-ai-solution.md) | 02: on-site pipeline, site alerts, capture timestamps, evidence, store-and-forward. 11: build-facing modules, sequences and acceptance tests. |
| How do detections reach screens and match the video? | [04](docs/en/04-detection-metadata-and-overlay.md) | Topics, message contracts, overlay synchronisation and rendering. |
| Which contracts bind the edge and the platform? | [15](docs/en/15-edge-platform-contracts.md) | Last will, evidence upload, signed device management items, device certificate profile, conformance vectors. |
| How are models, labels and rules configured? | [18](docs/en/18-modular-models-labels-rules.md) | Several models per unit, label catalogue, rule modules, site configuration, alarms and thresholds. |
| When is the GPU server used? | [05](docs/en/05-burned-in-streams-and-gpu-server.md) | Second-stage verification and burned-in streams. |
| How do other systems and SDKs connect? | [06](docs/en/06-integration-interfaces.md), [12](docs/en/12-consumer-interface-specification.md), [13](docs/en/13-sdk-design.md) | 06: consumer profiles, stream access, event delivery. 12: endpoints, MQTT 5, topics, message reference for SDK builders. 13: design of the consumer SDKs. |

Recommended order: 16, then 19, then 02, then 04.

Where documents 02, 11 and 16 describe the edge AI unit forwarding camera video with a capture-time SEI, document 19 is the later design and applies: on sites with an NVR, the NVR sends the video and the edge relay stays switched off.

## Documents

Document numbers follow the internal series; numbers that are missing belong to documents that are not part of this subset.

| No. | Title | Content |
|-----|-------|---------|
| 00 | [00. Solution overview](docs/en/00-solution-overview.md) | The problem, principles, building blocks, main flows (including the real-time alert on site), scaling and failure handling at solution level. |
| 01 | [01. Requirements and assumptions](docs/en/01-requirements-and-assumptions.md) | Users, functional and quality requirements, scope, assumptions, sizing parameters, constraints, glossary. |
| 02 | [02. Edge AI unit](docs/en/02-edge-ai-unit.md) | On-site pipeline, site alerts and alert devices, capture timestamps, hardware considerations, events and evidence, store-and-forward, health, remote management, failure modes. |
| 04 | [04. Detection metadata and overlay](docs/en/04-detection-metadata-and-overlay.md) | Topic layout, detection, event and health message contracts, schema versioning, metadata path and store, overlay synchronisation and rendering, playback overlay. |
| 05 | [05. Burned-in streams and GPU server](docs/en/05-burned-in-streams-and-gpu-server.md) | Jobs of the GPU server, overlay renderer pipeline, on-demand lifecycle and cap, cost model, benchmark plan, verification service, resource sharing. |
| 06 | [06. Integration interfaces](docs/en/06-integration-interfaces.md) | Consumer profiles, stream access flow, logical interface surface, error cases, metadata feed, event delivery, quotas, onboarding of external consumers. |
| 11 | [11. Edge AI solution](docs/en/11-edge-ai-solution.md) | Build-facing design of the edge AI unit: scope, interfaces, modules, per-frame sequence, outputs, state machines, site alerting, configuration, resource limits, failure behaviour, acceptance tests. |
| 12 | [12. Consumer interface specification](docs/en/12-consumer-interface-specification.md) | Consumer side of the metadata path for SDK builders: endpoints, MQTT 5 connection, token model, topics, Protocol Buffers encoding, message reference, gap detection and stored-detection requests, errors and reconnect, limits, conformance checklist. |
| 13 | [13. SDK design](docs/en/13-sdk-design.md) | Design of the consumer SDKs in TypeScript (browser and Node.js) and Go and of the simulator: public API, internal components, state machines, error model, security rules, test strategy, design decisions. The SDK code itself is not part of this repository. |
| 15 | [15. Edge and platform contracts](docs/en/15-edge-platform-contracts.md) | Contracts between the edge AI unit and the central services: last will on the health topic, evidence upload, device management pull with signed envelopes and replay protection, device certificate profile, conformance test vectors. |
| 16 | [16. Architecture overview](docs/en/16-architecture-overview.md) | The whole architecture at the level of roles: the problem, the six systems, the building blocks and their connections, camera connection in phase 1, the main flows, growth from phase 1 to phase 2, and how the system keeps running through faults. |
| 18 | [18. Modular models, labels and rules](docs/en/18-modular-models-labels-rules.md) | Several models per edge AI unit with an edge merge of duplicate detections, a system-level catalogue of labels, rule kinds and label attributes, rule modules with parameter schemas and a capability manifest per edge software release, per-part site configuration with a web zone editor and two-person approval, alert thresholds, false-alarm feedback and an optional alarm after verification. |
| 19 | [19. NVR ingest over GB28181 and time sync without edge SEI](docs/en/19-nvr-ingest-and-time-sync.md) | The site NVR sends every camera to the VMS over GB28181; how boxes stay matched to frames through a per-stream time mapping with keyframe fingerprint anchors; vendor profiles, the commissioning check and the measurements needed on a real NVR. |
| - | [Message contract files](proto/sitesafety/v1/) | Protocol Buffers (proto3) files, package `sitesafety.v1`, for the detection, event, health, command, edge log and stored-detection query messages of doc 04 and doc 12. |

## Languages

The Vietnamese version is in `docs/vi/` with the same file names. Start with [docs/vi/README.md](docs/vi/README.md).

## License

The documents and diagrams in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The full legal code is in [LICENSE](LICENSE). Copyright holder: CC1 Holdings. The proto files in `proto/` are released under the same licence.
