# 15. Edge and platform contracts

## Purpose

This document fixes the contracts between the edge AI unit and the central services that documents 02, 04 and 11 leave "to be set in the interface specification". Each of these contracts was first built in two different forms, one on the unit and one in the central services; this document chooses one form for each and fixes the exact wire shape.

For each contract it gives the chosen form, the exact wire shape and the conformance test vectors both sides must pass. In the text, "the edge form" is the form first built on the unit and "the platform form" the one first built in the central services. Key custody, the enrolment interface and secret delivery are described only at the level of principle.

How the choice was made, in this order:

1. The form the documents already specify, where they specify one.
2. Otherwise the more secure form: signature over the exact bytes, protection against replay, bounded sizes.
3. Between equally secure forms, the one with the smaller total change.

Every value that no document fixes is marked **PROPOSED**. A PROPOSED value is the value both sides build against now; a later interface specification changes this document first, then both implementations. Key words: "must" is a requirement of the contract; "may" is allowed and optional.

## 1. Summary

| No. | Contract | Chosen form | Reason |
|-----|----------|-------------|--------|
| C1 | Last will on `site/{site_id}/edge/{edge_id}/health` | The edge form: a valid `Health` message with `uplink_state` = `down`, retained, QoS 0 | Documents: every message on the bus is Protocol Buffers (doc 04 section 6); health is retained so a new subscriber gets the last value (doc 04 section 7.2) |
| C2 | Evidence upload | The platform form: `PUT /v1/evidence/{event_id}/{kind}`, `X-Content-SHA256`, bounded sizes, full status table. Clip media type `video/mp2t` | More secure (length required, limits before the body, conflict rule); the clip is not re-encoded on the unit (doc 02 section 7.2) |
| C3 | Device management pull and signed items | The platform form: routes under `/v1/device/`, one signed envelope per kind, signature over the exact payload bytes. Added: unit binding and a sequence number in the signed payload, artifacts served by device management over mutual TLS, a trust store with kinds | More secure (exact bytes, strict parsing); replay protection added because neither form had it; artifacts through device management because management traffic is mutual TLS to device management |
| C4 | Device certificate profile and enrolment | The platform form: SAN URI `urn:site-safety:edge:{site_id}:{edge_id}` | Equally secure; the issuer decides the names; smaller total change |
| C5 | Acceptance tests against the real contracts | Shared vectors; each side tests against them; acceptance tests run only against stand-ins are marked so until they run against the real services | Stand-ins had drifted from the real services |

## 2. Rules common to all contracts

1. **Identity.** On every mutual TLS connection the unit is the subject common name of its verified client certificate, which is its `edge_id` (section 6). No header and no body member is used as identity. A header or member that repeats an identifier is checked against the certificate and never trusted by itself.
2. **Identifiers.** `site_id`, `edge_id` and `camera_id` follow doc 04 section 2: lowercase letters, digits, `-` and `_`. **PROPOSED**: `edge_id` is at most 64 characters (the X.509 limit of the common name) and does not start with `svc-`.
3. **TLS.** TLS 1.2 or later (**PROPOSED** floor). The unit verifies the server against the root certificate provisioned at enrolment, never follows a redirect and uses no proxy from the environment.
4. **HTTP errors.** Every error answer of the platform carries the envelope of doc 06 section 6: `{"error":"<code>","message":"<text>","request_id":"<id>"}` with `Content-Type: application/json`. The unit reads at most 64 KiB of an answer (**PROPOSED**), uses the status and the `error` code, and never logs the body.
5. **Strict JSON.** Signed payloads and envelopes are JSON objects in UTF-8. A reader refuses unknown members, duplicate members and data after the object. Numbers that carry sizes or sequence numbers are integers between 0 and 2^53 - 1.
6. **Hashes.** SHA-256, written as 64 lowercase hexadecimal digits.
7. **Limits** are required configuration on both sides. The PROPOSED values in this document are the starting values; no built-in default exists in code.

## 3. C1: last will on the health topic

### 3.1 Choice

The edge form. The documents do not describe the will payload, but they do fix what the health topic carries: every message on the metadata bus is a Protocol Buffers message with `v` (doc 04 section 6, rule 1), and health is retained "so a new subscriber gets the last value at once" (doc 04 section 7.2). A zero-length payload is not a `Health` message, and a retained zero-length message removes the retained value in MQTT 5 (section 3.3.1.3 of the MQTT 5 standard), so a service that starts after a unit died would learn nothing about that unit. The edge form keeps both rules.

The mark that tells a will from a live message comes from doc 04 section 5: `uplink_state` = `down` means both channels, MQTT and video push, are down. A unit in that state cannot publish. A `Health` message with `uplink_state` = `down` that reaches a subscriber can therefore only have been published by the broker as the will.

### 3.2 Contract

**CONNECT of the unit** (MQTT 5):

| Field | Value | Status |
|-------|-------|--------|
| Will Flag | 1 | doc 11 EDGE-HL-03 |
| Will Topic | `site/{site_id}/edge/{edge_id}/health` | doc 04 section 2 |
| Will QoS | 0 | doc 04 section 7.2 |
| Will Retain | 1 | doc 04 section 7.2 |
| Will Delay Interval | absent (0) | **PROPOSED** |
| Other will properties | none | **PROPOSED** |
| Will Payload | `sitesafety.v1.Health`, see below | **PROPOSED** |

**Will payload.** A valid `Health` message (doc 04 section 5; `proto/sitesafety/v1/health.proto`):

| Field | Value in the will |
|-------|-------------------|
| `v` | 1 |
| `site_id`, `edge_id` | Equal to the topic |
| `ts` | UTC epoch milliseconds when the CONNECT packet was built. It is not the time of death |
| `uplink_state` | `down`. This is the will mark |
| `cameras` | One entry per configured camera, `stream_state` `down`, `inference_fps` 0, `last_frame_ts` and `dropped_frames` from the last health message or absent |
| Every other field | From the last health message published before the CONNECT, or empty before the first one |

**Rules for the unit.**

1. The unit must never publish a live health message with `uplink_state` = `down`. The MQTT session refuses it.
2. After every CONNACK the unit publishes a fresh health message at once (**PROPOSED**: within 1 second), retained, so the retained will is replaced.
3. A planned stop sends DISCONNECT with reason code 0x04 (Disconnect with Will Message), so the will is published for a planned stop as well (**PROPOSED**, kept from the edge).

**Retained flag.** The unit sets the retained flag on two kinds of topic only: its health topic (this contract) and the `timemap` topic of each of its cameras, `site/{site_id}/cam/{camera_id}/timemap` (doc 19 section 4.4; doc 04 section 7.2). The session refuses a retained publish on any other topic. The will stays on the health topic only.

**Rules for every central reader of health** (event service reachability, operations health bridge):

1. A health message that decodes, passes the identifier check against the topic and has `uplink_state` = `down` is the last will. The unit is unreachable for the event service and down for the operations bridge (reason last will) from the receipt time, until a health message that is not a will is received after it.
2. The rule holds for a retained will delivered on subscribe: a service that starts after the unit died marks it unreachable at once.
3. The `ts` of a will is never used for freshness or ordering. Order is by receipt time. A will and a live message received at the same instant: the will wins.
4. A zero-length payload on a health topic is not a will. It is counted and ignored. Operations use it only to remove the retained value of a retired unit.
5. A will that arrives after the unit has already reconnected (session takeover, a late broker) marks the unit down until its next health message, at most one health period. This is accepted.

### 3.3 Conformance vectors

| Id | Vector | Expected |
|----|--------|----------|
| LW-1 | Will built before any health: two configured cameras, empty versions | Decodes as `Health`; reader marks the unit unreachable |
| LW-2 | Will built from a last health with alarms and versions set | Same; alarms and versions kept |
| LW-3 | Live health with `uplink_state` `degraded`, received after LW-1 | Unit reachable again |
| LW-4 | LW-1 delivered with the retain flag on subscribe, no earlier message | Unit known and unreachable |
| LW-5 | Zero-length payload | Ignored and counted; state unchanged |
| LW-6 | Live health, then LW-1 with a `ts` older than the live message | Unit unreachable (order by receipt) |
| LW-7 | Unit side: publish a health with `uplink_state` `down` | Refused by the session |

## 4. C2: evidence upload

### 4.1 Choice

The platform form for the route, the hash header and the status table: it requires the length, checks limits before reading the body, refuses a second different file for the same event and kind, and takes identity only from the certificate. Both forms already used mutual TLS, accepted only the unit's own cameras, and had the hash computed on the unit and verified on receipt.

The clip media type is `video/mp2t`, **PROPOSED**. Doc 02 section 7.2 and EDGE-EV-09 require the clip to be cut from the encoded stream without re-encoding and hashed on the unit; no document fixes the container. The unit already cuts MPEG-TS; accepting it is a one-line change on the platform, while MP4 needs a new muxer on the unit. The only trace of MP4 in the documents is the example value `clip.mp4` in doc 04 section 4.1, which is an example of a reference and not a format rule. Browsers do not play MPEG-TS directly, so this choice has a cost on the viewing side: an open point (section 8).

### 4.2 Contract

**Request.**

```
PUT /v1/evidence/{event_id}/{kind}        over mutual TLS, to the evidence endpoint of the event service
Content-Type: image/jpeg                   kind = snapshot
Content-Type: video/mp2t                   kind = clip (PROPOSED)
Content-Length: <bytes>                    required; chunked uploads are refused
X-Content-SHA256: <64 lowercase hex>       SHA-256 computed on the unit when the file was created
body: the file bytes, exactly Content-Length of them
```

| Element | Rule | Status |
|---------|------|--------|
| `event_id` | 1 to 128 characters from `A-Z`, `a-z`, `0-9`, `-`, `_`. It becomes part of an object key | **PROPOSED** |
| `kind` | `snapshot` or `clip` | doc 11 section 6 |
| Size | 1 byte to the maximum of the kind. Maximum: snapshot 8 MiB, clip 256 MiB | **PROPOSED** values, required configuration on both sides |
| Other headers | The unit sends none of `X-Camera-Id`, `X-Edge-Id`, `X-Ts-From`, `X-Ts-To`. The platform ignores unknown headers | **PROPOSED** |
| Identity | Certificate common name = `edge_id`; the unit must be active; the event's `site_id` and `camera_id` must belong to the unit | - |
| Concurrency | One upload per event and kind at a time on the unit | **PROPOSED** |

**Answers and what the unit does.** The class decides the unit's behaviour; "final" means no retry, an error log with `event_id`, `kind`, status and code, and the file kept on the unit.

| Status | `error` code | Meaning | Unit class |
|--------|--------------|---------|------------|
| 201 | none; body `{"ref","sha256","size"}` | Stored now | Confirmed |
| 200 | none; same body | The same bytes were stored before | Confirmed |
| 400 | `invalid_request` | Malformed path or header, empty or truncated body | Final |
| 403 | `not_authorized` | Unit unknown or revoked, or not the event's unit | Final |
| 404 | `event_unknown` | The event has not reached the event service yet | Retry |
| 404 | any other code | Wrong path or endpoint | Final |
| 409 | `conflict` | Another file is already stored for this event and kind | Final; the stored file stays |
| 411 | `invalid_request` | No `Content-Length` | Final |
| 413 | `invalid_request` | Larger than the maximum of the kind | Final |
| 415 | `invalid_request` | Wrong `Content-Type` for the kind | Final |
| 422 | `hash_mismatch` | The body does not hash to the header; nothing stored | Hash again; if the file is unchanged retry once at once, else final. Both give-ups raise alarm `EVIDENCE_HASH_MISMATCH` (**PROPOSED**, kept from the edge) |
| 408, 429, 500 to 599 | any (`busy` with 503) | Temporary | Retry |
| Network or TLS error | | | Retry |
| Any other status, any redirect | | | Final |

**Retry rules for the unit** (**PROPOSED**):

1. Retries use the unit's exponential backoff (initial value, maximum and attempts per delivery are required configuration). `Retry-After` may be honoured up to the backoff maximum and may be ignored.
2. An item in the retry class goes back to the store-and-forward buffer when its attempts are used up (class B for a snapshot, class C for a clip).
3. `event_unknown` is retried for at most 24 hours after the first attempt (**PROPOSED** value, required configuration), then it is final.
4. One item that keeps failing must not stop the items behind it: after its attempts for one pass the unit moves on to the next item and comes back later. The same holds for class D and the class E permit.
5. A file is never removed from the unit before a confirmed answer.

### 4.3 Conformance vectors

Each vector is a request (path, headers, body bytes) and the expected status and `error` code. The platform runs them against the handler; the unit side runs them against its stand-in and checks the class its uploader takes.

| Id | Vector | Expected |
|----|--------|----------|
| EV-1 | Snapshot, 3 bytes `abc`, header `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`, event known | 201, body `sha256` equal, `size` 3 |
| EV-2 | EV-1 again | 200 |
| EV-3 | EV-1 path with another body and its correct hash | 409 `conflict`; unit: final |
| EV-4 | Correct request for an event not yet known | 404 `event_unknown`; unit: retry |
| EV-5 | Old edge path `/evidence/v1/events/{event_id}/snapshot` | 404 `not_found`; unit: final |
| EV-6 | Body that does not match the header | 422 `hash_mismatch`; unit: hash again, retry once |
| EV-7 | Clip with `Content-Type: video/mp4` | 415 |
| EV-8 | Clip with `Content-Type: video/mp2t` | 201 |
| EV-9 | No `Content-Length` (chunked) | 411 |
| EV-10 | `Content-Length` one byte above the maximum | 413, body not read |
| EV-11 | Event of a camera of another unit | 403 `not_authorized`, audit record |
| EV-12 | Revoked unit | 403 |
| EV-13 | Every upload slot in use | 503 `busy`; unit: retry |
| EV-14 | `event_id` with a `/` or longer than 128 characters | 400 or 404 from the router; unit: final |
| EV-15 | Uppercase hash header | Accepted by the platform; the unit never sends it |

## 5. C3: device management pull and signed items

### 5.1 Choice

The platform routes and envelope. The signature covers the exact payload bytes with the kind as a domain separator, parsing is strict (unknown and duplicate members refused), and one request returns one self-contained signed object with an ETag. The documents fix only "signed, versioned, pulled over outbound mutual TLS, previous version kept, rollback" (doc 02 section 10; EDGE-MG-01 to MG-06).

Four points come from outside the platform form:

1. **Replay protection is added (PROPOSED).** Neither form had it. Each signed payload now names the unit and carries a sequence number; a rollback is a new signed assignment.
2. **Artifacts are served by device management over mutual TLS**, not by short-lived addresses of the object store. Management traffic is outbound mutual TLS to the device management service, and the edge-facing endpoint in the ingest zone belongs to device management, not to the object store.
3. **The trust store with kinds is kept from the edge.** It lets the alert policy be signed by its own key, which is the more secure form.
4. **The alert policy and configuration bodies are the edge file format.** Validation exists once, in `edge-config-check`, with unknown fields refused; the platform's structures are declared minimal and left to this specification.

### 5.2 Routes

All routes are on the device listener of device management: mutual TLS, common name = `edge_id`, certificate serial equal to the one registered at enrolment, unit active.

| Route | 200 answer | Other answers |
|-------|------------|---------------|
| `GET /v1/device/policy` | Envelope of kind `alert_policy` | See below |
| `GET /v1/device/config` | Envelope of kind `config` | |
| `GET /v1/device/manifest` | Envelope of kind `manifest` | |
| `GET /v1/device/artifacts/{sha256}` | The artifact bytes, `Content-Type: application/octet-stream`, `Content-Length` equal to the manifest `size`, `ETag` = the quoted `sha256` | 404 `not_found` when the hash is not in the manifest assigned to this unit |

Rules for the three envelope routes:

- 200: `Content-Type: application/json`, body = the envelope bytes, `ETag` = the quoted lowercase hexadecimal SHA-256 of the envelope bytes, `Cache-Control: no-store`.
- `If-None-Match` equal to the ETag: 304 with no body. The unit sends the ETag of the last envelope it accepted or refused for good, so an unchanged assignment costs no transfer.
- 404 `not_found`: nothing of this kind is assigned. The unit keeps what it runs. For the alert policy on a unit that never had one this is the `NO_VALID_ALERT_POLICY` state (EDGE-AL-11).
- 403 `not_authorized`: unknown or revoked unit, or another certificate serial. The unit keeps what it runs and logs an error.
- 5xx, 429, network or TLS error: the unit tries again at the next poll.
- The route `GET /v1/device/artifacts` (list with download addresses) is removed.

The unit polls the three envelope routes every poll period (required configuration, "to be set"), in the order configuration, alert policy, manifest, and applies them in that order: the alert policy is validated against the active configuration (EDGE-AL-10), and software comes last because it restarts the processes.

| Limit | Value | Status |
|-------|-------|--------|
| Envelope size | At most 1 MiB | **PROPOSED** |
| Artifact size | At most 4 GiB; the object store limit of the platform is 5 GiB | **PROPOSED**, required configuration |
| Unpacked size of an archive | Required configuration on the unit | "to be set" |
| Range requests | Not used in version 1; an interrupted download starts again | **PROPOSED** |

### 5.3 Envelope

```json
{"kind":"<kind>","kid":"<key id>","alg":"Ed25519","payload":"<base64>","sig":"<base64>"}
```

| Member | Rule |
|--------|------|
| `kind` | `alert_policy`, `config` or `manifest`; must equal the kind of the route |
| `kid` | 1 to 64 characters from `A-Z`, `a-z`, `0-9`, `.`, `_`, `-` |
| `alg` | Exactly `Ed25519` |
| `payload` | The payload bytes in base64, standard alphabet with padding (RFC 4648 section 4); not empty |
| `sig` | The 64-byte signature in the same base64 |

The object has exactly these five members, each once. `kid` and `alg` are not signed.

**Signature input.** Ed25519 (RFC 8032, pure Ed25519, no context) over the byte string

```
"site-safety-envelope-v1" 0x0A  kind  0x0A  payload-bytes
```

where `kind` is the ASCII text of the `kind` member and `payload-bytes` are the decoded bytes of `payload`, unchanged. The verifier never re-serialises the payload: it verifies the bytes it received and only then parses them. All of this is **PROPOSED**; the algorithm, Ed25519, is decided.

**Example (vector EN-1).** Key: the first test key of RFC 8032 section 7.1, public key `d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a` (base64 `11qYAYKxCrfVS/7TyWQHOg7hcvPapiMlrwIaaPcHURo=`). This key is public test material and must never be in a trust store outside tests.

Payload, 282 bytes, one line:

```json
{"site_id":"site-017","edge_id":"site-017-edge-02","seq":7,"version":"rel-2026.12.1","created_at":"2026-12-06T00:00:00Z","artifacts":[{"kind":"model","name":"ppe-det","version":"ppe-det-2026.11","sha256":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad","size":3}]}
```

Signature input: 315 bytes, SHA-256 `73d46c4539512f053cfc4c26a3052b6cd06f757d5bf4ba18f115e1a0ff3dd7e2`. Signature (hexadecimal):

```
5a21f96b1b2add9d975e9deb2a136f21d2d23d49fc1eaa9451447de0545622279e7e7de0c0531d4bc9e2779af2de567e21468c043a8422f8d59a811c73e98e08
```

Envelope, one line; its SHA-256, the ETag value, is `1a2c1a251c24f6f7a93f0215a85d475909113b3064fd9d0841ab8efff57508bd`:

```json
{"kind":"manifest","kid":"test-rfc8032-1","alg":"Ed25519","payload":"eyJzaXRlX2lkIjoic2l0ZS0wMTciLCJlZGdlX2lkIjoic2l0ZS0wMTctZWRnZS0wMiIsInNlcSI6NywidmVyc2lvbiI6InJlbC0yMDI2LjEyLjEiLCJjcmVhdGVkX2F0IjoiMjAyNi0xMi0wNlQwMDowMDowMFoiLCJhcnRpZmFjdHMiOlt7ImtpbmQiOiJtb2RlbCIsIm5hbWUiOiJwcGUtZGV0IiwidmVyc2lvbiI6InBwZS1kZXQtMjAyNi4xMSIsInNoYTI1NiI6ImJhNzgxNmJmOGYwMWNmZWE0MTQxNDBkZTVkYWUyMjIzYjAwMzYxYTM5NjE3N2E5Y2I0MTBmZjYxZjIwMDE1YWQiLCJzaXplIjozfV19","sig":"WiH5axsq3Z2XXp3rKhNvIdLSPUn8HqqUUUR94FRWIieefn3gwFMdS8nid5ry3lZ+IUaMBDqEIvjVmoEcc+mOCA=="}
```

The values were computed for this document with an independent Ed25519 implementation and checked by verification.

### 5.4 Signed payloads

Every payload is one JSON object (section 2 rule 5). Three members are common to all kinds (**PROPOSED**):

| Member | Type | Rule |
|--------|------|------|
| `site_id` | string | The unit's site |
| `edge_id` | string | The unit the payload was signed for. An envelope is signed for one unit |
| `seq` | integer | Assignment sequence number, 1 or more (section 5.5) |

**Kind `alert_policy`.**

| Member | Type | Rule |
|--------|------|------|
| `alert_policy_version` | string | The value the unit reports in health (doc 04 section 5). **PROPOSED** form `{site_id}-ap-{n}`, n = 1, 2, ... per site |
| `policy` | object | The alert policy in the edge file format (`alert-policy.json`, format `json-v1`). Its `version` member must equal `alert_policy_version` |

The payload carries no author or approver (the policy on the unit holds no personal data). Only an approved version is ever signed.

**Kind `config`.**

| Member | Type | Rule |
|--------|------|------|
| `version` | string | Configuration version (version rule below) |
| `config` | object | The unit configuration in the edge file format (`edge-config.json`, format `json-v1`). `config.unit.site_id` and `config.unit.edge_id` must equal the common members. Rules are part of this object (`config.rules`); there is no separate `rules` item |

The backfill rate limit that device management sets per unit (doc 02 section 8) is `config.unit.backfill_rate_bytes_per_s`, in bytes per second (**PROPOSED** name and unit, from the edge).

**Kind `manifest`.**

| Member | Type | Rule |
|--------|------|------|
| `version` | string | Manifest version |
| `created_at` | string | RFC 3339 time in UTC |
| `artifacts` | array | At most one entry of each kind; at least one entry |
| `artifacts[].kind` | string | `model` or `software` (**PROPOSED**: configuration and rules are not artifacts) |
| `artifacts[].name` | string | 1 to 128 characters, for people |
| `artifacts[].version` | string | Reported in health as `model_version` or `sw_version` |
| `artifacts[].sha256` | string | Hash of the artifact bytes |
| `artifacts[].size` | integer | 1 to the artifact size limit |

`min_previous_version` is not part of version 1: no order is defined on version strings, and `seq` already prevents an unintended downgrade. A manifest that carries it is refused as an unknown member.

**Version strings** (**PROPOSED**): 1 to 64 characters from lowercase letters, digits, `.`, `_` and `-`, starting with a letter or a digit. The examples of doc 04 section 5 (`1.4.2`, `ppe-det-2026.11`, `site-017-ap-12`) fit. The edge version store must accept `.` in a version name.

**Artifacts** (**PROPOSED**, kept from the edge): a `model` or `software` artifact is an uncompressed tar archive holding only directories and regular files, with no absolute path, no `..` element, no link, no device and no duplicate entry. Its integrity comes from the signed manifest: the unit checks the size, then the SHA-256, before it unpacks anything.

### 5.5 Verification on the unit and the sequence rule

For every envelope the unit runs these steps in order and stops at the first failure. A refusal never changes what the unit runs.

| Step | Check | Refusal reason (**PROPOSED** log value) |
|------|-------|------------------------------------------|
| 1 | Body at most the envelope limit; strict envelope form; `alg` | `envelope_malformed` |
| 2 | `kind` equals the route | `kind_mismatch` |
| 3 | `kid` is in the trust store | `unknown_kid` |
| 4 | The key is allowed for this kind | `key_not_allowed` |
| 5 | The Ed25519 signature verifies over the signature input | `bad_signature` |
| 6 | The payload parses strictly and has the members of its kind | `payload_malformed` |
| 7 | `site_id` and `edge_id` equal the unit's identity | `wrong_unit` |
| 8 | Sequence rule, below | `replayed` |
| 9 | Kind checks: `edge-config-check` for configuration and policy (the policy against the active configuration); for each manifest artifact that is not installed: download, size, SHA-256, archive rules | `validation_failed`, `artifact_too_large`, `artifact_size_mismatch`, `artifact_digest_mismatch` |
| 10 | Install, switch, self-check; automatic local rollback on failure (doc 11 section 10) | Alarm `ROLLBACK_DONE` |

**Sequence rule** (**PROPOSED**).

1. Device management takes a new `seq` whenever the assignment of a kind to a unit changes, including a rollback by an operator or by a halted rollout. `seq` is strictly increasing per unit and kind; one counter per kind for the whole deployment is enough. Device management stores `seq` with the assignment, so the envelope of one assignment is the same bytes on every pull and the ETag is stable.
2. The unit stores, per kind, the highest `seq` it accepted at step 8 and the SHA-256 of that envelope, on disk, written before the installation starts.
3. An envelope with `seq` lower than the stored one is refused. An envelope with the same `seq` must be the same bytes, else it is refused. An envelope with a higher `seq` goes on.
4. A unit with nothing stored for a kind accepts any `seq`.
5. A rollback is an ordinary new assignment that names an earlier version. When that version is still on the unit with the same content, the unit switches to it without a download. The unsigned `rollback` list of the edge form does not exist.
6. A `seq` whose installation failed (validation, or self-check with automatic rollback) is remembered and not installed again while device management keeps offering it.

What the sequence rule does not cover: a server that keeps answering with the current envelope and hides a newer one. That needs the mutual TLS channel to be broken and is out of scope of version 1.

### 5.6 Trust store on the unit

The unit keeps a trust store of Ed25519 public keys, installed at enrolment. Each key is listed with its `kid` and with the envelope kinds it may verify, and verifies an envelope only for those kinds, so the alert policy can be signed by a key of its own. During a key rotation the store holds the old and the new key. How signing keys are held and approved on the central side is part of the security design and is not described here.
### 5.7 Conformance vectors

| Id | Vector | Expected on the unit |
|----|--------|----------------------|
| EN-1 | The envelope of section 5.3 with the test key allowed for `manifest` | Signature verifies; payload parses |
| EN-2 | EN-1 with one payload byte changed | `bad_signature` |
| EN-3 | EN-1 with `kind` changed to `config`, payload unchanged | `bad_signature` (the kind is signed) |
| EN-4 | EN-1 fetched from `/v1/device/config` | `kind_mismatch` |
| EN-5 | EN-1 with a sixth member, with a duplicate member, with data after the object | `envelope_malformed`, three cases |
| EN-6 | EN-1 with `alg` `ed25519` in lowercase | `envelope_malformed` |
| EN-7 | EN-1 with a `kid` not in the trust store | `unknown_kid` |
| EN-8 | EN-1 with a trust store that allows the key only for `alert_policy` | `key_not_allowed` |
| EN-9 | A validly signed payload with `edge_id` of another unit | `wrong_unit` |
| EN-10 | A validly signed payload with an unknown member | `payload_malformed` |
| EN-11 | `seq` 7 accepted, then `seq` 6 | `replayed` |
| EN-12 | `seq` 7 accepted, then the same bytes again | Accepted, nothing done |
| EN-13 | `seq` 7 accepted, then `seq` 7 with other bytes | `replayed` |
| EN-14 | `seq` 8 naming the version active before `seq` 7 | Rollback without a download |
| EN-15 | An artifact one byte longer than `size`; an artifact with the right size and another hash | `artifact_size_mismatch`; `artifact_digest_mismatch`; nothing unpacked |
| EN-16 | A tar archive with a `..` path, with a symbolic link | `validation_failed` |
| EN-17 | `If-None-Match` with the current ETag | 304 from the platform |
| EN-18 | Nothing assigned; revoked unit; another certificate serial | 404; 403; 403 |
| EN-19 | `GET /v1/device/artifacts/{sha256}` for a hash outside the unit's manifest | 404 |

The platform side of each vector: the signer produces EN-1 byte for byte from the test key and the payload (Ed25519 is deterministic), and the handler gives the listed status.

## 6. C4: device certificate profile and enrolment

### 6.1 Choice

The platform form of the URI. The certificate must name `edge_id` and `site_id`; both forms did, with equal security. The issuer takes the names from the approved asset record, never from the request, and the form matches the other names of the system (`site-safety-envelope-v1`).

### 6.2 Contract

**Device certificate** (leaf):

| Element | Rule | Status |
|---------|------|--------|
| Subject common name | `edge_id`. It is the broker login and the identity on every mutual TLS endpoint | **PROPOSED** (both sides) |
| Subject alternative name | Exactly one URI, `urn:site-safety:edge:{site_id}:{edge_id}`; no DNS, IP or e-mail name | **PROPOSED** |
| Public key | ECDSA P-256. Ed25519 is accepted by the platform; any other key is refused. The key is made on the unit and never leaves it | algorithm **PROPOSED** |
| Extended key usage | Must contain client authentication. **PROPOSED**: only client authentication | **PROPOSED** |
| Validity | Required configuration of device management | "to be confirmed" |
| Serial | Recorded by device management at issue; the device routes accept only this serial | **PROPOSED** |
| Chain | PEM, leaf first, then intermediates; must verify against the root provisioned on the unit | |

Reading the URI, on both sides: the text after the prefix `urn:site-safety:edge:` holds exactly one `:`; the part before it is `site_id`, the part after it `edge_id`; both follow doc 04 section 2; `edge_id` equals the common name.

**Certificate request:** PKCS#10, one PEM block `CERTIFICATE REQUEST`, at most 16 KiB (**PROPOSED**), self-signature valid, subject common name = `edge_id`, exactly one URI name equal to the URI above, no other names.

**Enrolment** takes place in a controlled place before the unit ships: the unit makes its key and the certificate request, an operator approves the request against the asset record, and the issued chain is installed on the unit. The enrolment interface itself is not part of this document.
**Checks by the unit at installation**: the certificate key is the device key; common name and URI equal the request; the chain verifies to the provisioned root for client authentication.

### 6.3 Conformance vectors

| Id | Vector | Expected |
|----|--------|----------|
| CP-1 | Certificate request made on the unit for `site-017` and `site-017-edge-02` with a fixed P-256 test key | Accepted by the issuer; after approval the issued certificate has the common name and the one URI of section 6.2 |
| CP-2 | The certificate of CP-1, issued by a test certificate authority | Accepted by the unit at installation |
| CP-3 | A certificate with the URI `urn:sitesafety:edge:site-017:site-017-edge-02` | Refused by the unit |
| CP-4 | A request with a DNS name; with two URIs; with an RSA key | 400 on submit |
| CP-5 | A certificate whose URI names another `site_id` than the request | Refused by the unit |
| CP-6 | A certificate without the client authentication usage | Refused by the unit |
| CP-7 | A URI with three identifiers (`a:b:c` after the prefix) | Refused on both sides |

## 7. C5: conformance vectors and acceptance tests

1. **One set of vectors** (**PROPOSED**): the vectors of sections 3.3, 4.3, 5.7 and 6.3 are kept as files (request and answer descriptions in JSON, binary payloads, the test trust store and the test keys). Each implementation holds a byte-identical copy, checked by hash in its verification run.
2. **Central side**: every vector with a central side runs against the real handler or reader.
3. **Unit side**: every vector with a unit side runs against the real client code. Simulator stand-ins are built from this document and must pass the central expectations of the same vectors, so a stand-in cannot drift from the contract.
4. **Acceptance tests** that have run only against stand-ins are marked "passed against stand-ins only" until they run against the real central services and the real broker.

## 8. Open items

| No. | Item |
|-----|------|
| 1 | The values marked PROPOSED in sections 3 to 6, above all the size limits and the 24 hour bound of `event_unknown` |
| 2 | Delivery of a new trust store to units in the field (key rotation). Until defined, the trust store installed at enrolment must already hold the next key |
| 3 | Certificate renewal before expiry, and the validity itself ("to be confirmed"; doc 11 section 15) |
| 4 | The health message has no field for the configuration version (doc 04 section 5), so a rollout of kind `config` cannot be observed the way software, model and policy rollouts are. A new optional field needs doc 04 first |

## 9. Related documents

- [02. Edge AI unit](02-edge-ai-unit.md), sections 7.2, 8, 9 and 10
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md), sections 2, 4.2, 5, 6 and 7.2
- [06. Integration interfaces](06-integration-interfaces.md), section 6
- [11. Edge AI solution](11-edge-ai-solution.md), sections 2, 6, 10, 13, 14 and 15
- [12. Consumer interface specification](12-consumer-interface-specification.md), section 7 (payload encoding)
- [Message contract files](../../proto/sitesafety/v1/)
