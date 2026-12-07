# 06. Integration interfaces

## Purpose

This document describes the interfaces the platform offers to the viewer client and to external consumers: how a consumer gets live and recorded video, how it gets detection metadata and violation events, what each kind of consumer costs the platform, and what an integrator must handle. It also records the decision on the external consumer interface. The operations listed here are a proposed logical design. They are not an existing API; names, transports and payloads are finalised in the API specification.

## 1. Scope

In scope:

- The three consumer profiles and the interface each one uses.
- The stream access flow for clean and burned-in video.
- The logical API surface (operations, inputs, outputs, errors).
- The metadata feed and event delivery for other systems, including the alert record carried on violation events.
- Versioning, limits and quotas, and onboarding of a new external consumer.

Not offered in the first version:

- Triggering, silencing or acknowledging a site alert device from an external consumer. Site alerts are decided and raised by the edge AI unit on site (P7); external consumers only read the alert record on the violation event. Acknowledgement from the application is available to the viewer client only.
- Burned-in playback of recordings (section 2).
- Edge health messages for external consumers (section 7).
- Subscription to the backfill topic: detections delivered after an uplink outage go to the metadata store only and are reachable through "Query stored detections".

Out of scope, covered elsewhere:

- The field-level definition of the detection message and the violation event: [04 Detection metadata and overlay](04-detection-metadata-and-overlay.md).
- How the stream relay packages video and which protocols it serves: the video ingest and distribution specification (not part of this subset).
- How burned-in streams are produced and capped: [05 Burned-in streams and GPU server](05-burned-in-streams-and-gpu-server.md).
- Authentication, token design, credential handling and privacy rules: the security and privacy specification (not part of this subset).

## 2. Consumer profiles

Every consumer, internal or external, falls into one of three profiles. The profile decides which interfaces it uses and what it costs the platform. The viewer client is a profile A consumer.

| Profile | Who | What it takes | Interfaces used | Cost to the platform |
|---------|-----|---------------|-----------------|----------------------|
| A. Can render an overlay | Viewer client; external systems with their own player or video pipeline (for example another monitoring console) | Clean video plus the metadata feed; draws the boxes itself. Reads the capture time of each displayed frame from the SEI in the video ([04](04-detection-metadata-and-overlay.md) section 8.2) | Stream access service (session), stream relay (WebRTC, HLS or RTSP), metadata feed (MQTT 5 over WebSocket or over TLS, Protocol Buffers), recorder playback, metadata store query | CPU and network only: one more copy on the stream relay and one more metadata subscription. No GPU. |
| B. Cannot render an overlay | Systems that can only display or record a plain video stream (for example a third-party video wall or NVR) | Burned-in stream, boxes inside the pixels | Stream access service (session with mode "burned-in"), stream relay (RTSP or HLS) | GPU work once per camera on the overlay renderer, shared by all profile B consumers of that camera, capped at K cameras platform-wide. Relay copies are CPU and network as for profile A. |
| C. Events and evidence only | Safety management, HR, incident reporting or ticketing systems | Violation events, snapshots and clips; no live video | Event delivery (webhook or subscription), event fetch, evidence download | None on the GPU per consumer. Event delivery and evidence downloads are CPU, storage and network work. |

Rules that follow from the principles:

- Profile A is the default for every new consumer (P3). A consumer is placed in profile B only if it shows it cannot draw an overlay.
- A profile B consumer never causes per-viewer GPU work. Ten profile B consumers watching the same camera share one burned-in stream (P4).
- Recorded video served to any profile is clean (P5). There is no burned-in playback of recordings in the first version; a profile B consumer that needs recorded video with boxes is an open point.

## 3. Decision: external consumer interface

| Option | Description | For | Against |
|--------|-------------|-----|---------|
| 1. Clean video plus metadata feed only | External systems must draw their own overlay | No GPU cost per consumer; evidence-grade video; one interface for all | Excludes systems that cannot draw an overlay |
| 2. Burned-in stream only | External systems get boxes in the pixels | Simplest for the integrator | GPU cost per camera for every externally watched camera; boxes cannot be switched off; metadata not usable for the consumer's own logic |
| 3. Clean plus metadata as default, burned-in as fallback | Profile A by default, profile B on request, within the cap K | Keeps GPU cost bounded while still serving simple consumers | Two modes to operate and support |

Recommendation: option 3. Clean video plus the metadata feed is the default for external consumers; the burned-in stream is a fallback granted per consumer, per camera set, within a share of K agreed at onboarding (section 11).

## 4. Stream access flow

Every video session starts at the stream access service. No consumer is given a permanent stream address.

1. The consumer authenticates (user sign-in for people, client credentials for systems).
2. It requests a live session for one camera, naming the mode ("clean" or "burned-in") and the protocol (WebRTC, HLS or RTSP).
3. The stream access service checks that the caller may see the camera, that the mode is allowed for the caller, and that the caller is within its session quota.
4. For clean mode, it returns a short-lived playback address on the stream relay. Detections of the camera are read on the consumer's metadata connection, which is opened with a metadata token ("Request metadata token", section 5); the camera must be in that token.
5. For burned-in mode, it checks whether a burned-in stream for the camera is already running. If yes, it adds the caller as a subscriber. If no, it checks the cap K and the caller's burned-in share; if both allow it, it asks the overlay renderer to start the stream. It then returns a short-lived playback address for the burned-in stream. No metadata address is returned, because the boxes are in the pixels.
6. The consumer keeps the session alive (by refreshing it before expiry) and releases it when done; releasing ends the session and its token. The subscriber count of a burned-in stream comes from the stream relay's session reports ([05](05-burned-in-streams-and-gpu-server.md), section 4.1): when the relay reports that the last viewer session of a burned-in stream has ended, the stream access service tells the overlay renderer to stop it after a grace period (value to be confirmed; see [05](05-burned-in-streams-and-gpu-server.md)).

```mermaid
sequenceDiagram
    participant C as Consumer
    participant SAS as Stream access service
    participant OVR as Overlay renderer
    participant REL as Stream relay
    participant BUS as Metadata bus
    C->>SAS: Authenticate
    SAS-->>C: Access credential
    C->>SAS: Request live session (camera, mode, protocol)
    SAS->>SAS: Check camera rights, mode rights, session quota
    alt mode is clean
        SAS-->>C: Playback address and video token
        C->>REL: Open clean video with token
        REL-->>C: Clean video, same copy as other viewers
        C->>BUS: Subscribe to camera detections on the metadata connection, opened with a metadata token
        BUS-->>C: Detection messages keyed by ts_capture
    else mode is burned-in
        alt burned-in stream already running for camera
            SAS->>SAS: Add subscriber
        else not running and below cap K and within consumer share
            SAS->>OVR: Start burned-in stream for camera
            OVR->>REL: Publish burned-in stream
            SAS->>SAS: Add subscriber
        else cap K or consumer share reached
            SAS-->>C: Error burned_in_cap_reached
        end
        SAS-->>C: Playback address and token for burned-in stream
        C->>REL: Open burned-in video with token
        REL-->>C: Burned-in video
    end
    C->>SAS: Release session
    REL->>SAS: Report session end
    SAS->>SAS: Remove subscriber
    opt last subscriber of a burned-in stream
        SAS->>OVR: Stop after grace period
    end
```

## 5. Logical API surface (PROPOSED)

The operations below are a proposed design to be finalised in the API specification. They describe what the platform must offer, not an API that exists today. The transport of request and response operations (for example HTTPS) is decided in the API specification. Detection metadata is the exception: subscriptions to detections and violation events use MQTT 5 with Protocol Buffers payloads, and stored detections are read through MQTT 5 request and response on the same connection, never over HTTP ([04](04-detection-metadata-and-overlay.md), sections 6 and 11). Every operation requires an authenticated caller and is filtered by that caller's rights.

| Operation | Inputs | Outputs | Notes |
|-----------|--------|---------|-------|
| List cameras | Optional filters: site_id, online status | For each camera the caller may see: site_id, camera_id, display name, online status (live, offline, or live without detections), allowed modes for this caller, available protocols | Cameras the caller may not see are not listed at all. The viewer client takes the camera state from this operation, not from edge health. |
| Request live session | camera_id, mode ("clean" or "burned-in"), protocol | session_id, playback address, video token expiry time; no metadata address: detections are read on the metadata connection opened with a metadata token ("Request metadata token") | See section 4. Counts against the session quota. |
| Refresh session | session_id | New video token and expiry | Rights are checked again; a revoked right ends the session. |
| Request playback session | camera_id, time range (start, end) | session_id, playback address for the clean recording, token expiry, request topic for the matching detection metadata (MQTT 5 request and response), list of gaps in the recording | Recordings are always clean (P5). The time range must lie within R_video. |
| Request metadata token | For a consumer backend: its client credential, the subject (one of its users, or none for the backend itself), the cameras, the topic types (detections, events); for the viewer client: the signed-in user and the cameras | Token, expiry time, addresses of the consumer-facing metadata endpoint, and the values the client needs to connect ([12](12-consumer-interface-specification.md), section 5.2) | HTTP request to the stream access service, outside the metadata path. The token names the user, the cameras, a read-only scope and the expiry; cameras outside the caller's scope are refused. The client credential never reaches a browser. Issuance is audit-logged. Details in [12](12-consumer-interface-specification.md), section 5. |
| Subscribe to detections | camera_id; the connection's metadata token must list the camera | Stream of detection messages as defined in [04](04-detection-metadata-and-overlay.md) | Only cameras in the token. |
| Subscribe to violation events | Filters: site_id list, camera_id list, rule list, minimum severity, verification state (pending, confirmed, rejected, not_required), alert raised or not | Stream of violation events as defined in [04](04-detection-metadata-and-overlay.md), each publication carrying the event's "rev" and, where the alert policy selected an action, the "alert" object; a new publication follows every change (verification result, ts_end, alert acknowledgement) | Delivery by webhook or pull subscription, see section 8. On an MQTT subscription the connection's metadata token must list the camera and the topic type `events`. |
| Fetch event | event_id | The violation event at its highest "rev", including the "alert" object if present, plus short-lived download addresses for snapshot_ref and clip_ref, and the evidence hashes | Evidence download is audit-logged. |
| Acknowledge alert for an event | event_id, optional comment | The violation event with "alert.ack" set (ts and the acknowledging user) and "rev" incremented | Viewer client only, for supervisors with the right on the camera's site. Not available to external consumers. The event service sends the acknowledgement to the site's edge AI unit, which stops the alert action and republishes the event with "alert.ack"; the path is defined in [04, section 4.2](04-detection-metadata-and-overlay.md). The acknowledgement counts as delivered only when the republished event with "alert.ack" arrives within a timeout (to be set); the command expires after a set time, and the edge AI unit ignores it if the alert is no longer active. If the site uplink or the unit is down (known from its last-will message or stale health), or the timeout passes, the operation returns site_unreachable (or a "not delivered" state, final form in the API specification), and the alert stops by its timeout or by the site button. Repeating it on an acknowledged alert returns the existing acknowledgement. Audit-logged. |
| Query stored detections | camera_id, ts_capture range or frame_seq range, optional filters (cls, flags, track_id) | Detection messages for the range, in ts_capture order, paged, in Protocol Buffers | Range must lie within R_meta. Served by the metadata store through MQTT 5 request and response on the caller's metadata connection (request topic, Response Topic and Correlation Data), not over HTTP ([04](04-detection-metadata-and-overlay.md), section 11). Used for playback overlay, search and filling frame_seq gaps. |
| Release session | session_id | Confirmation | Ends the session and its token and releases relay resources. For burned-in mode the subscriber count follows the stream relay's session report ([05](05-burned-in-streams-and-gpu-server.md), section 4.1), not this call. Sessions that are not released expire with their token. |

Common output fields on every response: a request identifier for support, and the interface version that served the request.

## 6. Error cases an integrator must handle

| Error | When it happens | What the consumer should do |
|-------|-----------------|-----------------------------|
| not_authorized | The caller has no right to the camera, the mode, or the operation, or the right was revoked during a session | Do not retry. Show a clear message; request access through the owner of the consumer account. |
| camera_offline | The camera or its edge AI unit is not sending video, or the site uplink is down | Show the camera as offline. Retry the session request with backoff. Playback of earlier recordings may still work. |
| burned_in_cap_reached | Starting a new burned-in stream would exceed K, or the consumer's share of K | Do not retry in a tight loop. Either fall back to clean mode with an own overlay, or retry later with backoff. The message says which limit was reached. |
| token_expired | The video token expired or the session was not refreshed; or the metadata token expired (the metadata endpoint ends the connection at expiry) | Video: refresh the session or request a new one; players must handle the relay closing the connection. Metadata: request a new metadata token ("Request metadata token") and reconnect the metadata connection ([12](12-consumer-interface-specification.md), sections 5.5 and 12). |
| metadata_unavailable | Video is available but detection metadata is not (edge inference stopped, metadata bus problem, or no stored metadata for the range) | Keep playing the video without boxes and show that the overlay is unavailable. Never show stale boxes; apply the staleness timeout from [04](04-detection-metadata-and-overlay.md). |
| quota_exceeded | The caller has reached a limit of section 11: concurrent sessions, metadata connections or subscriptions, or query rate | Release unused sessions, connections or subscriptions; do not retry immediately. |
| site_unreachable (proposed) | An alert acknowledgement could not be delivered to the edge AI unit because the site uplink or the unit is down | Tell the supervisor the site alert is still active and stops by its timeout or by the on-site button; do not retry in a tight loop. The acknowledgement attempt is logged. |
| range_not_available | The requested playback or query range is outside R_video or R_meta, or falls in a recording gap | Narrow the range; use the gap list from the playback session. |

Error responses carry a stable machine-readable code (the names above, final names in the API specification), a human-readable message, and the request identifier.

## 7. Metadata feed for external consumers

External consumers receive the same contracts as the viewer client. There is no separate external format.

- Live detections: one detection message per inferred frame for each subscribed camera, as defined in [04 Detection metadata and overlay](04-detection-metadata-and-overlay.md). Fields are not redefined here.
- Frame capture time: the detection messages carry boxes keyed by `ts_capture`; the capture time of each video frame is not in the feed but in the video, as an SEI message in every access unit. A consumer that draws its own overlay obtains each frame's capture time from that SEI and matches it to `ts_capture`. The SEI layout (in [04](04-detection-metadata-and-overlay.md), section 8.2) is part of the integration interface and is versioned like the message contracts (section 10). The SEI carries only a timestamp.
- Violation events: the violation event contract from [04](04-detection-metadata-and-overlay.md), sent when the event is created and again whenever it changes: ts_end set, verification moving from "pending" to "confirmed" or "rejected", or an alert acknowledged. Rules not sent to verification carry "not_required". Each publication carries "rev", set by the event service, which alone publishes events to consumers, and incremented by one on every publication of the same event_id.
- Site alert record: the event carries the "alert" object whenever the alert policy selected an action; "alert.raised" says whether a device was actually driven (other fields: ts_alert, action, devices, ack, and ts_stop, stop_reason or suppressed_by where they apply). The alert is raised before verification, so a consumer may see an alert on an event that is later "rejected"; it must not treat the alert as a confirmed violation.
- Edge health: not offered to external consumers in the first version. Camera online status is available through "List cameras", which is also where the viewer client gets it.

Consumer-facing transport is MQTT 5 with Protocol Buffers payloads: over WebSocket with TLS from the center (the same path the viewer client uses) for browsers and simple clients, and over TLS for systems that run an MQTT client. Stored detections are read through MQTT 5 request and response on the same connection ("Query stored detections"). External consumers never connect to the topics the edge AI units publish to directly; they connect to a consumer-facing endpoint that applies their rights.

Consumers must tolerate:

- detection messages at F_inf, which may be lower than the video frame rate;
- gaps in the live detection stream during uplink outages; detections buffered on the edge are delivered after recovery to the metadata store only (backfill topic) and become available through "Query stored detections", not on the live feed;
- violation events created during an outage arriving late, after recovery (ordering by ts_start, not by arrival);
- unknown fields in a message of the same schema version (ignore them).

## 8. Event delivery to other systems

Profile C consumers, and profile A consumers that want events, choose one of two delivery modes at onboarding.

| Mode | How it works | Suits |
|------|--------------|-------|
| Push by webhook | The event service sends each matching event to an HTTPS endpoint registered by the consumer | Systems that can expose an HTTPS endpoint reachable from the data center |
| Pull by subscription | The consumer holds a subscription (MQTT 5 over TLS or over WebSocket, Protocol Buffers payloads) or polls an event list since a cursor | Systems behind NAT or firewalls that cannot accept inbound calls |

Delivery rules:

- At-least-once delivery. An event, or an update of an event, may arrive more than once. Consumers must not assume exactly-once.
- Idempotency by event_id and rev. The consumer stores the latest state per event_id and keeps the publication with the highest "rev". A message with the same or a lower "rev" than the stored one is a duplicate or a late older state and is ignored.
- Webhook retries. A delivery counts as successful only when the consumer answers with a success status within a timeout. Otherwise the event service retries with increasing intervals up to a maximum retry window. Timeout, intervals and window are to be confirmed. After the window, the event stays available for pull and for "Fetch event", and the failure is visible to operations.
- Webhook authenticity. Each webhook request is signed so the consumer can verify it came from the platform (method in the security specification).
- Ordering. Delivery order is not guaranteed across events or within one event. Within one event, "rev" decides which state is current.
- Pull cursor. Pull consumers resume from their last cursor after a disconnect; events are kept for pull at least as long as violation events are retained.
- Evidence is referenced, not embedded. Events carry snapshot_ref and clip_ref; the consumer fetches the files through "Fetch event" with short-lived download addresses.
- Webhooks and polling are outside the metadata bus path and stay as described here: a webhook is an HTTPS request from the event service, and polling an event list is a request and response operation (section 5). Their payload encoding is decided in the API specification.

## 9. Integration guide for a profile A consumer

Steps for a system that draws its own overlay on clean video:

1. Obtain client credentials and the list of allowed cameras through onboarding (section 12).
2. Call "List cameras" and pick the camera.
3. Call "Request live session" with mode "clean" and a protocol the consumer's player supports. WebRTC gives the lowest latency; HLS and RTSP are available where WebRTC is not practical.
4. Open the playback address with the player. Open the metadata connection with a metadata token that lists the camera ("Request metadata token", section 5; [12](12-consumer-interface-specification.md), section 5) and subscribe to the camera's detections.
5. Buffer incoming detection messages per camera, ordered by ts_capture. Keep a short window; the window size is to be measured in the prototype.
6. For each displayed frame, read its capture time from the SEI message in the video (layout in [04](04-detection-metadata-and-overlay.md) section 8.2) and draw the boxes from the message whose ts_capture matches it under the matching rule defined in [04](04-detection-metadata-and-overlay.md). How the SEI is read depends on the protocol and the player, and is to be verified in the prototype; where it cannot be read, use the fallbacks in doc 04. Follow [04 Detection metadata and overlay](04-detection-metadata-and-overlay.md), which owns the sync rules.
7. Scale bbox values (normalized 0..1, origin top-left; wire encoding in [04](04-detection-metadata-and-overlay.md) section 6) to the displayed video size, taking letterboxing into account.
8. Interpolate between messages, extrapolate when the next message is late, and hide the boxes after the staleness timeout, as defined in [04](04-detection-metadata-and-overlay.md) section 8.1.
9. Refresh the session before the video token expires; on token_expired for video, refresh the session or request a new one and reopen the video. Before the metadata token expires, request a new metadata token and reconnect the metadata connection; when the metadata endpoint ends the connection at expiry, do the same ([12](12-consumer-interface-specification.md), section 5.5).
10. Release the session when the view closes.

For recorded video, replace step 3 with "Request playback session" and step 5 with "Query stored detections" for the same range; the queries run on the metadata connection of step 4, opened with a metadata token that lists the camera. Then apply steps 6 to 8 against the recording's timeline.

## 10. Versioning and compatibility

- Message contracts carry a schema version (field "v") and are encoded with Protocol Buffers ([04](04-detection-metadata-and-overlay.md) section 6). Within one version, the platform may add optional fields, each with a new field number; field numbers are never reused, and consumers must ignore unknown fields. Removing or renaming a field, or changing its meaning or unit, requires a new version.
- When a new message version is introduced, the old version keeps being published in parallel for a deprecation period agreed with consumers (length to be confirmed), on a separate topic or with a version selection at subscription time (mechanism in the API specification).
- Request and response operations are versioned as a whole (for example a version in the path or a header, decided in the API specification). Additive changes do not change the version.
- Error codes are stable within a version. New codes may be added; consumers must treat an unknown code as a generic failure.
- Protocol support (WebRTC, HLS, RTSP) is part of the contract: dropping a protocol is a breaking change announced in advance.
- Each external consumer has a named technical contact who receives deprecation notices.

## 11. Per-consumer limits and quotas

Limits protect the shared relay, the GPU server and the event service from any single consumer. Values are set per consumer at onboarding; defaults are to be confirmed after load testing.

| Limit | Applies to | Purpose |
|-------|-----------|---------|
| Concurrent live sessions | Each user and each external consumer | Bounds relay egress per consumer. |
| Concurrent playback sessions | Each user and each external consumer | Bounds recorder read load. |
| Burned-in share | Each consumer allowed burned-in mode: a number of cameras no greater than K; the sum of all reserved shares is at most K | Prevents one consumer from taking the whole cap. Unreserved capacity under K may be used first come, first served (policy to be confirmed). |
| Allowed modes | Each consumer: clean only, or clean and burned-in | Keeps profile A consumers off the GPU. |
| Metadata subscriptions | Each user and each external consumer: number of cameras subscribed at once | Bounds metadata fan-out. |
| Metadata connections | Each user and each external consumer | Bounds connections on the consumer-facing metadata endpoint ([12](12-consumer-interface-specification.md), section 14). |
| Query rate | Stored detection queries and event fetches per time unit | Protects the metadata store and evidence storage. |
| Webhook concurrency | Parallel deliveries in flight to one endpoint | Protects the consumer and the event service from each other. |

When a limit is reached the platform returns quota_exceeded or burned_in_cap_reached; it never queues video sessions silently.

## 12. Onboarding a new external consumer

1. Request: the business owner names the consumer system, its purpose, its technical contact, and the sites and cameras it needs. Purpose is recorded because it limits what the consumer may receive.
2. Profile: decide profile A, B or C. Profile B requires a stated reason why the consumer cannot draw an overlay, and a burned-in share.
3. Privacy check: if the consumer belongs to a party outside the company, apply the privacy masking decision before any video is granted.
4. Credentials: issue client credentials scoped to the consumer. Credentials are delivered through the agreed secrets channel, never by email or chat in clear.
5. Scope: configure allowed cameras (by site or by camera), allowed modes, allowed protocols, event filters, the browser origins allowed on the metadata endpoint, and the limits from section 11.
6. Delivery: for events, register the webhook endpoint (and verify it) or set up the pull subscription.
7. Test: the consumer runs against a test camera or a test site first. Acceptance covers token refresh, every error case in section 6, duplicate and out-of-order event handling by "rev", and events whose alert was raised but whose verification is later "rejected".
8. Go live and review: the consumer is added to the audit log reports. Its scope is reviewed periodically (interval to be confirmed) and credentials are rotated periodically.

Offboarding is the reverse: revoke credentials, end open sessions, remove the webhook, and keep the audit records.

## Open points

- API specification: transport, naming, payloads and version mechanism of every operation in section 5.
- Token lifetime and session refresh interval (shared with the security specification).
- Grace period before a burned-in stream with no subscribers stops (shared with [05](05-burned-in-streams-and-gpu-server.md)).
- Default values for every limit in section 11, and the policy for unreserved capacity under K.
- Webhook timeout, retry intervals and maximum retry window.
- Deprecation period for old message and interface versions.
- Whether profile B consumers need burned-in playback of recordings; not offered in the first version.
- Reading the SEI capture time in the consumer's player, per protocol: to be verified in the prototype ([04](04-detection-metadata-and-overlay.md)).
- SEI layout published to consumers: final layout, UUID and version rules, and how changes are announced.
- Payload encoding of webhooks, event polling and "Fetch event", which are outside the metadata bus path.
- Whether edge health should be exposed to any external consumer.

## Related documents

- [00. Solution overview](00-solution-overview.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md)
- [05. Burned-in streams and GPU server](05-burned-in-streams-and-gpu-server.md)
- [12. Consumer interface specification](12-consumer-interface-specification.md)
