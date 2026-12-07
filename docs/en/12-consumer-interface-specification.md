# 12. Consumer interface specification

## Purpose

This document specifies the consumer side of the metadata path: how a consumer system connects to the metadata bus, authenticates, subscribes to detection messages and violation events, decodes them, detects missing detection messages and reads them back from the metadata store. It is written so that client libraries (SDKs) can be built from it in TypeScript, for browsers and for Node.js, and in Go. The first consumer it serves is the external web system "công trường số", which has a React frontend and a Node.js TypeScript backend; both receive the feed.

The field-level contracts stay in [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md), which is authoritative. This document maps them to Protocol Buffers files in [`proto/sitesafety/v1/`](../../proto/sitesafety/v1/) and adds what doc 04 leaves to the interface specification: the MQTT 5 connection, the token model on the consumer-facing endpoint, the request and response messages for stored detections, and the rules an SDK must follow. Where this document decides something the other documents do not, the text says **PROPOSED** and the item is listed under open points. Values that no document sets are written as "to be set".

## 1. Scope

### 1.1 What a consumer can do

A consumer of this interface is a profile A consumer (it draws its own overlay) or a profile C consumer that takes violation events over a subscription ([06](06-integration-interfaces.md), sections 2 and 8). The viewer client is a profile A consumer. Through this interface a consumer can:

- subscribe to the live detection messages of the cameras in its scope ([04](04-detection-metadata-and-overlay.md), sections 2 and 3);
- subscribe to the violation events of the cameras in its scope, as published by the event service ([04](04-detection-metadata-and-overlay.md), sections 2 and 4);
- read stored detection messages of a camera in its scope for a range, for playback overlay, search and filling `frame_seq` gaps, through MQTT 5 request and response on the same connection ([04](04-detection-metadata-and-overlay.md), section 11; [06](06-integration-interfaces.md), section 5).

### 1.2 What a consumer cannot do

- Publish anything except requests for stored detections on the request topic (section 6). Detections and events are published only by edge AI units, central inference and the event service ([04](04-detection-metadata-and-overlay.md), section 2).
- Read edge health, edge log records, commands, edge-raised events or backfill ([06](06-integration-interfaces.md), sections 1 and 7).
- Trigger, silence or acknowledge a site alert. Acknowledgement from the application is available to the viewer client only, through the HTTP operation "Acknowledge alert for an event" ([06](06-integration-interfaces.md), sections 1 and 5).
- Connect to the edge-facing endpoint of the metadata bus ([06](06-integration-interfaces.md), section 7).
- Receive video. Video sessions go through the stream access service and the stream relay ([06](06-integration-interfaces.md), section 4) and are outside this document.

### 1.3 Topics visible to consumers

| Topic | Consumer-visible | Reason |
|-------|------------------|--------|
| `site/{site_id}/cam/{camera_id}/detections` | Yes, subscribe | Live detections ([04](04-detection-metadata-and-overlay.md), section 2) |
| `site/{site_id}/cam/{camera_id}/events` | Yes, subscribe | Violation events from the event service ([04](04-detection-metadata-and-overlay.md), section 2) |
| `site/{site_id}/cam/{camera_id}/detections/query` | Yes, publish requests only (**PROPOSED** name) | Stored-detection request (section 10.2) |
| `client/{client_id}/detections/response` | Yes, subscribe, own client id only (**PROPOSED** name) | Stored-detection response (section 10.2) |
| `site/{site_id}/cam/{camera_id}/detections/backfill` | No | Metadata store only ([04](04-detection-metadata-and-overlay.md), section 2; [06](06-integration-interfaces.md), section 1) |
| `site/{site_id}/cam/{camera_id}/events/edge` | No | Event service only ([04](04-detection-metadata-and-overlay.md), section 2) |
| `site/{site_id}/edge/{edge_id}/health` | No | Central services only ([06](06-integration-interfaces.md), section 7) |
| `site/{site_id}/edge/{edge_id}/log` | No | Event service only ([04](04-detection-metadata-and-overlay.md), section 2) |
| `site/{site_id}/edge/{edge_id}/commands` | No | Event service publishes, the edge AI unit subscribes |

The health, command and edge log messages have `.proto` files in the same package so that the whole metadata bus has one schema set ([04](04-detection-metadata-and-overlay.md), section 6 rule 8). A consumer SDK does not need to expose them.

### 1.4 Out of scope

These interfaces stay on HTTP and are described in [06](06-integration-interfaces.md), section 5; this document refers to them only:

- stream access session request, refresh and release, and token issue (section 5.2 describes the token request at the logical level);
- List cameras, playback session, Fetch event and evidence download, Acknowledge alert for an event;
- event polling and webhooks ([06](06-integration-interfaces.md), section 8).

## 2. Parties

| Party | Role name (doc 01) | Connects to | Credential |
|-------|--------------------|-------------|------------|
| Consumer backend (for "công trường số": the Node.js backend) | External consumer | Consumer-facing endpoint, MQTT 5 over TLS (or over WebSocket with TLS) | Short-lived token obtained with its own server-side client credential (section 5.1) |
| Consumer browser (for "công trường số": the React frontend) | External consumer | Consumer-facing endpoint, MQTT 5 over WebSocket with TLS | Short-lived token for one user, obtained by the consumer backend and handed to the browser (section 5.1) |
| Viewer client | Viewer client | Consumer-facing endpoint, MQTT 5 over WebSocket with TLS | Short-lived token from the stream access service ([04](04-detection-metadata-and-overlay.md), section 7.3) |
| Metadata bus | Metadata bus | Consumer-facing endpoint and edge-facing endpoint | Server certificate |
| Metadata store | Metadata store | Bus, internal | Internal service identity |
| Stream access service | Stream access service | Issues tokens over HTTP | Token signing key in the secrets store |
| Event service | Event service | Publishes on `events` | Internal service identity |

## 3. Endpoints

The metadata bus has an edge-facing endpoint in the data center ingest zone and a consumer-facing endpoint in the consumer-facing edge zone. Consumers use only the consumer-facing endpoint ([06](06-integration-interfaces.md), section 7). Whether that endpoint is the broker itself or a thin fan-out service in front of it is open ([04](04-detection-metadata-and-overlay.md), section 7.3); its behaviour towards the client is the same either way.

| Endpoint | Transport | Used by | Host name | Port | Path |
|----------|-----------|---------|-----------|------|------|
| Consumer-facing, TCP | MQTT 5 over TCP with TLS | Consumer backends (Node.js, Go) | to be set | to be set | not applicable |
| Consumer-facing, WebSocket | MQTT 5 over WebSocket with TLS | Browsers; also allowed for backends that cannot open raw TCP | to be set | to be set | to be set |
| Edge-facing | MQTT 5 over TCP with TLS, mutual authentication | Edge AI units and central inference only | not published to consumers | not published to consumers | not applicable |

Rules:

- HTTP appears only in the WebSocket opening handshake ([04](04-detection-metadata-and-overlay.md), section 6). The WebSocket sub-protocol is `mqtt` and MQTT packets travel in binary frames, as the MQTT 5 standard requires for WebSocket transport.
- No unencrypted listener is offered to consumers.
- The endpoint addresses are delivered to the consumer at onboarding and with each token (section 5.2, **PROPOSED**); an SDK takes them as configuration and never hard-codes them.

```mermaid
flowchart LR
    subgraph CONS["Consumer system"]
        BE["Consumer backend"]
        BR["Consumer browser"]
    end
    SAS["Stream access service"]
    subgraph EDGEZONE["Consumer-facing edge"]
        TCP["Metadata bus, consumer endpoint, MQTT 5 over TLS"]
        WSS["Metadata bus, consumer endpoint, MQTT 5 over WebSocket with TLS"]
    end
    subgraph CORE["Data center core"]
        BUS["Metadata bus"]
        MST["Metadata store"]
        EVT["Event service"]
    end
    INGEST["Metadata bus, edge-facing endpoint"]
    BE -->|"HTTPS, client credential"| SAS
    SAS -->|"token"| BE
    BE -->|"token for one user"| BR
    BE -->|"token"| TCP
    BR -->|"token"| WSS
    TCP --> BUS
    WSS --> BUS
    INGEST --> BUS
    BUS --> MST
    EVT --> BUS
```

## 4. Connection

### 4.1 TLS

- TLS is required on both consumer-facing endpoints. The client verifies the server certificate chain and host name.
- The TLS version floor and cipher suites are left to the security specification. **PROPOSED:** TLS 1.2 as the floor and TLS 1.3 preferred, final value in the security specification.
- A client certificate is not required on the consumer-facing endpoint in version 1; the token is the credential (section 5). Mutual TLS for consumer backends is an open point.

### 4.2 MQTT 5 CONNECT

| CONNECT field or property | Rule | Status |
|---------------------------|------|--------|
| Protocol version | 5 | - |
| Client Identifier | `{cid_prefix}-{instance}`. `cid_prefix` is a claim of the token (section 5.3), assigned by the stream access service; it is unique to the pair (consumer account `azp`, subject `sub`), is the same in every token issued for that pair, and contains only lowercase letters, digits and `_` (never `-`), so the first `-` in a Client Identifier always ends the prefix. `instance` is chosen by the client from lowercase letters, digits, `-` and `_`, and distinguishes its connections (for example one per browser tab or per backend process). The bus compares the part of the Client Identifier before the first `-` with the token's `cid_prefix` for exact equality and refuses any other value (CONNACK 0x85). Maximum length to be set. | **PROPOSED** |
| User Name | The token's subject (`sub`, section 5.3). The bus refuses the connection if it differs from the token (CONNACK 0x86). | **PROPOSED** |
| Password | The token, as issued by the stream access service. | **PROPOSED**: token in the Password field, not MQTT 5 enhanced authentication (section 4.3) |
| Authentication Method, Authentication Data | Not used in version 1. | **PROPOSED** |
| Clean Start | Browser: 1. Backend: 0 when it uses a persistent session, otherwise 1. | **PROPOSED** |
| Session Expiry Interval | Browser: 0 (session ends with the connection). Backend: to be set, not above the platform maximum (to be set). | **PROPOSED** |
| Keep Alive | To be set. The client uses the Server Keep Alive from CONNACK when present. | to be set |
| Receive Maximum | To be set. Bounds QoS 1 messages in flight towards the client (events and stored-detection responses). | to be set |
| Maximum Packet Size | Not lower than the platform maximum message size (to be set). The bus discards a message larger than the client's Maximum Packet Size without telling the client, so a lower value causes silent loss. | **PROPOSED** |
| Topic Alias Maximum | Any value; topic aliases from the bus are allowed and the SDK must resolve them. | **PROPOSED** |
| Request Problem Information | 1, so reason strings and user properties arrive with errors (section 12). | **PROPOSED** |
| Will message | None. Consumers publish no last-will message; a CONNECT with the Will Flag set is refused (section 5.4 rule 5). | **PROPOSED** |

### 4.3 Why the token travels in the Password field (PROPOSED)

| Option | For | Against |
|--------|-----|---------|
| Token in Password (chosen) | Supported by every MQTT 5 client library in browsers, Node.js and Go and by common brokers; simple to implement. | Changing the token needs a new connection; there is no in-band re-authentication. |
| MQTT 5 enhanced authentication (AUTH packet) carrying the token | Allows re-authentication on a live connection, so a token could be renewed or extended to more cameras without reconnecting. | Uneven support in browser client libraries and brokers; more states to test. |

The chosen model already ends the session at expiry and has the client reconnect with a new token (section 5.5), so in-band re-authentication is not needed for version 1. Re-authentication is listed as an open point.

### 4.4 After CONNACK (PROPOSED)

- On CONNACK reason code 0x00 the client subscribes to the topics it needs (section 6), even when Session Present is 1. A repeated SUBSCRIBE for the same filter replaces the existing subscription, so this is safe, and it covers subscriptions the bus removed because they are no longer in the token's scope (section 5.4).
- On any other CONNACK reason code the client follows section 12.

## 5. Authentication and authorization

### 5.1 Credentials per client kind

| Client | How it gets a token | Credential it holds |
|--------|---------------------|---------------------|
| Consumer backend | Calls the stream access service over HTTPS with its own client credential (secret or client certificate, issued at onboarding, [06](06-integration-interfaces.md), section 12) and receives a token whose subject is the consumer system. | Client credential, server side only, rotated periodically. |
| Consumer browser | The consumer backend requests a token for one of its users and for the cameras that user needs, with its own client credential, and passes only the token to the browser. The client credential is never sent to the browser. | The token only. |
| Viewer client | Gets the token from the stream access service after the user signs in through the company identity provider ([04](04-detection-metadata-and-overlay.md), section 7.3). | The token only. |

**Token handling in a browser (PROPOSED).** The token travels only in the CONNECT Password field. It is never placed in the WebSocket URL, its query string, a WebSocket sub-protocol value, a cookie or an HTTP header of the opening handshake. The browser keeps it in memory only: not in `localStorage`, `sessionStorage`, IndexedDB or a cookie. The consumer backend hands it to the browser only over HTTPS, to an authenticated user session, in a response marked `Cache-Control: no-store`, and never in a URL. The consumer-facing WebSocket endpoint logs no CONNECT payload. It keeps the `Origin` header of the opening handshake and checks it at CONNECT, when the token names the consumer account: if the handshake carried an `Origin` that is not in the list registered for the token's `azp` at onboarding, the connection is refused with CONNACK 0x87 and `error` = `not_authorized`. A handshake without an `Origin` header (a backend, not a browser) is accepted. The check limits misuse from other web pages; it does not replace the token.

The use of a token by the consumer backend on the metadata endpoint, rather than its client credential directly follows the security design, where the external consumer reaches the metadata feed endpoint with a metadata token and the access API with its client credential.

### 5.2 Token request (logical, over HTTP)

The token request is the HTTP operation "Request metadata token" of the stream access service ([06](06-integration-interfaces.md), section 5) and is specified with the other request and response operations in the API specification. The inputs, outputs and errors below are **PROPOSED** at the logical level:

| Direction | Item | Notes |
|-----------|------|-------|
| Input | Caller credential | The consumer's client credential (backend) or the signed-in user session (viewer client). |
| Input | Subject | For a browser token: the user id in the consumer system. For a backend token: none (the subject is the consumer system). |
| Input | Cameras | List of `camera_id` (with `site_id`) the token is to cover. Must lie within the consumer's onboarded scope ([06](06-integration-interfaces.md), section 12). |
| Input | Topic types | `detections`, `events`, or both. |
| Input | Requested lifetime | Optional, not above the platform maximum (to be set). |
| Output | Token | Signed, opaque to the client (section 5.3). |
| Output | Expiry and lifetime | Absolute expiry time, UTC epoch milliseconds, and the token lifetime in seconds counted from issue (**PROPOSED**). The client schedules renewal from the lifetime (section 5.5). |
| Output | Subject | The value of `sub`, to be sent as the CONNECT User Name (section 4.2). |
| Output | `cid_prefix` | Prefix the client must use in its Client Identifier (section 4.2). |
| Output | Endpoint addresses | Consumer-facing TCP and WebSocket endpoints (section 3). |
| Errors | not_authorized, quota_exceeded | As in [06](06-integration-interfaces.md), section 6. A camera outside the consumer's scope is refused, not silently dropped (**PROPOSED**). |

The platform checks the cameras against the consumer's scope. It cannot check the consumer's own users: the consumer backend is responsible for asking only for cameras its user may see. Whether users of an external consumer must be company identity provider users is an open point.

### 5.3 Token claims

Tokens are signed so the bus validates them without a call per connection. **PROPOSED:** a signed JSON Web Token (JWS compact form); the signature algorithm and key handling are set in the security specification. Whatever the algorithm, these rules hold (**PROPOSED**): the signature is asymmetric, the stream access service alone holds the private key and the consumer-facing endpoint holds only public keys; the endpoint accepts only the algorithm and key ids in its own configuration and never selects them from the token header; a token without `iss`, `aud`, `sub`, `azp`, `cams`, `topics`, `scope`, `cid_prefix`, `exp` or `jti` is refused; the `aud` of a metadata token differs from the audience of video stream tokens, the metadata endpoint refuses any other `aud`, and the stream relay and recorder refuse a metadata token; the same clock tolerance (to be set) applies to `iat` and `exp`. The claim names below are **PROPOSED**; the content (user, cameras, read-only scope, expiry) is decided.

| Claim | Meaning | Checked by the bus |
|-------|---------|--------------------|
| `iss` | Issuer: the stream access service | Must match the configured issuer |
| `aud` | Audience: the consumer-facing metadata endpoint | Must match the endpoint |
| `sub` | Subject: the user id (browser and viewer client tokens) or the consumer system id (backend tokens) | Must equal the CONNECT User Name. Per-user limits, the deny list and audit records are keyed on the pair (`azp`, `sub`), never on `sub` alone |
| `azp` | The consumer account the token was issued to (for example "công trường số"); for the viewer client, the platform's own application | Counted for per-consumer limits |
| `cams` | List of cameras covered, each as `site_id` and `camera_id` | Every subscription and request topic must name a camera in this list |
| `topics` | Topic types allowed: `detections`, `events` | Subscriptions are limited to these types |
| `scope` | `read`: subscribe, and publish stored-detection requests only | No other publish is allowed |
| `cid_prefix` | Prefix of the allowed Client Identifier; unique and stable per (`azp`, `sub`), without `-` (section 4.2) | The part of the Client Identifier before the first `-` must equal it |
| `iat` | Issued at, seconds since the epoch | Not in the future beyond a clock tolerance (to be set) |
| `exp` | Expiry, seconds since the epoch | Connection refused after it (plus the clock tolerance); session ended at it |
| `jti` | Token id | Written to the audit log; used for revocation |

The token carries no personal data beyond the user id and no camera rights the consumer does not already have. Token lifetime is to be set ([06](06-integration-interfaces.md), open points).

### 5.4 What the bus enforces

1. On CONNECT: valid signature, `iss`, `aud`, all required claims present (section 5.3), not expired, User Name equal to `sub`, the part of the Client Identifier before the first `-` equal to `cid_prefix`, and the per-user and per-consumer connection limits (section 14). A failure is refused with the CONNACK reason code in section 12.1.
2. The bus records (`azp`, `sub`) as the owner of every session. A CONNECT whose Client Identifier names an existing connection or stored session owned by a different (`azp`, `sub`) is refused with CONNACK 0x85; it never takes over the connection and never resumes the session (**PROPOSED**).
3. On SUBSCRIBE: each topic filter must be one of the forms in section 6.2, of a topic type in `topics`, for cameras in `cams`. Filters outside the scope are refused per filter with SUBACK 0x87; the others are granted. Wildcards are expanded against the token's cameras and never reach beyond them. The backfill topic is never granted ([04](04-detection-metadata-and-overlay.md), section 7.3). The per-user subscription limit applies to the expanded camera count (section 14).
4. On PUBLISH: allowed only on `site/{site_id}/cam/{camera_id}/detections/query` for a camera in `cams`, when `topics` contains `detections`, with QoS 1, RETAIN 0, a payload not above the maximum request size (to be set), a Response Topic equal to `client/{own client_id}/detections/response`, Correlation Data present, and a Message Expiry Interval present and not above the platform maximum (to be set) (**PROPOSED**). A Message Expiry Interval of 0 counts as absent (**PROPOSED**). Anything else is refused (PUBACK 0x87 for QoS 1; QoS 0 dropped; QoS 2 refused with PUBREC 0x87) and never forwarded.
5. A CONNECT with the Will Flag set is refused with CONNACK 0x87 (**PROPOSED**).
6. On the response topic: only a client whose token's `cid_prefix` equals the part of `client_id` before the first `-`, and whose own Client Identifier equals `client_id`, may subscribe to it; no consumer may publish to `client/...` topics (**PROPOSED**).
7. At `exp`: the bus ends the connection with DISCONNECT 0xA0 (Maximum connect time) and the user property `error` = `token_expired` (**PROPOSED**, section 12.2).
8. With a persistent session (backend), on reconnect the bus first checks the session owner (rule 2), then removes stored subscriptions that the new token does not cover and discards queued messages whose topic the new token does not cover, before it delivers anything. While a session has no live connection, the bus queues for it only until the `exp` of the last token used on it plus a grace period (to be set); after that the session is discarded and the next CONNECT gets Session Present 0 (**PROPOSED**).
9. Queues towards each client are bounded; a slow client loses its own older detection messages and no other client is affected ([04](04-detection-metadata-and-overlay.md), section 7.3). The bus never drops a QoS 1 message silently. When QoS 1 messages for a client exceed the queue bound, the bus ends the connection with DISCONNECT 0x97 and `error` = `quota_exceeded` and discards the session; the client reconnects with Clean Start 1 and catches up on events as after any reconnect (section 12.4) (**PROPOSED**).

### 5.5 Expiry and reconnect

The bus ends the session at expiry; the client requests a new token and reconnects. To avoid a gap at expiry, the client renews before expiry (**PROPOSED**: at a point of the lifetime to be set) and reconnects with the same Client Identifier; the new connection takes over the old one. The client measures that point on its own monotonic clock from the moment it received the token, as the configured fraction of the lifetime of section 5.2; it does not compare its wall clock with the absolute expiry. When the lifetime is absent the client derives it from the expiry and its local time, schedules no renewal if the result is not positive, still uses the token, and relies on DISCONNECT 0xA0 (**PROPOSED**). Detection messages missed during the switch are a `frame_seq` gap (section 10). A browser with Clean Start 1 also misses events published during the switch, and a new subscription does not receive events that are already open, because events are not retained. The browser SDK therefore does not call the platform over HTTP; after every (re)subscription it asks the application for the events since its last known state, and the application obtains them from its own backend, which calls the event list operation with the client credential ([06](06-integration-interfaces.md), section 8) (**PROPOSED**). Doc 06 section 5 has no row for that event list operation (open point). A backend with a persistent session receives the QoS 1 events queued for it, within the limits of section 5.4 rule 8.

```mermaid
sequenceDiagram
    participant BR as Consumer browser
    participant BE as Consumer backend
    participant SAS as Stream access service
    participant BUS as Metadata bus, consumer endpoint
    participant AUD as Audit log
    BR->>BE: Open page with cameras
    BE->>SAS: Request token (client credential, user id, cameras, topic types)
    SAS->>SAS: Check cameras against consumer scope and limits
    SAS->>AUD: Token issued (consumer, user, cameras, token id, expiry)
    SAS-->>BE: Token, subject, expiry, cid_prefix, endpoints
    BE-->>BR: Token, subject, expiry, cid_prefix, endpoints
    BR->>BUS: WebSocket with TLS, CONNECT (client id, user name, token)
    BUS->>BUS: Check signature, expiry, client id, connection limits
    BUS-->>BR: CONNACK 0x00
    BR->>BUS: SUBSCRIBE detections and events of the cameras
    BUS-->>BR: SUBACK granted QoS per filter
    BUS-->>BR: Detection messages QoS 0 and events QoS 1
    Note over BR: Before expiry, renew
    BR->>BE: Request new token
    BE->>SAS: Request token (same inputs)
    SAS->>AUD: Token issued
    SAS-->>BE: New token
    BE-->>BR: New token
    BR->>BUS: New connection, CONNECT with the same client id and the new token
    BUS-->>BR: CONNACK 0x00, old connection taken over
    BR->>BUS: SUBSCRIBE again
    alt token not renewed in time
        BUS-->>BR: DISCONNECT 0xA0 with error token_expired
        BR->>BE: Request new token
        BE-->>BR: New token or not_authorized
    end
```

### 5.6 Revocation

- Tokens are not revoked one by one in normal operation; early revocation relies on a short lifetime and the rights check at the next token request. Removing a grant or a camera from a consumer's scope takes effect when the current tokens expire.
- When a consumer is offboarded or its credential is suspected leaked, its client credential is revoked ([06](06-integration-interfaces.md), section 12). **PROPOSED:** the bus also keeps a deny list of token ids, of (consumer account, subject) pairs and of consumer accounts for immediate effect, and ends matching connections with DISCONNECT 0x98 (Administrative action) and `error` = `not_authorized`.

### 5.7 Limits

Per-user limits on connections and subscriptions apply, with values to be set, in addition to the per-consumer limits of [06](06-integration-interfaces.md), section 11. Per-user limits are counted per (consumer account, subject). Because an external consumer chooses its own subject values, the per-consumer connection, subscription and query limits (section 14) are the binding limits for an external consumer and are enforced independently of the per-user limits. All limits are listed in section 14.

### 5.8 Audit

- Token issuance is written to the audit log: consumer account, subject, cameras, topic types, token id, expiry, time.
- Refused connections, subscriptions and publications, and refused token requests, are written as "Failed authorization" with identity, requested resource and reason.
- A takeover of a connection from a different source address than the connection it replaces is written to the audit log with both addresses, the Client Identifier and the token ids (**PROPOSED**).
- Whether every metadata subscription is audited like a live view session, and whether stored-detection requests are audited like a playback session (identity, camera, requested range, time), is an open point.

## 6. Topics

### 6.1 Topic table for consumers

Identifiers `site_id`, `camera_id` and `client_id` use lowercase letters, digits, `-` and `_` ([04](04-detection-metadata-and-overlay.md), section 2).

| Topic | Direction for the consumer | QoS | Retained | Payload message | Who may use it |
|-------|----------------------------|-----|----------|-----------------|----------------|
| `site/{site_id}/cam/{camera_id}/detections` | Subscribe | 0 ([04](04-detection-metadata-and-overlay.md), section 7.2) | No ([04](04-detection-metadata-and-overlay.md), section 7.2: only health and the camera `timemap` topic are retained) | `sitesafety.v1.Detection` | Token with the camera in `cams` and `detections` in `topics` |
| `site/{site_id}/cam/{camera_id}/events` | Subscribe | 1 ([04](04-detection-metadata-and-overlay.md), section 7.2) | No | `sitesafety.v1.ViolationEvent` | Token with the camera in `cams` and `events` in `topics` |
| `site/{site_id}/cam/{camera_id}/detections/query` (**PROPOSED**) | Publish | 1 (**PROPOSED**) | No | `sitesafety.v1.StoredDetectionsRequest` | Token with the camera in `cams` and `detections` in `topics` |
| `client/{client_id}/detections/response` (**PROPOSED**) | Subscribe | 1 (**PROPOSED**) | No | `sitesafety.v1.StoredDetectionsResponse` | The client whose Client Identifier is `client_id` |

The client subscribes to detections with maximum QoS 0 and to events and responses with maximum QoS 1. The bus delivers detections at QoS 0 whatever QoS is requested ([04](04-detection-metadata-and-overlay.md), section 7.2). The granted QoS in SUBACK never exceeds these maximums: 0x00 for a detections filter requested at QoS 1 or 2, 0x01 for an events filter or the response topic requested at QoS 2 (**PROPOSED**). The topic decides the payload message type; the client does not need any property to decode it (section 7.2).

### 6.2 Allowed topic filters (PROPOSED)

| Filter form | Allowed | Result |
|-------------|---------|--------|
| Exact topic from section 6.1 | Yes | That camera and topic type. This is the default form for SDKs. |
| `site/{site_id}/cam/+/detections`, `site/{site_id}/cam/+/events` | Yes | Expanded to the cameras of that site in the token. |
| `site/+/cam/+/detections`, `site/+/cam/+/events` | Yes | Expanded to every camera in the token. |
| Any filter containing `#` | No | SUBACK 0x87 |
| `+` in any level other than `site_id` or `camera_id` | No | SUBACK 0x87 |
| Any other filter under `site/` whose last level is not `detections` or `events`, or with more than five levels | No | SUBACK 0x87; this keeps `detections/backfill`, `events/edge` and `detections/query` out of reach |
| Shared subscriptions (`$share/...`) | No, in version 1 | SUBACK 0x9E |
| `client/{own client_id}/detections/response` | Yes, exact only | Own responses |

A wildcard filter that expands to no camera of the token is refused with SUBACK 0x87 (**PROPOSED**). A filter with `+` in the `site_id` level and an exact `camera_id` (`site/+/cam/{camera_id}/detections` or `site/+/cam/{camera_id}/events`) is not one of the allowed forms and is refused with SUBACK 0x87 (**PROPOSED**, open question).

If the consumer-facing endpoint cannot expand wildcards against the token, both wildcard forms are refused with SUBACK 0x87 and only exact topics are allowed; an SDK must work with exact topics alone and uses them by default (**PROPOSED**). A client does not hold an exact subscription and a wildcard subscription that cover the same camera and topic type at the same time, because the bus may deliver one copy per matching subscription (**PROPOSED**).

Expansion is evaluated against the token when the SUBSCRIBE arrives. A camera added to the consumer's scope later needs a new token, and therefore a new connection, before it is delivered. Following [04](04-detection-metadata-and-overlay.md), section 7.3, a browser subscribes per camera when a tile becomes visible and unsubscribes when it closes or is hidden.

### 6.3 Subscription options

| Option | Value | Status |
|--------|-------|--------|
| Maximum QoS | 0 for detections, 1 for events and responses | Section 6.1 |
| No Local | 0 (no effect; consumers do not publish on these topics) | **PROPOSED** |
| Retain As Published | 0 | **PROPOSED** |
| Retain Handling | 2 (no retained messages; none exist on these topics) | **PROPOSED** |
| Subscription Identifier | Optional; the client may use it to route messages | **PROPOSED** |

## 7. Payload encoding

### 7.1 Protocol Buffers files

Every payload on the metadata path is Protocol Buffers (proto3); no message on the metadata path is JSON ([04](04-detection-metadata-and-overlay.md), section 6). The JSON examples in doc 04 are a readable rendering, not a wire format. The files are in [`proto/sitesafety/v1/`](../../proto/sitesafety/v1/), package `sitesafety.v1`:

| File | Messages | Consumer-visible |
|------|----------|------------------|
| [`detection.proto`](../../proto/sitesafety/v1/detection.proto) | `Detection`, `DetectedObject` | Yes |
| [`event.proto`](../../proto/sitesafety/v1/event.proto) | `ViolationEvent`, `Alert`, `AlertAck` | Yes |
| [`query.proto`](../../proto/sitesafety/v1/query.proto) | `StoredDetectionsRequest`, `TsCaptureRange`, `FrameSeqRange`, `QueryStatus`, `StoredDetectionsResponse` | Yes |
| [`health.proto`](../../proto/sitesafety/v1/health.proto) | `Health`, `CameraHealth`, `AlertDeviceHealth`, `UplinkOutage` | No |
| [`command.proto`](../../proto/sitesafety/v1/command.proto) | `Command` | No |
| [`edge_log.proto`](../../proto/sitesafety/v1/edge_log.proto) | `EdgeLogRecord` | No |

One MQTT publish carries one message ([04](04-detection-metadata-and-overlay.md), section 3). Doc 04 places the `.proto` files in the edge software repository ([04](04-detection-metadata-and-overlay.md), section 6 rule 8); how the copy in this repository and the copy there are kept identical is an open point.

### 7.2 MQTT 5 properties

| Property | Use on consumer-visible messages | Status |
|----------|----------------------------------|--------|
| Payload Format Indicator | 0 or absent (binary). Never 1, because the payload is not UTF-8 text. | **PROPOSED** |
| Content Type | May be absent. When present on a response or request, `application/x-protobuf`. The topic, not this property, decides the message type, and an SDK never requires it. Leaving it off detection messages saves bytes on the highest-rate topic. Consumer SDKs send requests without it. | **PROPOSED** |
| User Property for schema version | Not used. Every message carries `v` in the payload and the consumer reads it first ([04](04-detection-metadata-and-overlay.md), section 6 rule 1), so no property is required. | Follows doc 04 |
| Message Expiry Interval | Not set by the publisher on detections and events, and not added by the bus to the detections and events it delivers; a client ignores one on a received detection or event. Doc 04 requires it only on commands ([04](04-detection-metadata-and-overlay.md), sections 4.2 and 7.2). On stored-detection requests and responses: set to the request timeout (to be set), so a late request is not served and a late answer is not delivered. | **PROPOSED** for requests and responses, and for the bus adding none to detections and events (owner question) |
| Response Topic, Correlation Data | Required on stored-detection requests; Correlation Data copied to every response message ([04](04-detection-metadata-and-overlay.md), section 11). | Section 10.2 |
| Topic Alias | May be used by the bus towards the client (section 4.2). | **PROPOSED** |

### 7.3 Versioning and compatibility

These rules restate [04](04-detection-metadata-and-overlay.md), section 6, and [06](06-integration-interfaces.md), section 10.

- Every message carries `v`; the consumer reads it first. Version 1 is not released yet; its field set is fixed at the first release ([04](04-detection-metadata-and-overlay.md), section 6 rules 1 and 2).
- Additive changes keep the version: a new optional field with a new field number, or a new value in an open vocabulary (`cls`, `flags`, `rule`, `alert.action`, `alarms`, `kind`). Field numbers are never reused ([04](04-detection-metadata-and-overlay.md), section 6 rule 2).
- Breaking changes increase the version and are dual-published until all consumers have moved ([04](04-detection-metadata-and-overlay.md), section 6 rules 3 and 7; [06](06-integration-interfaces.md), section 10). How a consumer selects a version (separate topic or a choice at subscription time) is open ([06](06-integration-interfaces.md), section 10).
- Consumers ignore unknown fields and never reject a message for containing one. Protocol Buffers decoders do this by default; an SDK must not turn it off ([04](04-detection-metadata-and-overlay.md), section 6 rule 4). A message is a decoding error, skipped and counted, when its top-level fields cannot be walked with the Protocol Buffers wire format (a bad tag or a truncated value), when a known field number arrives with another wire type at any depth (a packed repeated scalar may arrive packed or unpacked), when a `uint32` value is encoded as a varint above 2^32 − 1, or when a `string` is not valid UTF-8 (**PROPOSED**).
- Unknown codes are generic: an unknown `flags` or `rule` is a violation labelled with the raw code, an unknown `cls` a neutral box ([04](04-detection-metadata-and-overlay.md), section 6 rule 5).
- A message with an unknown major version is skipped and counted in a metric ([04](04-detection-metadata-and-overlay.md), section 6 rule 6). A message whose `v` is 0 or absent is treated as an unknown version (**PROPOSED**). `v` is a single integer; every value of `v` is a major version, and a consumer supports an explicit set of values, which is {1} in version 1 (**PROPOSED**). `v` is the value of the last field 1 with wire type varint, and a field 1 with another wire type is a decoding error; the version is decided before the rest of the message is decoded, so a message of an unknown version is skipped as such even when its other fields would not decode (**PROPOSED**).
- An unknown `QueryStatus` value is a generic failure ([06](06-integration-interfaces.md), section 10).

### 7.4 Type mapping (PROPOSED)

Doc 04 gives logical types. The mapping to Protocol Buffers types is:

| Doc 04 type | Proto3 type | Applies to |
|-------------|-------------|------------|
| integer, UTC epoch milliseconds | `int64` | `ts_capture`, `ts_start`, `ts_end`, `ts_alert`, `ts_stop`, `ts`, `last_frame_ts`, `last_test_ts`, `last_outage.ts_start`, `last_outage.ts_end` |
| integer, counter or identity | `uint64` | `frame_seq`, `track_id`, `track_ids`, `rev`, `dropped_frames` |
| integer, bytes | `uint64` | `disk_free_bytes`, `buffer_backlog_bytes`, `bytes_buffered`, `bytes_dropped` |
| integer, pixels or schema version | `uint32` | `w`, `h`, `v` |
| number | `float` (32-bit) | `conf`, `inference_fps`, `temperature_c`, `cpu_pct`, `gpu_pct`, `mem_pct`, `buffer_backlog_s`, `buffer_oldest_age_s`, `clock_offset_ms` |
| array of 4 numbers (`bbox`) | `repeated uint32`, values 0 to 65535 | `bbox` (section 7.5) |
| boolean | `bool` | `raised`, `throttled`, `clock_synced` |
| string, including closed value lists | `string` | All string fields. Closed lists (`verification`, `severity`, `stream_state`, `uplink_state`, `state`, `stop_reason`, `suppressed_by`, `result`, `trigger`, `cmd`) stay strings, as typed in doc 04, so a new value does not change the schema; SDKs offer the known values as constants. |
| array | `repeated` | All arrays |
| object | message | `objects[]`, `alert`, `alert.ack`, `cameras[]`, `alert_devices[]`, `last_outage` |
| "or null", or not required | `optional` scalar, or message field (has presence) | Section 8, column "Presence" |

Required fields use implicit presence: the publisher always sets them, and a zero value on the wire (for example `buffer_backlog_s` = 0) decodes as that value. A field that doc 04 allows to be null or absent is `optional` or a message, so "not set" is distinct from zero. An empty repeated field and an absent one decode the same; for `objects` both mean "nothing detected" ([04](04-detection-metadata-and-overlay.md), section 3).

The TypeScript SDK exposes `int64` and `uint64` values as JavaScript numbers with a range check: a value above 2^53 − 1 is counted as a decoding error and the message is skipped. For signed 64-bit fields the same rule applies to a value below −(2^53 − 1) (**PROPOSED**). Timestamps in epoch milliseconds and the counters above stay far below that limit in practice. The Go SDK uses `int64` and `uint64`.

The command message fields (`v`, `cmd`, `event_id`, `by`, `ts`) have no field table in doc 04 ([04](04-detection-metadata-and-overlay.md), section 4.2); their types follow the same fields of the violation event.

### 7.5 Bounding box encoding (PROPOSED)

Doc 04 proposes normalised 16-bit integers on the wire, 0 to 65535 for 0..1, final in the interface specification ([04](04-detection-metadata-and-overlay.md), sections 3 and 6). This specification keeps that proposal as it stands, still **PROPOSED**:

- `bbox` holds exactly four values in the order `x`, `y`, `w`, `h`, each a `uint32` not above 65535 (Protocol Buffers has no 16-bit type).
- Encode: `round(value × 65535)`. Decode: `value / 65535`. The decoded values are the doc 04 values: normalised 0..1 to the full source frame, origin top-left, `x, y` the top-left corner.
- The publisher clamps each value to 0..1 before encoding. The decoder clamps `x + w` and `y + h` to 1, on the integers: if x + w > 65535 then w = 65535 − x, and the same for y and h, before dividing by 65535.
- The carrier of the four 16-bit values (packed `repeated uint32` as here, costing 1 to 3 bytes per value; one `fixed64`; or 8 `bytes`) is decided with the size measurement of the prototype; open point.
- A message whose `bbox` does not have four values, or has a value above 65535, is a malformed object; the SDK skips that object, counts it, and keeps the other objects of the message (**PROPOSED**).
- Drawing follows [04](04-detection-metadata-and-overlay.md), section 9.

## 8. Message reference

Field numbers are those in the `.proto` files. "Presence" says how an absent value is represented: "always set" for required fields, `optional` or message for fields doc 04 allows to be null or absent.

### 8.1 Detection (`sitesafety.v1.Detection`, [04](04-detection-metadata-and-overlay.md), section 3)

| No. | Proto field | Proto type | Doc 04 field | Unit | Required in doc 04 | Presence |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `v` | `uint32` | `v` | schema version, `1` | yes | always set |
| 2 | `site_id` | `string` | `site_id` | identifier | yes | always set |
| 3 | `camera_id` | `string` | `camera_id` | identifier | yes | always set |
| 4 | `ts_capture` | `int64` | `ts_capture` | UTC epoch ms | yes | always set |
| 5 | `frame_seq` | `uint64` | `frame_seq` | count | yes | always set |
| 6 | `w` | `uint32` | `w` | pixels | yes | always set |
| 7 | `h` | `uint32` | `h` | pixels | yes | always set |
| 8 | `objects` | `repeated DetectedObject` | `objects` | not applicable | yes | empty list means nothing detected |

### 8.2 Detected object (`sitesafety.v1.DetectedObject`, [04](04-detection-metadata-and-overlay.md), section 3)

| No. | Proto field | Proto type | Doc 04 field | Unit | Required in doc 04 | Presence |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `track_id` | `uint64` | `objects[].track_id` | identity | yes | always set |
| 2 | `cls` | `string` | `objects[].cls` | open vocabulary | yes | always set |
| 3 | `conf` | `float` | `objects[].conf` | 0..1 | yes | always set |
| 4 | `bbox` | `repeated uint32` | `objects[].bbox` | 0..65535 for 0..1 (section 7.5) | yes | exactly 4 values |
| 5 | `flags` | `repeated string` | `objects[].flags` | open vocabulary | yes | empty when compliant |

### 8.3 Violation event (`sitesafety.v1.ViolationEvent`, [04](04-detection-metadata-and-overlay.md), section 4)

| No. | Proto field | Proto type | Doc 04 field | Unit | Required in doc 04 | Presence |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `v` | `uint32` | `v` | schema version, `1` | yes | always set |
| 2 | `event_id` | `string` | `event_id` | identifier | yes | always set, never empty; an empty value is a decoding error, skipped and counted (**PROPOSED**) |
| 3 | `rev` | `uint64` | `rev` | count | yes | always set |
| 4 | `site_id` | `string` | `site_id` | identifier | yes | always set |
| 5 | `camera_id` | `string` | `camera_id` | identifier | yes | always set |
| 6 | `rule` | `string` | `rule` | open vocabulary | yes | always set |
| 7 | `severity` | `string` | `severity` | `low`, `medium`, `high` (proposed, to be confirmed) | yes | always set |
| 8 | `ts_start` | `int64` | `ts_start` | UTC epoch ms | yes | always set |
| 9 | `ts_end` | `optional int64` | `ts_end` | UTC epoch ms | yes, may be null | not set while ongoing |
| 10 | `track_ids` | `repeated uint64` | `track_ids` | identities | yes | list |
| 11 | `zone_id` | `optional string` | `zone_id` | identifier | no | not set for rules without a zone |
| 12 | `model_version` | `string` | `model_version` | version string | yes | always set |
| 13 | `snapshot_ref` | `optional string` | `snapshot_ref` | reference | yes, may be null | not set until stored |
| 14 | `clip_ref` | `optional string` | `clip_ref` | reference | yes, may be null | not set until stored |
| 15 | `verification` | `string` | `verification` | `pending`, `confirmed`, `rejected`, `not_required` | yes | always set |
| 16 | `alert` | `Alert` | `alert` | not applicable | no | absent when the policy selects action `none` |

### 8.4 Alert (`sitesafety.v1.Alert`, [04](04-detection-metadata-and-overlay.md), section 4)

| No. | Proto field | Proto type | Doc 04 field | Unit | Required in doc 04 | Presence |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `raised` | `bool` | `alert.raised` | boolean | yes, in `alert` | always set |
| 2 | `ts_alert` | `optional int64` | `alert.ts_alert` | UTC epoch ms | yes, in `alert`, may be null | not set when `raised` is false |
| 3 | `action` | `string` | `alert.action` | `light`, `siren`, `voice` or a combination code | yes, in `alert` | always set |
| 4 | `devices` | `repeated string` | `alert.devices` | device ids | yes, in `alert` | empty when `raised` is false |
| 5 | `ack` | `AlertAck` | `alert.ack` | not applicable | yes, in `alert`, may be null | not set until acknowledged |
| 6 | `ts_stop` | `optional int64` | `alert.ts_stop` | UTC epoch ms | no | not set while active |
| 7 | `stop_reason` | `optional string` | `alert.stop_reason` | `ack`, `timeout`, `restart` | no | set with `ts_stop` |
| 8 | `suppressed_by` | `optional string` | `alert.suppressed_by` | `cooldown`, `schedule`, `already_active`, `no_device` | no | set when `raised` is false |

### 8.5 Alert acknowledgement (`sitesafety.v1.AlertAck`, [04](04-detection-metadata-and-overlay.md), section 4)

| No. | Proto field | Proto type | Doc 04 field | Unit | Required in doc 04 | Presence |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `ts` | `int64` | `alert.ack.ts` | UTC epoch ms | yes, in `ack` | always set |
| 2 | `by` | `string` | `alert.ack.by` | `site-button:{button_id}` or a user id | yes, in `ack` | always set |

### 8.6 Stored-detection request (`sitesafety.v1.StoredDetectionsRequest`, PROPOSED)

The inputs come from [04](04-detection-metadata-and-overlay.md), section 11 and [06](06-integration-interfaces.md), section 5; the message layout is **PROPOSED**.

| No. | Proto field | Proto type | Source | Unit | Presence |
|-----|-------------|------------|--------|------|----------|
| 1 | `v` | `uint32` | schema version | `1` | always set |
| 2 | `site_id` | `string` | topic level (doc 04 section 2) | identifier | always set, equal to the topic |
| 3 | `camera_id` | `string` | `camera_id` (doc 04 section 11; doc 06 section 5) | identifier | always set, equal to the topic |
| 4 | `ts_capture_range` | `TsCaptureRange` (in `oneof range`) | ts_capture range (doc 04 section 11) | UTC epoch ms | exactly one of 4 and 5; repeated unchanged on a continuation request |
| 5 | `frame_seq_range` | `FrameSeqRange` (in `oneof range`) | frame_seq range (doc 04 section 11) | count, with a ts_capture window | exactly one of 4 and 5; repeated unchanged on a continuation request |
| 6 | `page_limit` | `uint32` | paging (doc 04 section 11; doc 06 section 5) | messages per page | always set, above 0; maximum to be set |
| 7 | `cls` | `repeated string` | optional filter (doc 06 section 5) | open vocabulary | empty means no filter |
| 8 | `flags` | `repeated string` | optional filter (doc 06 section 5) | open vocabulary | empty means no filter |
| 9 | `track_id` | `repeated uint64` | optional filter (doc 06 section 5) | identities | empty means no filter |
| 10 | `continuation` | `bytes` | continuation marker (**PROPOSED**; paging is required by doc 04 section 11) | opaque | empty on a first request |

**Filters (PROPOSED).** A detection message matches a filter when at least one of its objects matches it. When more than one of `cls`, `flags`, `track_id` is set, a message is returned only if one and the same object matches every filter that is set. A returned message is the stored message unchanged, with all its objects. Messages with no objects are never returned when any filter is set, so a filtered result must not be used for gap filling or to decide that nothing was detected. Several values in one filter combine as any-of: an object matches `cls` when its class is one of the listed values, `track_id` when its id is one of the listed values, and `flags` when at least one of its flags is listed. `page_limit` counts returned messages.

**Continuation (PROPOSED).** A request with a continuation repeats `site_id`, `camera_id`, the range, `cls`, `flags` and `track_id` of the first request unchanged. The store protects the marker against change and binds it to those fields; a marker that is altered, expired (lifetime to be set) or presented with different fields or on another camera's topic is answered with `QUERY_STATUS_INVALID_REQUEST`. A marker is not bound to the connection and stays valid across a reconnect and a token renewal. Until it expires a marker may be presented any number of times and gives a page that starts at the same position. The marker fixes the position after the last message of the page it ends, not the result set: messages stored in the range after the first request (store writer batching, backfill) appear on a later page only when they sort after that position, so a reader that needs them reads the range again (owner question).

`TsCaptureRange`: `from_ts_capture` (1, `int64`, inclusive) and `to_ts_capture` (2, `int64`, exclusive), UTC epoch ms. `FrameSeqRange`: `from_frame_seq` (1, `uint64`, inclusive), `to_frame_seq` (2, `uint64`, exclusive) and `window` (3, `TsCaptureRange`, required). The window is needed because `frame_seq` resets when the edge pipeline restarts ([04](04-detection-metadata-and-overlay.md), section 3), so a `frame_seq` value alone does not name one message. Bounds and the window are **PROPOSED**. A request whose lower bound is not below its upper bound (in the range or in the window), a `frame_seq` range without `window`, or a `page_limit` of 0 or above the maximum is answered with `QUERY_STATUS_INVALID_REQUEST` (**PROPOSED**).

### 8.7 Stored-detection response (`sitesafety.v1.StoredDetectionsResponse`, PROPOSED)

| No. | Proto field | Proto type | Source | Unit | Presence |
|-----|-------------|------------|--------|------|----------|
| 1 | `v` | `uint32` | schema version | `1` | always set |
| 2 | `status` | `QueryStatus` | status code (**PROPOSED** layout; names from doc 06 section 6) | enum | always set |
| 3 | `detections` | `repeated Detection` | detection messages (doc 04 sections 3 and 11) | not applicable | empty unless `status` is OK |
| 4 | `chunk_seq` | `uint32` | chunking (**PROPOSED**) | count from 0 | always set |
| 5 | `final_chunk` | `bool` | final-chunk flag (**PROPOSED**) | boolean | true on the last chunk of a page |
| 6 | `continuation` | `bytes` | continuation marker | opaque | only on the final chunk, only when more pages exist |
| 7 | `error_reason` | `string` | error reason | text for logs | only when `status` is not OK |

`QueryStatus` values:

| Value | No. | Meaning | Source |
|-------|-----|---------|--------|
| `QUERY_STATUS_UNSPECIFIED` | 0 | Not set; treated as a generic failure | Proto3 default |
| `QUERY_STATUS_OK` | 1 | Served | **PROPOSED** |
| `QUERY_STATUS_NOT_AUTHORIZED` | 2 | Camera not in scope | [06](06-integration-interfaces.md), section 6, not_authorized |
| `QUERY_STATUS_RANGE_NOT_AVAILABLE` | 3 | Range outside R_meta | [06](06-integration-interfaces.md), section 6, range_not_available |
| `QUERY_STATUS_QUOTA_EXCEEDED` | 4 | Query rate exceeded | [06](06-integration-interfaces.md), sections 6 and 11, quota_exceeded |
| `QUERY_STATUS_METADATA_UNAVAILABLE` | 5 | Metadata store cannot serve | [06](06-integration-interfaces.md), section 6, metadata_unavailable |
| `QUERY_STATUS_INVALID_REQUEST` | 6 | Malformed request or unknown continuation | **PROPOSED** |

### 8.8 Messages that are not consumer-visible

These are defined for completeness ([04](04-detection-metadata-and-overlay.md), section 6 rule 8). Consumer SDKs need not generate or expose them.

`sitesafety.v1.Health` ([04](04-detection-metadata-and-overlay.md), section 5):

| No. | Proto field | Proto type | Doc 04 field | Unit | Required in doc 04 | Presence |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `v` | `uint32` | `v` | schema version | yes | always set |
| 2 | `edge_id` | `string` | `edge_id` | identifier | yes | always set |
| 3 | `site_id` | `string` | `site_id` | identifier | yes | always set |
| 4 | `ts` | `int64` | `ts` | UTC epoch ms | yes | always set |
| 5 | `cameras` | `repeated CameraHealth` | `cameras` | not applicable | yes | list |
| 6 | `alert_devices` | `repeated AlertDeviceHealth` | `alert_devices` | not applicable | yes | empty if none |
| 7 | `temperature_c` | `float` | `temperature_c` | degrees Celsius | yes | always set |
| 8 | `cpu_pct` | `optional float` | `cpu_pct` | percent | no | optional |
| 9 | `gpu_pct` | `optional float` | `gpu_pct` | percent | no | optional |
| 10 | `mem_pct` | `optional float` | `mem_pct` | percent | no | optional |
| 11 | `disk_free_bytes` | `optional uint64` | `disk_free_bytes` | bytes | no | optional |
| 12 | `throttled` | `optional bool` | `throttled` | boolean | no | optional |
| 13 | `buffer_backlog_s` | `float` | `buffer_backlog_s` | seconds | yes | always set |
| 14 | `buffer_backlog_bytes` | `optional uint64` | `buffer_backlog_bytes` | bytes | no | optional |
| 15 | `buffer_oldest_age_s` | `optional float` | `buffer_oldest_age_s` | seconds | no | optional |
| 16 | `uplink_state` | `string` | `uplink_state` | `connected`, `degraded`, `down`, `recovering` | yes | always set |
| 17 | `last_outage` | `UplinkOutage` | `last_outage` | not applicable | yes, may be null | not set if no outage |
| 18 | `clock_synced` | `bool` | `clock_synced` | boolean | yes | always set |
| 19 | `clock_offset_ms` | `optional float` | `clock_offset_ms` | milliseconds | no | optional |
| 20 | `sw_version` | `string` | `sw_version` | version string | yes | always set |
| 21 | `model_version` | `string` | `model_version` | version string | yes | always set |
| 22 | `alert_policy_version` | `string` | `alert_policy_version` | version string | yes | always set |
| 23 | `alarms` | `repeated string` | `alarms` | open vocabulary | no | empty when none |

`CameraHealth`: `camera_id` (1, `string`, required), `stream_state` (2, `string`, `ok`, `degraded`, `down`, required), `inference_fps` (3, `float`, frames per second, required), `last_frame_ts` (4, `optional int64`, UTC epoch ms, required, null before the first frame), `dropped_frames` (5, `optional uint64`, frames, optional). `AlertDeviceHealth`: `id` (1, `string`, required), `state` (2, `string`, `ok`, `unreachable`, `fault`, required), `last_test_ts` (3, `optional int64`, UTC epoch ms, required, null if never tested). `UplinkOutage`: `ts_start` (1, `int64`), `ts_end` (2, `int64`), `bytes_buffered` (3, `uint64`), `bytes_dropped` (4, `uint64`), all required in `last_outage`.

`sitesafety.v1.Command` ([04](04-detection-metadata-and-overlay.md), section 4.2): `v` (1, `uint32`), `cmd` (2, `string`, `alert_ack`), `event_id` (3, `string`), `by` (4, `string`, user id), `ts` (5, `int64`, UTC epoch ms); all required.

`sitesafety.v1.EdgeLogRecord` ([04](04-detection-metadata-and-overlay.md), section 5.1): `v` (1, `uint32`, required), `edge_id` (2, `string`, required), `ts` (3, `int64`, UTC epoch ms, required), `kind` (4, `string`, open vocabulary, `alert_test`, required), `device_id` (5, `optional string`, required for `alert_test`), `result` (6, `optional string`, `pass` or `fail`, required for `alert_test`), `trigger` (7, `optional string`, `schedule` or `on_site`, required for `alert_test`).

## 9. Handling detections and events

### 9.1 Detections

- Detection messages are best effort at QoS 0 for every consumer, including backend consumers, and may be dropped under pressure; the client does not rely on MQTT redelivery ([04](04-detection-metadata-and-overlay.md), section 7.2).
- One message arrives per inferred frame at F_inf per camera, which may be lower than the video frame rate ([06](06-integration-interfaces.md), section 7).
- During an uplink outage the live feed has a gap. Detections buffered on the edge go to the metadata store only, through the backfill topic, and are read through stored-detection requests, not the live feed ([06](06-integration-interfaces.md), section 7).
- A message with no objects means "nothing detected": the client clears the boxes for that camera ([04](04-detection-metadata-and-overlay.md), section 3).

### 9.2 Events

- Events arrive at least once and may arrive more than once or out of order. The client stores the latest state per `event_id` and keeps the publication with the highest `rev`; a publication with the same or a lower `rev` is ignored ([06](06-integration-interfaces.md), section 8; [04](04-detection-metadata-and-overlay.md), section 7.2).
- Every publication carries the full event, not a delta ([04](04-detection-metadata-and-overlay.md), section 4).
- Events created during an outage may arrive late; order them by `ts_start`, not by arrival ([06](06-integration-interfaces.md), section 7).
- An alert may be raised on an event that is later `rejected`; the client must not treat the alert as a confirmed violation ([06](06-integration-interfaces.md), section 7).
- The request-time event filters of doc 06 (rule list, minimum severity, verification state, alert raised or not; [06](06-integration-interfaces.md), section 5) cannot be expressed as MQTT topic filters; on this path the camera is selected by topic and the SDK applies these filters for the application (**PROPOSED**). This does not apply to event filters that are part of a consumer's onboarded scope: the stream access service does not put `events` in `topics` for a consumer whose onboarded scope restricts events by rule, severity, verification state or alert, until the consumer-facing endpoint can filter events on the server side; such a consumer takes events by webhook or polling ([06](06-integration-interfaces.md), section 8) (**PROPOSED**, open point: whether onboarded event filters are an access restriction is an owner question). For the client-side filters, an unknown `severity` passes a minimum-severity filter and an unknown `verification` passes a verification filter; once a revision of an event has been delivered under a filter, later revisions of that event are delivered even when they no longer match, marked as not matching (**PROPOSED**).

## 10. Completeness

A consumer that needs every detection message detects gaps in `frame_seq` per camera and reads the missing range from the metadata store through MQTT 5 request and response on the same connection ([04](04-detection-metadata-and-overlay.md), sections 7.2 and 11). A live overlay does not need this: boxes older than the staleness timeout are not drawn anyway ([04](04-detection-metadata-and-overlay.md), section 8.1).

### 10.1 Gap detection

Per camera, the client keeps the last received `frame_seq` (`last_seq`) and `ts_capture` (`last_ts`). For each new message with `seq` and `ts`:

| Condition | Meaning | Action |
|-----------|---------|--------|
| No previous message for this camera (first message after subscribe or reconnect, with no state kept) | Start | Record `seq`, `ts`. No gap is known. |
| `seq = last_seq + 1` (any `ts`) | In order | Record `seq`, `ts`. If `ts ≤ last_ts`, also count a clock step back for the camera. |
| `seq > last_seq + 1` and `ts > last_ts` | Gap of `seq − last_seq − 1` messages | Record a gap with `ts_capture` bounds (`last_ts`, `ts`) exclusive; record `seq`, `ts`. |
| `seq ≤ last_seq` and `ts > last_ts` | Edge pipeline restart: `frame_seq` reset ([04](04-detection-metadata-and-overlay.md), section 3) | Not a gap ([04](04-detection-metadata-and-overlay.md), section 12). Record `seq`, `ts`. Messages lost between the restart and this message cannot be counted, because the first value after a reset is not specified (open point); when gap filling is enabled the client reads the `ts_capture` range (`last_ts`, `ts`) from the store as described under "When to stop waiting"; the reset is not reported as a gap and adds nothing to the gap or lost counters; it is reported to the application as a reset and counted in its own counter (**PROPOSED**). |
| `seq ≠ last_seq + 1` and `ts ≤ last_ts` | Duplicate or late message | Ignore for gap tracking; do not draw it in live view. If this row matches for a number of consecutive messages (to be set), the client drops its state for the camera and treats the next message as the first (**PROPOSED**). |

The rows are evaluated from top to bottom and the first that matches applies (**PROPOSED**).

Rules (**PROPOSED** where doc 04 is silent):

- MQTT delivers messages of one topic from one publisher in order, so a gap is declared as soon as a later message arrives; the client does not wait for the missing messages on the live feed.
- When a backend keeps per-camera state across a reconnect, the first message after the reconnect is compared with the state kept, so messages missed while disconnected show as a gap.
- A gap is filled by a `ts_capture` range request with bounds `last_ts + 1` (inclusive) and `ts` (exclusive). This works across a `frame_seq` reset. A `frame_seq` range request is allowed but must carry the `ts_capture` window (section 8.6). Gap-fill requests never carry `cls`, `flags` or `track_id` filters.
- When to stop waiting: the store may not yet hold messages that are on their way (store writer batching, [04](04-detection-metadata-and-overlay.md), section 11) or that come later through backfill after an uplink outage ([04](04-detection-metadata-and-overlay.md), section 7.2). The client first requests the gap after a delay (to be set). A counted gap (row 3) is complete when the store has returned `seq − last_seq − 1` messages with `frame_seq` strictly between `last_seq` and `seq` in the requested `ts_capture` range. A reset (row 4) has no known count: when gap filling is enabled the client requests the range once after the delay and once more at the maximum gap age, delivers what the store returns and counts nothing as lost. The age of a gap is counted from the moment the client detected it. If the answer is complete (status OK, empty continuation) and a counted gap is still short, the client repeats on a schedule (to be set) until the maximum gap age (to be set). After that the missing messages are counted as lost: they were dropped on the edge send queue, published while the store writer was down, or dropped from the edge buffer ([04](04-detection-metadata-and-overlay.md), sections 7.2 and 12). Messages returned by successive repeats for the same gap are added together, counted once per (`frame_seq`, `ts_capture`). A request that fails for a reason other than not_authorized, range_not_available or an invalid request does not close the gap; the client tries again on the repeat schedule until the maximum gap age. Gap-fill requests use a configured page limit and split a range longer than the maximum range length (section 14) into consecutive requests (**PROPOSED**). When the read range of a gap or reset is empty (`ts = last_ts + 1`), nothing is read: a counted gap is closed at the maximum gap age with its messages counted as lost, and a reset is dropped (**PROPOSED**). A gap or reset whose read range is longer than the maximum range length times a configured maximum number of ranges per gap (to be set) is never read and no request is made for it: a counted gap is closed at once and its messages are counted as not recovered, not as lost, and a reset is dropped (**PROPOSED**).
- Gaps are counted per camera in a client metric ([04](04-detection-metadata-and-overlay.md), section 12).

### 10.2 Stored-detection request and response

All topic names, the response topic scheme, the chunking and the timeouts in this section are **PROPOSED**; doc 04 leaves them to this specification ([04](04-detection-metadata-and-overlay.md), section 11).

**Topics.**

- Request: `site/{site_id}/cam/{camera_id}/detections/query`. Naming the camera in the topic lets the bus check camera scope on publish with the same rule as for subscriptions. The metadata store subscribes to all request topics.
- Response: `client/{client_id}/detections/response`, where `client_id` is the requesting client's own Client Identifier. Only that client may subscribe to it (section 5.4).

**Request.**

1. The client subscribes to its response topic once per connection, before its first request.
2. It publishes a `StoredDetectionsRequest` with QoS 1 on the camera's request topic, with these MQTT 5 properties: Response Topic = its response topic; Correlation Data = a new random value of 16 bytes, unique on the connection; Message Expiry Interval = the request timeout (to be set).
3. The PUBACK reason code tells whether the bus accepted the request: 0x00 accepted (this does not prove that the metadata store is connected; the first-chunk timeout covers that case); 0x10 (No matching subscribers) means the metadata store is not connected, handled as metadata_unavailable; 0x87 not authorized; 0x97 quota exceeded; 0x80, 0x83, 0x90, 0x91, 0x99 and any other code: generic failure, not retried unchanged. The PUBACK may or may not carry a Reason String; the client acts on the reason code only. A client that sent Request Problem Information 0 may receive 0x00 instead of 0x10 from some brokers, because some broker implementations omit a reason code below 0x80 from a PUBACK without properties (MQTT 5 allows the omission only for 0x00); this is one reason for Request Problem Information 1 (section 4.2).

**Response.**

1. The bus forwards an accepted request to the metadata store with these user properties, which it sets itself after removing any property of the same name sent by the client: `azp`, `sub` and `client_id` from the validated token and connection (**PROPOSED**). The metadata store takes the requester's identity only from these properties. It checks that `site_id` and `camera_id` in the message equal the topic levels, the range (within R_meta), the page limit and the continuation, and counts the query rate per `azp` and per (`azp`, `sub`). Camera scope is enforced by the bus on publish (section 5.4 rule 4), which gives the same scope as for live subscriptions ([04](04-detection-metadata-and-overlay.md), section 11); the store answers `QUERY_STATUS_NOT_AUTHORIZED` when the forwarded identity is missing. The store publishes a response only when the Response Topic is exactly `client/{client_id}/detections/response` with the forwarded `client_id`; its own bus identity may publish only on `client/+/detections/response` and subscribe only to `site/+/cam/+/detections`, `site/+/cam/+/detections/backfill` and `site/+/cam/+/detections/query`.
2. It answers with one or more `StoredDetectionsResponse` messages, QoS 1, on the Response Topic, each carrying the request's Correlation Data. Results are in `ts_capture` order ([06](06-integration-interfaces.md), section 5), in pages of at most `page_limit` messages. A client discards a page whose detections (decoded and skipped together) exceed the `page_limit` of its request, or for which a chunk arrives with a `chunk_seq` greater than `page_limit`, and treats it as a generic failure that is not retried unchanged (**PROPOSED**).
3. One page may be split into several response messages (chunks) so that no MQTT message exceeds the platform maximum message size (to be set). Chunks carry `chunk_seq` 0, 1, 2 and so on; the last chunk of the page has `final_chunk` = true. A request is answered with exactly one page.
4. If more results exist after the page, the final chunk carries `continuation`. The client asks for the next page with a new request carrying that marker and a new Correlation Data. An empty `continuation` on the final chunk means the range is exhausted.
5. When a request cannot be served at all, the answer is a single message with a `status` that is not OK, `final_chunk` = true, no detections, and `error_reason` set. The store may also end a page early, after OK chunks, with a chunk whose `status` is not OK and `final_chunk` = true. A chunk whose `status` is not OK ends the page whether or not `final_chunk` is set; the store always sets `final_chunk` on it.

**Timeouts and repeats.** The client waits for the first chunk up to a first-chunk timeout, counted from the PUBLISH of the request (**PROPOSED**), and between chunks up to an inter-chunk timeout (both to be set). On timeout the client discards the partial page and repeats the request for that page with a new Correlation Data after a delay taken from the backoff of section 12.4; after a number of consecutive timeouts (to be set) it reports metadata_unavailable to the application and stops repeating that request. A chunk whose `chunk_seq` was already received for the same Correlation Data is a duplicate and is ignored. A chunk whose `chunk_seq` is higher than the next expected one means a chunk was lost: the client discards the page and repeats as for a timeout. Once the final chunk is accepted the Correlation Data is forgotten, and later messages carrying it are ignored, as are messages with an unknown Correlation Data. When the store ends a page early with a non-OK chunk, the client discards the whole page and acts on that status. When the connection is lost, all requests in flight are abandoned and issued again after the reconnect with new Correlation Data. A renewal by takeover (section 5.5) is a connection loss for the requests in flight. Consecutive timeouts are counted per page, and the count returns to zero when a page completes. A detection inside a response that the client cannot decode is skipped and counted; the rest of the chunk is used (**PROPOSED**).

**Errors.**

| Status or signal | Client action |
|------------------|---------------|
| `QUERY_STATUS_OK` | Use the results. |
| `QUERY_STATUS_NOT_AUTHORIZED` or PUBACK 0x87 | Do not retry with the same token ([06](06-integration-interfaces.md), section 6). |
| `QUERY_STATUS_RANGE_NOT_AVAILABLE` | Narrow the range ([06](06-integration-interfaces.md), section 6). |
| `QUERY_STATUS_QUOTA_EXCEEDED`, PUBACK 0x97 | Do not retry immediately; back off (section 12.4). Retry at most the configured number of consecutive times (the same count as for timeouts); after a quota answer the client sends no stored-detection request at all until one backoff delay has passed (**PROPOSED**). |
| `QUERY_STATUS_METADATA_UNAVAILABLE` or PUBACK 0x10 | Retry with backoff (section 12.4), at most the configured number of consecutive times, the same count as for timeouts (**PROPOSED**); in playback show video without boxes ([06](06-integration-interfaces.md), section 6; [04](04-detection-metadata-and-overlay.md), section 12). |
| `QUERY_STATUS_INVALID_REQUEST` | Do not retry the same request; report it as a client error. If it carried a continuation, restart the range from the `ts_capture` of the last message received plus 1. The restart is made once per completed page; for a `frame_seq` range only the lower bound of the `ts_capture` window moves; when no message was received the original lower bound is used (**PROPOSED**). When the restart leaves an empty `ts_capture` range or window, the range is exhausted and the read ends without error (**PROPOSED**). |
| Unknown status | Generic failure ([06](06-integration-interfaces.md), section 10). |

**Limits.** Query rate per consumer, maximum `page_limit`, maximum range length, maximum concurrent requests per connection: to be set ([06](06-integration-interfaces.md), section 11).

```mermaid
sequenceDiagram
    participant C as Consumer client
    participant BUS as Metadata bus
    participant MST as Metadata store
    C->>BUS: SUBSCRIBE client/client_id/detections/response
    BUS-->>C: SUBACK granted QoS 1
    Note over C: Gap found on camera, ts_capture from last_ts plus 1 to ts
    C->>BUS: PUBLISH QoS 1 to the camera query topic with Response Topic and Correlation Data
    BUS->>BUS: Check camera in token and Response Topic is the client's own
    BUS-->>C: PUBACK 0x00
    BUS->>MST: Request
    MST->>MST: Check range within R_meta, read in ts_capture order
    MST->>BUS: Response chunk_seq 0 with the same Correlation Data
    BUS-->>C: Response chunk_seq 0
    MST->>BUS: Response chunk_seq 1, final_chunk true, continuation set
    BUS-->>C: Response chunk_seq 1
    C->>BUS: PUBLISH next request with continuation and new Correlation Data
    BUS->>MST: Request
    MST->>BUS: Response chunk_seq 0, final_chunk true, continuation empty
    BUS-->>C: Response, range complete
```

## 11. Time base and overlay matching

This section points to [04](04-detection-metadata-and-overlay.md), section 8, which owns the synchronisation rules; it does not repeat them.

- `ts_capture` is the capture time of the frame in UTC epoch milliseconds and the join key between metadata and video ([04](04-detection-metadata-and-overlay.md), sections 3 and 7.1).
- The capture time of each displayed frame (`t_frame`) is not in the metadata feed. It travels in the video as an SEI message on every access unit ([04](04-detection-metadata-and-overlay.md), section 8.2; [06](06-integration-interfaces.md), section 7). The SEI layout and UUID are not fixed by this document; they stay as proposed in [04](04-detection-metadata-and-overlay.md), section 8.2 (open point).
- To map a box to a frame the client needs, per camera: a buffer of detection messages ordered by `ts_capture` (window to be set), `t_frame` for each displayed frame from the SEI or, where it cannot be read, from the fallbacks of [04](04-detection-metadata-and-overlay.md), section 8.2, and the source frame size (`w`, `h`) to check the aspect ratio ([04](04-detection-metadata-and-overlay.md), section 9).
- Selection, interpolation, extrapolation and hiding follow [04](04-detection-metadata-and-overlay.md), section 8.1. Boxes are hidden when `t_frame − ts_capture` exceeds the staleness timeout (to be set); this covers late messages and frames that are not inferred ([04](04-detection-metadata-and-overlay.md), section 8.1).
- Playback uses the same rules, with detections read through stored-detection requests (section 10.2; [04](04-detection-metadata-and-overlay.md), section 10).
- Rendering (coordinate mapping, letterboxing, box and alert states) follows [04](04-detection-metadata-and-overlay.md), section 9.

## 12. Error handling and reconnect

The machine-readable error names of [06](06-integration-interfaces.md), section 6 are carried, where an MQTT reason code alone is ambiguous, in a user property `error` on CONNACK and DISCONNECT (**PROPOSED**). The client also logs the Reason String.

### 12.1 CONNACK reason codes

| Code | Name | When | Client action |
|------|------|------|---------------|
| 0x00 | Success | Connected | Subscribe (section 4.4) |
| 0x85 | Client Identifier not valid | Part of the client id before the first `-` differs from `cid_prefix`, the id uses other characters, or it names a connection or session owned by another (`azp`, `sub`) (section 5.4 rule 2) | Fix the configuration; do not retry unchanged |
| 0x86 | Bad User Name or Password | Token malformed, bad signature, wrong `iss` or `aud`, a required claim missing, or User Name not equal to `sub` | Request a new token once; if refused again, stop and report |
| 0x87 | Not authorized | `error` = `token_expired`: token expired. `error` = `not_authorized`: consumer or token revoked, a Will message was present, or the WebSocket `Origin` is not registered for the consumer account | `token_expired`: request a new token and reconnect. `not_authorized`, or no `error` property: do not reconnect with the same token; request a new token once; if the request or the next CONNECT is refused, stop and report ([06](06-integration-interfaces.md), section 6) |
| 0x88 | Server unavailable | Endpoint cannot accept connections | Retry with backoff |
| 0x89 | Server busy | Endpoint overloaded | Retry with backoff |
| 0x97 | Quota exceeded | Per-user or per-consumer connection limit reached | Close unused connections; do not retry immediately ([06](06-integration-interfaces.md), section 6) |
| 0x9C, 0x9D | Use another server, Server moved | Endpoint redirection | Connect to the Server Reference given, if any; otherwise retry with backoff. The Server Reference is a space-separated list of `host[:port]` entries or of `mqtts://` or `wss://` URLs; the client uses the first entry it accepts, keeps the transport and the WebSocket path when the entry is `host[:port]`, verifies TLS for the new host, and follows at most one redirect per connection attempt (**PROPOSED**). The list is split on single ASCII spaces and empty entries are skipped; any other white space belongs to an entry. An entry with `://` must be a valid endpoint URL for the client's platform; any other entry is `host[:port]` with a port from 1 to 65535, and takes the current port when it gives none (**PROPOSED**) |
| 0x9F | Connection rate exceeded | Too many connection attempts | Retry with backoff |
| Other | Any other code | Unexpected | Retry with backoff; report |

### 12.2 DISCONNECT from the bus

| Code | Name | When | Client action |
|------|------|------|---------------|
| 0xA0 | Maximum connect time | Token expired (`error` = `token_expired`) | Request a new token and reconnect at once (section 5.5) |
| 0x98 | Administrative action | Token or consumer revoked (`error` = `not_authorized`) | Do not reconnect with the same token; request a new token once; if refused, stop |
| 0x87 | Not authorized | Rights changed during the session | As 0x98 |
| 0x8E | Session taken over | Another connection with the same Client Identifier | Expected during a token renewal once the client has sent the CONNECT of the new connection (section 5.5); before that CONNECT, and outside a renewal, it is a takeover by another client (**PROPOSED**). In that case two clients share one id: do not reconnect automatically; report. The application may reconnect with a new `instance` value and a new token |
| 0x89, 0x8B | Server busy, Server shutting down | Load or maintenance | Reconnect with backoff |
| 0x9C, 0x9D | Use another server, Server moved | Redirection | Connect to the Server Reference given, if any, as in section 12.1: at once when the connection it ends had stayed up for the backoff reset period, otherwise after a backoff delay (**PROPOSED**) |
| 0x97 | Quota exceeded | Limit reached during the session, or QoS 1 messages for the client exceeded the queue bound (section 5.4 rule 9) | Back off; reduce subscriptions. If the session was discarded, reconnect with Clean Start 1 and catch up on events as after any reconnect (section 12.4) |
| 0x8D | Keep Alive timeout | Keep-alive missed | Reconnect with backoff |
| 0x95, 0x96 | Packet too large, Message rate too high | Client sent a too large or too many packets | Fix the client; back off |
| Connection lost without DISCONNECT | Network | Network failure | Reconnect with backoff |
| Other | Any other code | Unexpected | Reconnect with backoff; report (**PROPOSED**) |

### 12.3 SUBACK and PUBACK

- SUBACK per filter: 0x00 or 0x01 granted, never above the maximum QoS of section 6.1, and a client treats any code below 0x80 as a grant (**PROPOSED**); 0x87 not authorized (camera or topic type not in the token, or a filter form that is not allowed); 0x8F topic filter invalid; 0x97 subscription limit reached; 0x9E shared subscriptions not supported. A refused filter is not retried with the same token.
- PUBACK on a stored-detection request: section 10.2.

### 12.4 Reconnect and backoff (PROPOSED)

- Reconnect delays use exponential backoff with full jitter: the delay before reconnect attempt n, where n = 0 for the first attempt after a connection loss, is a random value drawn uniformly from 0 to min(cap, base × 2^n), and may be 0. After a quota answer (CONNACK or DISCONNECT 0x97, PUBACK 0x97, `QUERY_STATUS_QUOTA_EXCEEDED`) the delay is not below the base: max(base, the drawn value) (**PROPOSED**). Base and cap are to be set.
- The backoff resets after a connection has stayed up for a period to be set.
- Token expiry is not an error: on 0xA0 or on CONNACK 0x87 with `token_expired`, the client requests a new token and reconnects without backoff, at most once per token; a second failure falls back to backoff. The reconnect without backoff is made once per expiry; if the CONNECT with the new token does not succeed, the next attempt follows the backoff (**PROPOSED**). The reconnect without backoff is available again only after a connection has stayed up for the backoff reset period, not after every CONNACK 0x00; a session that the bus ends with 0xA0 before that is followed by a backoff delay (**PROPOSED**).
- `not_authorized` is not retried with the same token; `quota_exceeded` is retried only with backoff, never immediately ([06](06-integration-interfaces.md), section 6). "Refused again" in sections 12.1 and 12.2 means: the token request is refused, or the bus refuses or ends the connection made with the new token before it has stayed up for the backoff reset period. A client never sends a CONNECT with a token that was refused, for the life of the client (**PROPOSED**). A Server Reference received in a DISCONNECT is followed without delay only when the connection it ends had stayed up for the backoff reset period; otherwise the client connects to the referenced server after a backoff delay (**PROPOSED**).
- After every reconnect the client subscribes again (section 4.4), resumes gap tracking (section 10.1) and re-issues the stored-detection requests that were in flight (section 10.2). Events: when CONNACK has Session Present 0 (every browser connection; a backend that uses Clean Start 1; a backend whose persistent session was discarded under section 5.4 rule 8 or 9), events may have been missed, and the SDK reports this to the application with the time of the last event it received. A browser application then obtains the events since that time from its own backend (section 5.5); a backend application reads them through the event list operation with its client credential ([06](06-integration-interfaces.md), section 8). With Session Present 1 the queued events arrive and no catch-up is needed (**PROPOSED**).
- While the metadata connection is down, video keeps playing without boxes, and boxes older than the staleness timeout are never drawn ([04](04-detection-metadata-and-overlay.md), section 12; [06](06-integration-interfaces.md), section 6).

## 13. Generated code and SDK packaging

- Go: `go_package` = `example.com/site-safety-sdk/go/sitesafetyv1;sitesafetyv1` (**PROPOSED**; `example.com` stands in for the real module host), set in every `.proto` file.
- TypeScript: one package for browser and Node.js, generated from the same files; the code generator is to be chosen. The MQTT layer differs only in transport (WebSocket in browsers, TCP or WebSocket in Node.js).
- The SDK repository, its versioning and its release process are open points.
- An SDK built for consumers needs `detection.proto`, `event.proto` and `query.proto`.

## 14. Limits and quotas

Values are set per consumer at onboarding; defaults are to be set after load testing ([06](06-integration-interfaces.md), section 11).

| Limit | Applies to | Value | Source |
|-------|-----------|-------|--------|
| Metadata subscriptions (cameras subscribed at once, counted after wildcard expansion) | Each external consumer | to be set | [06](06-integration-interfaces.md), section 11 |
| Concurrent connections | Each user (consumer account + token subject) | to be set | Decided |
| Subscriptions | Each user (consumer account + token subject) | to be set | Decided |
| Concurrent connections | Each external consumer | to be set | **PROPOSED** |
| Cameras per token | Each token | to be set | **PROPOSED** |
| Query rate (stored-detection requests per time unit) | Each external consumer | to be set | [06](06-integration-interfaces.md), section 11 |
| Query rate | Each user (consumer account + token subject) | to be set | **PROPOSED** |
| Maximum request size, maximum Message Expiry Interval on requests | Each request | to be set | **PROPOSED** |
| Persistent session grace period after token expiry | Backend persistent sessions | to be set | **PROPOSED** |
| Concurrent stored-detection requests | Each connection | to be set | **PROPOSED** |
| Maximum `page_limit`, maximum range length | Each request | to be set | **PROPOSED** |
| Maximum message size (response chunk and any message to a consumer) | Platform | to be set | **PROPOSED** |
| Token lifetime | Each token | to be set | [06](06-integration-interfaces.md), open points |
| Session expiry maximum | Backend persistent sessions | to be set | **PROPOSED** |
| Queue towards a client | Each connection | to be set; bounded | [04](04-detection-metadata-and-overlay.md), section 7.3 |

When a limit is reached the platform answers with quota_exceeded (CONNACK, SUBACK or PUBACK 0x97, or `QUERY_STATUS_QUOTA_EXCEEDED`); it does not queue silently ([06](06-integration-interfaces.md), section 11).

## 15. Conformance checklist for an SDK

Each statement is testable against a test endpoint or a recorded message set, except CI-06, CI-40, CI-41 and CI-42, which are checked by inspection of the SDK and its logs.

| ID | Statement |
|----|-----------|
| CI-01 | The SDK connects with MQTT protocol version 5 only, over TLS (TCP) or WebSocket with TLS; it has no option for an unencrypted connection. |
| CI-02 | Over WebSocket the SDK requests the sub-protocol `mqtt` and sends MQTT packets in binary frames. |
| CI-03 | The SDK verifies the server certificate and host name and refuses TLS versions below the floor set in the security specification (testable once the floor is set). |
| CI-04 | The SDK builds the Client Identifier as `{cid_prefix}-{instance}` from the `cid_prefix` of the token response and an `instance` of lowercase letters, digits, `-` and `_`; it never decodes the token. |
| CI-05 | The SDK sends the token in the CONNECT Password field and the subject from the token response in the User Name field; it never decodes the token. |
| CI-06 | The browser SDK never accepts or stores a client credential; its only credential is a token supplied by the application. |
| CI-07 | The browser SDK connects with Clean Start 1 and Session Expiry Interval 0. |
| CI-08 | After every CONNACK 0x00, the SDK sends SUBSCRIBE for every topic the application has asked for, except a filter that was refused with the token in use (section 12.3), whether or not Session Present is 1. |
| CI-09 | The SDK subscribes to detection topics with maximum QoS 0 and to event and response topics with maximum QoS 1. |
| CI-10 | The SDK only produces topic filters of the forms allowed in section 6.2, and never subscribes to `detections/backfill`, `events/edge`, health, log or commands topics. |
| CI-11 | The SDK publishes only `StoredDetectionsRequest` messages, only on `site/{site_id}/cam/{camera_id}/detections/query`, with QoS 1. |
| CI-12 | The SDK selects the message type from the topic and decodes `Detection` from `detections`, `ViolationEvent` from `events` and `StoredDetectionsResponse` from the response topic, without requiring Content Type or Payload Format Indicator. |
| CI-13 | The SDK reads `v` first and skips, and counts, a message with an unknown major version. |
| CI-14 | The SDK decodes a message that contains unknown fields without error and keeps the known fields. |
| CI-15 | The SDK passes an unknown `cls`, `flags`, `rule`, `action` or `severity` value through to the application unchanged. |
| CI-16 | The SDK decodes each `bbox` value as `value / 65535`, exposes `[x, y, w, h]` in 0..1, and skips and counts an object whose `bbox` does not have four values or has a value above 65535. |
| CI-17 | The SDK exposes `ts_end`, `zone_id`, `snapshot_ref`, `clip_ref`, `alert`, `alert.ts_alert`, `alert.ack`, `alert.ts_stop`, `alert.stop_reason` and `alert.suppressed_by` as absent (null or undefined in TypeScript, nil pointer in Go) when not set, distinct from zero or empty. |
| CI-18 | The TypeScript SDK exposes 64-bit integers as numbers and treats a value above 2^53 − 1, or below −(2^53 − 1), as a decoding error (skipped and counted), never as a rounded number. |
| CI-19 | For events, the SDK keeps one state per `event_id` and delivers a publication to the application only if its `rev` is higher than the stored one. |
| CI-20 | The SDK tracks `last_seq` and `last_ts` per camera, evaluates the rows of the table in section 10.1 from top to bottom, and reports a gap exactly when `frame_seq > last_seq + 1` and `ts_capture > last_ts`. |
| CI-21 | The SDK accepts `frame_seq = last_seq + 1` whatever its `ts_capture` (counting a clock step back when `ts_capture ≤ last_ts`), does not report a gap when `frame_seq ≤ last_seq` and `ts_capture > last_ts` (pipeline restart), ignores for gap tracking a message with `frame_seq ≠ last_seq + 1` and `ts_capture ≤ last_ts`, and drops its camera state after the configured number of such messages in a row. |
| CI-22 | Gap filling, when enabled, requests the `ts_capture` range from `last_ts + 1` (inclusive) to the new `ts_capture` (exclusive) without filters, after the configured delay; it treats a counted gap as complete per section 10.1, and stops at the configured maximum gap age counted from detection, counting what is still missing as lost. After a reset (`frame_seq ≤ last_seq` and `ts_capture > last_ts`) it requests the range once after the delay and once at the maximum gap age and counts nothing as lost. It never reads an empty range, and it closes without any request a counted gap whose range is longer than the maximum range length times the maximum number of ranges per gap (section 10.1). |
| CI-23 | Every stored-detection request carries a Response Topic equal to `client/{own client_id}/detections/response` and a Correlation Data of 16 random bytes not used before on the connection, RETAIN 0, and a Message Expiry Interval equal to the configured request timeout. |
| CI-24 | The SDK subscribes to its response topic before publishing its first request on a connection. |
| CI-25 | The SDK assembles a page only from chunks with the request's Correlation Data, requires `chunk_seq` from 0 without holes up to the chunk with `final_chunk` = true, and discards a page with a missing chunk, and a page with more detections than `page_limit` or a chunk whose `chunk_seq` is greater than `page_limit` (section 10.2). |
| CI-26 | The SDK requests the next page with the `continuation` of the final chunk, the same `site_id`, `camera_id`, range and filters and a new Correlation Data, and stops when `continuation` is empty. |
| CI-27 | The SDK applies the first-chunk and inter-chunk timeouts, repeats a timed-out page after a backoff delay, stops after the configured number of consecutive timeouts and reports metadata_unavailable, and ignores response messages with an unknown or already completed Correlation Data. |
| CI-28 | The SDK maps PUBACK 0x10 to metadata_unavailable, 0x87 to not_authorized, 0x97 to quota_exceeded, and any other non-zero PUBACK code to a generic failure that is not retried unchanged. |
| CI-29 | The SDK maps each `QueryStatus` to the action in section 10.2 and treats an unknown value as a generic failure. |
| CI-30 | On DISCONNECT 0xA0, or CONNACK 0x87 with user property `error` = `token_expired`, the SDK asks the application for a new token and reconnects without backoff, once per token; the reconnect without backoff is available again only after a connection has stayed up for the backoff reset period (section 12.4). |
| CI-31 | The SDK asks the application for a new token before expiry, at the configured point of the token lifetime, and reconnects with the same Client Identifier. |
| CI-32 | On `not_authorized` (CONNACK 0x87 without `token_expired`, DISCONNECT 0x98 or 0x87, SUBACK 0x87) the SDK does not retry with the same token. |
| CI-33 | On `quota_exceeded` (CONNACK, DISCONNECT, SUBACK or PUBACK 0x97, or `QUERY_STATUS_QUOTA_EXCEEDED`) the SDK does not retry immediately and backs off: the delay before the next CONNECT or request is never below the backoff base (section 12.4). |
| CI-34 | All other reconnects use exponential backoff with full jitter as in section 12.4 (uniform between 0 and min(cap, base × 2^n), n from 0, so the delay may be 0), reset after a stable connection. |
| CI-35 | On CONNACK or DISCONNECT 0x9C or 0x9D with a Server Reference, the SDK connects to the referenced server; after a DISCONNECT it does so at once only when the connection had stayed up for the backoff reset period, otherwise after a backoff delay (section 12.4). |
| CI-36 | The SDK sets Maximum Packet Size not lower than the platform maximum message size, or leaves it unset. |
| CI-37 | The SDK resolves topic aliases sent by the bus, when it has sent a Topic Alias Maximum above 0. |
| CI-38 | The SDK publishes no will message. |
| CI-39 | The SDK exposes per-camera counters for received messages, gaps, messages lost after the maximum gap age, skipped unknown versions and decoding errors. |
| CI-40 | The SDK never logs the token or the client credential, including in the debug output of the MQTT library it uses. |
| CI-41 | The browser SDK sends the token only in CONNECT Password, never in the URL, query string or sub-protocol. |
| CI-42 | The browser SDK holds the token in memory only and writes it to no browser storage. |
| CI-43 | The SDK ignores a response chunk whose `chunk_seq` it already holds for the same Correlation Data, and discards the page when it receives a non-OK final chunk after OK chunks. |
| CI-44 | During a renewal it started, once it has sent the CONNECT of the new connection, the SDK treats DISCONNECT 0x8E on the old connection as expected and reports nothing; a DISCONNECT 0x8E before that CONNECT is a takeover by another client (section 12.2). |
| CI-45 | After a reconnect the SDK issues again, with new Correlation Data, every request that was in flight. |
| CI-46 | The SDK works when every wildcard filter is refused, using exact topics only. |
| CI-47 | The SDK skips, and counts, a message whose `v` is 0 or absent. |
| CI-48 | After a CONNACK with Session Present 0 that follows an earlier connection, and in a browser after every (re)subscription to an events topic, the SDK reports to the application that events may have been missed, with the time of the last event it received. |
| CI-49 | The SDK skips, and counts as a decoding error, a message whose fields cannot be walked with the wire format, that carries a known field with another wire type or a field 1 that is not a varint, a `uint32` varint above 2^32 − 1 or a `string` that is not valid UTF-8 (section 7.3), and a violation event with an empty `event_id` (section 8.3). |

## Open points

- **PROPOSED** decisions in this document, to be confirmed:
  - connection: token in the CONNECT Password field and User Name equal to the token subject (sections 4.2, 4.3); Client Identifier rule, with `cid_prefix` assigned per (consumer account, subject), stable across tokens, without `-`, compared for exact equality, and sessions bound to (consumer account, subject) (sections 4.2, 5.4 rule 2); Clean Start and Session Expiry per client kind (section 4.2); refusal of a CONNECT with a Will message (section 5.4 rule 5); re-subscription after every CONNACK (section 4.4);
  - token: token request inputs and outputs, including the subject and lifetime outputs (section 5.2); renewal measured on the client's monotonic clock, and a token used even when its expiry has passed on the client's clock (section 5.5); endpoint addresses delivered with the token (section 3); refusal of out-of-scope cameras at token issue (section 5.2); token as a signed JSON Web Token, the claim names and the validation rules (asymmetric signature, algorithm from configuration only, required claims, separate audience from video tokens, clock tolerance on `iat` and `exp`) (section 5.3); limits, deny list and audit keyed on (consumer account, subject) (sections 5.3, 5.7); browser token handling and the `Origin` check (section 5.1);
  - bus enforcement: publish rule for requests (QoS 1, RETAIN 0, size, Response Topic, Correlation Data, Message Expiry, 0 counted as absent), response-topic subscribe rule, trimming of persistent sessions and their queue limit after token expiry, no silent loss of QoS 1 messages, event catch-up after a lost session (sections 5.4, 12.4); renewal before expiry by takeover (section 5.5); deny list for immediate revocation (section 5.6); audit of takeovers from another address (section 5.8);
  - topics: request and response topic names (sections 6.1, 10.2); allowed topic filter forms, the exact-topics-only fallback, no overlapping exact and wildcard subscriptions, refusal of `site/+/cam/{camera_id}/…` filters, and refusal of shared subscriptions (section 6.2); subscription options (section 6.3); granted QoS never above the topic's maximum (sections 6.1, 12.3);
  - encoding: MQTT 5 property use, including no Content Type on requests and no Message Expiry Interval added by the bus to detections and events (section 7.2); `v` = 0 treated as unknown and every `v` value a major version, how `v` is read, and the decoding errors for unwalkable messages, wrong wire types, `uint32` overflow, invalid UTF-8 (section 7.3) and an empty `event_id` (section 8.3); type mapping, strings for closed value lists and the negative 64-bit bound (section 7.4); bounding box as normalised 16-bit integers, carried over from doc 04, with clamping on the integers (section 7.5);
  - stored detections: request and response layout, range bounds, `frame_seq` window, filter semantics, continuation and its binding, status values OK and INVALID_REQUEST, chunking with `chunk_seq` and `final_chunk`, early non-OK final chunk, QoS 1 for requests and responses, 16-byte Correlation Data, identity forwarding by the bus to the store and the store's own bus permissions, repeats and duplicate chunks, a non-OK chunk ending the page, per-page timeout count, takeover as a connection loss, retry limits and the pause after a quota answer, restart once per completed page and a restart that leaves an empty range, skipping undecodable detections in a response, any-of within one filter, `QUERY_STATUS_INVALID_REQUEST` for empty bounds, a missing window or a `page_limit` out of range, the continuation fixing a position rather than the result set, discarding a page above `page_limit`, the first-chunk timeout counted from PUBLISH, acting on the PUBACK reason code only (sections 8.6, 8.7, 10.2);
  - client-side request-time event filters on the MQTT path, unknown values passing them, later non-matching revisions delivered, and no `events` topic type for a consumer whose onboarded scope filters events (section 9.2);
  - gap rules where doc 04 is silent, with their evaluation order and completion test, reset reporting, answers of repeats added together, failures that keep a gap open, the gap-fill page limit and range splitting, an empty read range never read, and the maximum read span per gap (section 10.1);
  - `error` user property, reason-code mapping and backoff, the meaning of "refused again", one reconnect without backoff per expiry and its re-arming only by a stable connection, the backoff floor after a quota answer, refused tokens never sent again for the life of the client, Server Reference format, splitting and one redirect per attempt, a Server Reference in a DISCONNECT followed at once only from a stable connection, DISCONNECT 0x8E expected only after the renewal CONNECT was sent, a SUBACK code below 0x80 as a grant, and the row for other DISCONNECT codes (section 12); `go_package` path (section 13); per-consumer connection limit, per-user query rate, cameras per token and request limits (section 14).
- Values to be set: host names, ports and WebSocket path; TLS version floor and cipher suites (security specification); token lifetime and the renewal point; clock tolerance for `iat` and `exp`; Keep Alive; Receive Maximum; session expiry maximum and the persistent-session grace period after token expiry; maximum Client Identifier length; maximum message size; maximum request size and maximum Message Expiry Interval on requests; maximum `page_limit` and range length; continuation marker lifetime; request, first-chunk and inter-chunk timeouts and the number of consecutive timeouts before giving up; gap first-request delay, repeat schedule, maximum gap age and maximum number of ranges per gap; number of consecutive late messages before gap state is dropped; backoff base, cap and reset period; all limits in section 14.
- Open questions:
  - Value of `frame_seq` after a pipeline restart (doc 04 section 3 and doc 11 EDGE-DT-05 say only that it resets). If it were fixed, messages lost right after a restart could be counted.
  - Source of the `.proto` files: doc 04 section 6 rule 8 places them in the edge software repository; this repository holds a copy. One must be generated from the other or checked byte for byte.
  - TLS version floor on the consumer-facing endpoint (section 4.1).
  - The `ts_capture` window required on a `frame_seq` range request (section 8.6); doc 06 section 5 and doc 04 section 11 are aligned once it is confirmed.
  - Whether event filters set at onboarding ([06](06-integration-interfaces.md), section 12) are an access restriction the platform must enforce on the MQTT path, or a delivery preference (section 9.2).
  - Whether a JSON Web Token carried in the CONNECT Password is acceptable under "no JSON on the metadata path" (section 5.3).
  - Whether renewal may open the new connection under a second `instance` before closing the old one, which loses no events and needs no catch-up through the consumer backend (section 5.5).
  - Event catch-up (sections 5.5 and 12.4, CI-48): what the event list operation takes as its "since" value (publication time on the platform clock, `ts_start`, or a cursor), and therefore what the SDK reports per camera.
  - Relation between the request timeout (Message Expiry Interval) and the first-chunk timeout (sections 7.2 and 10.2): whether the first-chunk timeout must not be shorter, so that a request the store may still serve is never repeated.
  - Server Reference targets (sections 12.1 and 12.2): whether the bus may refer a client to a host that was not delivered at onboarding or with a token.
  - Late and duplicate detection messages (section 10.1, row 5): whether a backend consumer that needs every detection message must receive them, marked late, or may discard them.
  - DISCONNECT 0x97 (section 5.4 rule 9, section 12.2): whether the bus tells the client that it discarded the session (for example a user property), or a backend must reconnect with Clean Start 1 after every 0x97.
  - Late revisions of closed events: how long after `ts_end` an event can still receive a new revision (`snapshot_ref`, `clip_ref`, verification), which bounds how long a client must keep event state (section 9.2).
  - A token for another subject or `cid_prefix` on the same client (section 5.5): whether a client must refuse it and be recreated, rather than switch identity in place.
  - Continuation marker (section 8.6): whether it fixes only the position after the last message returned (messages stored meanwhile before that position are not returned) or the result set of the first request.
  - Filters `site/+/cam/{camera_id}/…` (section 6.2): whether a wildcard in the site level with an exact camera is an allowed form, or refused with SUBACK 0x87.
  - Message Expiry Interval on delivered detections and events (section 7.2): whether the chosen broker product can be kept from adding one; a client ignores it either way.
- Doc 06 section 5 has no row for the event list (polling) operation that section 8 refers to; the browser catch-up of section 5.5 depends on it.
- Whether users of an external consumer must exist in the company identity provider, and how the platform audits and limits per-user use when it cannot verify those users (section 5.2).
- MQTT 5 enhanced authentication and re-authentication, to renew a token or extend it to more cameras without reconnecting (section 4.3).
- Mutual TLS with a client certificate for consumer backends on the metadata endpoint (section 4.1).
- Whether every metadata subscription is audited like a live view session, and whether stored-detection requests are audited like a playback session (section 5.8).
- Carrier of the four 16-bit bounding box values: packed `repeated uint32` (as specified), one `fixed64`, or 8 `bytes`; to be decided with the size measurement of the prototype (section 7.5).
- Mechanism for selecting a message version during dual publication ([06](06-integration-interfaces.md), section 10; [04](04-detection-metadata-and-overlay.md), section 6 rule 7).
- SEI layout and UUID: doc 04 section 8.2 leaves them to the interface specification; this version of the document does not fix them.
- Whether the consumer-facing endpoint is the broker or a fan-out service ([04](04-detection-metadata-and-overlay.md), section 7.3); the enforcement in section 5.4 (wildcard expansion, publish checks, identity forwarding, session ownership, per-user limits) needs broker support or a fan-out service.
- Server-side filtering of events by rule, severity, verification state and alert on the consumer-facing endpoint (section 9.2).
- Shared subscriptions for consumer backends that run several instances.
- SDK repository, code generator for TypeScript, versioning and release process (section 13).

## Related documents

- [00. Solution overview](00-solution-overview.md)
- [01. Requirements and assumptions](01-requirements-and-assumptions.md)
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md)
- [06. Integration interfaces](06-integration-interfaces.md)
- [11. Edge AI solution](11-edge-ai-solution.md)
- [Message contract files (`proto/sitesafety/v1/`)](../../proto/sitesafety/v1/)
