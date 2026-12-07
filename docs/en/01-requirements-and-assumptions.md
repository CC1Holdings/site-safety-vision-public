# 01. Requirements and assumptions

## Purpose

This document states what the solution must do, the qualities it must have, what is in and out of scope, and what is assumed but not yet confirmed. It also defines the sizing parameters used across the document set and the role names used for the building blocks. Requirements are numbered (FR-n, QR-n, A-n, C-n) so that the detail documents, tests and decisions can refer to them. Numbers are stable: new items are appended, not inserted.

## 1. Stakeholders and users

Rows and examples marked "example, to be confirmed" are illustrations. The owner confirms the actual roles and systems.

| Stakeholder or user | Interest | Main use of the solution |
|---------------------|----------|--------------------------|
| Site safety officer | Stop unsafe work quickly | Hears and sees site alerts, acknowledges them, watches live video with boxes, receives violation notifications, reviews and closes events. |
| Site supervisor | Control of work on site | Receives escalations of site alerts, acknowledges alerts in the application, watches live video of own area. |
| Site manager | Safety performance of the site | Watches live video of own site, reviews events and evidence for own site, sees the false-alarm rate of own site. |
| Central HSE (health, safety and environment) team (example, to be confirmed) | Safety across all sites, reporting, investigations | Searches events across sites, plays back recordings with overlay, exports evidence. |
| Company management | Risk, cost | Reads reports; may watch live video occasionally. |
| IT and operations team | Running the platform | Monitors edge AI units, site alert devices, uplinks and central services; schedules the periodic alert tests in the alert policy and reviews their results; manages users, cameras and capacity. |
| AI and model team | Detection and alert quality | Reviews confirmed and rejected events, tunes rules, alert policy and models on the edge and on the GPU server. |
| Owners of other systems (external consumers) | Reuse of video and detections | Receive video and/or metadata. Examples, to be confirmed: a site display wall, a project management system, a client's reporting system. |
| Legal and data protection function | Compliance with personal data protection regulation | Approves retention, access rules and sharing with parties outside the company. |
| Workers on site | Their own safety, privacy, fair treatment | Are warned by site alert devices; are recorded, and their personal data must be handled lawfully. Not users of the application. |

## 2. Functional requirements

### Live video and overlay

- **FR-1** The viewer client shall show live video of any camera the user is authorised to see.
- **FR-2** The viewer client shall draw detection boxes, class labels and violation flags over the live video, using the detection messages produced by the edge AI unit.
- **FR-3** The user shall be able to switch the overlay on and off, and filter it (for example show only objects with violation flags).
- **FR-4** The viewer client shall show several cameras at once (a grid view). The maximum number per screen is to be confirmed with users. Each tile counts as one viewer stream in V.
- **FR-5** When detection messages stop arriving for a camera, the viewer client shall hide the boxes after a staleness timeout and show that detections are not current.
- **FR-6** The viewer client shall show the state of each camera: live, offline, or live without detections.

### Recording and playback

- **FR-7** The recorder shall record every camera continuously, without boxes in the video, for the retention period R_video, and expose its timeline as wall-clock time for playback.
- **FR-8** Detection metadata shall be stored per camera, indexed by capture time, for the retention period R_meta.
- **FR-9** The viewer client shall play back recorded video for a camera and time range, with the stored boxes drawn over it, matched by capture time, and with the same on/off and filter controls as live.
- **FR-10** Video, detections and events held at the edge during an uplink outage shall be sent to the center after the uplink returns and placed at their original capture time. Buffered detections are delivered to the metadata store only, on a separate backfill topic that live clients do not subscribe to (doc 04). Live video resumes before backfill.

### Violation events and evidence

- **FR-11** The edge AI unit shall raise violation events according to configured rules (for example missing helmet, missing harness, entering a restricted zone), each with rule, severity, start and end time, tracked objects and, where an alert was raised, the alert record.
- **FR-12** The edge AI unit shall upload a clean evidence snapshot and clip for each event to the event service, which attaches them to the event. If the clip upload fails permanently, the event service may cut the interval from the recorder.
- **FR-13** The event service shall notify the responsible people for the site of new events and escalate site alerts to supervisors. Channels and routing rules are to be confirmed.
- **FR-14** For high-severity rules, the verification service shall confirm or reject each flagged event, using the clip and snapshot uploaded by the edge, with the recorder only as a fallback source for extra context. Each event shall show its verification status: pending, confirmed, rejected, or not_required for rules that are not sent to verification.
- **FR-15** Users shall be able to search events by site, camera, rule, severity, verification status, alert status and time, and open the event's evidence with overlay.
- **FR-16** Users shall be able to export the evidence for an event (clip, snapshot, event record) for investigations.

### Interfaces for other systems

- **FR-17** External consumers shall be able to receive clean live video of authorised cameras.
- **FR-18** External consumers shall be able to receive detection metadata and violation events of authorised cameras as a feed, in the documented message format.
- **FR-19** External consumers that cannot draw an overlay shall be able to receive a burned-in stream of an authorised camera, subject to the cap K.
- **FR-20** A request for a burned-in stream beyond the cap K shall be refused with a clear message that names the reason.

### Access and administration

- **FR-21** All access to video, metadata and events shall require authentication and shall be authorised per site and camera.
- **FR-22** Stream access shall use short-lived stream tokens issued by the stream access service.
- **FR-23** The system shall log who accessed which camera, recording or evidence, and when. The stream relay shall report viewer session start and end to the stream access service.
- **FR-24** Administrators shall manage sites, cameras, edge AI units, site alert devices, rules and user rights from central configuration. The device management service shall enrol edge AI units and distribute configuration, models, rules and alert policy, with staged rollout and rollback.
- **FR-25** Each edge AI unit shall report health to the center: device state, clock synchronisation state, per-camera stream state and last frame time, inference rate, buffer use, uplink state, and the state of each site alert device. The center shall alert when a unit or camera stops reporting.

### Real-time alerting on site

- **FR-26** The edge AI unit shall decide and raise site alerts locally, by driving the site alert devices mapped to the camera and zone, without any dependency on the site uplink, the data center or verification.
- **FR-27** The alert policy shall select, per rule and severity, an alert action: none, light, siren, or voice message.
- **FR-28** The alert policy shall map cameras and zones to site alert devices.
- **FR-29** The alert policy shall support: a cooldown per track and per zone; schedules (for example working hours); and an automatic stop after a timeout. The alert is evaluated when the rule's minimum persistence is reached, at the moment the violation event opens; minimum persistence is set per rule and the alert policy does not redefine it.
- **FR-30** The alert policy shall be configured centrally, distributed by the device management service, and stored and executed on the edge AI unit, so that it applies during uplink outages.
- **FR-31** An active alert shall be acknowledgeable by a button on site or by a supervisor in the application. Acknowledgement shall be logged with time and actor and recorded in the violation event.
- **FR-32** The violation event shall record whether an alert was raised, when, which action and which devices, and its acknowledgement (contract in doc 04).
- **FR-33** The alert shall be raised before verification. Verification shall only update the event record afterwards. Rejected events shall be available for rule tuning.
- **FR-34** Each site alert device shall be tested periodically, and the time of the last successful test shall be reported in the health message.
- **FR-35** A site alert device that is unreachable or faulty shall be reported in the health message and shall raise a maintenance alarm at the center.
- **FR-36** Only the edge AI unit shall be able to trigger a site alert device. External consumers shall not be able to trigger site alerts in the first version.

## 3. Quality requirements

Target values marked "to be confirmed" or "to be set" must be agreed with the stakeholders before acceptance testing; this document does not set them.

| ID | Quality | Requirement | Target | How to verify |
|----|---------|-------------|--------|---------------|
| QR-1 | Live latency | Delay from capture on the camera to display in the viewer client, on the primary live path. | Sub-second on the low-latency path is the design aim; final target to be confirmed after measuring the site uplink. | Measure camera clock overlay against display time in the prototype. |
| QR-2 | Live latency, fallback path | Delay on the large-audience fallback path. | Several seconds accepted; value to be confirmed. | Same method as QR-1. |
| QR-3 | Overlay sync accuracy | Time offset between a displayed frame and the boxes drawn over it. | To be confirmed; the prototype must measure it on moving objects. | Compare drawn box against object position frame by frame in recorded test sequences. |
| QR-4 | Overlay freshness | Boxes are hidden when detection messages are older than the staleness timeout. | Timeout value to be confirmed; related to F_inf. | Stop the metadata for one camera and check the client hides the boxes. |
| QR-5 | GPU cost independence from viewer count | GPU server load must not depend on V. Live viewing with overlay in the viewer client uses no GPU work. Burned-in streams never exceed K cameras regardless of the number of consumers. | GPU load measured with 1 viewer stream and with V viewer streams on the same cameras differs by no more than measurement noise. | Load test: increase V at fixed camera count, record GPU utilisation and encode sessions. |
| QR-6 | Cost scaling | Central processing and storage scale with N_cam; only the stream relay and outbound network scale with V. | As stated. | Capacity model and load tests. |
| QR-7 | Availability, recording | Continuous recording of all cameras whose site uplink is up. | Target percentage to be confirmed. | Recording gap report per camera. |
| QR-8 | Availability, live viewing | Live viewing available when the camera, edge AI unit and site uplink are up. | Target percentage to be confirmed. | Synthetic viewer checks per camera. |
| QR-9 | Resilience to uplink outage | No loss of recording, metadata or events during an uplink outage shorter than the edge buffer duration. | Buffer duration to be confirmed; depends on edge storage, B and C_edge. | Disconnect the uplink in a test and check the backfill. |
| QR-10 | Isolation of failures | Failure of the GPU server shall not stop live viewing, recording, playback or site alerts. Failure of the stream relay shall not stop recording. | As stated. | Failure tests per component. |
| QR-11 | Evidence integrity | Recorded video is stored without boxes and without re-encoding by the viewing path. Evidence exports can be shown to be unchanged since capture. | Method to be defined in a security specification that is not part of this subset. | Verify export against stored integrity data. |
| QR-12 | Time base | The edge stamps ts_capture and the forwarded video from one clock, synchronised so that capture timestamps across video, metadata and events agree. The capture time of every frame also travels in the video as SEI, and every hop passes it unchanged. The stream relay and its packaging keep capture-time timing and do not substitute their own clock. The recorder exposes wall-clock time for playback. | Maximum clock offset to be confirmed. | Monitor clock synchronisation state reported in edge health; compare timestamps end to end in the prototype. |
| QR-13 | Privacy | Video of workers is personal data. Collection, retention, access and sharing follow Vietnamese personal data protection regulation, as confirmed by legal review. | Legal review required. | Legal sign-off before go-live. |
| QR-14 | Security | All site-to-center and center-to-client traffic is encrypted. Sites accept no inbound connections. Stream tokens are short-lived and scoped to camera and user. Site alert devices sit on the isolated site network and accept commands only from the edge AI unit. | Token lifetime to be confirmed. | Security review and penetration test. |
| QR-15 | Scalability of viewers | Adding viewer streams requires only stream relay and network capacity. | As stated. | Load test with increasing V. |
| QR-16 | Observability | Every component reports health and its key measures. | As stated. | Monitoring dashboards in place before go-live. |
| QR-17 | Alert latency | T_alert, the time from the violation becoming visible to the camera until the site alert device acts, is bounded. On the edge AI unit the alert path has priority over video forwarding and uploads. | Target to be set; value to be measured in the Phase 1 prototype on one site. | Stage a violation in front of a camera with a reference clock in view; record the time the device acts; repeat under full forwarding and backfill load. |
| QR-18 | Alerting without uplink | Site alerts work with the same behaviour and T_alert when the site uplink, the data center or the GPU server is down. | As stated. | Disconnect the uplink in a test and repeat the QR-17 measurement. |
| QR-19 | Alarm fatigue | The false-alarm rate (share of alerts whose events are rejected by verification or by review) and the number of alerts per zone per day are monitored per site and rule. | Acceptable rate to be set with the safety team. | Monthly report from event records; trend per rule after tuning. |

## 4. Scope

### In scope

- Real-time alerting on site by the edge AI unit through site alert devices, with a centrally configured alert policy, acknowledgement, escalation through the event service, and periodic alert tests.
- Video path from cameras through edge AI units to the center: ingest, recording, distribution to viewers.
- Detection metadata and violation events: contracts, transport, storage, replay during playback.
- Overlay drawing in the viewer client, live and in playback.
- Burned-in streams for consumers that cannot draw an overlay, with lifecycle and cap.
- Second-stage verification of high-severity violations on the GPU server.
- Remote management of edge AI units by the device management service.
- Interfaces for the web frontend and external consumers.
- Access control, stream tokens, audit logging, privacy controls.
- Capacity model, availability design and operations measures.

### Out of scope

- Training and selection of the detection models themselves (the solution consumes their outputs).
- Choice and installation of cameras and site network cabling.
- The site uplink contracts with internet providers.
- Certified safety functions. The solution assists site safety supervision; it does not replace supervision by people, physical protection, or certified safety interlocks.
- Personal wearable alerts (a later option, discussed in doc 02).
- Triggering of site alerts by external consumers (not in the first version).
- Business workflows after an event is raised (disciplinary procedures, safety training records).
- Mobile apps (the viewer client is a web frontend; a mobile app can reuse the same interfaces later).
- Replacing the existing VMS, unless the review of its capabilities shows it cannot act as the recorder.
- Audio from cameras. Camera audio is not required for safety monitoring and may be dropped from the video path. (Voice messages played by site alert devices are in scope.)

## 5. Assumptions

| ID | Assumption | Status |
|----|-----------|--------|
| A-1 | The edge AI unit on each site is a Jetson-class device. The exact module model (original Jetson Nano or a newer generation such as Jetson Orin Nano) is not known. This matters because the original Nano has a hardware video encoder and an end-of-life software stack, while the Orin Nano has no hardware video encoder. | To be confirmed |
| A-2 | The total number of cameras N_cam and their split across N_sites sites (n_s per site). Phase 1 is a few sites with a few tens of cameras; phase 2 is a few hundred cameras connecting at once (doc 16, section 6). | Set for phase 1 and phase 2 |
| A-3 | The number of cameras one edge AI unit can handle, C_edge, at the required inference rate F_inf, while also running the alert path. | To be measured |
| A-4 | Cameras produce H.264 and can be pulled over RTSP on the site network. | Given in the brief; per-model settings to be confirmed |
| A-5 | Cameras can be configured to send streams without B-frames, which is needed to pass H.264 to WebRTC without re-encoding. A camera that cannot is handled by CPU re-encoding as a stated exception, never on the GPU server. | To be confirmed per camera model |
| A-6 | Camera bitrate B and resolution per camera. | To be confirmed |
| A-7 | Each site uplink capacity U_site is enough to carry the video of all cameras on the site at bitrate B, plus metadata and evidence uploads. If not, a lower-bitrate stream per camera or fewer forwarded cameras is needed. | To be confirmed per site |
| A-8 | Sites are behind NAT, and only outbound connections from the site are possible. | Given in the brief |
| A-9 | The existing VMS can accept video from the ingest gateway, record continuously, export clips, expose its timeline as wall-clock time, and give playback access to recordings by camera and time. The VMS is the organisation's own system. It does not accept late (backfilled) video yet. | To be confirmed |
| A-10 | The GPU server model, its number of GPUs, and the limit on concurrent encode sessions for the card used. | To be confirmed |
| A-11 | Edge clocks are synchronised with NTP, and the edge AI unit stamps each frame with its capture time in UTC. | Given in the brief; achieved accuracy to be measured |
| A-12 | Detection runs at F_inf frames per second per camera, which may be lower than the video frame rate. | Value to be confirmed |
| A-13 | The detection models already deployed on the edge produce boxes, classes, confidences and track identities suitable for the detection message format. | To be confirmed |
| A-14 | The data center has enough network capacity toward viewers and external consumers for V concurrent viewer streams at bitrate B. | To be confirmed |
| A-15 | The edge AI unit has local storage for a buffer of video, metadata, events and evidence covering a typical uplink outage. Outage durations are not known. | To be confirmed |
| A-16 | A company identity provider exists for user sign-in to the web frontend. | To be confirmed |
| A-17 | Some external consumers need video with boxes in the pixels because they cannot draw an overlay. Which systems these are is not known; the systems named in section 1 are examples. | To be confirmed |
| A-18 | Video of workers may be shown to parties outside the company (for example clients or contractors) only after legal review; privacy masking may be required. | Legal review required |
| A-19 | Site alert devices (siren, strobe light, network loudspeaker) exist or will be installed at each site, can be driven by the edge AI unit over the site network or a switched output, and cover the zones where violations are detected. Which devices exist or are planned at each site is not known. | To be confirmed per site (input needed from the owner) |
| A-20 | Each site has an isolated site network on which cameras, the edge AI unit and site alert devices can be placed. | To be confirmed per site |

## 6. Sizing parameters

These symbols are used in every document. No values are set here; each is provided by the owner named below. Other documents may define local symbols where they use them; those are defined in place and not repeated here.

| Symbol | Meaning | Who provides the value |
|--------|---------|------------------------|
| N_sites | Number of construction sites connected. | Business owner (operations) |
| N_cam | Total number of cameras across all sites. | Business owner, with site survey |
| n_s | Number of cameras at site s. The sum of n_s over all sites is N_cam. | Business owner, with site survey |
| C_edge | Cameras handled by one edge AI unit: the largest count at which all benchmark criteria hold (required F_inf, alert path running, others in doc 02, section 6.1), minus a safety margin (to be decided). | AI and model team, by benchmark on the installed module |
| B | Bitrate of one camera stream forwarded to the center. | IT and operations team, from camera settings |
| U_site | Usable uplink capacity of a site (upstream direction). | IT and operations team, from provider contracts and measurement |
| V | Concurrent viewer streams at peak, from people and external consumers. A grid of n tiles counts as n streams. | Business owner, from user count and usage pattern |
| K | Cap on concurrent burned-in cameras. | Architecture team, after a benchmark on the GPU server |
| F_inf | Inference frames per second per camera. | AI and model team |
| R_video | Retention period for recorded video. | Business owner with legal review |
| R_meta | Retention period for detection metadata. Violation events may be kept longer. | Business owner with legal review |
| S_det | Average stored size of one detection message, after any compression. | Measured on busy scenes in the prototype |
| T_alert | Time from a violation becoming visible to the camera until the site alert device acts. | Target set by the safety team; value measured in the Phase 1 prototype |

First-order relations used in the capacity model:

- Upstream need for site s is about n_s x B, plus metadata and evidence uploads, which must fit in U_site with headroom.
- Edge AI units needed at site s is about n_s / C_edge, rounded up.
- Ingest and recording bandwidth is about N_cam x B.
- Outbound bandwidth from the stream relay is about V x B, independent of the GPU server.
- Recording storage is about N_cam x B x R_video.
- GPU work for burned-in streams is bounded by K encodes, independent of V.
- Alerting adds no central load; T_alert does not depend on V or on central capacity.

## 7. Constraints

- **C-1** GPU cost must not grow with the number of viewers (from the business requirement).
- **C-2** Sites are behind NAT; every connection is opened outbound from the site.
- **C-3** Cameras deliver H.264; the viewing path must not re-encode video for viewers. The only exception is CPU re-encoding of a camera whose stream has B-frames, stated per camera; it never uses the GPU server.
- **C-4** Recorded video must remain free of drawn boxes so it can serve as evidence.
- **C-5** Existing assets (cameras, edge AI units, VMS, GPU server, any installed alert devices) are reused where they meet the requirements; replacement needs a stated reason.
- **C-6** If the edge AI units are the original Jetson Nano, their software stack is end-of-life; new development on them carries a support risk.
- **C-7** Vietnamese personal data protection regulation applies to video of workers. A legal review is required before go-live and before any sharing outside the company.
- **C-8** Some GPU card families limit the number of concurrent encode sessions; the limit for the chosen card must be checked and can bound K.
- **C-9** Site alerts must not depend on the site uplink, the data center or verification (P7). If an edge AI unit is down, its cameras produce no alerts; this safety gap must be stated to site supervisors and mitigated (watchdog restart, heartbeat alarm at the center, spare unit).
- **C-10** The solution assists site safety supervision. It does not replace supervision, physical protection or certified safety interlocks.

## 8. Glossary

| Term | Meaning |
|------|---------|
| Camera | IP camera on a site that produces the video of a work area. |
| Edge AI unit | Jetson-class device on site that pulls camera streams locally, runs detection, raises site alerts, emits detection metadata and violation events, forwards video to the center, and buffers during uplink outages. |
| Site alert device | A siren, strobe light or loudspeaker at the site, driven by the edge AI unit over the site LAN or a relay output. |
| Site uplink | The site's internet connection. Sites are behind NAT, so every connection is opened outbound from the site. |
| Ingest gateway | Central entry point that accepts video pushed from sites and hands it to the recorder and the stream relay. |
| Recorder | The central VMS that records all cameras continuously. |
| Stream relay | Distribution tier that repackages the camera's H.264 for viewers without re-encoding and fans it out. |
| Metadata bus | Carries detection metadata, violation events and health messages from edge to center and to subscribers. |
| Metadata store | Keeps detection metadata, time-indexed per camera, for playback overlay and search. |
| Event service | Owns violation events, evidence snapshots and clips, notifications, and escalation of site alerts to supervisors. |
| Device management service | Central block for enrolment of edge AI units and distribution of configuration, models, rules and alert policy, with staged rollout and rollback. |
| Verification service | Second-stage models on the GPU server that confirm or reject violations flagged by the edge. Event-driven, works on the clip and snapshot uploaded by the edge. |
| Overlay renderer | Service on the GPU server that produces burned-in streams: decode, draw, encode once per camera. |
| Stream access service | Authentication and authorization for streams, short-lived stream tokens, subscriber counting, and the start/stop lifecycle and cap of burned-in streams. |
| Viewer client | The web frontend player with a canvas overlay. |
| External consumer | Another system that takes video and/or metadata. |
| Alert policy | Centrally configured, edge-executed settings that decide which alert action follows each rule and severity, which devices are used, and the cooldown, schedule, timeout and acknowledgement behaviour. It acts when a rule's minimum persistence is reached and does not redefine it. |
| Detection message | One message per inferred frame with the boxes, classes, confidences, track identities and violation flags, keyed by capture time. Defined in doc 04. |
| Violation event | A record that a rule was broken over a time span by tracked objects, with evidence, alert record and verification status. Defined in doc 04. |
| Capture timestamp (ts_capture) | The UTC time, in epoch milliseconds, at which a frame was captured. The key that matches boxes to video. |
| SEI | Supplemental enhancement information: a data unit inside an H.264 stream that does not change the picture. Here it carries the capture timestamp of each frame. |
| Burned-in stream | A video stream with the boxes drawn into the pixels. Produced only for consumers that cannot draw an overlay. |
| Clean video | The camera's own video without drawn boxes. |
| Overlay | Boxes and labels drawn by the viewer client over clean video. |
| Viewer stream | One video stream delivered to one viewer client tile or one external consumer connection. V counts viewer streams. |

## Open points

- Edge AI unit module model (A-1) and the resulting C_edge (A-3).
- Site alert devices installed or planned at each site, and how they are driven (A-19); isolated site network (A-20).
- T_alert target (QR-17) and the acceptable false-alarm rate (QR-19).
- Camera count and distribution (A-2), bitrate and resolution (A-6), B-frame settings (A-5).
- Site uplink capacity per site (A-7) and typical outage durations (A-15).
- Existing VMS capabilities and interfaces, including acceptance of backfilled video (A-9).
- GPU server model and encode session limit (A-10), which bound K.
- Target values for QR-1, QR-2, QR-3, QR-4, QR-7, QR-8, QR-9, QR-12 and the token lifetime in QR-14.
- Maximum cameras per grid screen (FR-4) and notification and escalation channels (FR-13).
- Which external consumers need burned-in streams (A-17), and the actual stakeholder roles marked as examples in section 1.
- Retention periods R_video and R_meta, and the legal review of privacy, retention and sharing (A-18, C-7).

## Related documents

- [00. Solution overview](00-solution-overview.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md)
