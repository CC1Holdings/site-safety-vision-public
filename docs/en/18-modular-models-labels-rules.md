# 18. Modular models, labels and rules

## Purpose

This document designs the changes that let one edge AI unit do more than one fixed job, and that let the operating team configure what it does without code changes: several detection models per unit, managed by the device management service, with duplicate detections merged on the unit; a catalogue kept at system level for labels, rule kinds and label attributes, so every model's classes and every rule have one name, colour and icon in Vietnamese and English; violation rules built as modules, each with its own parameter schema, declared by each edge software release; site configuration edited in parts (cameras, zones, rules, models) with a zone editor and two-person approval; and alarm thresholds, false-alarm feedback and an optional alarm after verification. It states the starting point, the goals and non-goals, the configuration and contract changes, the platform changes, the impact on the SDK and the migration of phase 1 units.

It is written for the engineers who build the edge, SDK, platform and web parts. It uses the terms of [00. Solution overview](00-solution-overview.md) and [02. Edge AI unit](02-edge-ai-unit.md). Every value that no document fixes is marked **PROPOSED**; key words as in [15. Edge and platform contracts](15-edge-platform-contracts.md): "must" is a requirement, "may" is allowed and optional.

## 1. Purpose and requests

**Request.** Today one edge AI unit can run only one model, and the rule kinds are fixed in code. The goal is a modular design: several models per unit, managed by device management; labels configurable at system level; rules as modules.

Agreed outline, which this document details:

1. Several models per unit: a model list, each model with its own class list, input size, engine, F_inf and assigned cameras; one batch scheduler per model; an optional second model on a deep learning accelerator.
2. Additive contract changes: a model identifier on detections, a list of models in health; old clients keep working.
3. A label catalogue on the platform: canonical labels with Vietnamese and English names, colour and icon; a mapping of each model's classes to canonical labels; the web app and the SDK draw from it.
4. A modular rule engine on the unit: each rule kind is a module with its own parameter schema (equipment, zone presence, person-to-machine distance, crowding, dwell time, and later others); compiled Rust, no code loaded at run time on the alert path; device management validates and signs rule configurations against the module schemas.

Trade-off: each extra model costs GPU time, so capacity must be benchmarked per model mix.

**Decisions.** Five decisions extend the outline; each is placed in the section it changes:

| No. | Decision | Sections |
|-----|----------|----------|
| A | **Edge merge of duplicate detections.** When two models on one camera detect the same object, the unit merges them before tracking (same camera, same frame, same canonical label, box overlap above a configurable threshold); merged confidence is the maximum; `model_id` is the model with the higher confidence; an optional field lists the contributing models. Tracking and rules run on merged objects, so one person never fires a rule twice, and consumers and old SDKs see one box. | 4.2, 4.3, 5.2 |
| B | **Site configuration and zone editor.** Device management composes each unit's configuration from structured parts (cameras, zones, rules, models), with create, read, update and delete per zone and per rule, server-side validation against the configuration schema of the edge software on each unit, approval as for alert policies, versions, differences and audit; the web app gets a zone editor. | 2, 10 |
| C | **Catalogue of labels and rule kinds, and capability declarations.** The catalogue covers rule kinds as well as labels; web, SDK, burned-in overlay and event filters read names from it; each edge software release declares the rule modules and labels it supports; each verifier on the GPU server declares the rules it handles; a rule no verifier handles is never left pending; a new feature is rolled out in a fixed, reversible order. | 2, 6, 15 |
| D | **Label attributes.** Each catalogue label may declare attributes (for example a person's helmet: yes, no, unknown); detected objects carry them; they come from a second-stage classifier or are derived from associated equipment boxes; rules, web and SDK use them. | 7, 5.2, 8.4 |
| E | **Alarms and thresholds.** Thresholds per label and per attribute inside each rule, with optional per-model calibration; threshold and persistence changes approved like the alert policy; an optional per-rule alarm after verification; false-alarm marking by operators with rates that lead to proposed (never automatic) threshold changes; a web screen for the alert policy and thresholds with a preview. | 2, 11 |

## 2. Starting point

In the first design a unit runs exactly one detection model, and its configuration has one model scope. Rules come in two kinds fixed in code: an equipment rule (required equipment, zone optional) and a zone presence rule (zone set, no equipment), both applied to objects of class `person`, with one confidence threshold per rule. A detected object on the wire carries `track_id`, `cls`, `conf`, `bbox` and `flags`, with no model identity and no attributes. Device management signs three kinds (`alert_policy`, `config`, `manifest`). Zones exist only inside each unit's configuration, as polygons per camera, and the configuration is posted as one document. Label and rule names are fixed in each client, and the burned-in overlay draws raw codes. The list of rules sent to verification on the GPU server is kept apart from the per-rule verification flag on the unit. The sections below replace each of these limits.

## 3. Goals and non-goals

**Goals**

| No. | Goal |
|-----|------|
| G1 | A unit runs one or more models; each model has its own class list, input size, engine per hardware class, F_inf and camera assignment. |
| G2 | One decode per camera feeds every model assigned to that camera; the camera is still pulled once (EDGE-IN-01). |
| G3 | Every model's classes map to canonical labels kept in one catalogue on the platform; the web app, the SDK, the overlay renderer and the rule configuration use canonical labels. |
| G4 | Each rule kind is a compiled module with a versioned parameter schema; a rule names its module and parameters. |
| G5 | Device management validates every rule set against the module schemas of the edge software on each target unit, and the model mix against the unit's hardware class, before it signs; rule sets need approval as alert policies do. |
| G6 | Models, the catalogue and rule sets are rolled out and rolled back on their own, with the existing staged rollout. |
| G7 | Capacity is measured per hardware class and model mix. |
| G8 | One physical object seen by two models is one object on the wire and in the rules (decision A). |
| G9 | Zones, rules and thresholds are edited as parts, validated on the server against the software on each unit, approved by a second person, versioned and audited; zones are drawn in the web app (decision B). |
| G10 | Every label, rule kind and attribute shown to a user has a catalogue name; every rule a unit runs is supported by its software; every rule marked for verification has a verifier (decision C). |
| G11 | Objects may carry attributes declared in the catalogue, and rules may use them (decision D). |
| G12 | No change that weakens alerting (threshold, persistence, zone, rule, schedule) takes effect without a second person seeing it highlighted; false alarms are measured from operator marks as well as verification (decision E). |

**Non-goals**

| No. | Non-goal |
|-----|----------|
| N1 | No code is loaded at run time on the unit: no scripts, no WebAssembly, no shared libraries named by configuration. A new rule kind is a new edge software release. |
| N2 | No breaking contract change: schema version stays 1; every new field is optional; old SDK, web and external clients keep working. |
| N3 | Phase 1 sites keep working with one model and the current rules, with no configuration change on the day the new software is installed. |
| N4 | Training, choosing or improving models stays out of scope. This design only carries models that the model team delivers. |
| N5 | No change to the alert path order, site alert devices or evidence, except the per-rule option `alarm_after_verification` (section 11.4), which is off by default and needs a separate decision. |
| N6 | No metric (real-world) distance in version 1: person-to-machine distance is measured in the image (section 8.4). |
| N7 | No automatic threshold change: the platform proposes, a person approves (section 11.5). |

## 4. Several models per unit

### 4.1 Configuration schema

The model scope becomes a list. Each entry describes how the unit runs a model; the model itself (files, class list, input size, output format) comes from a signed model package (section 9). **PROPOSED** shape, JSON as in the other edge file formats:

```json
{
  "models": [
    {
      "model_id": "ppe",
      "package_version": "ppe-2026.12.1",
      "kind": "detector",
      "primary": true,
      "accelerator": "gpu",
      "precision": "fp16",
      "max_batch": 8,
      "batch_wait_ms": 20,
      "f_inf": 5,
      "f_inf_floor": 2,
      "shedding_priority": 1,
      "sheddable": false,
      "camera_ids": ["site-017-cam-01", "site-017-cam-02", "site-017-cam-03"]
    },
    {
      "model_id": "machine",
      "package_version": "machine-2026.12.0",
      "kind": "detector",
      "primary": false,
      "accelerator": "dla0",
      "precision": "int8",
      "max_batch": 4,
      "batch_wait_ms": 40,
      "f_inf": 2.5,
      "f_inf_floor": 1,
      "shedding_priority": 0,
      "sheddable": true,
      "camera_ids": ["site-017-cam-02"]
    }
  ],
  "merge": { "iou_min": 0.5, "per_label": { "helmet": 0.4 } }
}
```

| Field | Meaning | Validation (on the unit and in device management) |
|-------|---------|----------------------------------------------------|
| `model_id` | Stable identifier of the model line, independent of version (identifier rule of doc 04 section 2; **PROPOSED** at most 16 characters, because it travels on every detected object). | Unique in the list; a signed model package with this id and `package_version` is installed. |
| `package_version` | Version of the model package to run. | Matches an installed, verified package. |
| `kind` | `detector` (whole frame, boxes) or `classifier` (second-stage model on object crops, attributes; section 7.2). **PROPOSED**; absent means `detector`. | Matches the kind in the package. A classifier entry also has `input_labels` and `classify_every_ms` (section 7.2). |
| `primary` | The model whose version is reported in the existing `Health.model_version` field (section 5.2). | Exactly one detector entry is primary. |
| `accelerator` | `gpu`, `dla0` or `dla1`. | The package holds an engine built for this hardware class and accelerator; the hardware class has that accelerator. The Orin Nano modules have no deep learning accelerator; the count on other modules is checked against the module datasheet. |
| `precision` | `fp16` or `int8`, as built in the engine. | Must match the engine's build record in the package. |
| `max_batch`, `batch_wait_ms` | Batch scheduler settings, as in the Orin `tensorrt` block, now per model. | Bounds as in the Orin work (`TENSORRT_MAX_BATCH_RANGE`); `batch_wait_ms` below `1000 / f_inf`. |
| `f_inf` | Optional. Inference rate of this model on each of its cameras, frames per second (detectors only). Absent means the model runs at each camera's own `cameras[].f_inf`. | See the rate rule below. |
| `f_inf_floor` | Optional. Lowest rate this model may be shed to; absent means `unit.f_inf_floor`. | `0 < f_inf_floor <=` the model's rate on each of its cameras. |
| `shedding_priority`, `sheddable` | Order and permission for shedding models (section 4.4); lower values are shed first, as for cameras. Camera shedding (step 5 of section 4.4) keeps using `cameras[].shedding_priority`. | A model whose labels or attributes are used by a rule with an alert action may be `sheddable` only if the approver accepts it (shown in the approval view). |
| `camera_ids` | Cameras this model runs on. | Every camera exists on the unit. |
| `merge.iou_min` | Box overlap above which two detections of the same label from different models are one object (section 4.3). **PROPOSED** 0.5, to be confirmed on pilot footage. | `0 < iou_min <= 1`. |
| `merge.per_label` | Optional override of `iou_min` per canonical label (small objects such as helmets overlap less). | Every key is a label in the catalogue; same range. |

**Rate rule (PROPOSED).** A camera's inference stream is decoded at the camera's own rate `cameras[].f_inf` (as today), called `F_cam` below; the camera sends its sub-stream at `F_cam` (section 2.1 of doc 02). Every detector on that camera runs at `F_cam / k` for a whole number `k`, on every k-th decoded frame, and at least one detector runs at `F_cam` (k = 1), so no frame is decoded for nothing. So `5` and `2.5` can share a camera whose `f_inf` is 5; `5` and `2` cannot. This keeps every model's frames aligned with decoded frames, which the merge (sections 4.2 and 4.3) and multi-model rules (section 8.3) need.

**Assignment is per camera, not per zone.** Inference runs on the whole frame, so running a model "for one zone" saves no GPU time; zones restrict rules, not models.

**Relation to today's per-camera settings (PROPOSED).** `cameras[].f_inf` stays and is `F_cam`, an upper bound for every model on the camera: a model's `f_inf` must divide it as above on each of the model's cameras. A model without `f_inf` runs at each camera's own rate, so cameras keep rates that differ from each other. `cameras[].shedding_priority` stays and orders step 5 of section 4.4; the model `shedding_priority` orders steps 3 and 4. `unit.f_inf_floor` stays as the default model floor and keeps its check against every camera's `f_inf`. Section 14 gives the mapping of a phase 1 configuration.

**What moves out of the unit scope.** The Orin `unit.tensorrt` block becomes per-model settings above plus the package contents (engine path, output format, class list). The duplicated `tensorrt.labels` and `model.class_list` become one class list, carried in the model package. The shim path stays a unit setting, because it is part of the edge software, not of a model.

### 4.2 Pipeline

```mermaid
flowchart LR
  CAM["Camera sub-stream at F_cam"] --> DEC["Hardware decoder (one per camera)"]
  DEC --> FAN["Frame fan-out (reference counted frame)"]
  FAN -->|"every frame"| SCA["Scale to model A input"]
  FAN -->|"every k-th frame"| SCB["Scale to model B input"]
  SCA --> BSA["Batch scheduler A"] --> RA["Runner A on GPU"]
  SCB --> BSB["Batch scheduler B"] --> RB["Runner B on GPU or DLA"]
  RA --> JOIN["Per-camera join of frame n"]
  RB --> JOIN
  JOIN --> MER["Duplicate merge (same label, IoU)"]
  MER --> TRK["Tracker for this camera"]
  TRK --> ATT["Attributes: classifier on crops, derived from equipment"]
  ATT --> RULES["Rule engine (modules)"]
  ATT --> MSG["Detection message, one per frame"]
  RULES --> ALERT["Alert controller"]
```

1. **One decode.** The decoder seam of the Orin work decodes each camera's inference stream once. The decoded frame is reference counted; it is returned to the pool when every model scheduled on it has taken its scaled copy (and, when a classifier runs, its crops).
2. **Scale per model.** Each model with a different input size gets its own hardware scale of the frame (letterbox as in the existing frame scaling). Models with the same input size share one scaled frame.
3. **One batch scheduler and one runner per model.** The Orin `BatchScheduler` and `BatchRunner` are used unchanged, one instance per model, each with its own `max_batch`, `batch_wait_ms`, thread and CUDA context use. Round-robin fairness and the depth-1 slot per camera hold per model.
4. **Join per camera frame.** For decoded frame n of a camera, the join waits until every detector scheduled on frame n has returned, or until `merge_wait_ms` (**PROPOSED** unit setting, to be measured) has passed. Each detection is labelled with its canonical label from the model's class map. A result that arrives after the join is dropped for frame n and counted (the next frame of that model carries fresh boxes); it never reorders frames. The join adds to alert latency: a rule of the primary model on a camera that also runs a slower model (for example an int8 model on a deep learning accelerator) waits up to `merge_wait_ms` on frames where both are scheduled. `merge_wait_ms` is therefore a stage of T_alert (doc 02 section 5.5): it must stay below the share of the T_alert target given to it once that target is set and below one frame interval `1000 / F_cam`, and the multi-model benchmark reports its alert-latency impact per camera.
5. **Duplicate merge (decision A).** Detections of the same canonical label from different models on frame n are merged when their boxes overlap above `merge.iou_min` (section 4.3). The result is one list of detections for frame n, each with its contributing models.
6. **One tracker per camera, after the merge.** The existing tracker runs once per camera on the merged list, associating within the same canonical label instead of the same class. A track whose label is produced only by models that did not run on frame n is held (last box, not moved) and its missed counter is not advanced; it is advanced only on frames where a model that produces that label ran. Track identifiers come from the one tracker per camera, so `track_id` is unique per camera across models, as doc 04 section 3 requires, and one physical object has one track.
7. **Attributes.** Attributes are attached to tracked objects (section 7.2): from a classifier run on crops of selected tracks, or derived from associated equipment boxes.
8. **Rules and messages.** The rule engine evaluates the tracked, merged objects (section 8). One detection message is published per decoded frame, with the merged objects; `frame_seq` and `ts_capture` are those of the decoded frame, so the per-camera rules of doc 04 (one message per inferred frame, empty list clears the boxes, gap detection by `frame_seq`) hold unchanged. A track held on frame n (step 6) is included in frame n's message with its last box and confidence, so the boxes of a model that runs at `F_cam / k` do not flicker between its frames; its `model_id` tells readers the model, and that model's rate is in health (`CameraHealth.models`). A rule runs on every frame of the fastest model it reads; for a slower model it uses that model's latest result, reused until the model's next run and at most one of its frame intervals old (section 8.3). A held box is therefore evaluated only as that latest result and never for longer than one interval of its model: when the next run of the model does not see the object, the track's missed counter advances as in step 6. Vector `detection-held-track` (section 5.5) covers this.

**GPU and DLA placement.** A model runs on the GPU or on one deep learning accelerator, as its `accelerator` says; the engine is built for that target. Layers the accelerator cannot run fall back to the GPU inside the engine, which costs GPU time; the benchmark (section 4.6) measures it. Two models on the GPU share it by time; the batch schedulers do not coordinate, so a large batch of one model delays the other. If measurements show that this delay breaks the alert latency target, a GPU arbiter that orders batches by model priority is added.

### 4.3 Merge of duplicate detections

Two models that both detect people (for example a PPE model and a machine model that also has a `person` class) would otherwise produce two boxes and two tracks for one worker, and an equipment rule would fire twice. The unit merges them before tracking (decision A):

| Item | Rule |
|------|------|
| Candidates | Two detections are candidates when they are on the same camera, from the same decoded frame (same `ts_capture`), from different models, with the same canonical label, and their IoU (the tracker's `iou` function) is at least `merge.iou_min` (or the label's `merge.per_label` value). Detections of one model are never merged with each other (the model's own non-maximum suppression already did that). |
| Grouping | Greedy, best IoU first, deterministic: ties by model order in `models`, then detection index. A group holds at most one detection per model. **PROPOSED**; same approach as the tracker's association. |
| Merged object | `conf` is the maximum confidence in the group; `model_id`, `cls` and `bbox` are those of the detection with the highest confidence (ties: model order), so `cls` and `model_id` stay consistent with each other; `label` is the shared label. |
| Contributing models | `merged_model_ids` (section 5.2) lists every model of the group, in model order, only when the group has two or more members; it is absent otherwise, to keep S_det small. It is for audit and tuning; no reader needs it to draw. |
| Attributes | If detections in a group carry attributes, the merged object keeps, per key, the value with the higher confidence (absent confidence counts as 0; ties: model order), with its `source` (section 7.6). |
| Labels without a mapping | A detection whose class is mapped to no label is never merged. |
| Cost | Bounded by objects per frame per label (`O(n^2)` pairs with n below the per-camera track bound, **PROPOSED** 256); no allocation on the per-frame path (storage sized at start), checked by the existing no-allocation test approach. |
| Effect on rules | Rules see one object per physical object, so one person yields one track and one event per rule. A merged object's threshold calibration (section 11.2) is that of its `model_id`. |
| Effect on consumers | One box per object; old SDKs and the web app before the change see a normal object (fields 1 to 5) and ignore fields they do not know. |

**Tests.** Unit tests on synthetic frames: two models, same label, IoU above and below the threshold and at the boundary; per-label override; three models with chained overlaps (grouping is deterministic and at most one detection per model per group); different labels never merged; a model that did not run on the frame; NaN confidence; empty lists; attribute combination per key. A property test that the merged result does not depend on the order of detections within a model. A tracker test that a merged object keeps one `track_id` while the two models alternate frames. The no-allocation test. A simulator scenario with the stub detector producing the same person from two models, checking one event per rule and one box per frame in the published detections.

### 4.4 Shedding with several models

The order of EDGE-RS-01 (backfill, sub-streams, F_inf reduction, lowest-priority cameras) stays; the F_inf step is split per model and one step is added:

1. Backfill.
2. Sub-stream forwarding (inference sub-streams are still pulled and decoded).
3. F_inf reduction, model by model in ascending `shedding_priority` (lower values first), each down to its `f_inf_floor`, keeping the rate rule of section 4.1 (a reduced rate is a whole fraction of the camera's decoded rate); a classifier's `classify_every_ms` is lengthened in the same step.
4. **New:** stop models marked `sheddable`, in ascending `shedding_priority`. Rules that need a stopped model's labels or attributes stop evaluating and close their open events with the reason `model_shed` (**PROPOSED**); the alarm `MODEL_SHED` (**PROPOSED** code, open vocabulary) is raised.
5. Inference on the lowest-priority cameras (video still forwarded), in ascending `cameras[].shedding_priority`, as today.

The alert path of rules whose models are still running is never shed. Relaxing runs in reverse order.

### 4.5 Health per model

Health reports, per model, its id, package version, accelerator, state and achieved rate per camera (contract in section 5.2). States: `ok`, `degraded` (achieved rate below `f_inf` on some camera), `shed`, `failed` (engine did not load or the runner stopped). A model that fails to load does not stop the other models; the rules that need it do not run, and the alarm `MODEL_LOAD_FAILED` (**PROPOSED**) is raised. The ops bridge exports per-model metrics and an alert rule for `failed` and `shed`.

### 4.6 Capacity method

The decoder load does not grow with the number of models, because each camera is decoded once. GPU and accelerator load do. A first estimate per unit, for planning only:

- GPU time per second: `sum over GPU detectors m of (cameras_m x F_m x t_m(b))`, where `t_m(b)` is the measured time per frame of model m at batch size b, plus for each classifier `crops per second x t_c(b)`, plus the GPU share of accelerator fallbacks; it must stay below the GPU time available with the headroom of doc 02 section 6.1.
- Each accelerator: the same sum over the models placed on it.
- Scaling: one hardware scale per frame per distinct input size, plus one crop scale per classified object.
- The duplicate merge (section 4.3) costs CPU time per frame bounded by the object count; it is measured with the rest.

C_edge is not taken from this estimate. It is measured as in doc 02 section 6.1, with the **model mix** as a fixed input of the benchmark: the list of models (detectors and classifiers), their versions, input sizes, precisions, accelerators, F_inf or `classify_every_ms`, and which cameras each runs on. C_edge becomes a value per hardware class and model mix. Device management refuses to assign more cameras to a unit than the measured C_edge for its hardware class and model mix (EDGE-RS-05, extended), and a change of the model mix on a unit is a change that needs a measured C_edge first (EDGE-RS-03, extended).

The benchmark is extended where it lives: the benchmark script and acceptance test for the development machine, and the on-module benchmark tool (doc 11 section 17 item 5). Both take a model mix file and report one row per model in addition to the per-unit row: achieved rate per camera, batch fill, time per batch, accelerator fallback share, crops per second for classifiers, merge time per frame, joins that hit `merge_wait_ms`, and the alert-latency impact of the join per camera, compared with the same cameras running the primary model alone.

## 5. Contract changes

All changes are additive, in schema version 1, with field numbers above the highest number in use in each message (section 2). They are first written into doc 04 and doc 12, then into the `.proto` files.

### 5.1 Where `model_id` goes: on `DetectedObject`

**Decision: `model_id` is a field of `DetectedObject`, not of `Detection`.** The alternative, one `Detection` message per model per frame, breaks four existing rules:

1. "An empty object list clears the boxes" (doc 04 section 3): an old client receiving model B's empty message would clear model A's boxes.
2. Gap detection by `frame_seq` per camera (doc 12 section 10): two messages per frame would need a sequence per model, which old SDKs do not have.
3. The detections table key `(camera_id, ts_capture)`: two messages with the same capture time would overwrite each other on upsert.
4. Multi-model rules flag objects of several models in one frame; their flags belong in one message.

With `model_id` on each object, one message per camera frame stays, and the cost is a few bytes per object; the change in S_det is measured with the rest (doc 04 section 11). The duplicate merge (section 4.3) also needs one message per frame: a merged object is one entry.

### 5.2 New fields

Numbers are chosen above the highest number in `main` of the SDK (section 2) and above the numbers this document assigns earlier in the same message; no `reserved` statement exists, and the new message names (`ModelHealth`, `CameraModelHealth`, `EventModel`, `Attribute`, `OperatorReview`) are not used in the package (`sitesafety.v1` declares `Alert`, `AlertAck`, `AlertDeviceHealth`, `CameraHealth`, `Command`, `DetectedObject`, `Detection`, `EdgeLogRecord`, `FrameSeqRange`, `Health`, `StoredDetectionsRequest`, `StoredDetectionsResponse`, `TsCaptureRange`, `UplinkOutage`, `ViolationEvent`, and the enum `QueryStatus`). Names in the internal IPC package are in section 5.6.

| Message | Field | Number | Type | Meaning |
|---------|-------|--------|------|---------|
| `DetectedObject` | `model_id` | 6 | `optional string` | Model that produced the object; for a merged object, the model with the highest confidence (section 4.3). Absent means the unit's only model (messages from software before this change). |
| `DetectedObject` | `label` | 7 | `optional string` | Canonical label id of the object (section 6), resolved on the unit from `(model_id, cls)` with the catalogue version the unit runs. Absent when the class has no mapping. `cls` stays and keeps its meaning. |
| `DetectedObject` | `attributes` | 8 | `repeated Attribute` | Attributes of the object (section 7). Empty when the label declares none or none is known. |
| `DetectedObject` | `merged_model_ids` | 9 | `repeated string` | Every model whose detection was merged into this object, in model order; empty unless two or more models contributed (section 4.3). Audit only. |
| `Attribute` (new) | `key` 1, `value` 2 | 1-2 | strings | Attribute key and value from the label's attribute schema (section 7.1), for example `helmet` = `no`. |
| `Attribute` | `confidence` | 3 | `optional float` | 0..1; absent for derived values without a confidence. |
| `Attribute` | `source` | 4 | `string` | `classifier:{model_id}`, `detector:{model_id}` or `derived:equipment` (section 7.2). Open vocabulary. |
| `Health` | `models` | 24 | `repeated ModelHealth` | One entry per configured model. |
| `Health` | `label_catalogue_version` | 25 | `optional string` | Catalogue version active on the unit. |
| `Health` | `rule_set_version` | 26 | `optional string` | Rule set version active on the unit (section 9). |
| `ModelHealth` (new) | `model_id` 1, `package_version` 2, `accelerator` 3, `state` 4 | 1-4 | strings | As in section 4.5. |
| `ModelHealth` | `batch_ms_p95` | 5 | `optional float` | 95th percentile time per batch over the last period, milliseconds. |
| `CameraHealth` | `models` | 6 | `repeated CameraModelHealth` | Per model on this camera. |
| `CameraModelHealth` (new) | `model_id` 1, `inference_fps` 2 | 1-2 | string, float | Achieved rate of that model on that camera. `CameraHealth.inference_fps` stays the rate of detection messages (decoded frames). |
| `ViolationEvent` | `models` | 17 | `repeated EventModel` | Every model whose objects the rule read, with its package version. |
| `EventModel` (new) | `model_id` 1, `model_version` 2 | 1-2 | strings | |
| `ViolationEvent` | `rule_module` | 18 | `optional string` | Module and module version that produced the event, for example `equipment@1` (section 8). |
| `ViolationEvent` | `subject_attributes` | 19 | `repeated Attribute` | Attributes of the subject track when the event opened, so events can be filtered by attribute (section 7.5). |
| `ViolationEvent` | `review` | 20 | `optional OperatorReview` | Operator's mark on the event (section 11.5). Set only by the event service; never by the unit. |
| `OperatorReview` (new) | `verdict` 1, `by` 2, `ts` 3 | 1-3 | string, string, int64 | `verdict` is `false_alarm` or `true_alarm` (open vocabulary); `by` is a user id, as in `AlertAck.by`; `ts` is UTC epoch milliseconds. |
| `OperatorReview` | `reason` | 4 | `optional string` | Reason code from the catalogue (for example `wrong_object`, `outside_zone`; **PROPOSED** list). |
| `Alert` | `released_by` | 9 | `optional string` | For a rule with `alarm_after_verification` (section 11.4): `verification` when a `confirmed` result released the alert, `verification_timeout` when the timeout did. Absent for every other rule. |
| `Alert` | `held_for_verification` | 10 | `optional bool` | True when the unit holds the alert for a verification result (section 11.4); set by the unit in the revision it publishes when the event opens. The event service sends `verification_result` only for such events. Absent for every other rule. |
| `Command` | `verification` | 6 | `optional string` | With `cmd` = `verification_result` (new command value): `confirmed` or `rejected` for `event_id` (section 11.4). `by` is the service identity `svc-verification`. |
| `StoredDetectionsRequest` | `model_id` | 11 | `repeated string` | Filter: a message is returned only if it has an object of one of these models. |
| `StoredDetectionsRequest` | `label` | 12 | `repeated string` | Filter by canonical label, same rule. |
| `StoredDetectionsRequest` | `attribute` | 13 | `repeated string` | Filter by attribute, each entry `key=value`; an object matches when it has every listed pair. |

Existing fields keep their meaning: `Health.model_version` (21) carries the primary model's package version; `ViolationEvent.model_version` (12) carries the version of the model that produced the event's subject tracks (for example the person model). `Alert.suppressed_by` (8) gains the value `verification_rejected` (section 11.4). New alarm codes (`MODEL_SHED`, `MODEL_LOAD_FAILED`, `RULE_SET_REFUSED`, `LABEL_CATALOGUE_REFUSED`, `CONFIG_REFUSED_CAPABILITY`, all **PROPOSED**) and new rule codes (for example `MACHINE_PROXIMITY`, `CROWDING`, `DWELL_TIME`, `NO_HELMET_ATTRIBUTE`) are additions to open vocabularies (doc 04 section 6 rule 2).

### 5.3 How old clients behave

| Client | Behaviour |
|--------|-----------|
| SDK and web before the change | Ignore fields 6 to 9 of `DetectedObject` and fields 17 to 20 of `ViolationEvent` and 9 to 10 of `Alert` (rule 4). Objects of new models arrive with classes they do not know and are drawn as neutral boxes (rule 5); flagged objects are drawn as violations with the raw code. Duplicates from two models arrive as one object, because the unit merged them. Gap detection, interpolation and clearing behave as before, because there is still one message per camera frame. |
| External consumers | Same as above; they see more objects per message, which they already must accept (open vocabulary). A consumer that keeps its own false-alarm list keeps it; `review` is extra. |
| Store and query services before the change | Store the message unchanged (payload is kept as bytes); do not index the new fields. A request with filter fields 11 to 13 sent to an old store-query is answered without those filters, so the SDK applies them again on the client when it set them. |
| Ops bridge before the change | Ignores `models`; per-model monitoring is added in a later step. |
| Edge units before the change | Send no new fields; readers treat an absent `model_id` as the unit's only model and look up a label from the catalogue mapping of that unit's model (section 6.4). They ignore a `verification_result` command: the command handler acts on `alert_ack` only, and the platform sends `verification_result` only for events whose `alert.held_for_verification` is true (section 11.4), which old units never set (they cannot run `alarm_after_verification`, section 8.6 check 1). |

### 5.4 Web changes

- **Web:** fetches the catalogue (section 6.3), caches it by version, shows label names (Vietnamese or English per user language), rule kind names and icons in box labels, the legend, event lists, event detail and filters, and replaces the hard-coded rule names of  with catalogue names, keeping the raw-code fallback for codes the catalogue does not have. Box outline colour stays the violation state colour of doc 04 section 9 (neutral, warning, alarm, dashed); the label colour is used for the label chip and legend only, so state and label are never confused and colour is never the only signal. Attributes are shown on the box label and in event detail with catalogue names (section 7.5). New screens: zone editor (section 10.5), alert policy and thresholds (section 11.6), false-alarm marking (section 11.5).
- **SDK:** section 15.

### 5.5 Conformance vectors

Added to the shared conformance vectors and used by both SDKs, the edge and the platform (as in doc 15 section 7):

| Vector | Checks |
|--------|--------|
| `detection-model-id-two-models` | One message with objects of two models; `model_id` and `label` decode; track ids unique. |
| `detection-model-id-absent` | Message without fields 6 to 9 decodes; reader treats objects as the unit's only model. |
| `detection-merged-object` | One object with `merged_model_ids` of two models, `model_id` the higher-confidence model, `conf` the maximum. |
| `detection-held-track` | Two consecutive messages of one camera where model B ran only on the first: the second carries model B's object with the same `track_id`, `bbox` and `conf` (section 4.2 step 8); readers keep drawing it and track ids stay unique. |
| `detection-attributes` | Objects with attributes from each source, with and without confidence; an unknown key and an unknown value decode and are shown raw. |
| `detection-label-unknown` | `label` not in the catalogue: drawn neutral with the raw `cls`. |
| `detection-new-fields-old-decoder` | Bytes with fields 6 to 9 decoded by the version 0.3.0 decoder: same values for fields 1 to 5. |
| `health-models` | `models`, `label_catalogue_version`, `rule_set_version`, `CameraHealth.models`. |
| `event-models-rule-module` | `models` with two entries and `rule_module`. |
| `event-attributes-review` | `subject_attributes` and `review`; the same event bytes decoded by the 0.3.0 decoder keep fields 1 to 16. |
| `event-alert-released-by` | `Alert.released_by` `verification` and `verification_timeout`; `suppressed_by` `verification_rejected`; `held_for_verification` true, and absent on an event of another rule. |
| `command-verification-result` | `cmd` `verification_result` with field 6; an `alert_ack` without field 6 is unchanged. |
| `stored-request-model-label-attribute-filters` | Fields 11 to 13, and the client-side filter result on a page that ignored them. |
| `label-catalogue-v1` (JSON) | Catalogue document (labels, rule kinds, attribute schemas, reason codes) and resolver answers for a fixed set of inputs, identical in TypeScript and Go. |

### 5.6 Internal edge IPC contract

Inside the unit the new values do not reach the public messages directly: they cross the internal IPC contract (section 2), from edge-infer, where the models, the merge, the tracker and the attributes run, to edge-guard (`TrackedObject`), then from edge-guard to edge-agent, which builds the detection, event and health messages (`FlaggedObject`, `EventChange`, `InferenceStatus`). The verification result travels the other way, from edge-agent to the alert controller in edge-guard. The contract never leaves the unit, but its changes follow the same additive rule as the public contract. **PROPOSED** numbers, above the highest number in use on edge `main`:

| Message | Field | Number | Type | Meaning |
|---------|-------|--------|------|---------|
| `TrackedObject` | `model_id` | 8 | `string` | As `DetectedObject.model_id` (section 5.2); for a merged object, the highest-confidence model. Empty only from software before this change. |
| `TrackedObject` | `label` | 9 | `optional string` | Canonical label id, resolved in edge-infer from the model's class map. edge-guard maps it to its label index with a table built at rule set activation (one lookup per object). |
| `TrackedObject` | `attributes` | 10 | `repeated Attribute` | Attributes from detector heads, the classifier and `derived:equipment` (section 7.2). |
| `TrackedObject` | `merged_model_ids` | 11 | `repeated string` | As section 4.3. |
| `TrackedObject` | `held` | 12 | `bool` | True when no model of the object's label ran on this frame and the tracker held its last box (section 4.2 steps 6 and 8); edge-guard does not evaluate rules on it. |
| `Attribute` (new, package `sitesafety.edgeipc.v1`) | `key` 1, `value` 2, `confidence` 3, `source` 4 | 1-4 | `string`, `string`, `optional float`, `string` | Same meaning as `sitesafety.v1.Attribute`. |
| `FlaggedObject` | `model_id` 9, `label` 10, `attributes` 11, `merged_model_ids` 12 | 9-12 | as in `TrackedObject` | Copied from the tracked object; edge-agent writes them to `DetectedObject` fields 6 to 9. |
| `EventChange` | `models` | 17 | `repeated EventModel` (new: `model_id` 1, `model_version` 2) | To `ViolationEvent.models`. |
| `EventChange` | `rule_module` | 18 | `string` | To `ViolationEvent.rule_module`. |
| `EventChange` | `subject_attributes` | 19 | `repeated Attribute` | To `ViolationEvent.subject_attributes`. |
| `AlertRecord` | `released_by` 9, `held_for_verification` 10 | 9-10 | `optional string`, `bool` | To `Alert` fields 9 and 10 (section 11.4). |
| `InferenceStatus` | `models` | 2 | `repeated ModelStatus` (new: `model_id` 1, `package_version` 2, `accelerator` 3, `state` 4, `batch_ms_p95` 5) | To `Health.models`. |
| `CameraInference` | `models` | 4 | `repeated ModelInference` (new: `model_id` 1, `inference_fps` 2) | To `CameraHealth.models`. |
| `FromAgent` (oneof) | `verification_result` | 8 | `VerificationResult` (new: `seq` 1, `event_id` 2, `verification` 3, `cmd_ts_ms` 4, `received_ms` 5) | To edge-guard; reliable, acknowledged by `ToAgent.ack` as `AlertAck` is (section 11.4). |
| `ReloadKind` | `RELOAD_KIND_LABEL_CATALOGUE` | 5 | enum value | A new catalogue became active; `RELOAD_KIND_RULES` and `RELOAD_KIND_MODEL` already exist. |

`EventChange` uses 1 to 16 (not 1 to 13), so its new fields start at 17. The new message names (`Attribute`, `EventModel`, `ModelStatus`, `ModelInference`, `VerificationResult`) are not used in `sitesafety.edgeipc.v1`. The file's rule that no `FromAgent` message triggers or tests a site alert device (EDGE-AL-15) gains one stated exception: `verification_result` = `confirmed` only ends early a hold that the unit's own rule and policy already decided, which the timeout releases anyway; it never makes the unit sound an alarm it had not decided and never tests a device. The file comment and `docs/IPC.md` are updated with it.

## 6. Catalogue of labels and rule kinds

### 6.1 Data model

**PROPOSED** tables. One catalogue version covers labels, rule kinds, attribute schemas and review reasons, so a client needs one version to name everything:

| Table | Columns | Notes |
|-------|---------|-------|
| `label_catalogue_versions` | `version` (text, primary key), `created_at`, `author`, `approver`, `approved_at`, `state` (`draft`, `approved`, `superseded`), `reason` | Same approval rule as policy versions: approver is not the author. One approved version is current. |
| `labels` | `catalogue_version`, `label_id`, `name_vi`, `name_en`, `category` (`person`, `ppe`, `vehicle`, `machine`, `hazard`, `other`), `colour` (design token name), `icon` (name from the web icon set), `state` (`active`, `deprecated`) | Primary key `(catalogue_version, label_id)`. A label id is never reused with another meaning; a label is deprecated, not deleted. |
| `label_attributes` | `catalogue_version`, `label_id`, `key`, `type` (`enum` or `text`), `allowed_values` (for `enum`), `name_vi`, `name_en`, value names in both languages, `personal_data` (boolean) | Section 7.1. A key is never reused with another meaning. |
| `rule_kinds` | `catalogue_version`, `code` (for example `NO_HELMET`), `name_vi`, `name_en`, `colour`, `icon`, `default_severity`, `module` (the module that usually implements it, informative), `state` | Replaces the `rule_codes` table of the first draft. Display names, colour and icon of violation codes, so the web, the SDK, the burned-in overlay and event filters show names instead of raw codes. `default_severity` pre-fills a new rule; the rule's own `severity` decides. |
| `review_reasons` | `catalogue_version`, `code`, `name_vi`, `name_en` | Reasons an operator may give with a false-alarm mark (section 11.5). |
| `model_class_maps` | `model_id`, `package_version`, `cls`, `label_id` or null (ignored class), `catalogue_version` | Written when a model package is registered (section 9); every class of the package's class list has a row. |

Label ids follow the identifier rule (lowercase letters, digits, `-`, `_`), for example `person`, `helmet`, `vest`, `excavator`, `crane`, `fire`, `smoke`. Rule kind codes keep the existing form (upper case, `_`), because events already carry them.

### 6.2 Mapping of model classes

Each model package declares its class list. When the package is registered, the operator maps every class to one canonical label or marks it ignored; device management refuses registration while a class is unmapped. Several classes may map to one label (for example `hardhat` and `helmet` from two models both map to `helmet`). The mapping is part of the signed model package payload, so the unit resolves labels without asking the platform. Catalogue version 1 is seeded with the classes of the phase 1 model, mapped to labels of the same name, and with the rule kinds the web knows today (`NO_HELMET`, `NO_HARNESS`, `RESTRICTED_ZONE`) with today's Vietnamese and English names.

### 6.3 API

Owned by device management, which already holds versions, approvals and signing. **PROPOSED** routes:

| Route | Who | Returns |
|-------|-----|---------|
| `GET /v1/label-catalogue` | Any signed-in user and consumer backends, on the event public API listener | The current approved version: labels, attribute schemas, rule kinds, review reasons, model class maps of registered packages. With `ETag` equal to the version. |
| `GET /v1/label-catalogue/{version}` | Same | That version; immutable, cacheable without expiry. |
| Operator routes (create draft, edit, approve, refuse) | Operators with the catalogue right | On the operator listener, audited. |

The catalogue holds no personal data (it holds names of things and rules, not observations); it is readable by every authenticated party, including external consumers. The same approved version is signed as a package of kind `label_catalogue` for units (section 9).

**Listeners (PROPOSED).** Device management adds no route for users or consumers: its listeners stay the device mutual TLS listener, the operator listener and the internal mutual TLS listener. The two read routes are served by the event service on its public API listener, which already authenticates users and external consumers and filters every operation by the caller's rights (doc 06 section 5). The event service fetches each approved version from device management through a new internal route `GET /v1/internal/label-catalogue/{version}` on P-15 and serves the bytes unchanged. Operator routes stay on P-14.

### 6.4 How clients use it

- The web and SDK-based applications fetch the current version at start, keep it in memory, and fetch a version they have not seen when a health or detection field names it, or every hour (**PROPOSED**). A label not in the cached catalogue is shown with the raw `cls` as a neutral box, and a rule code not in it with the raw code, as today.
- Resolution order for an object: `label` field if present; else `model_class_maps` for `(model_id or the unit's only model, cls)`; else raw `cls`. For a rule: `rule_kinds` by code; else the raw code.
- **Event filters.** The event list filters by rule kind, label and attribute offer the catalogue entries, with names; the filter value sent is the code, label id or `key=value`.
- **Burned-in overlay.** The overlay renderer reads the catalogue version from the detections it composes and draws rule kind names instead of raw codes. Its font covers ASCII only (section 2), so either it gains a font with Vietnamese glyphs or it draws the English name; the choice is open. A code the catalogue does not have is drawn raw, as today.
- Stored detections and events keep their `label`, codes and attributes as sent at capture time, so a later change of mapping or name does not change history; only display names follow the current catalogue.

### 6.5 How rules refer to labels

Rule parameters name canonical label ids and attribute keys, never model classes. On the unit, at rule set activation, each label used by a rule is resolved to the set of `(model_id, cls)` pairs of the models running on the rule's cameras, using the class maps in the installed model packages, and each attribute key to the sources that produce it (section 7.2). A rule whose labels or attributes resolve to nothing on one of its cameras is refused, and the whole rule set is refused (section 8.6). A label that resolves to several models running at different rates is not refused for that reason: the sources are one label for the rule, and the rule reuses the slower model's latest result as section 8.3 states. The rule engine then works on integer label and attribute indices, with no string comparison on the per-frame path.

### 6.6 Capability declarations of edge software

Each edge software release carries a **capability manifest**, generated at build time from the code and published as an artifact of the software package in the signed manifest (its SHA-256 is in the signed payload, so it is signed with the software). It replaces the "module catalogue" of the first draft and holds:

| Entry | Content | Source in the build |
|-------|---------|---------------------|
| `modules` | Every `(module id, version, JSON Schema)` in `MODULES` (section 8.2) | `edge-guard` |
| `config_schema` | JSON Schema of `edge-config.json` accepted by this release (closes the open JSON Schema export) | `edge-config` types |
| `alert_policy_schema` | JSON Schema of `alert-policy.json` accepted by this release | `edge-config` or `edge-guard` types |
| `labels` | Labels with built-in behaviour in this release (for example the subject label `person` for zone tests, equipment labels the `derived:equipment` source understands) | `edge-guard` constants |
| `attribute_sources` | Attribute derivations built in (for example `derived:equipment` for keys `helmet`, `vest`, `harness`) and whether a classifier stage is supported | `edge-infer` |
| `model_limits` | Output formats supported (today `yolox` in the Orin work), model kinds, maximum models per unit | `edge-infer` |
| `commands` | Commands the agent handles (`alert_ack`, and `verification_result` from the release that implements section 11.4) | `edge-agent` |

Device management reads the capability manifest of the release installed on each unit (from its manifest assignment and reported `sw_version`) and, during a software rollout, of the target release too. It accepts a configuration or rule set for a set of units only when:

1. every rule's module and version is in `modules`, and its parameters validate against the module schema;
2. the composed configuration validates against `config_schema`, and the alert policy against `alert_policy_schema`;
3. every label, attribute key and rule kind code the rules use has an approved catalogue entry (an unnamed code would reach users as a raw code);
4. every attribute a rule uses has a source on each of the rule's cameras (`attribute_sources` or a classifier in the model mix);
5. a rule with `alarm_after_verification` targets units whose `commands` include `verification_result` (section 11.4).

The unit runs checks 1, 2 and 4 again against its own code before activation (it does not need the catalogue to run: names are for people); on failure it keeps the previous version and raises `CONFIG_REFUSED_CAPABILITY` or `RULE_SET_REFUSED`.

### 6.7 Verification registry

Each verifier on the GPU server declares the rule kinds it handles, so no event waits for a verifier that does not exist (section 2):

- **Registration.** A verifier (model worker plus its version) is registered in a **verification registry** held by the verification service and mirrored in device management: `verifier_id`, `version`, `rules` (rule kind codes), `state` (`active`, `draining`, `retired`). It replaces the separate `RULES` list as the source of truth; the list becomes the registry content. Registering or retiring a verifier is an audited operator action.
- **At configuration time.** Device management sets a rule's `verification_list` only if an active verifier handles the rule's code; a rule set that asks for verification of an unhandled code is refused with a clear reason, and `alarm_after_verification` needs a handled code too.
- **At run time.** If the registry changes after a rule set was signed (a verifier retired), the event service marks a new `pending` event of an unhandled code `not_required`, with an audit record and the reason `no_verifier` (**PROPOSED**), instead of leaving it pending. Today only the verification service changes `pending`, and only to `confirmed` or `rejected` (EDGE-EV-04, doc 04 section 4); this is an extension of doc 04 section 4, it never sets `confirmed` or `rejected`, and the unit's rule is still never changed by it.
- **Visibility.** The catalogue's rule kinds show whether a verifier handles each code, so the rule editor (section 10) can say so.

### 6.8 Rollout order of a new feature

A new detection or rule capability reaches a site in this order; each step is reversible on its own, and no step is visible to users or units before the step it depends on:

| Step | What | Reversal |
|------|------|----------|
| 1 | **Catalogue:** labels, attributes, rule kinds, names (approved catalogue version). Clients show names for codes that do not occur yet. | Supersede with the previous version; nothing uses the new entries yet. |
| 2 | **Verifier** (only if the rule is to be verified): registered in the verification registry, first on a shadow queue if wanted. | Retire the verifier; events of that code fall back to `not_required` (section 6.7). |
| 3 | **Edge software** declaring the new module, attribute source or command (capability manifest), and a new model package if needed, by staged rollout. Units run it with the old rule set; nothing changes on site. | Roll back the software or model; device management refuses rule sets that need it on units that do not have it. |
| 4 | **Rule configuration** through device management (section 10): the new rule, approved by a second person, staged per site. | Roll back to the previous rule set version. |

## 7. Label attributes

### 7.1 Attribute schema in the catalogue

Each catalogue label may declare an optional list of attributes (table `label_attributes`, section 6.1): a key, a type (`enum` with allowed values, or `text`), names of the key and of each value in Vietnamese and English, and whether the value is personal data. **PROPOSED** first entries, to be confirmed with the owner:

| Label | Key | Type and values | Personal data |
|-------|-----|-----------------|---------------|
| `person` | `helmet` | enum `yes`, `no`, `unknown` | No |
| `person` | `vest` | enum `yes`, `no`, `unknown` | No |
| `person` | `harness` | enum `yes`, `no`, `unknown` | No |
| `vehicle` | `type` | enum (truck, excavator, crane, forklift, car, motorbike, other) | No |
| `vehicle` | `plate` | text | Yes: a plate can identify a person; personal data rules apply, and the owner decides whether it is collected at all |
| `fire`, `smoke` | none | | |

`unknown` is a real value (the person is too small, truncated or turned away), not an absence: a rule that needs `no` never fires on `unknown` (section 7.4).

### 7.2 Where attributes come from

| Source | How | `source` value |
|--------|-----|----------------|
| Derived from equipment boxes | After tracking, using today's association rule (equipment box centre inside the person box): `helmet` = `yes` when an associated `helmet` object meets its threshold (confidence = that object's confidence); `no` when none is associated and the person box is at least `min_box_height` (**PROPOSED** unit setting, in pixels of the source frame); `unknown` otherwise. Costs no GPU time. | `derived:equipment` |
| Second-stage classifier | A model of kind `classifier` (section 4.1) runs on crops of tracked objects of its `input_labels`; each track is classified when it starts and then every `classify_every_ms` (**PROPOSED** 1000), and the last result is kept on the track between runs, so GPU time grows with tracks, not frames. Its package declares which keys and values it outputs, mapped to catalogue attributes like classes to labels. | `classifier:{model_id}` |
| Detector heads | A detector whose package declares attribute outputs per box. | `detector:{model_id}` |

When several sources give the same key for one object, the value with the higher confidence is kept (absent confidence counts as 0; ties: classifier, detector, derived, **PROPOSED**). The source is always recorded, so an event states how its attribute was obtained.

### 7.3 Contract

`DetectedObject.attributes` (field 8) and `ViolationEvent.subject_attributes` (field 19), with the new message `Attribute` (section 5.2). An attribute travels with every detection message of the object, so a viewer joining late sees it; a value changes only when its source changes it.

### 7.4 Rules that use attributes

Attributes enter rules only through rule modules:

- New module `attribute_match` v1 (section 8.4): a subject label, an optional zone, and a list of conditions `{key, values, min_confidence}`; it holds when the subject meets its threshold, is in the zone if one is set, and every condition matches. Example: "person with `helmet` = `no` in zone A". A value `unknown` matches only if a condition lists it.
- `equipment` v2 (section 8.4) may use the `derived:equipment` attributes instead of re-doing the association, so the rule and the attribute shown to users agree.
- Thresholds per attribute (`min_confidence`) are part of the rule and follow the threshold rules of section 11.2.

### 7.5 Display and filters

- **Web:** shows attributes on the box label (names and values from the catalogue, in the user's language; unknown keys or values raw) and in event detail, and filters events and stored-detection search by attribute (`key=value`).
- **SDK:** attributes on typed objects and events; the catalogue reader names them (section 15).
- **Event service:** stores `subject_attributes` and filters the event list by attribute.
- **Personal data:** an attribute marked personal data (for example `plate`) is shown only to roles allowed to see it, is excluded from external consumers unless the owner decides otherwise, and follows the retention rules for personal data.

### 7.6 Attributes and the duplicate merge

The duplicate merge (section 4.3) combines attributes that detectors attached before tracking, keeping per key the higher-confidence value. Classifier and derived attributes are added after tracking, on the merged object, so they are computed once per physical object.

## 8. Modular rule engine

### 8.1 Split between module and lifecycle

Today one function decides both rule kinds, and the lifecycle (minimum persistence, hold-off, cooldown, event open and close, flags) is shared. The design keeps that split and makes the condition pluggable at compile time:

- A **module** decides, per frame, for which subjects the rule's condition holds.
- The shared **lifecycle** turns condition results into flags, events and alert requests, with the rule's `min_persistence_ms`, `hold_off_ms`, `event_cooldown_ms`, clip settings, verification flag and `alarm_after_verification` (section 11.4), unchanged for every module.

### 8.2 Module interface (Rust)

**PROPOSED** interface in `edge-guard`:

```rust
/// A subject the lifecycle tracks: one object, or one zone of one camera.
pub enum Subject {
    Track(u64),          // track_id
    Zone(ZoneIndex),     // for rules about a zone as a whole (crowding)
}

/// One frame of one camera, after the merge of all models and tracking.
pub struct FrameInput<'a> {
    pub camera: CameraIndex,
    pub rule_time_ms: u64,              // rule time of doc 11 (RULE_TIME), monotonic-bounded
    pub objects: &'a [LabelledObject],  // track_id, label index, model index, conf, bbox, attributes
    pub zones: &'a [Polygon],           // zones of this camera, by index
}

/// Output of one frame: subjects for which the condition holds, and the
/// tracks to list in the event for each subject.
pub trait ConditionSink {
    fn holds(&mut self, subject: Subject, tracks: &[u64]);
}

/// A compiled rule condition. One instance per rule; it may keep state per
/// camera (for example dwell timers), with storage sized at compile time.
pub trait Condition: Send {
    fn evaluate(&mut self, frame: &FrameInput<'_>, out: &mut dyn ConditionSink);
    /// A track ended (lost by the tracker) or the pipeline restarted.
    fn forget(&mut self, camera: CameraIndex, track: Option<u64>);
}

/// A rule module: identity, schema, and the compiler from parameters.
pub trait RuleModule: Sync {
    fn id(&self) -> &'static str;          // for example "equipment"
    fn version(&self) -> u32;              // parameter schema version
    fn schema(&self) -> &'static str;      // JSON Schema, embedded at build time
    fn compile(&self, params: &serde_json::Value, env: &CompileEnv<'_>)
        -> Result<Box<dyn Condition>, CompileError>;
}

/// The fixed list of modules of this software release.
pub static MODULES: &[&dyn RuleModule] = &[/* equipment, zone_presence, ... */];
```

Rules for every module:

- `evaluate` must not allocate, block or do input and output; the existing no-allocation test runs over every module.
- `compile` does all string work: it resolves label ids and attribute keys to indices through `CompileEnv`, resolves thresholds per label and calibration per model (section 11.2), checks zones against cameras, sizes state tables (bounded by the number of tracks per camera, **PROPOSED** 256).
- A module never reads configuration other than its parameters, and never sees model classes, only labels and attributes.
- Adding a module means adding a Rust type, its schema file and tests, and listing it in `MODULES`; it ships with an edge software release and appears in its capability manifest (section 6.6).

### 8.3 Rule configuration

A rule keeps the common fields and gains `module` and `params`; `required_equipment`, the hard-coded `person` and the single threshold move into parameters:

```json
{
  "rule": "NO_HELMET",
  "module": "equipment",
  "module_version": 2,
  "severity": "high",
  "camera_ids": ["site-017-cam-01"],
  "zone_id": null,
  "params": {
    "subject_label": "person",
    "required_labels": ["helmet"],
    "thresholds": { "person": 0.5, "helmet": 0.4 },
    "calibration": { "machine": { "person": 0.6 } }
  },
  "min_persistence_ms": 2000, "hold_off_ms": 0, "event_cooldown_ms": 60000,
  "clip_pre_ms": 5000, "clip_post_ms": 5000,
  "verification_list": true, "alarm_after_verification": false
}
```

A rule may read labels from several models, also when they run at different rates. A label produced by several models, and a merged object (section 4.3), count as one source; a merged object counts as an object of its `model_id`. The rule runs at the rate of the fastest model it reads. For each slower model it uses that model's latest result, reused until the model's next run and at most one of that model's frame intervals old (`k / F_cam` for a model at `F_cam / k`), so a rule compares a fresh box with a box that is at most one slower-model interval old. Rules keep the faster model's rate and are not refused for a rate difference.

### 8.4 First modules

| Module | New | Parameters (JSON Schema, all required unless noted) | Condition | Subject |
|--------|-----|------------------------------------------------------|-----------|---------|
| `equipment` v1 | No (today's equipment rule) | `subject_label` (label id, default in schema `person`), `required_labels` (1 to 8 label ids), `confidence_threshold` (0..1), `zone_id` (optional) | A subject object meets the threshold, is in the zone if one is set (bottom-centre point), and for at least one required label has no object of that label meeting the threshold whose box centre lies inside the subject box. | Track |
| `equipment` v2 | Yes | As v1, with `thresholds` per label instead of `confidence_threshold`, optional `calibration` per model (section 11.2), and optional `use_attributes` (use `derived:equipment` attributes, section 7.4) | As v1, with the threshold of each label. | Track |
| `zone_presence` v1 | No (today's zone presence rule, the "danger zone" rule) | `subject_label`, `confidence_threshold`, `zone_id` | A subject object meets the threshold and its bottom-centre point is in the zone. | Track |
| `zone_presence` v2 | Yes | As v1 with `thresholds` and `calibration` | As v1. | Track |
| `machine_proximity` v1 | Yes | `subject_label` (person), `machine_labels` (1 to 8 label ids), `thresholds`, `calibration` (optional), `margin_ratio` (0 to 2: the machine box is enlarged by this share of its width and height on each side), `zone_id` (optional) | The subject's bottom-centre point is inside an enlarged machine box. Image-plane only; no metric distance (N6). | Track (the person); event lists the person and machine tracks |
| `crowding` v1 | Yes | `subject_label`, `thresholds`, `zone_id`, `max_count` (1 to 200) | More than `max_count` subject objects have their bottom-centre point in the zone. | Zone; event lists the tracks in the zone |
| `dwell_time` v1 | Yes | `subject_label`, `thresholds`, `zone_id`, `dwell_ms` (1000 to 3600000), `gap_tolerance_ms` (0 to 10000) | A subject track has been in the zone for at least `dwell_ms`, counting absences shorter than `gap_tolerance_ms` as present. The timer is per track and ends with the track. | Track |
| `attribute_match` v1 | Yes | `subject_label`, `thresholds`, `calibration` (optional), `zone_id` (optional), `conditions` (1 to 4 of `{key, values, min_confidence}`) | A subject object meets its threshold, is in the zone if set, and every condition matches (section 7.4). | Track |

`equipment` v1 and `zone_presence` v1 reproduce today's behaviour exactly, including the threshold comparisons and the edge rule of the polygon test. The v2 modules with a single threshold for every label behave as v1. All new module semantics are **PROPOSED** and listed as values to confirm with the safety team.

**Test approach.** Per module: unit tests with a fake clock on synthetic frames (holds, does not hold, boundaries of every parameter and of every per-label threshold and calibration, NaN confidence, empty frames, track loss, attribute `unknown`); a property test that `evaluate` gives the same result whatever the order of objects; the no-allocation test; a schema test that every example in the schema file deserialises into the Rust parameter type and every invalid example is refused by both. For `equipment` and `zone_presence`, today's rule tests run unchanged against the legacy configuration form, as regression. Scenario tests in the simulator for each new module, with the stub detector producing a second model's objects and attributes.

### 8.5 Versioning of modules

- A module's `version` is the version of its parameter schema. A change that removes a parameter, changes its meaning or narrows its range is a new version; the old version stays compiled in until no approved rule set uses it.
- Each edge software release lists its modules in its capability manifest. Device management reads it from the release, not from the unit.
- `ViolationEvent.rule_module` records `id@version`, so the evidence record states which logic decided it.

### 8.6 Validation and signing in device management

Before a rule set version can be approved for a set of units, device management checks, for each target unit:

1. Every rule's `module@module_version` is in the capability manifest of the edge software **installed** on the unit (from its manifest assignment and reported `sw_version`) and, while a software rollout is in progress, of the **target** software too; the same holds for every attribute source and command the rule needs (section 6.6).
2. `params` validates against that module's JSON Schema (draft 2020-12, **PROPOSED**), with the common fields validated as today.
3. Every label and attribute in `params` is in the approved catalogue and resolves, through the class maps of the model packages assigned to the unit and the attribute sources, to at least one source on each of the rule's cameras; a rule that reads several models at different rates is accepted and follows the reuse rule of section 8.3 (it is not refused for the rate difference). The rule's code has a `rule_kinds` entry.
4. Zones exist on every camera of the rule (section 10).
5. `verification_list` and `alarm_after_verification` only for codes an active verifier handles (section 6.7).
6. Size limits: rules per unit (**PROPOSED** 128), labels per rule, zone points as today.

Only a rule set that passes for every target unit can be approved; the approver is not the author, and changes that weaken alerting are highlighted in the approval view (section 11.3), as for alert policies. The approved bytes are signed as kind `rule_set`. The unit runs checks 1 to 4 and 6 against its own module list and installed packages before activation; on any failure it keeps the previous rule set, raises `RULE_SET_REFUSED` and reports the refused version in health. The platform check makes a unit refusal rare; the unit check is what keeps the unit safe if the platform is wrong.

## 9. Device management changes

### 9.1 Package kinds

| Kind | Content | Scope | Approval | New |
|------|---------|-------|----------|-----|
| `alert_policy` | As today | Site | Two persons; highlight list extended (section 11.3) | No |
| `config` | Unit, cameras, zones, `models` list (section 4.1), merge settings; no rules once a `rule_set` is assigned. Composed from parts (section 10). | Unit | **Two persons (new)**, with highlights (section 10.4) | No (body and approval change) |
| `manifest` | Software artifacts; the capability manifest of each release is an artifact of the software package (section 6.6) | Unit | As today | No |
| `model` | One per `model_id`: kind (detector or classifier), package version, class list (or attribute outputs), input size, output format, class map to labels with the catalogue version, and one engine artifact per hardware class and accelerator (SHA-256, size, TensorRT version built against, precision), plus the benchmark reference of section 4.6 | Unit, per model id | Model registration by the model team, rollout by operators | Yes |
| `label_catalogue` | One approved catalogue version (labels, attributes, rule kinds, review reasons); the same bytes for every unit | Fleet | Two persons | Yes |
| `rule_set` | All rules of a unit, with module ids, versions, parameters and thresholds. Composed from parts (section 10). | Unit (built from site templates, **PROPOSED**) | Two persons, as alert policy | Yes |

Model files leave the `manifest` kind: today a model is an artifact in the manifest. With per-model rollout, each model has its own kind and assignment, so a second model can be rolled out without a new manifest. Engine artifacts are fetched through the existing route `GET /v1/device/artifacts/{sha256}`.

### 9.2 Assignments and rollouts

The assignment key `(edge_id, kind)` becomes `(edge_id, kind, item)`, where `item` is the model id for kind `model` and the empty string for every other kind; the kind checks gain the three new kinds. A rollout has one kind (except the `config` and `rule_set` pair of section 9.5) and, for `model`, one model id, so a model is rolled out stage by stage like any other item, and rolled back to the previous package version of the same model id. Removing a model from a unit is a `config` change (the `models` list) followed by withdrawing the `model` assignment.

### 9.3 Compatibility checks before signing or rollout

| Check | Applied to |
|-------|-----------|
| The engine artifact exists for the unit's hardware class, accelerator and the TensorRT version of the software installed (and the target software during a software rollout). | `model`, `config`, `manifest` |
| The software release supports the model's kind and output format and the number of models in the config. | `model`, `config`, `manifest` |
| The composed configuration validates against the `config_schema` of the software installed and, during a software rollout, the target software (section 6.6). A software rollout whose target schema refuses a unit's current configuration is refused until the configuration is changed. | `config`, `manifest` |
| A measured C_edge exists for the unit's hardware class and model mix, and the unit's camera count is within it. | `config`, `model` |
| The rule set validates (section 8.6) against the result of the change. A model change that removes a class or attribute used by a rule is refused until the rule set is changed. | every kind |
| The alert policy's zone and camera references exist in the composed configuration (section 10.3). | `config`, `alert_policy` |
| The catalogue version referenced by the model class maps is approved and assigned (or assigned in the same rollout, catalogue first). | `model`, `label_catalogue` |

### 9.4 Audit

Every draft, approval, refusal, signing, rollout stage, rollback and unit refusal of the new kinds and of `config` is written to the audit log through the existing audit writer, with author, approver, version before and after, highlights, and units, as for alert policies. Zone and rule part edits (section 10.2), verifier registration (section 6.7) and operator review marks (section 11.5) are audited the same way.

### 9.5 Activation as one set

`config`, `rule_set`, `alert_policy`, `label_catalogue` and `model` are separate kinds, pulled and verified on their own, but they refer to each other: rules and the alert policy name zones and cameras of the configuration, and rules name labels resolved through the model packages and the catalogue. Today the rules are inside the configuration, so they always change together. With separate kinds, a unit that activated a new configuration before the new rule set (or the reverse) would run a rule on a zone that no longer exists, or refuse a rule whose zone has not arrived. **PROPOSED** binding:

- Every `rule_set` payload carries `binds`: the exact `config` version, `label_catalogue` version and model package version per `model_id` it was validated with in device management (sections 8.6 and 10.3).
- The `config` and `rule_set` items produced by one approved site configuration version are rolled out together: one rollout carries both items at every stage, and their two assignments change in one transaction. A change to the configuration alone (for example a stream URL) still produces a new `rule_set` version with the same rules and a new `binds`.
- On the unit, edge-agent stages each pulled item once its signature and hash are verified, and activates a new set only when every item named by `binds` is staged and the set passes the unit's checks together (sections 6.6 and 8.6, EDGE-AL-10). It then switches all active versions in one atomic step and sends `Reload`. Otherwise the whole previous set stays active, the staged items are kept, and activation is tried again when another item arrives; after a timeout (**PROPOSED** 10 minutes) the unit raises `RULE_SET_REFUSED` and reports the missing items in health.
- The `alert_policy` (site scope) is not bound: it activates alone when its zone and camera references exist in the active configuration, as today (EDGE-AL-10). A policy that names a zone not yet active stays staged and is tried again when the active set changes. Check 3 of section 10.3 refuses a draft that deletes a zone the policy still names, so a configuration change never removes a reference of the active policy.
- A `model` rollout that a rule set needs comes first (section 6.8); the rule set that names the new package version waits, staged, until the package is present.
- Units on the legacy form (rules inside `config`, section 14) keep today's single-item activation.

## 10. Site configuration and zone editor

### 10.1 Configuration as parts

Today the whole configuration is one JSON document posted by an operator and checked only for identifiers (section 2). Device management instead keeps the site configuration as **parts** and composes the signed items from them (decision B):

| Part | Content | Keyed by |
|------|---------|----------|
| Unit | Unit settings (uplink, tracker, merge settings, backfill rate) | `edge_id` |
| Camera | Camera settings, stream URLs and credential references, assigned unit | `camera_id` |
| Zone | `zone_id`, camera, polygon (points 0..1), **name** (Vietnamese and English), **type** (`danger`, `restricted`, `work`, `walkway`, `other`; **PROPOSED** list kept in the catalogue) | `(camera_id, zone_id)` |
| Rule | Common fields, module, parameters, thresholds (section 8.3) | `(site_id, rule_id)`, where `rule_id` is a stable part id (**PROPOSED**), since one code may appear in several rules |
| Model assignment | Entries of the `models` list (section 4.1) | `(edge_id, model_id)` |

Device management composes, per unit, the `config` item (unit, cameras, zones, models) and the `rule_set` item (rules), in the form the unit's software accepts (section 10.3). Zone names and types stay on the platform: the edge needs only `zone_id` and the polygon, and today's edge refuses unknown fields, so names and types are sent to a unit only if its `config_schema` accepts them. Events keep carrying `zone_id`; the web resolves the zone name from the platform.

### 10.2 API

**PROPOSED** routes on the operator listener, all audited; every write creates or edits a **draft** site configuration version, never the live one:

| Route | Purpose |
|-------|---------|
| `GET /v1/admin/sites/{site_id}/config` | Current approved parts and the open draft, with versions |
| `POST`, `GET`, `PUT`, `DELETE /v1/admin/sites/{site_id}/zones[/{camera_id}/{zone_id}]` | Create, read, update and delete a zone in the draft |
| `POST`, `GET`, `PUT`, `DELETE /v1/admin/sites/{site_id}/rules[/{rule_id}]` | Same for a rule |
| `PUT /v1/admin/sites/{site_id}/cameras/{camera_id}`, `PUT .../units/{edge_id}/models` | Camera and model assignment parts |
| `POST /v1/admin/sites/{site_id}/config/validate` | Run the checks of section 10.3 on the draft and return every problem per unit |
| `GET /v1/admin/sites/{site_id}/config/diff?from=&to=` | Difference between two versions, part by part, with the highlights of section 10.4 |
| `POST /v1/admin/sites/{site_id}/config/submit`, `.../approve`, `.../refuse` | Submit the draft for approval; approve (approver role, approver is not the author); refuse with a reason |
| `GET /v1/admin/sites/{site_id}/config/versions` | Version history with author, approver, reason |

`POST /v1/admin/configs` stays for the transition (section 14) and is then limited to units whose software cannot take composed configurations. From the first platform release of this design it no longer activates a configuration by itself: a configuration posted there becomes a draft that needs approval by a second person, with the highlights of sections 10.4 and 11.3 computed from the difference with the unit's current configuration in the legacy form (zones, rules, thresholds, persistence). So the gap of section 2 closes on units on old software too.

### 10.3 Server-side validation, fail closed

Before a draft can be submitted, and again before signing, device management validates for each target unit:

1. The composed `config` against the `config_schema` of the edge software installed on the unit (and the target software during a software rollout), and the `rule_set` as in section 8.6. A unit whose capability manifest is missing or unreadable fails the check: nothing is sent to it.
2. Zone geometry with the same rules as the unit (unique id per camera, minimum points, coordinates 0..1), plus a simple-polygon check (**PROPOSED**: no self-intersection).
3. References: every rule's zone exists on every camera of the rule; every zone and camera named in the site's alert policy (buttons, device mapping, schedules) exists; a zone used by a rule or by the policy cannot be deleted in the same draft without removing its uses.
4. Capacity and model checks of section 9.3.

Any failure refuses the draft with every problem listed; nothing partly valid is signed. The unit runs its own checks again before activation (`edge-config-check`) and keeps the previous version on failure.

### 10.4 Approval, versions and audit

A site configuration version is approved like an alert policy: an approver role, the approver is not the author, with the reason recorded. One approval covers the `config` and `rule_set` items it produces, and the unit activates them only together (section 9.5), so a zone and the rule that uses it change together. The approval view highlights changes that weaken alerting:

| Highlight (**PROPOSED** names) | Change |
|-------------------------------|--------|
| `zone_removed` | A zone of type `danger` or `restricted`, or any zone used by a rule with an alert action, is removed |
| `zone_shrunk` | Part of the old polygon of such a zone lies outside the new polygon (polygon difference computed on the server, in normalised coordinates) |
| `rule_removed`, `rule_disabled` | A rule is removed, or loses a camera, or its zone changes |
| `threshold_raised`, `persistence_lengthened`, ... | Threshold and timing changes of section 11.3 |
| `camera_removed` | A camera with rules leaves the unit |
| `model_removed`, `model_sheddable` | A model whose labels a rule uses is removed or becomes sheddable |

Every version is kept with its parts, author, approver, reason and highlights; differences between any two versions are available (section 10.2); every part edit, submission, approval and refusal is audited (section 9.4). Who may approve is an open point.

### 10.5 Web zone editor

A web screen for operators with the site configuration right:

- Shows a current frame of the camera (a snapshot from the live stream or the latest event snapshot, through the existing video access; no new video path) with the zones of the draft drawn on it.
- Draw and edit a polygon by clicking points; move and delete points; coordinates are stored normalised 0..1 to the full source frame, as the unit expects. Zones may not leave the frame.
- Name the zone (Vietnamese and English) and choose its type from the catalogue list; attach rules (create a rule from a rule kind, with a form generated from the module's parameter schema in the capability manifest, and thresholds per label).
- Shows validation problems from `POST .../config/validate` next to the zone or rule they concern, and the highlights of section 10.4 before submission.
- Keyboard operable; zone types are told apart by pattern and label, not by colour only (doc 04 section 9 principle).

### 10.6 Edge work for decision B

The edge exports the JSON Schemas of its configuration and alert policy formats per software version into the capability manifest, first as schema files for the formats of edge `main`, then extended with the formats of this design. A parity test keeps them equal to the Rust types the unit deserialises: every example accepted by the schema is accepted by `edge-config` and every refused example is refused by both.

## 11. Alarms and thresholds

### 11.1 What stays

The alert policy keeps its content and its approval (section 2). The alert path order of doc 02 section 5.1 stays: the unit decides and actuates locally, before the event is published (EDGE-AL-01, EDGE-AL-02), for every rule without `alarm_after_verification`.

### 11.2 Thresholds per label, per attribute and per model

Thresholds move into each rule's module parameters (section 8.3):

- `thresholds`: one confidence threshold per canonical label the rule uses (subject and others, for example `person` 0.5, `helmet` 0.4). Today one threshold applies to every object of a rule (section 2).
- `min_confidence` per attribute condition (section 7.4).
- `calibration` (optional): per model id and label, a threshold that replaces the label's threshold for objects whose `model_id` is that model, because two models' confidences are not on the same scale.
- Persistence and timing stay common fields: `min_persistence_ms`, `hold_off_ms`, `event_cooldown_ms`.

Thresholds are part of the rule set, so they are validated against the schema, approved by a second person and signed (section 8.6); a threshold can no longer change without approval. The unit resolves thresholds at compile time; the per-frame cost is an index lookup.

### 11.3 Changes that weaken alerting

The approval views of site configurations (section 10.4) and of alert policies highlight, in addition to today's list:

| Highlight (**PROPOSED** names) | Change |
|-------------------------------|--------|
| `threshold_raised` | Any label threshold, attribute `min_confidence` or calibration value of a rule rises |
| `persistence_lengthened` | `min_persistence_ms` or `hold_off_ms` grows |
| `cooldown_lengthened` | `event_cooldown_ms`, or the policy's `cooldown_per_track_ms` or `cooldown_per_zone_ms`, grows |
| `schedule_narrowed` | A policy schedule window shrinks or is removed for a rule, camera or zone (today not reported) |
| `automatic_stop_shortened` | The policy's `automatic_stop_ms` shrinks |
| `verification_gate_added` | A rule gains `alarm_after_verification` (section 11.4) |

Lowering a threshold is not highlighted as weakening but is shown in the difference, because it can raise false alarms.

### 11.4 Alarm after verification (per rule, off by default)

Some rules may have a false-alarm rate that makes the site ignore the siren. For those, the owner may allow a rule to sound only after the GPU server confirms. This is a deliberate exception to P7 and EDGE-AL-01 for that rule only, and needs an owner decision.

| Item | Design (**PROPOSED**) |
|------|------------------------|
| Option | Rule common fields `alarm_after_verification` (default `false`) and `verification_timeout_ms` (default 10000, range 2000 to 30000). Allowed only with `verification_list` true, a code an active verifier handles (section 6.7), and software that handles `verification_result` (section 6.6). |
| On the unit | When the event opens and the policy selects an action other than `none`, the alert controller does not actuate yet; it publishes the event `pending` and starts the timeout. It sets `alert.held_for_verification` true in that revision (section 5.2). |
| Result path | The verification service posts the result to the event service (as today); for an event whose `alert.held_for_verification` is true, the event service then sends `Command` `cmd` = `verification_result`, `event_id`, `verification` = `confirmed` or `rejected` on the unit's commands topic, the same path as `alert_ack`. On the unit, edge-agent passes it to the alert controller in edge-guard as `FromAgent.verification_result` (section 5.6). |
| Confirmed | The unit actuates; `alert.raised` true, `alert.released_by` = `verification`. |
| Rejected | The unit does not actuate; `alert.raised` false, `alert.suppressed_by` = `verification_rejected`. The event stays, with its evidence. |
| Timeout, uplink down, GPU server down, unknown result | The unit actuates at the timeout; `alert.released_by` = `verification_timeout`. The alarm is delayed, never lost: only an explicit `rejected` suppresses it. A result that arrives after the timeout does not stop the alarm (an operator can acknowledge it). |
| Added delay | Time from event open to alarm grows by the round trip unit, broker, event service, verification queue, model worker, event service, broker, unit: at least the verification item time of doc 05 section 8 plus two broker hops, bounded by `verification_timeout_ms`. It is measured in the pilot before any rule uses the option. |
| Safety trade-off | Every true violation of such a rule alarms late, by up to the timeout; a verifier that wrongly rejects (a false negative) silences a true violation on site. Recommended only for rules whose hazard is not immediate (for example PPE), never for danger zone, machine proximity, fire or smoke. Turning the option on is highlighted as `verification_gate_added`. |
| Contract | `Alert.released_by` (9) and `Alert.held_for_verification` (10), `Command.verification` (6), `suppressed_by` value `verification_rejected` (section 5.2); IPC `FromAgent.verification_result` and `AlertRecord` fields 9 and 10 (section 5.6). |

### 11.5 False-alarm feedback

- **Marking.** In event detail and the event list, a supervisor or HSE user marks an event `false_alarm` or `true_alarm`, with an optional reason from the catalogue (`review_reasons`). The event service stores the mark with user and time, audits it, and publishes a new event revision with `review` (field 20), so the SDK and external consumers see it. A later mark replaces the earlier one; all marks stay in the audit log.
- **Rates.** The false-alarm statistics route gains operator marks as a second source next to verification results, per rule kind, camera, zone, subject label, attribute, rule module and model, over a rolling window; the two sources are reported separately and combined, since verification covers verified rules only (doc 05 section 8).
- **Proposals, never automatic.** A tuning job computes, per rule and camera, a proposed threshold or persistence change when the false-alarm rate is above a target (**PROPOSED**, to be set) and enough marked events exist (**PROPOSED** minimum 30). It writes a **proposal** with its evidence (rates, sample events), shown in the thresholds screen; an operator may turn it into a draft site configuration (author = that operator), which then needs approval by a second person with the usual highlights. The platform never changes a threshold itself (N7).

### 11.6 Web screen for the alert policy and thresholds

A web screen for operators and approvers:

- Shows the site's alert policy (actions per rule kind and severity with catalogue names, device mapping, schedules, cooldowns, automatic stop) and every rule's thresholds, persistence and verification options, side by side.
- Edits create drafts through the existing policy route and the site configuration routes (section 10.2); approval happens on the same screen for the approver role.
- **Preview before submission:** the difference with the highlights of sections 10.4 and 11.3; the cameras, zones and devices affected; for each changed rule, its event count and false-alarm rates over the last 30 days; and, for a threshold change, the number of past events whose subject confidence at event start was below the new threshold (computed from stored detections by `track_id` and `ts_start`; **PROPOSED**, bounded to the last 30 days and a maximum number of events).
- Shows open proposals from the tuning job (section 11.5) with their evidence.

## 12. Data and storage impacts

| Store | Change |
|-------|--------|
| Detections hypertable | Columns filled by the store writer from the payload: `model_ids text[]`, `labels text[]`, `attributes text[]` (`key=value`), each with a GIN index like `flags`. Payload bytes stay unchanged. Existing rows have empty arrays; no backfill. Retention and compression unchanged. |
| Stored-detection queries | Filters by `model_id`, `label` and `attribute` (fields 11 to 13); the old `cls` filter stays. Searches such as "all frames with a person near an excavator on camera X" become label filters plus flag filters. |
| Events | Columns `models jsonb` (model id and version pairs), `rule_module text`, `subject_attributes text[]`, review columns (`review_verdict`, `review_by`, `review_ts`, `review_reason`); event list filters by rule module, label of the subject and attribute (**PROPOSED**). False-alarm statistics per rule (doc 05 section 8) are split per source (verification, operator), module, label, attribute and model. |
| Device management | Tables of section 6.1, `model_packages`, `rule_set_versions`, site configuration parts and versions (section 10), verification registry mirror (section 6.7), tuning proposals (section 11.5), the assignment key change (section 9.2). |
| Edge | Disk for the extra engines (active and previous version per model); memory for each loaded engine. Both enter the benchmark and the resource budget of doc 11 section 11. |
| Size | S_det grows with `model_id`, `label`, attributes and (rarely) `merged_model_ids` per object, to be measured with the rest of S_det. |

## 13. Security

- **Signed packages only.** Models, the catalogue, configurations and rule sets are signed envelopes, verified on the unit with the trust store before use, with the sequence rule of doc 15 section 5.6. Engine files are checked against the SHA-256 and size in the signed `model` payload before loading. The capability manifest is covered by the signed software manifest.
- **No code from configuration.** A rule set is data: module ids from a list compiled into the software, parameters checked against a schema. There is no expression language, no script and no library path in any package. The TensorRT shim library is part of the software package, not of a model package; engine files must be built without custom TensorRT plugins, and the unit refuses to load an engine that needs a plugin not built into the shim (**PROPOSED**; checked at engine build and at load).
- **Engines from the company pipeline only.** Engines are built by the company's build job on the target hardware class and registered with their build record; the model team delivers the source model, not engines.
- **Validation fails closed.** Any failed check (signature, hash, schema, capability, label resolution, module unknown, engine load) keeps the previous active item and raises an alarm; it never runs a partly valid configuration, rule set or a model without its class map.
- **Bounded cost.** Schema bounds limit counts and times; the module state per camera is sized at compile time; a rule set above the size limits is refused.
- **Two-person rule.** Site configurations (zones, rules, thresholds), rule sets and the catalogue need an approver who is not the author, as alert policies do; weakening changes are highlighted. Model rollouts follow the staged rollout with observation periods.
- **Verification command.** `verification_result` reaches only the unit's own commands topic, is idempotent by `event_id`, is discarded past its expiry, and can only release or hold an alarm of a rule that has `alarm_after_verification`; a missing or forged-looking command never suppresses an alarm, because only a valid `rejected` does and the timeout always fires.
- **Personal data in attributes.** Attributes marked personal data are role-restricted (section 7.5).

## 14. Migration

**Phase 1 units keep working.** The new edge software accepts both forms:

- The legacy `model` object is read as a `models` list of one entry with `model_id` `default`, `primary` true, accelerator from the Orin `tensorrt.dla_core` (or `gpu`), `max_batch` and `batch_wait_ms` from the Orin `tensorrt` block, no `f_inf` (so every camera keeps its own `cameras[].f_inf`), no `f_inf_floor` (so `unit.f_inf_floor` applies), `sheddable` false, and the camera list of all cameras. `cameras[].f_inf`, `cameras[].shedding_priority` and `unit.f_inf_floor` keep their meaning and values, so a phase 1 configuration with different rates per camera runs as before (N3). A configuration with both `model` and `models` is refused. With one model there is nothing to merge; the merge stage passes objects through and the join waits for no other model.
- A legacy rule (no `module` field) is compiled as `equipment` v1 when `required_equipment` is non-empty, else as `zone_presence` v1 when `zone_id` is set, with `subject_label` `person` and labels equal to the class names of the default model (catalogue version 1 maps them one to one). Its behaviour is unchanged; today's tests prove it.
- Without a `label_catalogue` package, the unit uses the identity mapping of its default model and sends no `label` field.
- Device management writes the new forms only for units whose capability manifest declares them (section 6.6).
- **Site configuration.** Each unit's current configuration is imported into parts (section 10.1) once: zones get their `zone_id` as provisional name and type `other` until an operator names them; the imported version is recorded as approved by the import with an audit record, and every later change goes through drafts and approval. `POST /v1/admin/configs` stays for units on old software, with the two-person approval of section 10.2.
- **Verification.** The current `RULES` list of the verification service becomes the first registry entry of the verifier; rules whose `verification_list` is true but whose code is not in the list are reported to the operator before the registry is enforced.

## 15. Impact on the SDK

The SDK gains the changes below in its next minor release, all additive; applications built on the earlier release keep working without change (section 5.3).

| Area | Change |
|------|-----------------|
| Generated types | All fields and messages of section 5.2, in Go and TypeScript, from the updated `.proto` files. |
| Typed values | `modelId`, `label`, `attributes`, `mergedModelIds` on detected objects; `models`, `ruleModule`, `subjectAttributes`, `review` on events; `releasedBy` on alerts; per-model health. The overlay buffer passes them through with each object. |
| Catalogue reader | A pure reader over a catalogue document that the application fetched and passed in (the SDK still makes no HTTP request, [13](13-sdk-design.md) section 1.2): names (Vietnamese and English), colour and icon for a label, a `(modelId, cls)` pair, a rule kind code, an attribute key and value, and a review reason; with the raw-code fallback for anything not in the document. Same answers in TypeScript and Go, checked by the `label-catalogue-v1` vector. |
| Filters | Stored-detection requests accept `modelIds`, `labels` and `attributes` and filter again on the client when the server ignored them; event helpers filter by rule kind, label and attribute. |
| Conformance | The vectors of section 5.5, run by both SDKs. |
| Not in the SDK | Commands (`verification_result`, `alert_ack`) are between the platform and units; the SDK only decodes the generated type. Marking false alarms is a platform API, not an SDK call. |
| Release | Changelog, and the integration and testing guide (Vietnamese and English) updated with real commands and outputs and attached to the release, as for every SDK release. |

## Open points

- All values marked PROPOSED, above all `merge_wait_ms`, `merge.iou_min`, the rate rule, the limits on rules, labels and tracks, `min_box_height`, `classify_every_ms`, `verification_timeout_ms`, the highlight names, and the semantics of the new modules.
- C_edge per hardware class and model mix, which needs the Orin on-module benchmark.
- Whether a GPU arbiter between models is needed (section 4.2), from measurements.
- The end-to-end delay of verification (section 11.4), to be measured in the pilot before the option can be turned on.
- The target false-alarm rate and the minimum number of marked events for tuning proposals (section 11.5).
- The configuration version is still not in health (doc 15, section 8, item 4); this design adds the rule set and catalogue versions only. With configurations now approved, adding it is recommended.

## Related documents

- [00. Solution overview](00-solution-overview.md), principle P7
- [02. Edge AI unit](02-edge-ai-unit.md), sections 2.1, 5, 6.1, 10 and 11
- [04. Detection metadata and overlay](04-detection-metadata-and-overlay.md), sections 3, 4, 5, 6, 9 and 11
- [05. Burned-in streams and GPU server](05-burned-in-streams-and-gpu-server.md), section 8
- [06. Integration interfaces](06-integration-interfaces.md), section 5
- [11. Edge AI solution](11-edge-ai-solution.md), sections 10, 11 and 17; EDGE-AL-01 to EDGE-AL-11
- [12. Consumer interface specification](12-consumer-interface-specification.md), sections 7, 8 and 15
- [13. SDK design](13-sdk-design.md), sections 1.2, 3.5 and 7
- [15. Edge and platform contracts](15-edge-platform-contracts.md), sections 5 and 8
