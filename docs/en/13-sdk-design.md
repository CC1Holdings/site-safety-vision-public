# 13. SDK design

## Purpose

This document is the design of the consumer SDKs that implement [12. Consumer interface specification](12-consumer-interface-specification.md). It describes the behaviour of the SDKs: public API shape, internal components, state machines, algorithms, error model, security rules and test strategy. It is written for the engineers who build the SDKs and for the engineers of the first consuming system, the web application "công trường số" (React frontend and Node.js TypeScript backend, both receiving the feed). It is precise enough that the TypeScript and Go SDKs, built from it by different people, behave the same way; where a rule could be read two ways, this document picks one and says so.

Relation to other documents:

- Doc 12 owns the wire contract: topics, CONNECT fields, token handling, reason codes, gap rules, request and response, limits and the conformance checklist (CI-01 to CI-49). This document does not restate it; it cites the section or the CI item for every protocol rule. **On a conflict about the wire contract, doc 12 wins.**
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md) owns the message fields (sections 3 and 4), versioning (section 6), overlay synchronisation (section 8), rendering (section 9) and playback (section 10).
- [06. Integration interfaces](06-integration-interfaces.md) owns the logical operations (section 5), the error names (section 6) and the profile A integration steps (section 9).

Facts decided by the owner and taken as given here:

- SDKs are delivered in TypeScript (one package; browsers over MQTT 5 on WebSocket with TLS, Node.js over MQTT 5 on TCP with TLS) and in Go (MQTT 5 on TCP with TLS).
- They live in a separate repository, `site-safety-sdk`, which is not part of this public subset.
- They are verified against a simulator that publishes sample messages through a local MQTT 5 broker, because no deployed platform has been tested against them yet.
- Detections are QoS 0 and events QoS 1; missed detections are found by `frame_seq` gaps and read back from the metadata store by MQTT 5 request and response.
- The browser never holds the consumer's server-side credential: the consumer backend requests a short-lived metadata token and hands it to the browser.

Rules used in this document:

- Every doc 12 "to be set" value the SDK needs in order to act (timers, counts, fractions) is a required option **with no built-in default**. Values that only bound what the SDK sends (Receive Maximum, Maximum Packet Size, Topic Alias Maximum, Client Identifier length, concurrent requests) are optional; when unset, the MQTT 5 default applies and no check is made (SD-11).
- Everything doc 12 marks **PROPOSED** is implemented behind the same **PROPOSED** label in the SDK source (one module per language holds the proposed topic names, property rules and status values, so a change after owner confirmation touches one place). Where this document takes a default while an owner question is open, the default is also labelled **PROPOSED** and the question is listed in section 13.2.
- Where the SDK itself must choose (library, layout, API names), the choice and its reason are stated where it is made and listed in section 13.1 with an id SD-nn.
- The two languages expose the same capabilities under the names of the equivalence table in section 4.6. Only the overlay helper and the React hooks are TypeScript only.

## 1. Scope and non-goals

### 1.1 What the SDKs do

| Capability | Doc 12 source |
|------------|---------------|
| Obtain a token from the application through a token provider callback, connect, renew before expiry, reconnect | Sections 4, 5.1, 5.2, 5.5, 12 |
| Subscribe to detections and events per camera or by wildcard, and unsubscribe | Sections 6.1 to 6.3 |
| Decode `Detection`, `ViolationEvent` and `StoredDetectionsResponse` into typed values | Sections 7, 8.1 to 8.7 |
| Keep one state per event and deliver only newer revisions; apply request-time event filters on the client | Section 9.2 |
| Report that events may have been missed and run the application's catch-up | Sections 5.5, 12.4, CI-48 |
| Detect `frame_seq` gaps per camera and, when enabled, fill them from the metadata store | Section 10 |
| Read stored detections for a range, with paging and chunking hidden from the application | Sections 8.6, 8.7, 10.2 |
| Report connection state, subscription state, errors and per-camera counters | Sections 12, CI-39 |
| Browser only: a time-indexed buffer per camera for overlay matching | Section 11; doc 04 section 8.1 |

### 1.2 Non-goals

- **No video.** The SDKs do not open, play, decode or record video, and do not call the stream access service for video sessions (doc 12 section 1.2; doc 06 section 4).
- **No HTTP API client.** The SDKs make no HTTP request to the platform. The token request, "List cameras", "Fetch event", event polling and webhooks stay with the application (doc 12 section 1.4). The only bridges are the token provider callback (section 3.2) and the event catch-up callback (section 3.6), both implemented by the application.
- **No drawing.** The overlay helper returns boxes in normalised coordinates; coordinate mapping, letterboxing and box styles stay in the application (doc 04 section 9).
- **No SEI parsing.** The SEI layout and UUID are not fixed (doc 12 section 11, open point); reading the capture time of the displayed frame is left to the player integration (section 7).
- **No publishing** other than stored-detection requests (doc 12 section 1.2, CI-11). The SDKs never publish a will message (CI-38).
- **No health, command, edge log or backfill messages.** The SDKs do not generate code for `health.proto`, `command.proto` or `edge_log.proto` and never subscribe to those topics (doc 12 sections 1.3 and 13, CI-10).

### 1.3 What the browser build may and may not do

| May | May not |
|-----|---------|
| Connect over MQTT 5 on WebSocket with TLS only | Open TCP connections, or offer any unencrypted transport (CI-01) |
| Receive a token, subject, expiry, lifetime and `cid_prefix` from the application's token provider | Accept, hold or ask for a client credential (CI-06) |
| Keep the token in memory for the life of the connection | Write the token to `localStorage`, `sessionStorage`, IndexedDB or a cookie (CI-42), or put it in the URL, query string or sub-protocol (CI-41) |
| Connect with Clean Start 1 and Session Expiry Interval 0 | Use a persistent session (CI-07); the option is refused at run time |
| Ask the application for events since its last known state after every (re)subscription | Call the platform's event list operation itself (doc 12 section 5.5) |
| Use the overlay helper and the React hooks | Import Node.js built-in modules (section 3.8) |

## 2. Repository layout of `site-safety-sdk`

### 2.1 Layout

```text
site-safety-sdk/
  proto/sitesafety/v1/        byte-identical copy of the six .proto files
  proto/SOURCE                origin repository, commit and SHA-256 of each copied file
  buf.yaml, buf.gen.yaml      lint, breaking-change check and code generation for both languages
  api-map.yaml                TypeScript name to Go name for every public item (section 4.6); checked in CI
  ts/                         TypeScript package (browser and Node.js)
    src/core/                 session, registry, codec, sequencer, gap filler, query, events, errors, clock, log
    src/transport/            WebSocket transport (browser and Node.js), TCP transport (Node.js only)
    src/overlay/              overlay buffer (browser use; no DOM access)
    src/react/                optional React hooks
    src/testing/              test-only entry: fake clock, seeded random, createClient that accepts them
    src/gen/                  generated code, internal, never exported
    src/index.browser.ts      browser entry point
    src/index.node.ts         Node.js entry point
    test/                     unit tests, vector runner, simulator integration tests, browser tests
  go/                         Go module example.com/site-safety-sdk/go
    sitesafetyv1/             generated code; path fixed by go_package (doc 12 section 13)
    sitesafety/               public API
    internal/                 session, registry, codec, sequencer, gap filler, query, events
    internal/testhooks/       fake clock and seeded random for the module's own tests
  simulator/                  Go program: embedded MQTT 5 broker, publisher, store stand-in, token stand-in
    scenarios/                scenario scripts (section 10.3)
  conformance/
    vectors/                  binary payloads and expected decoded values, shared by both languages
    sequences/                sequencer and gap-filler input sequences and expected effects, shared by both languages
    rules/                    rule data files (event filters, endpoints, Server References), shared by both languages
    gen/                      Go generator for the vectors, sequences and rule files
  examples/
    react-viewer/             React frontend: token from its backend, tiles, overlay buffer, events panel
    node-backend/             Node.js backend: token provider with the client credential, browser token endpoint, event catch-up endpoint, gap-filled detections
    go-consumer/              Go backend consumer with gap filling
```

### 2.2 The proto copy and how it stays in step

The `.proto` files in `site-safety-vision/proto/sitesafety/v1/` are copied without change into `proto/sitesafety/v1/`. All six files are copied so the copy can be compared byte for byte with its source; code is generated only for `detection.proto`, `event.proto` and `query.proto` (doc 12 section 13).

- `proto/SOURCE` names the source repository, the commit the copy was taken from and the SHA-256 of each file. A sync script refreshes the copy and this file; it is the only way the copy changes.
- CI checks that each file's SHA-256 equals `proto/SOURCE`, runs `buf lint`, and runs `buf breaking` against the copy of the last SDK release. A breaking change fails the build unless the release is planned as a schema version change (section 12).
- Which repository is the source of the `.proto` files (this repository or the edge software repository) is an owner question (doc 12, open points). `proto/SOURCE` records whichever source is in force; the check is the same.

### 2.3 Build and generated-code policy

- Generation uses `buf generate` with `protoc-gen-es` (TypeScript) and `protoc-gen-go` (Go) (SD-03, SD-04, SD-06).
- Generated code is committed in both languages. CI regenerates and fails on any difference (SD-34). Reason: Go consumers cannot run the generator when they fetch the module, and committed code makes generated changes visible in review.
- Generated types are an internal layer. The public API exposes hand-written types in both languages (SD-07), because the public values differ from the wire values: `bbox` is decoded to 0..1 (CI-16), 64-bit integers are range-checked in TypeScript (CI-18), and absent fields must be distinct from zero (CI-17).
- In Go, the generated package `sitesafetyv1` is importable because its path is fixed by `go_package`, but it is not part of the supported API and carries a package comment saying so.

## 3. Public API, TypeScript

Package name `@example/site-safety-sdk`, published to the GitHub Packages npm registry of the organisation (SD-42). Names below are the API; bodies are omitted.

### 3.1 Client construction and options

```ts
import { createClient } from "@example/site-safety-sdk";

const client = createClient({
  endpoint: "wss://…",            // from onboarding or the grant; never hard-coded (doc 12 section 3)
  tokenProvider,                  // section 3.2
  timing: { … },                  // required group, see the table
  gapFill: { … },                 // optional group; when present all its fields are required
  eventRetentionMs,               // required when events are subscribed
  // optional: instance, useGrantEndpoints, allowedRedirectHosts, tls, persistentSession,
  // receiveMaximum, maximumPacketSize, topicAliasMaximum, maxClientIdLength,
  // maxConcurrentRequests, staleDetectionMs, eventCatchUp, logger, metrics
});
```

Every option, its Go name and its rule. "Required" means `createClient` and `NewClient` fail with `ConfigError` when it is missing; the SDK holds no default for it.

| TypeScript option | Go field or option | Required | Source and rule |
|-------------------|--------------------|----------|-----------------|
| `endpoint` | `Config.Endpoint` | Yes | Doc 12 section 3. Scheme `wss://` (browser) or `mqtts://` or `wss://` (Node.js, Go: `mqtts://` only); other schemes refused (CI-01). Grammar (**PROPOSED**, SD-28): `mqtts://host:port` with the port required (doc 12 section 3 sets no default), 1 to 65535, and no path, not even `/`; `wss://host[:port]/path` with the port optional and a path allowed; host one or more of `a-z`, `0-9`, `.`, `-`, or a bracketed IPv6 literal, upper case refused; user information, query (even an empty `?`) and fragment refused |
| `tokenProvider` | `Config.Tokens` | Yes | Section 3.2 |
| `timing.keepAliveS` | `Config.Timing.KeepAlive` | Yes | Doc 12 section 4.2, to be set; Server Keep Alive from CONNACK wins |
| `timing.renewAtFraction` | `Config.Timing.RenewAtFraction` | Yes | Doc 12 section 5.5, to be set; greater than 0 and less than 1 |
| `timing.backoff.baseMs`, `.capMs`, `.resetAfterMs` | `Config.Timing.Backoff.Base`, `.Cap`, `.ResetAfter` | Yes | Doc 12 section 12.4, to be set |
| `timing.request.requestTimeoutMs` | `Config.Timing.Request.RequestTimeout` | Yes | Doc 12 section 10.2 (Message Expiry Interval), to be set |
| `timing.request.firstChunkTimeoutMs` | `Config.Timing.Request.FirstChunkTimeout` | Yes | Doc 12 section 10.2, to be set. Refused when lower than `requestTimeoutMs` rounded up to whole seconds (**PROPOSED**, owner question OQ-2) |
| `timing.request.interChunkTimeoutMs` | `Config.Timing.Request.InterChunkTimeout` | Yes | Doc 12 section 10.2, to be set |
| `timing.request.maxConsecutiveFailures` | `Config.Timing.Request.MaxConsecutiveFailures` | Yes | Doc 12 section 10.2, to be set |
| `timing.lateStreakLimit` | `Config.Timing.LateStreakLimit` | Yes | Doc 12 section 10.1 row 5, to be set |
| `gapFill.firstDelayMs`, `.repeatEveryMs`, `.maxGapAgeMs` | `WithGapFill(GapFill{FirstDelay, RepeatEvery, MaxGapAge, …})` | When gap filling is used | Doc 12 section 10.1, to be set |
| `gapFill.pageLimit` | `GapFill.PageLimit` | When gap filling is used | Doc 12 sections 8.6 and 10.1 |
| `gapFill.maxRangeMs`, `.maxRangesPerGap` | `GapFill.MaxRange`, `GapFill.MaxRangesPerGap` | When gap filling is used | Doc 12 sections 10.1 and 14 (maximum range length, and maximum number of ranges per gap, both to be set); a gap whose read range is longer than `maxRangeMs × maxRangesPerGap` is never read (section 5.8, **PROPOSED**) |
| `gapFill.maxOpenGaps` | `GapFill.MaxOpenGaps` | When gap filling is used | SDK bound, section 5.8 (SD-65) |
| `eventRetentionMs` | `WithEventRetention(d)` | When events are subscribed | Section 3.6; `Infinity` (Go: `sitesafety.KeepAllEvents`) keeps everything and must be given explicitly (SD-16) |
| `instance` | `WithInstance(s)` | No (yes with `persistentSession`) | Doc 12 section 4.2 character set. When omitted: 12 lowercase hex characters from the random source |
| `useGrantEndpoints` | `WithGrantEndpoints()` | No | Section 3.2 (**PROPOSED**, doc 12 sections 3 and 5.2) |
| `allowedRedirectHosts` | `WithAllowedRedirectHosts(...string)` | No; empty by default | Section 5.2, Server Reference (**PROPOSED**, OQ-3) |
| `tls: { ca, minVersion }` | `WithTLS(TLSOptions{RootCAs, MinVersion})` | No | Node.js and Go only; section 9.2. Go: a `MinVersion` below TLS 1.2 or above TLS 1.3 is a `ConfigError` |
| `persistentSession: { sessionExpiryS }` | `WithPersistentSession(d)` | No | Node.js and Go only; refused in the browser (CI-07). Doc 12 section 4.2, to be set |
| `receiveMaximum`, `maximumPacketSize`, `topicAliasMaximum` | `WithConnectLimits(receiveMaximum, maximumPacketSize, topicAliasMaximum)` | No | Doc 12 section 4.2; omitted from CONNECT when unset (CI-36, SD-27) |
| `maxClientIdLength` | `WithMaxClientIDLength(n)` | No | Doc 12 section 4.2; checked only when set |
| `maxConcurrentRequests` | `WithMaxConcurrentRequests(n)` | No | Doc 12 section 14; queued above it when set |
| `staleDetectionMs` | (not applicable) | No | Browser only, section 5.9 |
| `eventCatchUp` | `WithEventCatchUp(fn)` | Browser: when events are subscribed. Otherwise no | Section 3.6 |
| `logger` | `WithLogger(*slog.Logger)` | No | Section 8.2 |
| `metrics` | `WithMetrics(sink)` | No | Section 5.10 |
| `clock`, `random` | (internal `testhooks`) | Test only | Accepted only by `createClient` from the subpath `./testing`; the production entry points refuse them (SD-56) |

Further construction rules:

- `ConfigError` names each missing or invalid option by name only; it never contains an option value (section 9.1).
- `persistentSession` without an explicit `instance` is refused, because a random instance at each process start leaves orphan sessions on the bus (doc 12 section 5.4 rule 8).
- `instance` must match the character set of doc 12 section 4.2. When `maxClientIdLength` is set, the built Client Identifier is checked against it.
- `allowedRedirectHosts` entries are exact host names or `*.suffix` patterns; a `*.suffix` pattern matches only a host with at least one label before the suffix.
- The client is not connected until `start()`.

### 3.2 Token provider

```ts
type TokenProvider = (request: {
  reason: "initial" | "renewal" | "expired" | "rejected";
  signal: AbortSignal;
}) => Promise<TokenGrant>;

interface TokenGrant {
  token: string;            // opaque; wrapped in a Secret at once (section 9.1)
  subject: string;          // sent as User Name (doc 12 section 4.2, CI-05)
  expiresAt: number;        // UTC epoch ms (doc 12 section 5.2)
  lifetimeMs?: number;      // from the token lifetime output (doc 12 sections 5.2 and 5.5, PROPOSED)
  cidPrefix: string;        // doc 12 sections 4.2 and 5.2, CI-04
  endpoints?: { tcp?: string; websocket?: string };  // PROPOSED, doc 12 sections 3 and 5.2
}

class TokenRefusedError extends Error {}  // thrown by the provider when the token request was refused
```

- In the browser, the application implements the provider by calling its own backend over HTTPS (doc 12 section 5.1). In Node.js, the provider calls the stream access service with the client credential, which the SDK never sees.
- The SDK never decodes the token (CI-04, CI-05). Renewal timing is computed from `lifetimeMs` when given, else from `expiresAt` (section 5.2, SD-30).
- A grant is checked before use: `token` not empty, `subject` present, `cidPrefix` present as a string, `expiresAt` a finite number (Go: not zero), and `lifetimeMs`, when given, a finite number. A failing grant is a `TokenProviderError` and is not used. A `cidPrefix` that is present but breaks the character rule of doc 12 section 4.2 is a `ConfigError` and the client stops (section 8.1; SD-72). The SDK does not compare `expiresAt` with its local clock to accept or refuse a grant (doc 12 section 5.5): a grant whose `expiresAt` is not later than the local time is used; when `lifetimeMs` is absent no renewal is scheduled for it, `ClockSkewWarning` is reported once for that grant and the client relies on DISCONNECT 0xA0; when `lifetimeMs` is given the local clock is not consulted at all (section 5.2).
- **Subject pinning (PROPOSED, owner question OQ-7).** The first grant fixes `subject` and `cidPrefix` for the life of the client (section 5.2). A later grant with another `subject` or `cidPrefix` is never used for a CONNECT; the client stops with `SubjectChangedError` and the application creates a new client for the other user (SD-45).
- When `endpoints` is present and `useGrantEndpoints` is set, the SDK uses the grant's endpoint for the next connection (**PROPOSED**, doc 12 section 3). Grant endpoints pass the same checks as `endpoint` (section 3.1). With `useGrantEndpoints` set, a grant whose endpoint for the platform's transport fails them is an invalid grant (`TokenProviderError`, backoff) (**PROPOSED**).
- `reason` tells the application why it is asked: first connection, planned renewal, expiry (doc 12 sections 5.5 and 12.4), or a refused token (CONNACK 0x86, CONNACK 0x87 with `not_authorized` or without `error`, DISCONNECT 0x98 or 0x87, doc 12 sections 12.1 and 12.2).
- **Provider failures.** The provider is called by one caller at a time; a second need for a token while a call is in flight waits for that call and uses its result. Its `signal` is aborted by `close()`. A provider error is retryable: the client goes to backoff (same counter as reconnects) and reports `TokenProviderError`. It is not retryable, and the client stops, when the provider throws `TokenRefusedError` or when the request reason was `rejected` (section 6.1, SD-60).

### 3.3 Lifecycle

| Member | Meaning |
|--------|---------|
| `start(options?: { signal?: AbortSignal }): Promise<void>` | Requests a token and connects. Resolves at the first CONNACK 0x00. Rejects when the client enters `stopped` or `closed` before that. Stays pending during backoff; aborting `signal` gives up, closes the client and rejects with `signal.reason`. A second call returns the same promise while it is pending; called in `stopped`, it starts again, asking the provider with reason `initial` and keeping the refused tokens, the rejected-retry flag, the backoff counter and the pinned subject (section 6.1; SD-73) |
| `close(): Promise<void>` | Idempotent; allowed from any state and from inside a handler. Sends DISCONNECT 0x00 when connected, aborts the provider call, fails in-flight requests with `ClosedError`, clears all token copies. After it resolves no handler is called and no timer is left. Closed is final: every later call fails with `ClosedError` |
| `state` | Current connection state (section 6.1) |
| `on("state", fn)` | State changes, with the reason code and `error` user property that caused them |
| `on("error", fn)` | Errors and warnings surfaced to the application (section 8); each error has `fatal: boolean` |
| `on("eventsMayBeMissed", fn)` | Section 3.6 (CI-48) |
| `stats(camera?)` | Counters per camera (CI-39) and totals (section 5.10) |

`on(name, fn)` returns a function that removes the listener. Handlers may call `close()` on the client or on any handle; the call takes effect before the next callback.

### 3.4 Subscriptions

```ts
const sub = client.detections({ siteId, cameraId }, onDetection, {
  onGap,          // counted gap detected (section 5.6)
  onRecovered,    // detections read back from the store (section 5.8)
  onGapClosed,    // gap complete, given up, closed by an error or too large to read, with recovered, lost and unrecovered counts
  onReset,        // frame_seq reset seen (row 4); never a gap
  onLate,         // row 5 messages, with reason "late" or "duplicate" (section 5.6)
  onState,        // subscription state changes
});
await sub.ready;  // resolves at the first grant, rejects at the first refusal
sub.close();      // releases this handle; see below

const evSub = client.events({ siteId, cameraId }, onEvent, {
  filter: { rules, minSeverity, verification, alertRaised },  // client-side, PROPOSED (doc 12 section 9.2)
  onState,
});
```

- The default and recommended form is the exact topic per camera (doc 12 section 6.2). The browser subscribes when a tile becomes visible and closes the handle when the tile is hidden or closed (doc 12 section 6.2, last paragraph; doc 04 section 9, toggles).
- Wildcard forms are `client.detectionsForSite(siteId, …)`, `client.detectionsForAll(…)`, `client.eventsForSite(siteId, …)` and `client.eventsForAll(…)`. They produce only the filters allowed by doc 12 section 6.2 (CI-10). The SDK never needs a wildcard to work (CI-46).
- Subscription options and maximum QoS follow doc 12 section 6.3 and CI-09.
- **Handle state.** Each handle has `state`: `pending` (not yet acknowledged on the current connection), `active`, `refused` (with `error`), `closed`; the option `onState(state, error?)`; and `ready: Promise<void>`. A refusal is also sent to `on("error")` with the handle; a wildcard refused with SUBACK 0x87 carries `wildcardRefused: true`, so the application can fall back to exact subscriptions. After a new grant a refused filter is tried again and the state may change. Creating a subscription never throws for a wire reason and never waits; it throws only `ConfigError` (invalid identifiers, missing `eventRetentionMs`, missing browser `eventCatchUp`) or `ClosedError`.
- **Several handles.** The registry counts handles per topic filter. SUBSCRIBE is sent when the first handle of a filter is created, UNSUBSCRIBE when the last is closed. The sequencer state, open gaps and overlay feed of a camera live as long as any handle covers the camera. A camera covered by a registered wildcard filter is not also subscribed by exact topic: the registry sends only the widest registered filter and routes each message to every handle that covers its camera; when the wildcard handle is closed, the exact filters still held are subscribed before the wildcard is unsubscribed (doc 12 section 6.2). With a persistent session, filters whose last handle was closed while disconnected are kept in a pending-unsubscribe list and UNSUBSCRIBE is sent after the next CONNACK 0x00. `close()` on a handle is idempotent; after it returns the handle's callbacks are not called again (SD-51, SD-52).
- A registered filter is sent again after every CONNACK 0x00, except a filter refused with the token in use (section 5.4, CI-08).

**Shape: listener callbacks, not async iterators (SD-08).** A live subscription delivers through callbacks and returns a handle. Reason: detections are QoS 0 and the latest value matters most, so an async iterator that buffers until the consumer pulls would either grow without bound or need a drop policy hidden behind `for await`; callbacks also map onto React's `useSyncExternalStore` (section 3.9) and need no Node.js `EventEmitter` in the browser. Handlers are called synchronously from the transport's message handler. A handler that throws is caught, counted and reported through `on("error")` without payload contents.

### 3.5 Typed messages

Public types are hand-written and use camelCase names (SD-19): `Detection`, `DetectedObject`, `ViolationEvent`, `Alert`, `AlertAck`. Field meaning is doc 04 sections 3 and 4; field presence is doc 12 section 8.

- `bbox` is a readonly tuple `[x, y, w, h]` in 0..1 (CI-16). Clamping is done on the wire integers before division, as doc 12 section 7.5 states: if x + w > 65535 then w = 65535 − x, the same for y and h; each value is then divided by 65535 in 64-bit floating point (SD-68).
- Fields with presence (doc 12 section 8 column "Presence"; CI-17) are optional properties whose absent value is `undefined`, never `null`, `0` or `""` (SD-18).
- Open vocabularies (`cls`, `flags`, `rule`, `action`, `severity`) and closed lists carried as strings (`verification` and others, doc 12 section 7.4) are typed `string`; the known values are exported as constants (`Verification.Pending`, `Severity.High`, …), and unknown values are passed through unchanged (CI-15).
- **64-bit integers.** `tsCapture`, `frameSeq`, `trackId`, `rev`, `tsStart`, `tsEnd`, `tsAlert`, `tsStop`, `ack.ts` and `trackIds` are JavaScript numbers. The codec reads them as `bigint` from the generated layer and converts each value with a range check: a value above 2^53 − 1, or for signed fields below −(2^53 − 1), makes the detection or event a decoding error, skipped and counted (doc 12 section 7.4, CI-18; SD-21).
- Each delivered `Detection` carries `origin: "live" | "store"` (section 5.8).
- Values passed to handlers are shared between handlers and must be treated as read-only; freezing them in TypeScript development builds is planned for a later release and not implemented.

### 3.6 Events

- **Revision rule.** The SDK keeps the latest state per `event_id` and delivers a publication only when its `rev` is higher than the stored one (doc 12 section 9.2, CI-19).
- **Retention (SD-16, PROPOSED, owner question OQ-6).** `eventRetentionMs` is required when events are subscribed. An event is evicted when `eventRetentionMs` has passed since its last accepted publication and it has `tsEnd` set and no active alert (`alert` absent, or `alert.raised` false, or `alert.tsStop` set). Every other event (no `tsEnd`, or an alert still active) is evicted after `eventRetentionMs` × 10 without an accepted publication. After eviction, a late publication of that `event_id` is delivered as new; the API documentation says so.
- `client.eventsSnapshot(filter?)` returns the latest state of the events held, ordered by `tsStart` (doc 12 section 9.2). The store keeps a version counter; the snapshot for the same filter and version is the same array object (section 3.9). Callbacks are called in arrival order.
- **Filters (doc 12 section 9.2).** The client-side filters are applied after the revision check, so an event that starts to match on a later revision is delivered then. An unknown `severity` passes a minimum-severity filter and an unknown `verification` passes a verification filter (SD-17). An empty `rules` or `verification` list is the same as an absent one; a `minSeverity` that is not `low`, `medium` or `high` is a `ConfigError` when the subscription is created (Go: `WithEventFilter`, field `MinSeverity`); `alertRaised` compares with `alert.raised`, and an absent alert is "not raised" (**PROPOSED**, SD-81). An event of which a revision was delivered to a subscription is followed for that subscription: every later revision is delivered to it whether or not it matches, with `matchesFilter: false` when it does not, so the application can remove or update what it showed. The set of followed `event_id` values is dropped with the subscription and follows the eviction rule (SD-67).
- **Missed-events report (PROPOSED, doc 12 sections 5.5 and 12.4, CI-48; owner question OQ-1).** The SDK emits `eventsMayBeMissed` with

  ```ts
  { reason: "sessionLost" | "subscribed", scope: EventScope,  // { kind: "camera", siteId, cameraId } | { kind: "site", siteId } | { kind: "all" }
    cameras: [{ siteId, cameraId, lastEventReceivedAt?, lastEventTsStart? }] }  // Go: MissedEvents{Reason, Scopes []EventScope, Cameras}
  ```

  - `sessionLost`: after a CONNACK 0x00 with Session Present 0 that follows an earlier connection, in every build, covering every registered events scope: in TypeScript one report per scope, in Go one `MissedEvents` whose `Scopes` lists them all.
  - `subscribed`: in the browser, after every granted SUBSCRIBE of an events filter, for the scope of that filter: the camera, the site or all. For a wildcard scope the SDK cannot list the cameras covered (it does not read the token); `cameras` then lists only the cameras for which it holds times, and the application fetches the events of every camera of the scope, using the times only for the cameras listed (**PROPOSED**, SD-50).
  - Times are kept per camera for the life of the client, also after a subscription is closed. `lastEventReceivedAt` is the local receipt time (UTC epoch ms, local clock) of the last event publication of that camera. `lastEventTsStart` is the highest `ts_start` among the events received for that camera (platform clock). Both are absent for a camera with no event received, including a camera subscribed for the first time; the application must then fetch all events it needs for that camera. Because the local clock may differ from the platform clock, the example backend subtracts a margin and relies on the revision rule to drop duplicates.
  - A backend with Session Present 1 gets no `sessionLost` report (doc 12 section 12.4).
- **Catch-up callback.** When `eventCatchUp({ reason, cameras, signal })` is configured, the SDK calls it right after each report with the same payload and passes the returned events through the revision rule. In the browser the application implements it by calling its own backend (doc 12 section 5.5), so it is required in the browser when events are subscribed. In Node.js and Go it is optional; the backend application reads the event list operation with its client credential (doc 12 section 12.4). If the callback rejects, the SDK reports `EventCatchUpError` (non-fatal) through `on("error")` with the same camera list and does not retry by itself; the application may call `client.catchUpEvents(cameras)` to run it again. Doc 06 section 5 has no row for the event list operation yet (doc 12, open points).

### 3.7 Stored detections

```ts
for await (const d of client.storedDetections({
  siteId, cameraId,
  range: { tsCapture: { from, to } } | { frameSeq: { from, to, window: { from, to } } },
  pageLimit,                        // required; maximum to be set (doc 12 section 8.6)
  cls, flags, trackId,              // optional filters (doc 12 section 8.6)
  signal,
})) { … }
```

- Paging is hidden: the iterator issues the first request, yields detections in `ts_capture` order when each page is complete, and requests the next page with the `continuation` of the final chunk until it is empty (CI-26).
- The iterator requests the next page only when the consumer has taken the last item of the current page; at most one page is held in memory.
- Detections are yielded per complete page, never from a partial page, because a page with a missing chunk is discarded (CI-25).
- Breaking out of the loop or aborting `signal` ends the request in the `Cancelled` state (section 6.3); later chunks are ignored (CI-27).
- Errors are thrown as the classes of section 8. Retries follow section 5.7. When the client stops, the iterator throws the error that stopped the client; when it is closed, `ClosedError`.
- `client.storedDetectionPages(…)` gives the same as an iterator of pages `{ detections, final: boolean }`, for callers that want page boundaries (playback prefetch, doc 04 section 10), with the same one-page-ahead rule.

### 3.8 Browser and Node.js entry points

- `package.json` `exports` has conditions `browser` (to `index.browser.js`) and `node` (to `index.node.js`), plus subpaths `./overlay`, `./react` and `./testing` (SD-01).
- The browser entry imports only the WebSocket transport. MQTT.js resolves to its pre-bundled browser build through its own `browser` export condition (`dist/mqtt.esm.js` in `mqtt` 5.17.0), so the SDK's browser bundle contains no Node.js built-in. The browser entry refuses `persistentSession` and `tls` with `ConfigError`.
- The Node.js entry adds the TCP with TLS transport (`mqtts://`) and keeps WebSocket with TLS for backends that cannot open raw TCP (doc 12 section 3).
- The package is ESM only, built with `tsc`, with `"sideEffects": false` so unused parts (overlay, React hooks) are removed by bundlers (SD-39).
- CI bundles the browser entry with esbuild for the browser platform and fails if any `node:` or Node.js built-in import is reached.
- Runtime dependencies: `mqtt` and `@bufbuild/protobuf`. `react` is an optional peer dependency used only by `./react`.

### 3.9 React hooks

Kept thin: no token fetching, no drawing.

| Hook | Returns | Notes |
|------|---------|-------|
| `useSiteSafetyClient(options)` | The client, or `undefined` before it exists | Creates and starts the client inside an effect and closes it in the cleanup |
| `<SiteSafetyProvider client={client}>` | Context | Takes the client from `useSiteSafetyClient` or from the application |
| `useConnectionState()` | Connection state and last error | |
| `useDetections(camera, { enabled })` | Latest `Detection` or `undefined` | For low-rate uses (a count, a badge); it re-renders at F_inf per camera |
| `useOverlayBuffer(camera, { enabled })` | The camera's overlay buffer (section 7) | Drawing reads `buffer.lookup(tFrame)` from `requestVideoFrameCallback` and causes no re-render |
| `useEvents(filter)` | Events ordered by `tsStart` | Snapshot of the event store |

- All hooks use `useSyncExternalStore`, available from React 18; the peer dependency range is React 18 or later (SD-41).
- Hooks cache their snapshot: `useEvents` returns the same array until the event store's version counter or the filter changes.
- `camera` and `filter` arguments are compared by value (site id, camera id, filter fields), not by identity.
- A closed client is final (section 6.1). Under React StrictMode the extra setup and cleanup of `useSiteSafetyClient` create and close a throwaway client before the real one; the example uses this hook (SD-57).
- Subscribing and unsubscribing from the hooks are deferred to a microtask, so a StrictMode mount, unmount, mount sends one SUBSCRIBE.

## 4. Public API, Go

Module `example.com/site-safety-sdk/go`, package `sitesafety`, minimum Go 1.26 (the floor declared by `github.com/eclipse/paho.golang` v0.24.0) (SD-37, SD-40).

### 4.1 Construction

```go
c, err := sitesafety.NewClient(sitesafety.Config{
    Endpoint:      "mqtts://…",        // from onboarding or the grant
    Tokens:        provider,           // TokenProvider
    Timing:        sitesafety.Timing{ /* the required values of the table in section 3.1 */ },
    DeliveryQueue: n,                  // required; section 5.9
},
    sitesafety.WithInstance("ingest-1"),
    sitesafety.WithGapFill(sitesafety.GapFill{ /* section 3.1 */ }),
    sitesafety.WithEventRetention(retention),
    sitesafety.WithPersistentSession(sessionExpiry),
    sitesafety.WithTLS(sitesafety.TLSOptions{RootCAs: pool, MinVersion: tls.VersionTLS12}),  // TLS 1.2 to 1.3; others refused
    sitesafety.WithLogger(logger),
)
```

Required values sit in `Config` and are validated by `NewClient`, which returns `*ConfigError` naming each missing value. Optional behaviour uses functional options; every option of the table in section 3.1 has its Go form there. Reason: a struct makes the values without a default visible at the call site, and options keep the optional surface small (SD-43). `WithTLS` takes only a CA pool and a minimum version, never a `*tls.Config` (section 9.2, SD-47).

### 4.2 Token provider

```go
type TokenReason int
const (TokenReasonInitial TokenReason = iota; TokenReasonRenewal; TokenReasonExpired; TokenReasonRejected)

type TokenRequest struct{ Reason TokenReason }

type TokenProvider interface {
    Token(ctx context.Context, req TokenRequest) (Grant, error)
}
type Grant struct {
    Token     Secret        // built with sitesafety.NewSecret(string); redacting wrapper, section 9.1
    Subject   string
    ExpiresAt time.Time
    Lifetime  time.Duration // zero when the token response gives none (PROPOSED)
    CIDPrefix string
    Endpoints *Endpoints    // PROPOSED
}
```

The rules of section 3.2 apply unchanged: grant checks, subject pinning (`ErrSubjectChanged`), one provider call at a time, `ctx` cancelled by `Close`. A provider error wrapping `ErrNotAuthorized` or `ErrQuotaExceeded` is the Go form of `TokenRefusedError` (not retryable); any other error is retryable.

### 4.3 Lifecycle, subscriptions and queries

| Call | Meaning |
|------|---------|
| `c.Start(ctx) error` | `ctx` bounds only the wait for the first CONNACK 0x00; cancelling it makes `Start` return `ctx.Err()` and closes the client. Returns the stopping error if the client enters `Stopped` first. Called in `Stopped`, it starts again, as in section 3.3 |
| `c.Close() error` | Idempotent. Stops the session, delivery and timer goroutines and returns when they have ended, except when called from a handler, where it returns at once and the goroutines end after the handler returns. Closed is final |
| `c.State() State`, `c.OnState(func(StateChange))` | Section 6.1 |
| `c.OnError(func(error))` | Asynchronous errors and warnings (section 8) |
| `c.OnEventsMayBeMissed(func(MissedEvents))` | Section 3.6 (CI-48); `MissedEvents{Reason, Scopes []EventScope, Cameras}`, `EventScope{Kind ScopeKind, SiteID, Camera}`, `ScopeKind` one of `ScopeCamera`, `ScopeSite`, `ScopeAll` |
| `c.SubscribeDetections(cam, h, opts...)`, `c.SubscribeDetectionsForSite(site, h, opts...)`, `c.SubscribeDetectionsForAll(h, opts...)` | Options `WithGapHandler`, `WithRecoveredHandler`, `WithGapClosedHandler`, `WithResetHandler`, `WithLateHandler`, `WithSubStateHandler` |
| `c.SubscribeEvents(cam, h, opts...)`, `c.SubscribeEventsForSite(site, h, opts...)`, `c.SubscribeEventsForAll(h, opts...)` | Options `WithEventFilter`, `WithSubStateHandler` |
| `(*Subscription).State()`, `(*Subscription).Ready(ctx) error`, `(*Subscription).Close()` | Section 3.4. After `Close` returns no handler of that subscription runs, except the one that called it |
| `c.StoredDetections(ctx, Query) iter.Seq2[*Detection, error]` | Section 3.7; stops on the first error |
| `c.StoredDetectionPages(ctx, Query) iter.Seq2[*Page, error]` | Section 3.7 |
| `c.EventsSnapshot(filter) []*ViolationEvent` | Section 3.6 |
| `c.CatchUpEvents(ctx, cameras) error` | Section 3.6 |
| `c.Stats(cam Camera) Stats` | CI-39, section 5.10 |

- The `Subscribe…` calls validate their arguments, register the subscription and return at once; the returned error is only a `*ConfigError` or `ErrClosed`.
- The client owns exactly: one session goroutine, one delivery goroutine, and the paho goroutines of each connection; none outlives `Close`.
- Values passed to handlers are shared and read-only.

**Callbacks on a delivery goroutine, not channels (SD-09).** Handlers are called from one delivery goroutine per client, fed by bounded queues (section 5.9). Reason: the SDK must apply different overflow rules to detections (drop the oldest, counted) and events (never drop), which a channel handed to the application cannot express without exposing close and drain rules; callbacks also keep the Go and TypeScript shapes alike. Queries use `iter.Seq2` so `for d, err := range` reads like the TypeScript `for await`. Cancellation is by `context.Context` throughout.

Types use Go names (`TsCapture int64`, `FrameSeq uint64`). Absent fields are nil pointers (`TsEnd *int64`, `Alert *Alert`, `Ack *AlertAck`) (CI-17). `BBox` is `[4]float64` in 0..1, decoded as in section 3.5. Go keeps full 64-bit ranges (doc 12 section 7.4). The reason a gap was closed is a `GapCloseReason`: `GapComplete`, `GapMaxAge`, `GapError`, `GapOverflow` or `GapTooLarge` (TypeScript `complete`, `maxAge`, `error`, `overflow`, `tooLarge`; section 5.8).

### 4.4 Error types

Sentinel errors for `errors.Is`: `ErrNotAuthorized`, `ErrQuotaExceeded`, `ErrMetadataUnavailable`, `ErrRangeNotAvailable`, `ErrInvalidRequest`, `ErrGenericFailure`, `ErrSessionTakenOver`, `ErrSubjectChanged`, `ErrDroppedLocally`, `ErrClosed`. Typed errors for `errors.As`: `*ReasonCodeError` (packet type, reason code, `error` user property, reason string), `*QueryStatusError` (status, `error_reason`), `*ConfigError`, `*TokenProviderError`, `*EventCatchUpError`, `*TLSError`, `*ClockSkewWarning`. Section 8 maps them.

### 4.5 Ownership and threading rules common to both languages

- A handler may call `close` on the client or on any subscription.
- No handler runs after the client's `close` has completed, or after a subscription's `close` has returned (other than the handler that called it).
- No SDK timer or goroutine outlives `close`.

### 4.6 Equivalence of the two APIs

Every capability of section 3 except the overlay helper and the React hooks exists in Go. `api-map.yaml` maps each TypeScript name to its Go name; CI fails when an item is missing on one side (SD-70).

| TypeScript | Go |
|------------|----|
| `createClient(options)` | `NewClient(Config, ...Option)` |
| `start({ signal })`, `close()` | `Start(ctx)`, `Close()` |
| `on("state")`, `on("error")`, `on("eventsMayBeMissed")` | `OnState`, `OnError`, `OnEventsMayBeMissed` |
| `detections`, `detectionsForSite`, `detectionsForAll` | `SubscribeDetections`, `SubscribeDetectionsForSite`, `SubscribeDetectionsForAll` |
| `events`, `eventsForSite`, `eventsForAll` | `SubscribeEvents`, `SubscribeEventsForSite`, `SubscribeEventsForAll` |
| `onGap`, `onRecovered`, `onGapClosed`, `onReset`, `onLate`, `onState` | `WithGapHandler`, `WithRecoveredHandler`, `WithGapClosedHandler`, `WithResetHandler`, `WithLateHandler`, `WithSubStateHandler` |
| `sub.state`, `sub.ready`, `sub.close()` | `State()`, `Ready(ctx)`, `Close()` |
| `storedDetections`, `storedDetectionPages` | `StoredDetections`, `StoredDetectionPages` |
| `eventsSnapshot`, `catchUpEvents` | `EventsSnapshot`, `CatchUpEvents` |
| `stats` | `Stats` |
| `TokenRefusedError` | provider error wrapping `ErrNotAuthorized` or `ErrQuotaExceeded` |
| Error classes of section 8.1 | Sentinels and types of section 4.4 |

## 5. Internal components

Both languages have the same components with the same names. The core is written against interfaces for transport, clock and randomness, so it runs under unit tests without a broker.

```mermaid
flowchart LR
    APP["Application"]
    subgraph SDK["SDK"]
        API["Public API"]
        SES["Session and auth manager"]
        REG["Subscription registry"]
        COD["Codec"]
        SEQ["Sequencer per camera"]
        GAP["Gap filler"]
        QRY["Request engine"]
        EVS["Event store"]
        DEL["Delivery"]
        OVL["Overlay buffer"]
        TRA["Transport adapter"]
        CLK["Clock and random"]
    end
    BUS["Metadata bus, consumer-facing endpoint"]
    APP -->|"token provider"| SES
    APP --> API
    API --> REG
    API --> QRY
    SES --> TRA
    REG --> TRA
    TRA --> COD
    COD --> SEQ
    COD --> EVS
    COD --> QRY
    SEQ --> GAP
    GAP --> QRY
    SEQ --> DEL
    GAP --> DEL
    EVS --> DEL
    DEL --> APP
    DEL --> OVL
    QRY --> TRA
    TRA <--> BUS
    CLK -.-> SES
    CLK -.-> GAP
    CLK -.-> QRY
```

### 5.1 Transport adapter

A narrow interface over one MQTT 5 connection: `connect(params)` returning the CONNACK (reason code, Session Present, Server Keep Alive, Server Reference, user properties, reason string); `subscribe` returning the reason code per filter; `unsubscribe`; `publish` returning the PUBACK reason code; and events for received PUBLISH packets (topic after alias resolution, payload, properties), received DISCONNECT (reason code, properties) and connection loss.

| | TypeScript | Go |
|--|-----------|----|
| Library | `mqtt` (MQTT.js) 5.17.0 (SD-02) | `github.com/eclipse/paho.golang` v0.24.0, low-level `paho` package (SD-05) |
| Library reconnect | Off (`reconnectPeriod: 0`); the session manager owns reconnects (SD-10) | The low-level client has none. `autopaho` is not used: it can change the password per connection through `ConnectPacketBuilder`, but it owns the reconnect timing, while doc 12 sections 12.1 to 12.4 need a different action per reason code, a token request between attempts and a second connection during renewal |
| Request and response | Own correlation in the request engine | Own correlation; the `paho/extensions/rpc` handler is not used, because it fixes its own response topic and expects one response per request, while doc 12 section 10.2 fixes the response topic and allows several chunks |
| Reason codes and properties | CONNACK, SUBACK and DISCONNECT from the received packets (`packetreceive` and `disconnect` events). PUBACK reason codes are read from `packetreceive` and matched by packet identifier, because the MQTT.js publish callback reports 0x10 as success without the code | `paho.Connack`, `paho.Disconnect` (`OnServerDisconnect`), PUBACK and SUBACK results |
| Topic aliases from the bus | Resolved by the library when Topic Alias Maximum is advertised (CI-37) | Resolved by the client's inbound alias table (CI-37) |
| TLS | Node.js `tls` options built by the adapter, `rejectUnauthorized: true` set explicitly on both transports; the browser's own TLS | `crypto/tls` connection dialled by the adapter and passed to the client as `net.Conn` (section 9.2) |
| Library logging | MQTT.js option `log` always set to a function that discards its arguments (section 8.2) | paho `Debug` and `Errors` loggers never set to a logger that receives packets |
| Password | Passed as a string, never as a buffer | `[]byte` built from the `Secret` at CONNECT time only |
| WebSocket sub-protocol | `mqtt` for MQTT 5 (CI-02) | Not used |

The adapter sets the CONNECT fields of doc 12 section 4.2 from the session manager's parameters: protocol version 5, Client Identifier, User Name, Password, Clean Start, Session Expiry Interval, Keep Alive, Receive Maximum and Maximum Packet Size when configured (CI-36), Topic Alias Maximum (SD-27), Request Problem Information 1, no will (CI-38).

### 5.2 Session and auth manager

Owns the connection lifecycle of section 6.1:

- **Token.** Asks the token provider for a grant before every connection that needs one, through the single-caller rule of section 3.2. Keeps exactly one current grant in memory; replaces and clears the previous one on renewal. Each connection attempt keeps the grant it was sent with, so a refusal marks that grant, never a newer one. One CONNECT is in flight at a time, and no CONNECT is sent while a provider call is in flight (SD-75).
- **Subject pinning (PROPOSED, OQ-7).** The first grant fixes `subject` and `cidPrefix` for the life of the client. A later grant whose `subject` or `cidPrefix` differs is never used for a CONNECT: the SDK clears it, closes the current connection with DISCONNECT 0x00, clears the event store, sequencer state, overlay buffers and pending requests, enters `stopped` and raises `SubjectChangedError` (Go: `ErrSubjectChanged`) (SD-45).
- **Client Identifier.** `{cid_prefix}-{instance}` (doc 12 section 4.2, CI-04). The instance stays the same for the life of the client, so renewal reconnects with the same identifier (CI-31).
- **Renewal (doc 12 section 5.5, PROPOSED; SD-30).** Renewal is scheduled on the monotonic clock at `renewAtFraction × lifetime` after the grant was received, where `lifetime` is `lifetimeMs` when the provider gives it and otherwise `expiresAt − receivedAt` on the local clock. If the computed lifetime is not positive, no renewal is scheduled for that grant, `ClockSkewWarning` is reported once, and the SDK relies on DISCONNECT 0xA0. At most one planned renewal is started per grant. At the renewal time it gets a new grant and opens a second connection with the same Client Identifier. When that connection gets CONNACK 0x00, it becomes current, the registry resubscribes on it, and DISCONNECT 0x8E on the old connection is expected and not reported, in either order relative to that CONNACK (CI-44). 0x8E is expected only after the renewal CONNECT was sent; before that it is a takeover by another client and stops the client with `SessionTakenOverError` (doc 12 section 12.2; SD-76). If a renewal fails (provider error, or the new connection is refused or lost), it is retried with the backoff of doc 12 section 12.4 while the old connection is alive, never more often than that backoff allows. The end of the grant's lifetime is kept as a monotonic deadline (receipt time plus the lifetime); "the grant has expired" (section 6.1 notes) is tested against that deadline, and `expiresAt` is never compared with the local clock. When the renewal timer fires at or after the deadline (device sleep, tab throttling), the renewal is skipped and the expiry path is used. When the renewal time is reached while the client is not in `Connected`, the renewal starts after the next CONNACK 0x00 if the deadline has not passed.
- **Expiry (doc 12 section 12.4, CI-30).** On DISCONNECT 0xA0, or CONNACK 0x87 with `error` = `token_expired`, the SDK asks for a new grant with reason `expired` and reconnects without backoff exactly once per expiry: after an expiry-triggered token request, any outcome of the next CONNECT other than CONNACK 0x00 (including CONNACK 0x87 `token_expired` for the new grant) goes to backoff, and the following attempt asks for a token after the delay. On 0xA0 and on CONNACK 0x87 `token_expired` the grant is dropped. The free reconnect is available again only after a connection has stayed up for `resetAfterMs`, not after every CONNACK 0x00; a DISCONNECT 0xA0 on a connection younger than that goes to backoff, and the attempt after the delay asks for a token (doc 12 section 12.4; SD-74).
- **Refused tokens (doc 12 sections 12.1, 12.2, 12.4; CI-32).** The SDK keeps one flag `rejectedRetryUsed`. On CONNACK 0x86, CONNACK 0x87 with `not_authorized` or without `error`, and DISCONNECT 0x98 or 0x87: if the flag is clear, the SDK sets it, asks the provider with reason `rejected` and connects with the new grant; if it is set, the client goes to `stopped` with `NotAuthorizedError`. The flag is cleared only when a connection has stayed up for `resetAfterMs` after CONNACK 0x00. The SDK never sends a CONNECT with a token that was refused; a provider that returns the same token value again is treated as a refusal (SD-59). Refused tokens are remembered as SHA-256 digests until the client is closed, also across `stopped` and `start()`, at most 8, the oldest forgotten first (**PROPOSED**).
- **Reconnect and backoff (doc 12 section 12.4, CI-34).** All other reconnects use exponential backoff with full jitter. For attempt n (from 0), the bound is computed as min(cap, base × 2^min(n, 30)) in floating-point milliseconds before conversion, so it cannot overflow; the delay is `floor(random × bound)` milliseconds with `random` in [0, 1), and may be 0. After a quota answer (CONNACK or DISCONNECT 0x97, PUBACK 0x97, `QUERY_STATUS_QUOTA_EXCEEDED`) the delay is `max(baseMs, floor(random × bound))`, never 0 (doc 12 section 12.4, **PROPOSED**). n resets after a connection has stayed up for `resetAfterMs`. The same n counts token provider failures. A TLS verification failure is reported at once as `TLSError` and then follows the backoff (SD-58).
- **Reason codes.** Each CONNACK and DISCONNECT code is handled as doc 12 sections 12.1 and 12.2 say, including the row "Other"; section 6.1 shows the resulting transitions and section 8 the errors.
- **Server Reference (doc 12 sections 12.1 and 12.2, CI-35; host policy PROPOSED, OQ-3).** A Server Reference is split as doc 12 section 12.1 says; the SDK uses the first entry that passes these checks: an entry with `://` passes the endpoint grammar of section 3.1 for the platform (Go skips `wss://` entries), any other entry is `host[:port]` (host per section 3.1, port 1 to 65535), which keeps the current scheme, port (when none is given) and WebSocket path; and its host is a known host (the configured endpoint host, a host of the current grant's `endpoints`, or the host of an endpoint installed by an earlier 0x9D) or matches `allowedRedirectHosts` (empty by default, so by default only known hosts are followed). A reference received in a DISCONNECT is followed at once only when the connection it ends had stayed up for `resetAfterMs`; otherwise the referenced server is used after a backoff delay (doc 12 section 12.4; SD-74). At most one redirect is followed per connection attempt; a second 0x9C or 0x9D in a row, or no usable entry, goes to backoff. After 0x9D the referenced server replaces the endpoint until the client is closed or a grant names another; after 0x9C it is used for this attempt only. TLS verification applies to the new host (section 9.2) (SD-29, SD-48).
- **Clean Start and session.** Browser: Clean Start 1, Session Expiry 0 (CI-07). Node.js and Go: Clean Start 1 unless `persistentSession` is configured, then Clean Start 0 and the configured Session Expiry Interval (doc 12 section 4.2). After DISCONNECT 0x97 on a persistent-session connection, the next CONNECT uses Clean Start 1 with the configured Session Expiry Interval (doc 12 section 5.4 rule 9, section 12.2); later connects return to Clean Start 0. Because the bus does not say whether it discarded the session, this is done after every DISCONNECT 0x97 (**PROPOSED**, OQ-5); the resulting Session Present 0 triggers the missed-events report (section 3.6) (SD-49).

### 5.3 Clock and timers

A `Clock` interface (`now()` in UTC epoch ms for wall time, `monotonicNow()` for durations, `setTimer`, `clearTimer`) and a `Random` interface (uniform float in [0, 1) for jitter, 16 random bytes for Correlation Data, the default instance). Production uses the system clock (`performance.now()` and `time.Now()` monotonic readings for durations), `crypto.getRandomValues` (a global in browsers and Node.js, so no Node.js built-in import) and `crypto/rand` in Go. These interfaces are not accepted by the production entry points; tests reach them through `./testing` (TypeScript) and `internal/testhooks` (Go) (SD-56). Library timers (keep-alive inside MQTT.js and paho) are not under the fake clock; unit tests therefore use a fake transport, and the libraries' timers are exercised only in simulator tests.

### 5.4 Subscription registry

- Holds every handle the application created: topic filter, topic type, camera or wildcard scope, handlers, state. Counts handles per filter and sends only the widest registered filter per camera and topic type (section 3.4, SD-51).
- Builds topic filters only from the forms of doc 12 section 6.2, from validated identifiers (doc 12 section 6.1) (CI-10).
- After every CONNACK 0x00, sends SUBSCRIBE for every registered filter whether or not Session Present is 1, except a filter refused with the token in use (doc 12 section 4.4, section 12.3; CI-08), with the options of doc 12 section 6.3 (CI-09). Sends pending UNSUBSCRIBE packets after the SUBSCRIBE.
- On SUBACK, sets each handle's state (a code below 0x80 is a grant) and maps each refused filter to an error (doc 12 section 12.3); a refused filter is not sent again until a new grant arrives (CI-32, CI-33).
- Subscribes to the response topic `client/{client_id}/detections/response` lazily, on the first stored-detection request of a connection, and waits for its SUBACK before publishing that request (doc 12 section 10.2 request step 1, CI-24) (SD-22). A refused SUBACK of the response topic fails every request queued for it with the error of that code (section 8.1), and the response topic is not subscribed again until a new grant arrives (**PROPOSED**, SD-79).

### 5.5 Codec

- Selects the message type from the topic, never from Content Type or Payload Format Indicator (doc 12 section 7.2, CI-12). A message on a topic that matches no registered form is dropped and counted.
- Decodes with the generated code, keeping unknown fields (the default of both `@bufbuild/protobuf`, `readUnknownFields`, and `google.golang.org/protobuf`, `DiscardUnknown` false); the SDK never changes these settings (doc 12 section 7.3, CI-14).
- Checks `v` before using any other field: a message whose `v` is not in the supported set, including 0 or absent, is skipped and counted (doc 12 section 7.3, CI-13, CI-47). Every value of `v` is a major version (doc 12 section 7.3); the supported set in this release is {1}. The order is fixed in both languages (**PROPOSED**, SD-78): first the top-level fields are walked with a wire-format reader, and a walk that fails is a decoding error; then `v` is read from that walk (the last field 1 with wire type varint) and an unsupported version is skipped before the full decode; then the generated code decodes the message, and a known field with another wire type at any depth, a `uint32` varint above 2^32 − 1, a `string` that is not valid UTF-8 or an empty `event_id` is a decoding error (doc 12 sections 7.3 and 8.3, CI-49).
- Checks that `site_id` and `camera_id` in a detection or event equal the topic levels; a mismatch is a decoding error, skipped and counted (SD-20).
- Applies the `bbox` rules of doc 12 section 7.5 per object (CI-16; section 3.5) and, in TypeScript, the 64-bit range rule (section 3.5, CI-18).
- **Responses (doc 12 section 10.2, timeouts and repeats).** In a `StoredDetectionsResponse` the checks apply at two levels. Envelope: the rules above apply to the envelope without its field 3; an unsupported `v` of the response makes the chunk "not received" (section 6.3). Each embedded `Detection` is then checked on its own (the rules above, `v`, 64-bit range in TypeScript, `site_id` and `camera_id` equal to those of the request, `bbox` per object): a failing detection is skipped and counted under the request's camera, and the rest of the chunk is used. For the completion test of a counted gap (section 5.8), the gap filler counts the (`frame_seq`, `ts_capture`) pair of a skipped detection whenever the pair itself is readable, so a detection that one language cannot represent does not make a gap incomplete in that language only (SD-55). "Readable" means: skipped for the 64-bit rule with `frame_seq` and `ts_capture` themselves within the bound; a detection skipped for an unsupported `v` is not counted, because its other fields are not read before `v` (**PROPOSED**).
- `bbox` decoding is one function in each language, so a change of the carrier (doc 12 section 7.5, open point) touches one place.

### 5.6 Sequencer per camera

Holds `last_seq`, `last_ts` and a late-streak counter per camera, and evaluates the rows of doc 12 section 10.1 **from top to bottom, first match wins**:

| Order | Doc 12 section 10.1 row | Sequencer action | Delivery |
|-------|-------------------------|------------------|----------|
| 1 | No state for the camera | Record `seq`, `ts`; reset streak | Live handler |
| 2 | `seq = last_seq + 1` | Record; reset streak; if `ts ≤ last_ts` count a clock step back | Live handler |
| 3 | `seq > last_seq + 1` and `ts > last_ts` | Emit a counted gap (missing = `seq − last_seq − 1`, bounds `last_ts`, `ts` exclusive) to `onGap` and the gap filler; record; reset streak | Live handler |
| 4 | `seq ≤ last_seq` and `ts > last_ts` | Emit a reset: `onReset` is called and the counter `resets` rises; `onGap` is not called and the `gaps` and `lost` counters do not change; when gap filling is enabled, schedule a reset read (section 5.8); record; reset streak | Live handler |
| 5 | `seq ≠ last_seq + 1` and `ts ≤ last_ts` | Do not record; increment streak; at `lateStreakLimit` drop the camera state | `onLate` only, with reason `duplicate` (`seq = last_seq` and `ts = last_ts`) or `late`; counted |

This is CI-20 and CI-21. Further rules:

- The state is kept across reconnects and renewals while any handle covers the camera, in every build, so messages missed while disconnected show as a gap (doc 12 section 10.1 rules; SD-15). It is dropped when the last handle that covers the camera is closed.
- Row 5 messages are never passed to the detection handler or the overlay buffer (doc 12 section 10.1: not drawn in live view). They go only to the optional `onLate` handler (Go: `WithLateHandler`). A backend that needs every message sets `onLate`; nothing reads row 5 messages back from the store, because row 5 records no gap (SD-14; **PROPOSED**, OQ-4).
- A sequencer state drop at `lateStreakLimit` does not affect open gaps.
- Counters per camera: received, gaps (row 3 only), lost (row 3 gaps only), unrecovered, resets (row 4), late, duplicate, clock steps back (CI-39). With gap filling off, gaps are reported and counted but `lost` does not rise, because doc 12 defines lost messages only at the maximum gap age of gap filling (**PROPOSED**).

### 5.7 Request engine

One engine serves both application queries (section 3.7) and the gap filler. Per page it runs the state machine of section 6.3:

- Builds `StoredDetectionsRequest` as doc 12 section 8.6 and publishes it as doc 12 section 10.2 request steps 2 and 3 say: QoS 1, the camera's query topic, Response Topic, 16 random bytes of Correlation Data, Message Expiry Interval = `requestTimeoutMs` rounded up to whole seconds (CI-11, CI-23; SD-44), and no Content Type (doc 12 section 7.2). A new Correlation Data value is checked against the values of requests in flight and of the last 1024 completed requests of the connection; the test suite asserts uniqueness over whole runs (SD-62).
- Maps the PUBACK reason code as doc 12 section 10.2 request step 3 and CI-28.
- Correlates response messages by Correlation Data; reassembles chunks by `chunk_seq` from 0 without holes up to `final_chunk` (CI-25); ignores a duplicate `chunk_seq` (CI-43); discards the page on a hole or on a timeout; a chunk whose `status` is not OK ends and discards the page whether or not `final_chunk` is set (doc 12 section 10.2 response step 5, CI-43); forgets the Correlation Data when the page ends and ignores later or unknown Correlation Data (CI-27). A page fails with `GenericFailureError`, is discarded and is not retried unchanged when its detections, decoded and skipped together, exceed the request's `page_limit`, or when a chunk arrives with a `chunk_seq` greater than `page_limit`, so an endless stream of empty non-final chunks cannot keep a page open (doc 12 section 10.2 response step 2, CI-25; **PROPOSED**, SD-79).
- **Timeouts and repeats.** Applies the first-chunk timeout, started when the PUBLISH is sent (not at PUBACK), and the inter-chunk timeout, and repeats a page with new Correlation Data after a backoff delay (doc 12 section 10.2, CI-27). The failure counter of a query counts consecutive passes through `RetryWait` and is reset to 0 by each completed page; the delay before repeat k (k from 0) uses the formula of section 5.2 with the connection backoff values. At `maxConsecutiveFailures` the request fails: with `MetadataUnavailableError` after timeouts, `METADATA_UNAVAILABLE` or PUBACK 0x10, and with `QuotaExceededError` after `QUOTA_EXCEEDED` or PUBACK 0x97 (doc 12 section 10.2, Errors; SD-26).
- **Quota pause.** After `QUOTA_EXCEEDED` or PUBACK 0x97 the engine sends no request of any kind (gap fill or application) until one quota delay of section 5.2, never 0, has passed; the delay counter is shared by all requests of the client and is reset by the first completed page (doc 12 section 10.2, Errors; SD-54).
- Acts on the other `QueryStatus` values as doc 12 section 10.2 "Errors" says (CI-29). `RANGE_NOT_AVAILABLE` is thrown at once; the SDK does not know R_meta and does not narrow ranges itself. Unknown status and `UNSPECIFIED`: `GenericFailureError`, not retried.
- **Invalid continuation.** `INVALID_REQUEST` on a request with a continuation restarts the range from the `ts_capture` of the last detection of the last completed page plus 1 (from the original lower bound when no page with a detection was completed), without continuation; for a `frame_seq` range only the window's lower bound is moved. One restart is allowed per completed page: if the restarted request is itself answered with `INVALID_REQUEST` before it completes a page, or the request had no continuation, `InvalidRequestError` is thrown (doc 12 section 10.2, Errors; SD-25). A restart whose `ts_capture` range or window would be empty ends the query without error (doc 12 section 10.2, Errors).
- **Connection loss.** On connection loss every request in flight is abandoned and issued again after the reconnect with new Correlation Data, continuing from the page it was on (CI-45). A renewal by takeover is a connection loss for the requests in flight (doc 12 section 10.2); they are abandoned when the new connection becomes current, not when the renewal starts (SD-24).
- **Stop and close.** When the client enters `stopped`, every request fails with the error that stopped the client; on close, with `ClosedError`.
- When `maxConcurrentRequests` is set, requests above it wait in a queue in the order they were made.

### 5.8 Gap filler

Active only when `gapFill` is configured (SD-12). It implements doc 12 section 10.1 rules and CI-22:

- For each counted gap it waits `firstDelayMs` from detection, then reads the `ts_capture` range from `last_ts + 1` (inclusive) to `ts` (exclusive) with no filters and `page_limit` = `gapFill.pageLimit`, through the request engine, following every continuation. A gap whose span is longer than `gapFill.maxRangeMs` is read as consecutive ranges of at most that length, in `ts_capture` order; the completion test applies to the sum (doc 12 section 10.1). Sub-ranges are computed one at a time when the previous one ends, never listed in advance, with overflow-safe arithmetic. An empty read range (`ts = last_ts + 1`) is never read: a counted gap is closed at `maxGapAgeMs` as `maxAge` with its messages lost, and a reset is dropped at once without a handler. A gap or reset whose read range is longer than `maxRangeMs × maxRangesPerGap` (milliseconds of `ts_capture`) is never read and no request is issued for it: a counted gap is closed at once with reason `tooLarge` (Go `GapTooLarge`) and its messages counted as `unrecovered`, and a reset is dropped at once without a handler (doc 12 section 10.1; **PROPOSED**, SD-77).
- **Counted gap.** It collects returned detections whose `frame_seq` lies strictly between `last_seq` and `seq`, counted once per (`frame_seq`, `ts_capture`) across repeats and ranges (doc 12 section 10.1). The gap is complete when the distinct count equals the missing count. If a complete answer (status OK, empty continuation) is still short, it repeats every `repeatEveryMs` until `maxGapAgeMs` after detection, then counts the remainder as lost. A repeat, after a short complete answer or a retryable error, is due `repeatEveryMs` after the previous read ended. A gap is complete as soon as its distinct count equals the missing count, also after its maximum age.
- **Reset read.** For a reset (row 4) it reads the range once after `firstDelayMs` and once more at `maxGapAgeMs`, and takes what the store returns, de-duplicated the same way. Detections found are delivered through `onRecovered`; `onGap` and `onGapClosed` are not called for a reset, and nothing is counted as lost (doc 12 section 10.1, SD-66). When the first read of a reset ends at or after `maxGapAgeMs`, the second read is made as soon as the slot is free. `NOT_AUTHORIZED`, `RANGE_NOT_AVAILABLE` or `INVALID_REQUEST` ends the reset; read errors of a reset are never reported (**PROPOSED**).
- **Scheduling (SD-23, SD-65).** At most one gap-fill request per camera is on the wire at a time. A gap holds that slot only from PUBLISH until its page sequence ends; between repeats the slot is free. Waiting gaps are served by due time (first delay or next repeat), oldest first: a pass starts with the waiting entry due first, the oldest detection first on a tie. Each gap ages from its detection whether or not it was served; a gap that reaches `maxGapAgeMs` gets one last read if it has had none, when the slot is free, then is closed; a read still on the wire at that time is waited for. The pass takes the adjacent waiting entries (gaps and resets; adjacent means the `to_ts` of one equals the `from_ts` of the other) on both sides of the first whose first delay has passed, as long as the merged read range stays within `maxRangeMs × maxRangesPerGap`, and reads them as one range; the returned detections are attributed to each entry by its `ts_capture` range, and a gap also needs `frame_seq` strictly between its bounds. The number of open entries (gaps and resets) per camera is bounded by `gapFill.maxOpenGaps`; a new entry beyond it removes the oldest: a gap is closed with its remainder counted as lost and reason `overflow`, a reset is dropped without a handler (**PROPOSED**).
- **Closing on errors (doc 12 section 10.1).** A gap is closed before `maxGapAgeMs` only when complete, or on `NOT_AUTHORIZED`, PUBACK 0x87, `RANGE_NOT_AVAILABLE` or `INVALID_REQUEST` without continuation; it is then closed with that error, and its remainder is reported as `unrecovered`, not added to the lost counter. Every other failure (`METADATA_UNAVAILABLE`, PUBACK 0x10, `QUOTA_EXCEEDED`, PUBACK 0x97, timeouts, generic failure, connection down) keeps the gap open; the gap filler tries again at the next repeat time until `maxGapAgeMs`, and only then counts the remainder as lost (CI-22). A gap is closed early only by such an error of its own read, never by the error that stopped the client.
- **Lifecycle.** Closing the last handle of a camera cancels the request on the wire and drops all open gaps of the camera without calling handlers. On `stopped`, the read on the wire is abandoned (its later pages are ignored) and no read is started; open gaps keep ageing and are closed at `maxGapAgeMs` as `maxAge` with their remainder lost, not as errors. On close, all are dropped without handlers.
- **Delivery.** Recovered detections are delivered through `onRecovered` with `origin: "store"`, in `ts_capture` order within a gap, when each page is complete. They are not merged into the live stream and do not change the sequencer state (SD-13). The next page of a gap is requested only after the handler has returned for the previous page (both languages; in Go on the delivery goroutine), so recovered detections are never dropped. The pair of a detection skipped under SD-55 counts for completion and in the `recovered` count of `onGapClosed`, but is never delivered.

### 5.9 Delivery, ordering and back-pressure

Ordering guarantees given to the application:

- Live detections of one camera are delivered in arrival order, which is publication order for one publisher on one topic (doc 12 section 10.1 rules), without row 5 messages.
- Recovered detections are delivered per gap in `ts_capture` order (doc 12 section 10.2 response step 2), on their own handler.
- Event publications are delivered in arrival order, only when newer by `rev`; ordering by `tsStart` is offered by the snapshot (section 3.6).
- No ordering is promised between cameras, or between detections and events.

Back-pressure:

- **TypeScript.** Handlers run synchronously inside the message handler; the SDK keeps no detection queue. In Node.js a slow handler slows reading from the socket, and the bus then drops this client's older detections (doc 12 section 5.4 rule 9). In a browser, messages that arrive while the main thread is busy are buffered by the browser, so handlers must return quickly. When the optional `staleDetectionMs` is set, the SDK skips delivery to the detection handler of a detection whose `ts_capture` is older than the newest one already delivered for the camera by more than that value, after the sequencer has seen it, and counts it (SD-61).
- **Go.** The receive callback decodes, runs the sequencer and the event store, and enqueues; it never calls application code. Local drops happen after the sequencer, so they are never gaps and never cause a store request. The detection queue per subscription is bounded by `DeliveryQueue` (oldest dropped); drops are counted as `droppedLocally` and reported once per burst through `OnError` as `ErrDroppedLocally`. Every queue is bounded: row 5 detections for the late handler share the detection queue of their subscription, and gap, reset and gap-closed reports have their own queue per subscription with the same `DeliveryQueue` bound, oldest dropped and counted (**PROPOSED**, SD-80); recovered pages stay bounded by the one-page rule of section 5.8. The event queue is never truncated: it is coalesced per `event_id` (a newer revision replaces an undelivered older one), so its length is bounded by the number of distinct events with an undelivered change; its length is a metric. One delivery goroutine serves all handlers of a client in arrival order, so a slow handler delays every camera and the events; applications hand heavy work to their own goroutines (SD-53).
- **Acknowledgement.** QoS 1 events are acknowledged by the library once they are received and placed in the event store; the SDK does not withhold acknowledgements.

### 5.10 Metrics and observability

`stats()` (TypeScript) and `Stats()` (Go) return, per camera, the counters of CI-39 (received, gaps, lost, skipped unknown versions, decoding errors) plus: resets, unrecovered, late, duplicate, clock steps back, malformed objects, stale skipped (browser), dropped locally (Go); and in totals: event queue length, request retries, current connection state. An optional metrics sink receives the same values as counters and gauges, named in one table in the SDK source that both languages generate from `api-map.yaml`.

## 6. State machines

### 6.1 Connection lifecycle

The transitions follow doc 12 sections 5.5, 12.1, 12.2 and 12.4.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> FetchingToken: start
    FetchingToken --> Connecting: grant accepted
    FetchingToken --> Backoff: provider failed, retryable
    FetchingToken --> Stopped: TokenRefusedError, or refused after reason rejected
    FetchingToken --> Stopped: grant with another subject or cid_prefix
    FetchingToken --> Closed: close, abort provider signal
    Connecting --> Connected: CONNACK 0x00, resubscribe
    Connecting --> FetchingToken: CONNACK 0x87 token_expired, expiry retry unused
    Connecting --> Backoff: CONNACK 0x87 token_expired, expiry retry used
    Connecting --> FetchingToken: CONNACK 0x86 or 0x87 not_authorized or no error, rejected retry unused
    Connecting --> Stopped: CONNACK 0x86 or 0x87 not_authorized or no error, rejected retry used
    Connecting --> Stopped: CONNACK 0x85
    Connecting --> Backoff: CONNACK 0x88 0x89 0x97 0x9F or other
    Connecting --> Connecting: CONNACK 0x9C 0x9D, usable reference, first redirect of this attempt
    Connecting --> Backoff: CONNACK 0x9C 0x9D, no usable reference or second redirect
    Connecting --> Backoff: network or TLS failure
    Connecting --> Closed: close, drop the socket
    Connected --> Renewing: renewal time reached
    Renewing --> Connected: new connection CONNACK 0x00, old one gets 0x8E silently
    Renewing --> Connected: renewal failed, old connection alive, retry renewal with backoff
    Renewing --> Connecting: old connection ended and new CONNECT still pending
    Renewing --> Backoff: old connection ended and new CONNECT failed
    Renewing --> FetchingToken: DISCONNECT 0xA0 on the old connection, joins the provider call
    Renewing --> Stopped: grant with another subject or cid_prefix
    Renewing --> Stopped: DISCONNECT 0x8E before the renewal CONNECT was sent
    Renewing --> Closed: close, both sockets
    Connected --> FetchingToken: DISCONNECT 0xA0, expiry retry unused, marks it used
    Connected --> Backoff: DISCONNECT 0xA0, expiry retry used
    Connected --> FetchingToken: DISCONNECT 0x98 or 0x87, rejected retry unused
    Connected --> Stopped: DISCONNECT 0x98 or 0x87, rejected retry used
    Connected --> Stopped: DISCONNECT 0x8E not during renewal
    Connected --> Connecting: DISCONNECT 0x9C 0x9D with a usable reference, connection was stable
    Connected --> Backoff: DISCONNECT 0x89 0x8B 0x8D 0x97 0x95 0x96 other, or connection lost, or 0x9C 0x9D on a connection not yet stable
    Connected --> Closed: close
    Backoff --> FetchingToken: delay elapsed, new token needed or provider call in flight
    Backoff --> Connecting: delay elapsed, grant still usable, no provider call in flight
    Backoff --> Closed: close
    Stopped --> FetchingToken: start
    Stopped --> Closed: close
    Closed --> [*]
```

Notes:

- `Backoff` uses the delay of section 5.2 (CI-34). Quota codes (CONNACK or DISCONNECT 0x97) never retry immediately: their delay is the quota delay of section 5.2, never 0 (CI-33); the application is told through an error so it can close unused connections or reduce subscriptions (doc 12 sections 12.1 and 12.2).
- "Expiry retry" and "rejected retry" are the two rules of section 5.2. A new token is needed after `Backoff` when the grant's monotonic deadline has passed (section 5.2), the expiry retry is used, or the grant was refused. A grant that arrives during `Backoff` is used when the delay has elapsed. When the old connection of a renewal ended with the expected 0x8E and the new CONNECT does not succeed, the SDK reports the connection loss to its components (registry, request engine, gap filler) before the backoff.
- DISCONNECT 0x95 and 0x96 also raise `ClientBugError` ("fix the client", doc 12 section 12.2).
- After DISCONNECT 0x97 on a persistent-session connection, the next CONNECT uses Clean Start 1 (section 5.2).
- After any CONNACK 0x00 with Session Present 0 that follows an earlier connection, the registry resubscribes as always and the SDK emits `eventsMayBeMissed` (section 3.6, CI-48).
- `Stopped` keeps subscriptions in the registry; `start()` begins again from `FetchingToken`, asking the provider with reason `initial` and keeping the refused tokens, the rejected-retry flag, the backoff counter n and the pinned subject (SD-73) (for example with a new `instance` after an unexpected takeover, doc 12 section 12.2, or after the application fixed its provider). After `SubjectChangedError` the stores are already cleared and `start()` is refused; the application creates a new client.
- `Closed` is final: `close()` is idempotent, may be called from any state and from inside a handler, and after it completes no handler is called and no timer is left.

### 6.2 Per-camera sequencer

```mermaid
stateDiagram-v2
    [*] --> NoState
    NoState --> Tracking: any message, row 1, record seq and ts, live handler
    Tracking --> Tracking: row 2 next seq, record, live handler
    Tracking --> Tracking: row 3 forward jump, emit counted gap, record, live handler
    Tracking --> Tracking: row 4 seq not above last and ts later, emit reset, schedule reset read, record, live handler
    Tracking --> LateStreak: row 5 late or duplicate, late handler, streak is 1
    LateStreak --> LateStreak: row 5 again, late handler, streak below limit
    LateStreak --> NoState: row 5 again, late handler, streak reaches limit, drop state
    LateStreak --> Tracking: row 2 3 or 4, reset streak
    NoState --> [*]: last handle closed
    Tracking --> [*]: last handle closed
    LateStreak --> [*]: last handle closed
```

The sequencer state survives reconnects (section 5.6). The streak limit is `lateStreakLimit` (doc 12 section 10.1 row 5, to be set). Dropping the state does not close open gaps.

### 6.3 One stored-detection request

One page of one request. The engine runs it once per page and again for a repeat.

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> SubscribingResponse: no response subscription on this connection
    Queued --> Publishing: response subscription granted, no quota pause
    SubscribingResponse --> Publishing: SUBACK granted
    SubscribingResponse --> Failed: SUBACK refused, every queued request fails
    Publishing --> AwaitFirstChunk: PUBACK 0x00
    Publishing --> RetryWait: PUBACK 0x10 or 0x97
    Publishing --> Failed: PUBACK 0x87 or other non-zero
    AwaitFirstChunk --> Assembling: chunk_seq 0 OK, not final
    AwaitFirstChunk --> PageDone: chunk_seq 0 OK and final
    AwaitFirstChunk --> StatusAction: non-OK chunk, final or not
    AwaitFirstChunk --> RetryWait: first-chunk timeout or chunk_seq above 0
    AwaitFirstChunk --> Failed: detections or chunk_seq above page_limit, generic failure
    Assembling --> Assembling: next chunk_seq OK, duplicate ignored
    Assembling --> PageDone: final chunk OK, no holes
    Assembling --> RetryWait: inter-chunk timeout or hole, page discarded
    Assembling --> Failed: detections or chunk_seq above page_limit, generic failure
    Assembling --> StatusAction: non-OK chunk, final or not, page discarded
    StatusAction --> RetryWait: METADATA_UNAVAILABLE or QUOTA_EXCEEDED
    StatusAction --> Restart: INVALID_REQUEST with continuation, restart allowed
    StatusAction --> Failed: other status, unknown status, or restart not allowed
    Restart --> Queued: range from last completed ts_capture plus 1, no continuation
    RetryWait --> Queued: backoff elapsed, new Correlation Data
    RetryWait --> Failed: maxConsecutiveFailures reached
    PageDone --> Queued: continuation not empty, consumer took the page
    PageDone --> Done: continuation empty
    Queued --> Abandoned: connection lost
    SubscribingResponse --> Abandoned: connection lost
    Publishing --> Abandoned: connection lost
    AwaitFirstChunk --> Abandoned: connection lost
    Assembling --> Abandoned: connection lost
    RetryWait --> Abandoned: connection lost
    Abandoned --> Queued: reconnected, new Correlation Data
    Abandoned --> Failed: client stopped or closed
    Queued --> Failed: client stopped or closed
    Queued --> Cancelled: aborted
    SubscribingResponse --> Cancelled: aborted
    Publishing --> Cancelled: aborted
    AwaitFirstChunk --> Cancelled: aborted
    Assembling --> Cancelled: aborted
    RetryWait --> Cancelled: aborted
    Abandoned --> Cancelled: aborted
    Done --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

Notes:

- Every arrow into `Queued` uses new Correlation Data (doc 12 section 10.2, CI-27, CI-45). A chunk the codec skips (unsupported `v` of the response envelope) is treated as not received. The first-chunk timeout starts when the request is published, not at PUBACK (section 5.7).
- The failure counter counts consecutive passes through `RetryWait` and is reset to 0 by each `PageDone`; the delay before repeat k (k from 0) uses the formula of section 5.2 with the connection backoff values (section 5.7).
- During a renewal, requests are abandoned when the new connection becomes current, not when the renewal starts.
- When the client enters `stopped`, the connection ends, so every request reaches `Abandoned` and then `Failed` with the error that stopped the client; on close, `Failed` with `ClosedError`.
- A cancelled request sends nothing more; later chunks with its Correlation Data are ignored.
- "Restart allowed" is the once-per-completed-page rule of section 5.7.

## 7. Overlay helper for the browser

The overlay helper implements steps 1, 3, 5 and 6 of doc 04 section 8.1 for one camera, on data the SDK already has. It is exported from `./overlay` and has no DOM access.

### 7.1 What the SDK provides

```ts
const buf = createOverlayBuffer({ windowMs, stalenessMs });   // both to be set (doc 04 section 8.1; doc 12 section 11)
buf.push(detection);            // live feed (automatic with useOverlayBuffer) or stored detections in playback
const frame = buf.lookup(tFrame);
// frame.state: "boxes" | "empty" | "stale" | "noData"
// frame.objects: [{ trackId, cls, flags, conf, bbox, how: "exact" | "interpolated" | "extrapolated" | "held" }]
// frame.source: { w, h, tsCapture }  for the aspect-ratio check of doc 04 section 9
buf.clear();                    // on seek (doc 04 section 9)
```

- **Buffer.** Detections ordered by `ts_capture`, bounded by `windowMs` behind the newest entry. Only live (rows 1 to 4) and stored detections are pushed; row 5 messages never reach it (doc 12 section 10.1).
- **Selection.** The message with the largest `ts_capture` not later than `tFrame` (doc 04 section 8.1 step 3). A selected message with no objects gives `empty`, which clears the boxes (doc 04 section 3).
- **Interpolation.** For each object of the selected message, if a later message in the buffer has the same `trackId`, the box is interpolated linearly between the two at `tFrame` (step 5).
- **Extrapolation.** Otherwise the box is moved along the track's recent motion, estimated linearly from the track's last two observations in the buffer, for at most `stalenessMs`; a track with one observation is held in place (`held`) (step 6). The motion model is an SDK choice; doc 04 says "recent motion" without a model (SD-36).
- **Hiding.** When `tFrame − ts_capture` of the selected message exceeds `stalenessMs`, `lookup` returns `stale` and no boxes (step 6; doc 12 section 11).
- Boxes are clamped to 0..1 after interpolation and extrapolation.
- Pause needs nothing: `tFrame` does not advance (doc 04 section 9).
- Playback feeds the same buffer from `storedDetectionPages` with a look-ahead window chosen by the application (doc 04 section 10, to be set).
- `lookup` allocates nothing when the result has not changed, so it can run in every `requestVideoFrameCallback` without React re-renders (section 3.9).

### 7.2 What is left to the player integration

- Obtaining `tFrame` for each displayed frame: reading the SEI of the encoded frame (WebRTC encoded-frame transform with `requestVideoFrameCallback`, or SEI parsing in a Media Source Extensions player for HLS) and the fallbacks, as doc 04 section 8.2 describes. The SDK does not parse SEI while its layout and UUID are open (doc 12 section 11).
- Drawing, coordinate mapping, letterboxing, device pixel ratio, box and alert styles (doc 04 section 9).
- Deciding what an aspect-ratio mismatch between `source.w`/`source.h` and the decoded video means; doc 04 section 9 calls it a configuration error and hides the overlay. The helper only returns the two sizes.
- Showing "overlay unavailable" while the connection is down (doc 12 section 12.4, last rule); the helper reports `stale` or `noData`, and the connection state is available from the client.

## 8. Error model and logging

### 8.1 Error classes

Every error has `fatal` (true when the client enters `stopped` or a request fails) and, when it came from the bus, the packet type, the reason code, the `error` user property and the Reason String (doc 12 section 12). Decoding problems are not errors: they are counted (sections 5.5, 5.10).

| Class (TypeScript) | Go | Raised from | Retried by the SDK | Surfaced |
|--------------------|----|-------------|--------------------|----------|
| `ConfigError` | `*ConfigError` | Invalid or missing options; a grant `cidPrefix` that is present but breaks the character rule of doc 12 section 4.2 (SD-72); CONNACK 0x85 (doc 12 section 12.1) | No | `createClient`/`NewClient` and `Subscribe…` throw; at runtime, state `stopped` |
| `TokenProviderError` | `*TokenProviderError` | The application's provider failed, or returned an invalid grant (section 3.2), including a missing or non-string `cidPrefix` and, with `useGrantEndpoints`, an unusable grant endpoint | Yes, with backoff (section 3.2) | Each failure, non-fatal |
| `TokenRefusedError` (thrown by the application) | provider error wrapping `ErrNotAuthorized` or `ErrQuotaExceeded` | The token request was refused | No | State `stopped` |
| `SubjectChangedError` | `ErrSubjectChanged` | A grant for another subject or `cid_prefix` (section 5.2) | No | State `stopped`, stores cleared |
| `NotAuthorizedError` | `ErrNotAuthorized` | CONNACK 0x86, CONNACK 0x87 with `not_authorized` or without `error`, DISCONNECT 0x98 or 0x87, each after the rejected retry; SUBACK 0x87; PUBACK 0x87; `QUERY_STATUS_NOT_AUTHORIZED` (doc 12 sections 10.2, 12.1 to 12.4; doc 06 section 6) | Never with the same token (CI-32) | Yes |
| (none: token expiry is not an error) | | DISCONNECT 0xA0, CONNACK 0x87 `token_expired` (doc 12 section 12.4) | Yes, without backoff, once per expiry (CI-30) | State change only |
| `QuotaExceededError` | `ErrQuotaExceeded` | CONNACK, SUBACK, PUBACK or DISCONNECT 0x97, `QUERY_STATUS_QUOTA_EXCEEDED` (doc 12 sections 12, 14) | Connection: with backoff. Requests: section 5.7. Subscriptions: not until a new grant (CI-33) | Yes |
| `MetadataUnavailableError` | `ErrMetadataUnavailable` | PUBACK 0x10, `QUERY_STATUS_METADATA_UNAVAILABLE`, timeouts (doc 12 section 10.2) | Yes, up to `maxConsecutiveFailures` | After the limit |
| `RangeNotAvailableError` | `ErrRangeNotAvailable` | `QUERY_STATUS_RANGE_NOT_AVAILABLE` | No | Yes |
| `InvalidRequestError` | `ErrInvalidRequest` | `QUERY_STATUS_INVALID_REQUEST` | Once per completed page when a continuation was used (section 5.7) | Yes, as a client error |
| `GenericFailureError` | `ErrGenericFailure` | Unknown `QueryStatus`, `QUERY_STATUS_UNSPECIFIED`, other PUBACK codes (doc 12 sections 7.3, 10.2; doc 06 section 10) | No, not unchanged (CI-28) | Yes |
| `ConnectionError` | `*ReasonCodeError` | CONNACK 0x88, 0x89, 0x9F, other; DISCONNECT 0x89, 0x8B, 0x8D, other; connection loss | Yes, with backoff | After each failed attempt, non-fatal, with the attempt number |
| `TLSError` | `*TLSError` | Certificate chain or host name verification failed | Yes, with backoff | At once, non-fatal |
| `SessionTakenOverError` | `ErrSessionTakenOver` | DISCONNECT 0x8E outside a renewal (doc 12 section 12.2) | No | State `stopped` |
| `ClientBugError` | `*ReasonCodeError` | DISCONNECT 0x95, 0x96 | With backoff | Yes |
| `EventCatchUpError` | `*EventCatchUpError` | The `eventCatchUp` callback rejected (section 3.6) | No | Non-fatal, with the camera list |
| `ClockSkewWarning` | `*ClockSkewWarning` | Computed token lifetime not positive: no `lifetimeMs` and `expiresAt` not later than the local time; the grant is still used (sections 3.2, 5.2) | Not applicable | Non-fatal, once per grant |
| (Go only) | `ErrDroppedLocally` | Delivery queue overflow (section 5.9) | Not applicable | Non-fatal, once per burst |
| `ClosedError` | `ErrClosed` | Calls after `close()`, requests in flight at close | No | Yes |

### 8.2 Logging

- The SDK logs through an injected logger (TypeScript: an object with `debug`, `info`, `warn`, `error`; Go: `*slog.Logger`). With no logger it logs nothing.
- Logged: state changes, reason codes, `error` user properties, Reason Strings (doc 12 section 12), topic names, camera ids, counts, request outcomes, Correlation Data in hex.
- Never logged: the token, any part of it, the CONNECT Password, the client credential (CI-40), payload bytes or decoded payload contents, user properties other than `error`, and the message of an error returned by the token provider.
- The token type is a wrapper whose string, JSON and inspection forms are `[redacted]` (section 9.1), so an accidental log call prints nothing secret.
- **Library debug output (CI-40).** MQTT.js prints every outgoing packet, the CONNECT with its password included, on its `mqttjs:client` debug channel (`_writePacket :: packet: %O`, mqtt 5.17.0). The transport adapter therefore always passes the MQTT.js option `log` set to a function that discards its arguments, so that channel does not exist for SDK connections, whatever `DEBUG` or `localStorage.debug` says. The adapter passes the password as a string, never as a buffer. For paho.golang, the SDK never sets the paho `Debug` or `Errors` loggers to a logger that receives packets. The CI-40 test runs every scenario with `DEBUG=*` (Node.js) and `localStorage.debug = "*"` (browser) and scans all output for the token as raw text, hex, base64 and base64url; it must pass before any release and after every change of the `mqtt` or `mqtt-packet` version (SD-46).

## 9. Security requirements on the SDK

### 9.1 Token handling

- The browser SDK follows doc 12 section 5.1, "Token handling in a browser" (**PROPOSED**), and CI-06, CI-41, CI-42: the token goes only into the CONNECT Password; it is held only in memory; it is never put in the URL, query string, sub-protocol, a cookie, an HTTP header or browser storage.
- The SDK does not use MQTT.js `transformWsUrl` or `createWebsocket`, the two hooks that could alter the WebSocket URL or sub-protocol.
- **Secret wrapper (SD-38).** TypeScript: a class holding the value in a `#private` field, with `toString`, `toJSON`, `valueOf` and the `Symbol.for("nodejs.util.inspect.custom")` method returning `[redacted]`. Go: a struct with an unexported field and `String`, `GoString`, `Format`, `MarshalText`, `MarshalJSON` and `LogValue` returning `[redacted]`, built with `sitesafety.NewSecret`. It is unwrapped only inside the transport adapter when the CONNECT is built.
- **Errors.** Errors never carry a grant, a token or an option value: `ConfigError` names options only; `TokenProviderError` keeps the provider's error as `cause` without copying its message into SDK logs.
- **Library objects.** The MQTT library client object (which holds the password in its options) is never exposed by the API, events or errors. The adapter releases it when the connection closes.
- On renewal, stop, subject change and close, the SDK drops every reference it holds to the old token, except the SHA-256 digests of refused tokens, kept until close so that a refused token is never sent again (section 5.2, SD-59).
- The SDK never decodes or validates the token (CI-04, CI-05); it has no JSON Web Token dependency.
- The Node.js and Go SDKs take no client credential either. The examples show the credential held by the backend's own token provider.
- **Subject pinning** (section 5.2) prevents state built for one user from being served to another user in the same browser tab.

### 9.2 TLS

- No option for an unencrypted connection exists in any build (CI-01). URL schemes other than `mqtts://` and `wss://` are refused, for `endpoint`, grant endpoints and Server References.
- **Verification always on (CI-03, SD-47).** Node.js: the adapter sets `rejectUnauthorized: true` explicitly on both transports (TCP and WebSocket), so the environment variable `NODE_TLS_REJECT_UNAUTHORIZED` has no effect on SDK connections; the only TLS options an application may pass are `ca` and `minVersion`; `rejectUnauthorized`, `checkServerIdentity`, `servername` and an `agent` are refused with `ConfigError`. Go: `WithTLS` takes only `TLSOptions{RootCAs *x509.CertPool; MinVersion uint16}`, not a `*tls.Config`, and refuses a `MinVersion` below TLS 1.2 or above TLS 1.3 with `ConfigError`; the SDK builds the `tls.Config` itself with `ServerName` equal to the host it dials (also after a Server Reference) and `InsecureSkipVerify` false. A private CA is supplied by adding it to the trusted set, never by turning verification off.
- Minimum TLS version 1.2 in Node.js and Go (**PROPOSED**, doc 12 section 4.1), raised by option when the security specification sets the floor. In the browser the TLS version is the browser's choice.
- The simulator does not need an exception: it serves TLS with a certificate from a throwaway local CA generated at start, and tests add that CA to the trusted set (section 10.1). There is no "simulator profile" that weakens TLS in the SDK.
- **Redirects.** Server References are followed only to allowed hosts (section 5.2), so a misconfigured endpoint cannot send tokens to another domain (**PROPOSED**, OQ-3).

### 9.3 Dependency policy and supply chain

- Runtime dependencies are kept to the transport and the codec: TypeScript `mqtt` and `@bufbuild/protobuf`; Go `github.com/eclipse/paho.golang` and `google.golang.org/protobuf`. Adding a runtime dependency needs a decision entry (section 13).
- Versions are pinned exactly (no ranges) in `package.json` and `go.mod`. `package-lock.json` and `go.sum` are committed; CI installs with `npm ci --ignore-scripts` and builds Go with `-mod=readonly`.
- The lock file protects the SDK's own builds only, because a library's lock file is not published: a Node.js consumer resolves the dependencies of `mqtt` (caret ranges) at install time. The README tells consumers to commit their own lock file and to bind the scope with `@example:registry=https://npm.pkg.github.com` in `.npmrc`. The organisation also registers the `@example` scope on the public npm registry, so the name cannot be taken there (SD-69).
- The npm package is published from CI with provenance. For Go, consumers of the private module set `GOPRIVATE` to its path; public dependencies stay verified by the checksum database.
- CI runs `npm audit` and `govulncheck` (module `golang.org/x/vuln`, v1.10.0 seen) on every change; a finding of high severity blocks the release.
- `mqtt` 5.17.0 declares dependencies used by its command-line tools (for example `commist`, `help-me`, `minimist`). They are installed in Node.js consumers but are not in the browser build, which uses the library's pre-bundled file. This is accepted and recorded (SD-02).
- Updates are made by pull request with the library's change log read, the full conformance suite run (including the CI-40 debug scan) and the decisions table updated when the version is named here.
- Releases are built in CI from a tag; the package and the Go module tag are produced from the same commit, and the release notes record the `proto/SOURCE` hashes.

## 10. Simulator

### 10.1 What it is

A single Go program in `simulator/` that runs, in one process:

| Part | What it does | Built on |
|------|--------------|----------|
| Broker | MQTT 5 over TCP with TLS and over WebSocket with TLS on localhost, with a throwaway CA | `github.com/mochi-mqtt/server/v2` v2.7.9, embedded (SD-31) |
| Token stand-in | Issues opaque random tokens with an expiry, lifetime, subject, `cid_prefix` and camera list through a local HTTPS endpoint for the examples, and through a Go call for tests; checks them on CONNECT. The HTTPS control endpoint requires `Content-Type: application/json` on requests with a body, refuses a request with a foreign `Origin`, and checks `Host` | Broker hooks |
| Enforcement stand-in | Applies the checks of doc 12 section 5.4 that a broker hook can apply: User Name equal to the subject, Client Identifier prefix, will refused, subscription forms of doc 12 section 6.2, camera and topic-type scope, publish rule for requests | `OnConnect`, `OnACLCheck`, `OnSubscribe`, `OnPublish` hooks |
| Publisher | Publishes detections (QoS 0) and events (QoS 1) from a scenario | Inline client |
| Store stand-in | Subscribes to `site/+/cam/+/detections/query`, keeps every detection it published, answers with chunked pages, continuation, statuses and delays from the scenario | Inline client subscription and packet injection with MQTT 5 properties |
| Packet recorder | Records every packet the client sends and receives, the WebSocket handshake (path, query, headers stored verbatim, so a token placed outside the Password can be detected, sub-protocol) and the WebSocket frame types. For CONNECT it stores a SHA-256 of the Password, never the Password. The `remote` field and the relative order of records from different connections are not part of the outcome compared between runs (section 10.4 rule 5) | Hooks and a wrapper around the WebSocket listener |

Evidence for the broker features relied on (mochi-mqtt v2.7.9 source):

- `OnConnect` may refuse a connection after the hook sends its own CONNACK with `SendConnack` (reason code and properties).
- `DisconnectClient` sends DISCONNECT with a reason code, and `OnPacketEncode` lets a hook add user properties such as `error` to outgoing packets. `Server.Close` can deadlock when a client disconnects at the same moment (`Clients.GetByListener` takes the read lock twice), so the simulator disconnects every client itself before calling it. The library logs whole packets under the keys `pk` and `packet` on some errors, and a CONNECT holds the token, so its log passes through a redaction handler.
- SUBACK codes per filter come from `OnACLCheck` (0x87) or `OnSubscribe`.
- PUBACK 0x87 comes from `OnACLCheck`. PUBACK 0x10, 0x97 and other codes are written by the `OnPacketEncode` hook, which replaces the reason code of the outgoing PUBACK for a request the scenario marks (0x10 whenever the store stand-in is stopped); the broker never sends 0x10 by itself. The library writes an acknowledgement reason code below 0x80 only when the packet has properties, so the simulator sends PUBACK 0x10 with a Reason String; that Reason String is a simulator artefact (doc 12 section 10.2 request step 3).
- The inline client can subscribe with a handler, and `InjectPacket` can publish a packet with properties.
- The WebSocket listener offers the sub-protocol `mqtt`, refuses a handshake that does not offer it, and accepts every `Origin`.
- Outbound topic aliases are assigned when the client advertises a Topic Alias Maximum.

### 10.2 What it can and cannot reproduce

| Doc 12 behaviour | Reproduced | Notes |
|------------------|------------|-------|
| CONNECT field checks, CONNACK 0x85, 0x86, 0x87 with `error`, 0x88, 0x89, 0x97, 0x9C, 0x9D, 0x9F (sections 4.2, 12.1) | Yes | Scripted or rule-driven |
| Will refused (section 5.4 rule 5) | Yes | |
| DISCONNECT 0xA0 at token expiry with `error` = `token_expired` (section 5.4 rule 7) | Yes | Triggered by a scenario step |
| DISCONNECT 0x98, 0x87, 0x8E, 0x89, 0x8B, 0x8D, 0x97, 0x95, 0x96, 0x9C, 0x9D and other codes (section 12.2) | Yes | 0x8E is produced naturally by a takeover |
| Takeover with the same Client Identifier (section 5.5) | Yes | Standard broker behaviour |
| SUBACK 0x87, 0x8F, 0x97, 0x9E; wildcard expansion against the token; exact-only mode; granted QoS (sections 6.1, 6.2, 12.3) | Yes | Expansion in a hook; exact-only is a scenario setting; granted QoS clamped to the topic's maximum; `site/+/cam/{camera_id}/…` refused with 0x87; the subscription limit (0x97) is a scenario value per connection, or scripted |
| Request publish rule and PUBACK 0x10, 0x87, 0x97, other (sections 5.4 rule 4, 10.2) | Yes | 0x87 by `OnACLCheck`; the others written by `OnPacketEncode` |
| Chunking, duplicates, holes, non-OK chunks, continuation, statuses, timeouts (section 10.2) | Yes | Scripted per request |
| Topic aliases towards the client (section 4.2) | Yes | |
| Persistent session, Session Present 1, queued QoS 1 events (section 5.5) | Yes | Basic broker sessions |
| Trimming of persistent sessions against a new token, grace period (section 5.4 rule 8) | Partly | Trimming in a hook, on by default (a scenario can turn it off), before anything is delivered; no grace period and no discard at `exp` |
| Session-ownership refusal (section 5.4 rule 2) | Yes | Rule-driven (owner = subject and `cid_prefix`), and scriptable as CONNACK 0x85 |
| Bus-side token validation as the platform does it: signature, `iss`, `aud`, claims (section 5.3) | No | The stand-in token is opaque random bytes; the SDK treats every token as opaque, so its behaviour does not depend on this |
| Identity forwarding to the store as user properties (section 10.2 response step 1) | Partly | Client-sent `azp`, `sub`, `client_id` removed and `sub`, `client_id` set; no `azp`; not visible to the client |
| `Origin` check on the WebSocket handshake (section 5.1) | No | The stock listener accepts every origin; the handshake is recorded instead |
| Per-client queue bound and DISCONNECT 0x97 under real load (section 5.4 rule 9) | Scripted only | The disconnect is scripted, not caused by load |
| Silent discard above the client's Maximum Packet Size (section 4.2) | No | Broker-specific |
| Receive Maximum flow control | No | Not exercised |
| Overlapping subscriptions delivering one copy per subscription (section 6.2) | Scripted only | The publisher sends the duplicate |
| Message Expiry of requests and responses (section 7.2) | No | Responses carry none; late answers are scripted instead. Delivered detections and events carry no Message Expiry Interval, as section 7.2 says |
| Real limits, timeouts, token lifetime, TLS floor (sections 4.1, 14) | No | Scenario values only |
| Broker or fan-out service in front (section 3) | No | Behaviour towards the client is meant to be the same |
| Store batching and backfill timing (section 10.1 rules) | Scripted only | The store stand-in can delay or withhold messages per scenario |

### 10.3 Scenario scripts

A scenario is a YAML file: cameras, a token plan, a publication timeline, store behaviour, injected faults, and expected client-visible outcomes. Steps are triggered by recorded client packets or by earlier steps ("after SUBACK", "after 50 detections", "after the renewal CONNECT"), never by the simulator's clock (section 10.4).

| Id | Scenario | Exercises |
|----|----------|-----------|
| SC-01 | Steady stream on several cameras, exact topics, events with several revisions | Decode, delivery, counters |
| SC-02 | Counted gap: detections withheld from the live feed but stored; store returns them after a delay; a long gap split by `maxRangeMs` | Sequencer row 3, gap filler, completion |
| SC-03 | `frame_seq` reset with later `ts_capture` | Row 4, reset read, `gaps` unchanged |
| SC-04 | Late and duplicate detections, a run of late messages up to the streak limit, a clock step back | Rows 2 and 5, late handler, state drop |
| SC-05 | Store down: no responder (PUBACK 0x10), `METADATA_UNAVAILABLE`, silent responder (timeouts) | Request engine retries and give-up; gap kept open |
| SC-06 | Token expiry: DISCONNECT 0xA0 with `token_expired`; CONNACK 0x87 with `token_expired`; Session Present 1 on a persistent session | Immediate renewal once, resubscribe |
| SC-07 | Planned renewal by takeover; renewal failure; old connection ending during renewal; publication after the renewal waits for the resubscription | 0x8E ignored, old connection kept, Renewing transitions |
| SC-08 | Quota: CONNACK, SUBACK, PUBACK and DISCONNECT 0x97, `QUERY_STATUS_QUOTA_EXCEEDED`, discarded session; Clean Start 1 after 0x97 on a persistent session | Backoff, quota pause, missed-events report |
| SC-09 | Not authorized: CONNACK 0x87 `not_authorized`, CONNACK 0x86 twice, DISCONNECT 0x98 and 0x87, CONNACK 0x00 followed at once by 0x98 twice, SUBACK 0x87, PUBACK 0x87 | Rejected retry, no reuse of a refused token |
| SC-10 | Chunked pages, duplicate chunk, missing chunk, non-OK chunks with and without `final_chunk`, multi-page continuation, `INVALID_REQUEST` on a continuation twice separated by a completed page, a chunk with one undecodable detection | Reassembly and paging |
| SC-11 | Events: duplicates, lower `rev` after higher, late events, catch-up results overlapping live ones, a revision that stops matching a filter | Revision rule, filter follow-up |
| SC-12 | Wildcards refused, exact topics only; exact and wildcard handles on the same camera | Exact-only operation, widest filter |
| SC-13 | 0x9C and 0x9D with a Server Reference list to a second listener; a reference to a host not allowed; two redirects in a row | Redirection policy |
| SC-14 | Topic aliases from the broker | Alias resolution |
| SC-15 | Bad configuration: CONNACK 0x85; invalid `cid_prefix` from the token stand-in; untrusted CA; wrong host name; `NODE_TLS_REJECT_UNAUTHORIZED=0` with an untrusted CA on wss | Config and TLS errors |
| SC-16 | Server busy, shutting down, keep-alive timeout, unknown DISCONNECT code, connection cut during a request; publications wait for the SUBACK of the subscription that carries them | Backoff, request re-issue |
| SC-17 | Unexpected takeover by another client with the same identifier | `SessionTakenOverError` |
| SC-18 | Recording run: asserts every packet and handshake against doc 12 | CONNECT fields, SUBSCRIBE options, request properties, no will, no token outside the Password |
| SC-19 | Renewal by takeover while a multi-chunk request is in flight | Request re-issued once, no duplicate delivery |
| SC-20 | Subscription closed during a gap fill; client closed during CONNECT | No handler call and no packet after close |
| SC-21 | Token stand-in returns another subject or `cid_prefix` on renewal | No CONNECT with it, `SubjectChangedError` |
| SC-22 | Browser: example mounted under React StrictMode | One connection, one SUBSCRIBE per camera |

### 10.4 Determinism

Assertions are on outcomes the client exposes (delivered sequence, counters, errors, recorded packets), never on elapsed time. To keep outcomes independent of machine speed:

1. The simulator never acts on its own clock. Token expiry (DISCONNECT 0xA0), store answers and faults are triggered by scenario steps that wait for a recorded client packet (for example: expire the token after the renewal CONNECT of SC-07 has, or has not, been seen, as the step says).
2. Every scenario states, for each SDK timer it relies on, which recorded packet proves that the timer fired; the simulator waits for that packet with a generous limit that only fails the test. A scenario that holds a request lists the request timeout among its timers. A step that publishes for a client waits for the SUBACK of the subscription that will carry the publication, never for CONNACK or for the incoming SUBSCRIBE; a scripted disconnect placed right after CONNACK is never followed by a trigger that counts SUBACKs of that connection.
3. SDK timing values in scenarios are chosen so that no two timers of one scenario are within a factor of ten of each other. They are test values, not platform values, and the SDK ships none of them.
4. The TypeScript and Go integration tests may inject the SDK clock through `./testing` or `internal/testhooks` to shorten waits, but never assert on it.
5. Each scenario is run 20 times in CI when it is introduced and must give identical outcome records. Every scenario SC-01 to SC-22 is also run end to end against a reference client in the simulator's own tests, so each script can reach its end with a client that follows doc 12.

Payloads are generated from a seed in the scenario, and the store stand-in serves exactly the messages the publisher stored, with chunk boundaries and faults taken from the script. Randomness inside the SDK (jitter, Correlation Data, instance) comes from the injected source and is seeded in tests; Correlation Data uniqueness is still asserted (SD-64).

## 11. Test strategy

### 11.1 Unit tests with a fake clock

The core (session manager, registry, codec, sequencer, gap filler, request engine, event store, overlay buffer) runs against a fake transport, a fake clock and a seeded random source. Unit tests cover every row and transition of sections 5 and 6, including:

- backoff bounds and the formula of section 5.2 over many seeds, with the same expected values in both languages;
- a provider that always returns an expired token: attempt times follow the backoff after the first free reconnect;
- CONNACK 0x00 followed at once by DISCONNECT 0x98, twice: `stopped` after exactly two tokens;
- a fake clock ahead of the grant's expiry by twice the lifetime: no renewal loop, one `ClockSkewWarning`;
- two handles on one camera, and exact plus wildcard handles;
- a grant for another subject.

TypeScript uses Vitest (5.1.2 seen); Go uses the standard `testing` package.

### 11.2 Shared conformance data

- `conformance/vectors/` (format 1): per case a binary payload (`<case>.bin`) and a JSON file with the `topic` (the message type follows from it, CI-12), the `message` name, `payload_size` and `payload_sha256`, `wire` (the payload decoded by the generated code in the proto3 JSON mapping, or null when it cannot be decoded at all) and `expect`: `result` (`decoded` or `skipped`), for a skipped message the `counter` that rises (`skipped_unknown_versions` or `decoding_errors`), `malformed_objects`, the public decoded `value`, and for responses the optional `counters` and `skipped_pairs` (SD-55). 64-bit values are decimal strings; each `bbox` value is the float64 quotient `value / 65535` after clamping on the integers, exact in JSON; `conf` is the shortest decimal of the 32-bit value and is compared after rounding to 32 bits (`Math.fround`, `float32`) (SD-68).
- Cases: every field set, every optional field absent, unknown fields at known and new numbers, `v` = 0, absent and 2, unknown vocabulary values, `bbox` with 3 and 5 values and with 65536, `bbox` sums above 65535, 64-bit values at 2^53 − 1, 2^53 and −2^53, payload ids not equal to the topic, response chunks of every status, a response chunk holding one good and one unrepresentable detection, every alert shape of doc 04 section 4, and the wire-format cases of section 5.5 (truncated payload, wrong wire types at the top level and nested, a `v` that is not a varint, a `uint32` varint above 2^32 − 1, invalid UTF-8, an empty `event_id`; CI-49).
- Vectors, sequences and rule files are written deterministically by the Go program `conformance/gen` (vectors with the low-level wire encoder, so malformed cases can be written) and committed. An oracle in the generator applies the rules to `wire` while each case also declares its outcome; the generator refuses a case whose computed outcome differs from its declaration, or a decoded case whose payload does not re-encode to the same bytes.
- `conformance/sequences/` (format 1): per scenario one camera, a `config` (`late_streak_limit`; `gap_fill` with `first_delay_ms`, `repeat_every_ms`, `max_gap_age_ms`, `max_range_ms`, `max_ranges_per_gap` and `max_open_gaps`, absent when gap filling is off) and `steps` on a fake monotonic clock (`at_ms`), each an input (`message`, `advance`, `answer` of a read with its status, detections, skipped pairs and `final`, or `stop`) with the expected doc 12 section 10.1 row, the ordered effects (`clock_step_back`, `gap`, `reset`, `live`, `late`, `state_dropped`, `read`, `recovered`, `gap_closed` with reason `complete`, `max_age`, `error`, `overflow` or `too_large`) and the sequencer state, and `final` counters and state. They cover every row of doc 12 section 10.1 and their order, a case asserting `gaps` = 0 after a reset, and the gap-filler rules of section 5.8.
- `conformance/rules/`: `event-filters.json` (filter validation, matching and retention, section 3.6), `endpoints.json` (endpoint grammar per platform `go`, `node` and `browser`, section 3.1) and `server-references.json` (splitting and target choice for `go` and `node`, section 5.2). Both languages run the same files (SD-32); a case that one language cannot express (the 2^53 rule, TypeScript only) carries `expect_by_language`. `conformance/README.md` lists the shared rules these files pin (codec R1 to R7, event filters E1 to E5, endpoints U1 to U4, Server References S1 to S4, gap filler G1 to G9, request engine Q1 to Q6); the request-engine rules are pinned by unit tests in each language, because no shared file covers the request engine.

### 11.3 Integration tests against the simulator

- Node.js and Go clients run every scenario of section 10.3 over TCP with TLS; Node.js also over WebSocket with TLS.
- The browser build runs the browser-relevant scenarios in headless browsers through Playwright (1.65.2 seen; SD-33), against the simulator's WebSocket listener; the test browser trusts the throwaway CA.
- Every scenario run, with `DEBUG=*` (Node.js) and `localStorage.debug = "*"` (browser), scans all SDK logs, library debug output and recorded packets for the token as raw text, hex, base64 and base64url (CI-40, CI-41).
- After each browser run the test reads `localStorage`, `sessionStorage`, IndexedDB and cookies and asserts the token is in none of them (CI-42).

### 11.4 Traceability from doc 12 conformance items

"Unit" means section 11.1, "Vectors" and "Sequences" section 11.2, "SC-nn" the scenario of section 10.3, "Inspection" a review item on the release checklist.

| CI | Covered by |
|----|-----------|
| CI-01 | Unit (scheme refusal in options, grants and references); Inspection (no plain transport in code); SC-18 |
| CI-02 | SC-18 (negotiated sub-protocol and frame types recorded); browser and Node.js WebSocket |
| CI-03 | Unit (refusal of options that disable verification); SC-15 (untrusted CA, wrong host name, `NODE_TLS_REJECT_UNAUTHORIZED=0`); TLS floor: not testable until the floor is set |
| CI-04 | Unit (identifier builder, `cid_prefix` and `instance` checks); SC-18; Inspection (no token decoding) |
| CI-05 | SC-18; Inspection (no token decoding, no JSON Web Token dependency) |
| CI-06 | Inspection (browser options have no credential field); type tests |
| CI-07 | SC-18 (browser); Unit (browser entry refuses `persistentSession`) |
| CI-08 | Unit (resubscribe after every CONNACK 0x00 except filters refused with the token in use); SC-06 (Session Present 1) |
| CI-09 | SC-18 |
| CI-10 | Unit (filter builder over all API inputs); SC-18 |
| CI-11 | Unit; SC-18 |
| CI-12 | Vectors; SC-18 (simulator sends neither Content Type nor Payload Format Indicator) |
| CI-13 | Vectors |
| CI-14 | Vectors |
| CI-15 | Vectors |
| CI-16 | Vectors |
| CI-17 | Vectors |
| CI-18 | Vectors (TypeScript; upper and lower bound) |
| CI-19 | Unit; SC-11 |
| CI-20 | Sequences; SC-02 |
| CI-21 | Sequences; SC-03; SC-04 |
| CI-22 | Unit (fake clock); Sequences (empty range, too large, merging, overflow, stop); SC-02; SC-03; SC-05 |
| CI-23 | Unit; SC-18 |
| CI-24 | SC-18 (packet order) |
| CI-25 | Unit (including the `page_limit` rule); SC-10 |
| CI-26 | SC-10 |
| CI-27 | Unit (fake clock); SC-05; SC-10 |
| CI-28 | Unit; SC-05; SC-08; SC-09 |
| CI-29 | Unit; Vectors (response statuses); SC-10 |
| CI-30 | Unit (fake clock: zero delay on the first expiry, backoff delay on the second, provider called once per attempt, free reconnect re-armed only after `resetAfterMs`); SC-06 |
| CI-31 | Unit (fake clock, monotonic renewal time); SC-07 |
| CI-32 | Unit (no CONNECT carries a refused token); SC-09 (the recorder stores a SHA-256 of each CONNECT Password; no two consecutive CONNECT packets after a refusal carry the same hash) |
| CI-33 | Unit (fake clock, `random` 0: delay before the next CONNECT, SUBSCRIBE or request is the quota delay of section 5.2, never zero); SC-08 |
| CI-34 | Unit (bounds over seeds, the delay may be 0 ms, reset, no overflow); SC-16 |
| CI-35 | Unit (stable and young connection); SC-13 |
| CI-36 | Unit; SC-18 |
| CI-37 | SC-14 |
| CI-38 | SC-18 |
| CI-39 | Unit; SC-02; SC-04 |
| CI-40 | Inspection; debug-enabled scan in every scenario (section 11.3) |
| CI-41 | Inspection; SC-18 (browser handshake recorded) |
| CI-42 | Inspection; browser storage check (section 11.3) |
| CI-43 | Unit; SC-10 |
| CI-44 | Unit (0x8E before and after the renewal CONNECT); SC-07; SC-19 |
| CI-45 | Unit; SC-16; SC-19 |
| CI-46 | SC-12 |
| CI-47 | Vectors |
| CI-48 | Unit (fake transport: Session Present 0 after an earlier connection; browser resubscription; per-camera times; scopes); SC-08; SC-11 |
| CI-49 | Vectors (codec cases of section 11.2); Unit (an embedded detection breaking the rules) |

### 11.5 Not verified until a real platform exists

- Token issue and validation by the stream access service and the bus: signature, claims, audience, clock tolerance (doc 12 section 5.3), and the real token response format of "Request metadata token" (doc 06 section 5), including the lifetime output.
- All platform values: endpoints, Keep Alive, Receive Maximum, maximum message and request sizes, timeouts, token lifetime, renewal point, limits (doc 12 sections 4.2 and 14). The SDK is tested only with scenario values.
- The TLS floor (CI-03) and the browser's TLS behaviour against the real endpoint.
- The `Origin` check and the endpoint's handling of the WebSocket handshake (doc 12 section 5.1).
- Wildcard expansion by the real endpoint, and whether it supports it at all (doc 12 section 6.2).
- Real store latency, writer batching and backfill after an uplink outage, which decide whether the gap filler's delays find the messages (doc 12 section 10.1).
- Persistent-session trimming and the queue bound under real load (doc 12 section 5.4 rules 8 and 9), silent discard above Maximum Packet Size, Receive Maximum flow control, Message Expiry.
- Interoperability with the chosen broker product or fan-out service (doc 12 section 3).
- The event list operation used by catch-up (doc 12 section 5.5). It is built in the platform (`GET /v1/events` with a cursor) but has not been run against the SDK; the SDK uses a simulator stand-in.
- Overlay matching accuracy against real video (doc 04 section 8.4), which also depends on the player integration.

## 12. Versioning and release

- **SDK version.** Semantic versioning, independent of the schema version `v`. The TypeScript package and the Go module are released together with the same version number from one commit; the Go tag is `go/vX.Y.Z` because the module sits in the `go/` directory (SD-35, SD-40).
- **Before schema version 1 is released** (doc 04 section 6 rule 2) and while doc 12 items are **PROPOSED**, the SDK stays at 0.x. Any confirmed change to a proposed item may break the 0.x API.
- **Additive schema change** (doc 12 section 7.3): a new optional field is passed through as unknown by older SDKs; a minor SDK release exposes it.
- **Breaking schema change** (a new `v`): a minor SDK release adds decoding of the new version while keeping the old one, during dual publication (doc 04 section 6 rule 7). How a consumer selects a version is open (doc 12 section 7.3); the SDK implements it when it is decided. Dropping an old version from the supported set is a major SDK release.
- **SDK API change** that breaks callers: major release.
- **Compatibility record.** Each release notes the supported `v` values, the `proto/SOURCE` commit and hashes, the doc 12 revision it was checked against, and which items are behind the **PROPOSED** label.
- **Distribution.** TypeScript to the GitHub Packages npm registry under the `@example` scope (SD-42, SD-69); Go through the private module path with `GOPRIVATE`. Consumers need read access to the private repository.

## 13. Design decisions and open points

### 13.1 Design decisions

Rows SD-01 to SD-44 keep their ids; amended rows say "amended". New rows start at SD-45.

| Id | Choice | Reason | Alternatives |
|----|--------|--------|--------------|
| SD-01 | One TypeScript package with `browser` and `node` export conditions and `./overlay`, `./react`, `./testing` subpaths (amended: `./testing`) | Doc 12 section 13 asks for one package; conditions keep TCP code out of browsers | Two packages; one entry with runtime detection |
| SD-02 | `mqtt` (MQTT.js) 5.17.0 for TypeScript | Supports MQTT 5 properties (Response Topic, Correlation Data, user properties), WebSocket in browsers with a pre-bundled browser build, TCP with TLS in Node.js, inbound topic aliases, disabling its own reconnect, and replacing its logger (`log` option) | Other browser MQTT 5 clients with less use and fewer of these features |
| SD-03 | `@bufbuild/protobuf` and `@bufbuild/protoc-gen-es` 2.17.0 for TypeScript code generation, as an internal layer | Keeps unknown fields by default and reads 64-bit integers as `bigint`, so the SDK can apply the 2^53 rule itself | `ts-proto` (2.23.13 exists), which has its own 64-bit options |
| SD-04 | `buf` (npm `@bufbuild/buf` 1.76.0) for lint, breaking-change check and generation in both languages | One tool for both languages and the breaking check of section 2.2 | `protoc` with plugins and no breaking check |
| SD-05 | `github.com/eclipse/paho.golang` v0.24.0, low-level `paho` package (amended reason) | MQTT 5 with properties, inbound topic aliases, DISCONNECT and CONNACK properties including Server Reference; the low-level client leaves reconnect timing, token requests between attempts and the second renewal connection to the SDK | `autopaho` (own reconnect loop and timing; one connection at a time); its `rpc` extension (fixed response topic, one response) |
| SD-06 | `google.golang.org/protobuf` v1.36.11 with `protoc-gen-go` | Standard Go runtime; keeps unknown fields by default; `optional` gives pointers | Third-party generators |
| SD-07 | Hand-written public types over generated code, in both languages | Public values differ from wire values (bbox, 64-bit, presence) | Exposing generated types |
| SD-08 | TypeScript live feeds as listener callbacks returning a handle; async iterators only for stored queries | Section 3.4 | Async iterators for live feeds; Node.js `EventEmitter` |
| SD-09 | Go handlers called from a delivery goroutine with bounded queues; `iter.Seq2` for queries | Section 4.3 | Channels returned to the caller |
| SD-10 | The SDK's session manager owns reconnects; library reconnect is off | Doc 12 sections 12.1 to 12.4 need per-code behaviour and a new token per attempt | Library reconnect with hooks |
| SD-11 | Doc 12 "to be set" values the SDK needs to act are required options with no default; values that only bound what the SDK sends are optional (amended) | Avoids shipping invented platform values without blocking optional MQTT limits | Defaults later overridden |
| SD-12 | Gap detection always on; gap filling off unless configured | Live overlays do not need filling (doc 12 section 10); counters are always wanted (CI-39) | Filling on by default |
| SD-13 | Recovered detections on a separate handler with `origin: "store"`, not merged into live order | Doc 12 is silent; merging would delay live delivery | Reordering buffer that merges |
| SD-14 | Row 5 messages go only to an optional late handler, never to the live handler or overlay; counted (amended; PROPOSED, OQ-4) | Doc 12 section 10.1 row 5 forbids drawing them; nothing reads them back, so a backend that needs them must be able to receive them | Discarding them; delivering them flagged late on the live handler |
| SD-15 | Sequencer state kept across reconnects in all builds while any handle covers the camera | Makes disconnection gaps visible (doc 12 section 10.1 rules) | Browser drops state on reconnect |
| SD-16 | `eventRetentionMs` required when events are subscribed; eviction rule of section 3.6, where an event with an active alert counts as open (amended twice); QoS 1 acknowledged on acceptance (amended; PROPOSED, OQ-6) | No silent unbounded default; long-running backends stay bounded | Keep everything by default |
| SD-17 | Unknown `severity` passes a minimum-severity filter; unknown `verification` passes a verification filter (amended) | Hiding an unknown value is the riskier error (doc 12 section 9.2) | Unknown fails the filter |
| SD-18 | Absent fields are `undefined` in TypeScript | Matches optional properties and the generated layer | `null` |
| SD-19 | camelCase field names in TypeScript, Go names in Go | Idiomatic in each language; doc 04 names are mapped one to one | snake_case in TypeScript |
| SD-20 | Payload `site_id`/`camera_id` not equal to the topic (or, in a response, to the request): skip and count (amended) | The topic decides routing (doc 12 section 6.1); a mismatch is a publisher fault | Trust the payload |
| SD-21 | Signed 64-bit values below −(2^53 − 1) are decoding errors in TypeScript | Doc 12 section 7.4 as amended | Upper bound only |
| SD-22 | Response topic subscribed on the first request of each connection; a refused SUBACK fails every request queued for it (amended) | Clients that never query hold no extra subscription | Subscribe at every connect |
| SD-23 | One gap-fill request per camera on the wire at a time; a gap holds the slot only while its request is on the wire (amended) | Bounds load on the store without starving later gaps | Parallel per gap; slot held for the gap's life |
| SD-24 | A renewal by takeover abandons in-flight requests when the new connection becomes current, and re-issues them (amended) | Doc 12 section 10.2 as amended | Keep waiting for answers on the new connection |
| SD-25 | `INVALID_REQUEST` after a continuation: restart from the last completed page's last `ts_capture` + 1, once per completed page (amended) | Doc 12 section 10.2 as amended; slow paged reads survive repeated marker expiry without looping | Once per query; unlimited |
| SD-26 | Retry limit for timeouts, `METADATA_UNAVAILABLE` and quota on requests is `maxConsecutiveFailures`, counted per page (amended) | Doc 12 section 10.2 as amended | Unlimited retries; per query count |
| SD-27 | Topic Alias Maximum is an option; when unset the CONNECT carries no value (0, aliases off) | Doc 12 section 4.2 allows any value; no number is invented | A fixed non-zero value |
| SD-28 | Endpoint URLs with user information or a query string are refused; amended: the full grammar of section 3.1 (port required for `mqtts://`, no path there, lower-case host, no fragment), also for grant endpoints, which make a grant invalid with `useGrantEndpoints` (PROPOSED) | Nothing secret may travel in the URL (CI-41); both languages accept and refuse the same strings (`conformance/rules/endpoints.json`) | Allow and trust configuration |
| SD-29 | Server Reference: space-separated list, first acceptable `mqtts://`/`wss://` URL or `host[:port]`, one redirect per attempt, 0x9D persistent and 0x9C once (amended); split on single spaces, entries checked with the endpoint grammar, known hosts include a 0x9D endpoint, a reference in a DISCONNECT followed at once only from a stable connection (amended again; PROPOSED) | Doc 12 sections 12.1, 12.2 and 12.4 as amended; keeps CI-01 and avoids redirect loops; both languages choose the same target (`conformance/rules/server-references.json`) | Free-form; unlimited redirects |
| SD-30 | Renewal scheduled on the monotonic clock from the grant's lifetime (or `expiresAt` minus receipt time), with a skew guard (amended); amended again: the lifetime ends at a monotonic deadline, a grant whose `expiresAt` is not later than local time is used with `ClockSkewWarning`, `expiresAt` is never compared with the wall clock, and a renewal that came due while disconnected starts after the reconnect (review ruling (a)) | The SDK must not decode the token (CI-04); doc 12 sections 5.2 and 5.5 as amended | Wall-clock comparison with `expiresAt` |
| SD-31 | Simulator in Go embedding `github.com/mochi-mqtt/server/v2` v2.7.9, TLS only, throwaway CA | Hooks give control of CONNACK, SUBACK, PUBACK and DISCONNECT codes and properties (section 10.1); no TLS exception in the SDK | Mosquitto in Docker with plugins |
| SD-32 | Shared binary vectors, sequence files and rule files for both languages, with the formats of section 11.2 (amended) | One expected result per case | Separate suites per language |
| SD-33 | Vitest 5.1.2 for TypeScript tests; Playwright 1.65.2 for browser tests | Fast unit runs; real browsers for WebSocket and storage checks | Jest; browser mocks |
| SD-34 | Generated code committed; CI regenerates and diffs | Section 2.3 | Generate at install |
| SD-35 | SDK semver independent of `v`; 0.x until schema 1 is released | Section 12 | SDK major tied to `v` |
| SD-36 | Extrapolation from the last two observations of a track, linear | Doc 04 section 8.1 names no model | Velocity smoothing over more observations |
| SD-37 | Go 1.26 minimum | Floor declared by `paho.golang` v0.24.0 | Older Go with an older paho |
| SD-38 | Token in a redacting `Secret` wrapper with a private field (amended: `#private`, Go marshal and `LogValue` methods, `NewSecret`; amended: devtools) | CI-40 by construction in logs, string forms, JSON and `slog`; a debugger that inspects private fields can still show the value | Plain strings |
| SD-39 | TypeScript ESM only, built with `tsc`; esbuild (0.28.2 seen) used in CI to check the browser bundle for Node.js built-ins | Simple build; check is automatic | Dual ESM and CommonJS |
| SD-40 | Go module root `go/`, module `example.com/site-safety-sdk/go` | Matches the `go_package` of doc 12 section 13 | Module at the repository root |
| SD-41 | React hooks on `useSyncExternalStore` with cached snapshots and value comparison; React 18 or later as an optional peer (19.3.1 current) (amended) | Tear-free reads of an external store without re-render loops | Context state with effects |
| SD-42 | TypeScript package `@example/site-safety-sdk` on GitHub Packages | The repository is private on GitHub under the same organisation | Public npm; a private registry |
| SD-43 | Go: required values in a `Config` struct, optional ones as functional options | Section 4.1 | Functional options only |
| SD-44 | Message Expiry Interval on requests is `requestTimeoutMs` rounded up to whole seconds | MQTT 5 counts the interval in seconds | Rounded down |
| SD-45 | Subject and `cid_prefix` pinned for the client's life; another subject stops the client and clears its state (PROPOSED, OQ-7) | Prevents cross-user disclosure inside one browser tab and two live connections with different identifiers | Switch identity in place |
| SD-46 | MQTT.js `log` option always set to a discarding function; password passed as a string | MQTT.js prints CONNECT packets with the password on `mqttjs:client`; this removes the channel for SDK connections | Documentation forbidding `DEBUG` |
| SD-47 | TLS options limited to CA and minimum version; `rejectUnauthorized: true` explicit in Node.js; Go builds `tls.Config` itself with `ServerName` = dialled host | Closes `NODE_TLS_REJECT_UNAUTHORIZED` and `ServerName` off switches | Accept library TLS objects and check them |
| SD-48 | Redirects followed only to the configured, granted or `allowedRedirectHosts` hosts (PROPOSED, OQ-3) | A misconfigured endpoint cannot send tokens to another domain | Follow any reference |
| SD-49 | Clean Start 1 after every DISCONNECT 0x97 on a persistent session; `persistentSession` requires `instance` and is refused in the browser (PROPOSED, OQ-5) | Doc 12 section 5.4 rule 9; the client cannot tell whether the session was discarded | Keep Clean Start 0 |
| SD-50 | Missed-events report per camera with local receipt time and highest `ts_start`; `subscribed` reason in the browser (PROPOSED, OQ-1); amended: the report names its scope (camera, site or all; Go `Scopes`), and for a wildcard scope the times apply only to the cameras listed (review ruling (e)) | One time for several cameras skips open events of a newly subscribed camera | One time for all cameras |
| SD-51 | Registry counts handles per filter and sends only the widest filter per camera and topic type; pending unsubscribe list for persistent sessions | Several hooks on one camera; doc 12 section 6.2 as amended forbids overlapping subscriptions | One subscription per handle |
| SD-52 | Subscription handles with state, `onState`, `ready` (Go: `State`, `Ready`, `WithSubStateHandler`); creating never waits or throws for wire reasons | Per-tile outcome and wildcard fallback need a per-handle result | Global error only |
| SD-53 | Go: sequencer runs before the bounded queue; local drops are never gaps; one delivery goroutine | Local drops must not cause store load; deterministic counters | Sequencer after the queue |
| SD-54 | Client-wide quota pause for all requests after a quota answer | Doc 12 section 10.2 as amended; N cameras must not hammer an exhausted quota | Per-request backoff only |
| SD-55 | Response chunks checked per embedded detection; skipped detections still count for gap completion when their pair is readable | One unrepresentable stored detection must not make a range unreadable in one language | Drop the whole chunk |
| SD-56 | `clock` and `random` only from `./testing` (TypeScript) and `internal/testhooks` (Go) | Production code cannot be given a weak random source or a fake clock | Public options |
| SD-57 | `useSiteSafetyClient(options)` creates, starts and closes the client inside an effect; hook subscriptions deferred to a microtask | Correct under React StrictMode; closed clients are final | Application-managed client only |
| SD-58 | Backoff bound min(cap, base × 2^min(n, 30)) in floating point; delay `floor(random × bound)`, which may be 0; provider failures share n; amended: after a quota answer the delay is `max(baseMs, floor(random × bound))` (PROPOSED, review ruling (b)) | Same values in both languages; no overflow in Go | Integer shifts |
| SD-59 | One `rejectedRetryUsed` flag, cleared after a connection stays up for `resetAfterMs`; never reuse a refused token; amended: refused tokens kept as SHA-256 digests until close, also across `stopped`, at most 8 (PROPOSED) | Doc 12 section 12.4 as amended; no refusal loop, no permanent fatal state | Per grant; per client life |
| SD-60 | Token provider called by one caller at a time; errors retryable except `TokenRefusedError` and reason `rejected` | A transient backend failure must not stop the client; no concurrent token requests | Any provider error is fatal |
| SD-61 | Optional `staleDetectionMs` in the browser skips delivery of detections far behind the newest one | Browsers buffer WebSocket data without flow control | No browser rule |
| SD-62 | Correlation Data checked against requests in flight and the last 1024 completed requests | Bounded memory with a cryptographic source | Set of all values of the connection |
| SD-63 | `firstChunkTimeoutMs` not lower than `requestTimeoutMs` rounded up to seconds, else `ConfigError` (PROPOSED, OQ-2) | The SDK never repeats a request the store may still serve, which would count twice against the query quota | Independent values |
| SD-64 | Simulator steps triggered by recorded client packets; timers a factor of ten apart; 20 identical runs on introduction | Outcomes independent of machine speed | Real-time scripts |
| SD-65 | Gap filler merges adjacent waiting gaps and bounds open gaps per camera with `gapFill.maxOpenGaps`; amended: merging takes adjacent gaps and resets on both sides within `maxRangeMs × maxRangesPerGap`, and the bound counts resets (PROPOSED) | Bounded memory and store load when a camera loses many messages | Unbounded queue of gaps |
| SD-66 | Row 4 produces a reset (handler `onReset`, counter `resets`) and a reset read, never a gap | Doc 12 section 10.1 row 4, CI-20, CI-21 | Reset gap |
| SD-67 | A subscription follows every event it has delivered and sends later non-matching revisions with `matchesFilter: false` | Doc 12 section 9.2 as amended; the application must learn that an alert was rejected | Filter every revision independently |
| SD-68 | `bbox` clamped on wire integers before division; vectors store the float64 quotients after integer clamping and `conf` as the shortest decimal of its 32-bit value, compared after rounding to 32 bits (amended) | Exact cross-language comparison (doc 12 section 7.5 as amended) | Clamp after division |
| SD-69 | Consumer-side supply-chain rules: `.npmrc` scope binding, public scope registration, provenance, `npm ci --ignore-scripts` | A library lock file does not protect consumers | Rely on the SDK lock file |
| SD-70 | `api-map.yaml` maps every public TypeScript name to its Go name; CI fails on a missing side | The two SDKs are built by different people and must not diverge | Review only |
| SD-71 | Default `instance`: 12 lowercase hex characters from the random source | Same length in both languages | Library-chosen identifier |
| SD-72 | A grant `cidPrefix` present but breaking the character rule is a `ConfigError` and stops the client; a missing or non-string `cidPrefix` is a retryable `TokenProviderError` (review ruling (c)) | The client-side form of CONNACK 0x85 ("do not retry unchanged"); a retry would get the same prefix and issue a token each time, while a malformed answer is like a missing subject | Both retryable; both fatal |
| SD-73 | `start()` in `stopped` asks the provider with reason `initial` and keeps the refused tokens, the rejected-retry flag, the backoff counter and the pinned subject | A restart is a new decision of the application, so a provider failure stays retryable; the kept state stops a refusal loop across restarts | Reason `rejected`; reset all state |
| SD-74 | The reconnect without backoff after expiry is re-armed only by a connection that stayed up for `resetAfterMs`; a Server Reference in a DISCONNECT is followed at once only from such a connection (PROPOSED) | A bus that accepts and ends sessions at once must not drive an unbounded loop of token requests and CONNECT packets (doc 12 section 12.4) | Re-arm at every CONNACK 0x00 |
| SD-75 | One CONNECT in flight; no CONNECT while a provider call is in flight; each attempt keeps the grant it was sent with | A refusal must mark the token that was refused, and a CONNECT must never race a newer grant | Shared current grant |
| SD-76 | DISCONNECT 0x8E during a renewal is expected only after the renewal CONNECT was sent; before that it is a takeover by another client (PROPOSED) | Before that CONNECT no takeover by this client can exist | Expected for the whole renewal |
| SD-77 | Gap filler: an empty read range is never read; a gap or reset longer than `maxRangeMs × maxRangesPerGap` is closed as `tooLarge` without a request; sub-ranges computed one at a time (PROPOSED) | A publisher clock fault or a hostile payload must not cause endless store reads or a huge range list | Maximum gap age as the only bound; listing sub-ranges in advance |
| SD-78 | Codec order: wire walk, then `v`, then the full decode; wrong wire types, `uint32` overflow, invalid UTF-8 and an empty `event_id` are decoding errors (PROPOSED) | The two runtimes otherwise accept, truncate or reject different payloads | Rely on each runtime's default |
| SD-79 | Request engine: first-chunk timeout from PUBLISH; no Content Type on requests; a page above `page_limit` (detections or `chunk_seq`) is a generic failure; a restart that leaves an empty range ends the query; a refused response-topic SUBACK fails every queued request (PROPOSED) | One behaviour in both languages; an endless chunk stream cannot hold a page open | Timer from PUBACK; unbounded pages |
| SD-80 | Go: every delivery queue bounded, row 5 detections with the detection queue and reports with the same bound per subscription; the next gap-fill page only after the recovered handler returned (PROPOSED) | No unbounded memory behind a slow handler; recovered detections are never dropped | Unbounded report queue |
| SD-81 | Event filters: empty lists equal absent ones; an unknown `minSeverity` is a `ConfigError`; an absent alert is "not raised" (PROPOSED) | Both languages accept and match the same filters (`conformance/rules/event-filters.json`) | Empty list matches nothing |
| SD-82 | `start()` aborted by its `signal` rejects with `signal.reason`; Go `WithTLS` refuses a `MinVersion` above TLS 1.3 | The application sees its own abort reason; no TLS version the Go runtime does not know is accepted | Reject with `ClosedError`; accept any value |
| SD-83 | Simulator: trimming of resumed sessions on by default, no Message Expiry Interval on delivered messages, sub-protocol `mqtt` enforced, granted QoS clamped, control endpoint checks `Content-Type`, `Origin` and `Host`, all scenarios run end to end against a reference client (section 10) | The simulator must behave as doc 12 says by default and must not be driven by other local web pages | Opt-in fidelity per scenario |

### 13.2 Open points

**Open questions raised by this design**, each with the default the SDK takes meanwhile (all **PROPOSED**; also listed in doc 12, open points):

| Id | Question | SDK default meanwhile |
|----|----------|-----------------------|
| OQ-1 | What does the event list operation take as its "since" value (platform publication time, `ts_start`, or a cursor)? | Report per camera the local receipt time and the highest `ts_start`; the example backend subtracts a margin (section 3.6, SD-50) |
| OQ-2 | Must the first-chunk timeout be not shorter than the request timeout (Message Expiry Interval)? | Yes: `ConfigError` otherwise (SD-63) |
| OQ-3 | May the bus refer a client to a host not delivered at onboarding or with a token? | No: only configured, granted and `allowedRedirectHosts` hosts (SD-48) |
| OQ-4 | Must a backend that needs every detection receive row 5 messages, marked late? | Optional `onLate` handler; discarded when it is not set (SD-14) |
| OQ-5 | Will the bus tell the client that it discarded the session on DISCONNECT 0x97? | No information assumed: Clean Start 1 after every 0x97 (SD-49) |
| OQ-6 | How long after `ts_end` can an event still receive a new revision? | `eventRetentionMs` chosen by the application, required (SD-16) |
| OQ-7 | Must a token for another subject on the same client be refused, forcing a new client? | Yes: `SubjectChangedError` (SD-45) |
| OQ-8 | Does a continuation marker fix only the position after the last message returned, or the result set of the first request (doc 12 section 8.6)? | Position only; the gap filler's repeats find messages stored later (section 5.8) |
| OQ-9 | Is `site/+/cam/{camera_id}/…` (wildcard in the site level only) an allowed filter (doc 12 section 6.2)? | Not produced by the SDK; refused with SUBACK 0x87 in the simulator |
| OQ-10 | Can the bus be kept from adding a Message Expiry Interval to the detections and events it delivers (doc 12 section 7.2)? | The SDK ignores the property on received detections and events |

Doc 12 open points that change SDK behaviour, with what the SDK does meanwhile:

| Open point (doc 12) | SDK behaviour meanwhile |
|---------------------|-------------------------|
| All **PROPOSED** items (open points, first list) | Implemented as written, behind the **PROPOSED** label in one module per language |
| All "to be set" values (open points, second list) | Required options with no default, or optional bounds (SD-11) |
| Renewal under a second `instance` before closing the old connection | Not implemented; renewal reconnects with the same Client Identifier (section 5.2, CI-31). The session manager is built so a second-instance mode can be added without API change |
| Value of `frame_seq` after a restart | Resets handled as doc 12 section 10.1 row 4 says, with a reset read and no count |
| Source of the `.proto` files | Copy pinned with hashes in `proto/SOURCE` (section 2.2) |
| TLS version floor | 1.2 minimum in Node.js and Go, **PROPOSED** (section 9.2) |
| `ts_capture` window on `frame_seq` ranges | Required in the query API, as doc 12 section 8.6 states |
| Onboarded event filters as access restriction or preference | Client-side filters treated as a delivery preference (section 3.6) |
| JSON Web Token in CONNECT Password | No effect: the token is opaque to the SDK |
| Event list operation missing in doc 06 section 5 | Catch-up goes through the application callback whose contract the SDK defines (section 3.6) |
| Users of external consumers in the company identity provider | No effect on the SDK |
| MQTT 5 enhanced authentication | Not implemented; the token travels in the Password (doc 12 section 4.3) |
| Mutual TLS for consumer backends | Not implemented; the Node.js and Go transports can take a client certificate later without API change |
| Bounding box carrier | Packed `repeated uint32`, decoded in one function per language (section 5.5) |
| Version selection during dual publication | Supported set {1}; no selection (section 12) |
| SEI layout and UUID | Overlay helper takes `tFrame` from the integration (section 7.2) |
| Broker or fan-out service | No effect expected; checked when the platform exists (section 11.5) |
| Server-side event filtering | Client-side filters (section 3.6) |
| Shared subscriptions | Not used (doc 12 section 6.2) |
| SDK repository, code generator, versioning and release (doc 12 section 13) | Decided here: sections 2, 12; SD-03 |

SDK open points:

- Supported browser list, which also bounds what the overlay integration can rely on (doc 04 section 8.2).
- Licence and access rules for the private package and module.
- Whether the SDK should later ship an SEI reader once the layout is fixed.

### 13.3 Places where doc 12 was not precise enough

Items 1 to 13 are those of the first version of this document; items 14 to 22 were found in review; items 23 to 35 were found in the review of the implemented SDKs and the simulator. "Amended" means doc 12 now carries the rule (still **PROPOSED** where doc 12 says so); "OQ-n" means an owner question with the SDK default of section 13.2.

| No. | Place in doc 12 | What was not precise | Resolution |
|-----|-----------------|----------------------|------------|
| 1 | Section 7.4, "a value above 2^53 − 1 is counted as a decoding error" | Negative `int64` values | Amended (section 7.4, CI-18); SD-21 |
| 2 | Section 10.2, Errors, "restart the range from the `ts_capture` of the last message received plus 1" | `frame_seq` ranges, empty pages, how often | Amended (section 10.2, Errors); SD-25, section 5.7 |
| 3 | Section 10.2, Errors, "Retry with backoff" for `METADATA_UNAVAILABLE` | No retry limit; gaps closed early; per-request quota backoff | Amended (section 10.2, Errors; section 10.1); SD-26, SD-54, section 5.8 |
| 4 | Section 10.2, "When the connection is lost, all requests in flight are abandoned" | Whether a renewal by takeover counts | Amended (section 10.2, timeouts and repeats); SD-24 |
| 5 | Section 5.5, renewal "at a point of the lifetime to be set" | No start for the lifetime; clock skew | Amended (sections 5.2 and 5.5, lifetime output and monotonic clock); SD-30 |
| 6 | Sections 12.1 and 12.2, "Connect to the Server Reference given, if any" | Format, redirect count, allowed hosts | Format and one redirect amended (section 12.1); host policy OQ-3; SD-29, SD-48 |
| 7 | Section 7.3, "A message with an unknown major version is skipped" | `v` has no major part | Amended (section 7.3) |
| 8 | Section 10.1, "A counted gap (row 3) is complete when the store has returned" | Whether repeats add up | Amended (section 10.1, "When to stop waiting") |
| 9 | Section 10.1 row 5, "Ignore for gap tracking; do not draw it in live view." | Whether a backend receives the message | OQ-4; SD-14 |
| 10 | Sections 12.1 and 12.2, "Request a new token once; if refused again, stop and report" | Scope of "refused again" | Amended (section 12.4); SD-59 |
| 11 | Section 10.2, request timeout, first-chunk and inter-chunk timeouts | Relation between the values | OQ-2; SD-63 |
| 12 | Section 9.2, client-side filters | Unknown values; revisions that stop matching | Amended (section 9.2); SD-17, SD-67 |
| 13 | Section 12.4, "the SDK reports this to the application with the time of the last event it received" | Which time, per camera or for all | OQ-1; SD-50 |
| 14 | Section 5.4 rule 9 and section 12.2 (0x97), "If the session was discarded, reconnect with Clean Start 1" | The client cannot tell whether the session was discarded | OQ-5; SD-49 |
| 15 | Section 5.5, renewed tokens | A token for another subject or `cid_prefix` | OQ-7; SD-45 |
| 16 | Section 10.1 row 4 | How a reset is reported | Amended (section 10.1 row 4); SD-66 |
| 17 | Section 10.2 response step 5 | A non-OK chunk without `final_chunk` | Amended (section 10.2 response step 5) |
| 18 | Section 10.2, decoding of responses | An undecodable detection inside a chunk | Amended (section 10.2, timeouts and repeats); SD-55 |
| 19 | Section 12.2 | No row for other DISCONNECT codes | Amended (section 12.2, row "Other") |
| 20 | Section 12.3 and CI-08 | Resubscribing filters refused with the same token | Amended (CI-08) |
| 21 | Section 6.2 | Exact and wildcard subscriptions covering one camera | Amended (section 6.2); SD-51 |
| 22 | Section 7.5 and CI-40 | Clamping domain; library debug output | Amended (section 7.5, CI-40); SD-46, SD-68 |
| 23 | Section 12.4, "at most once per token" | A bus that accepts and at once ends each session re-arms the free reconnect without limit | Amended (section 12.4, CI-30); SD-74 |
| 24 | Section 12.4, "never immediately" for `quota_exceeded` | Full jitter from 0 can give a delay of 0 ms | Amended (section 12.4, CI-33, CI-34); SD-58 |
| 25 | Section 12.2, row 0x8E, "Expected during a token renewal" | 0x8E before the renewal CONNECT was sent | Amended (section 12.2, CI-44); SD-76 |
| 26 | Sections 12.1 and 12.2, Server Reference | Splitting of the list, entry grammar, a reference in a DISCONNECT from a young connection | Amended (sections 12.1, 12.2, 12.4, CI-35); SD-29, SD-74 |
| 27 | Section 10.1, "When to stop waiting" | No bound on the span of a gap read; an empty read range | Amended (section 10.1, CI-22); SD-77 |
| 28 | Section 10.2, response step 2, "in pages of at most `page_limit` messages" | A page above `page_limit`; an endless stream of chunks | Amended (section 10.2 response step 2, CI-25); SD-79 |
| 29 | Section 10.2, request step 3 and timeouts | Reason String on PUBACK; where the first-chunk timeout starts; a restart that leaves an empty range | Amended (section 10.2); SD-79 |
| 30 | Sections 7.3 and 8.3 | Wrong wire types, truncated payloads, `uint32` overflow, invalid UTF-8, an empty `event_id`, how `v` is read | Amended (sections 7.3, 8.3; CI-49); SD-78 |
| 31 | Section 7.2, Message Expiry Interval and Content Type | Expiry added by the bus to delivered messages; Content Type on requests | Amended (section 7.2); OQ-10 |
| 32 | Section 5.4 rule 4 | A Message Expiry Interval of 0 on a request | Amended (section 5.4 rule 4) |
| 33 | Sections 6.1, 6.2 and 12.3 | Granted QoS above the maximum; `site/+/cam/{camera_id}/…` filters; SUBACK codes below 0x80 | Amended (sections 6.1, 6.2, 12.3); OQ-9 |
| 34 | Section 8.6, filters and continuation | Several values in one filter; empty bounds, missing window, `page_limit` out of range; what a marker fixes | Amended (section 8.6); OQ-8 |
| 35 | Section 5.5, "relies on DISCONNECT 0xA0" | Whether a token whose expiry has passed on the local clock is used | Amended (section 5.5); SD-30 |

## 14. Related documents

- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md)
- [06. Integration interfaces](06-integration-interfaces.md)
- [12. Consumer interface specification](12-consumer-interface-specification.md)
- [Message contract files (`proto/sitesafety/v1/`)](../../proto/sitesafety/v1/)
