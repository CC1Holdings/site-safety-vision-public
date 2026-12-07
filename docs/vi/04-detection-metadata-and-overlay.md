# 04. Metadata phát hiện và overlay

## Mục đích

Tài liệu này là định nghĩa chuẩn về các hợp đồng dữ liệu mang kết quả phát hiện và cảnh báo: cách tổ chức topic trên Metadata bus (kênh truyền metadata), bản tin phát hiện, sự kiện vi phạm (kèm bản ghi cảnh báo tại công trường) và bản tin health. Tài liệu cũng định nghĩa cách metadata đi từ Edge AI unit (thiết bị AI tại công trường) đến Metadata store (kho lưu metadata) và Viewer client (ứng dụng xem trên trình duyệt), cách Viewer client giữ bbox khớp với video bằng thời điểm ghi hình (capture timestamp) mà mỗi frame mang trong video dưới dạng SEI, cách vẽ bbox và cảnh báo khi xem live và playback, và cách các thành phần xử lý khi có sự cố. Các tài liệu khác tham chiếu các hợp đồng này và không định nghĩa lại.

## 1. Vì sao bbox được truyền dưới dạng dữ liệu

Bbox được gửi dưới dạng các bản tin dữ liệu nhỏ, không vẽ vào pixel của video (P3). Viewer client vẽ chúng lên canvas phủ trên video sạch (không vẽ bbox), khớp theo thời điểm ghi hình (capture timestamp) của frame tương ứng. Edge AI unit mang thời điểm ghi hình của mọi frame bên trong video dưới dạng SEI, nên client biết chính xác mình đang hiển thị thời điểm ghi hình nào (mục 8). Trong video đã ghi, SEI của frame đầu tiên trong mỗi file ghi bị mất, và client suy ra thời điểm ghi hình của frame đó từ frame kế tiếp (mục 8.2).

- **Chi phí.** Vẽ vào pixel nghĩa là decode, vẽ rồi encode; nếu làm theo từng người xem thì tải GPU tăng theo số người xem. Một bản tin dữ liệu chỉ tạo một lần cho mỗi camera và phục vụ mọi người xem (P1, P6).
- **Chất lượng và độ trễ.** Video sạch được chuyển tiếp mà không re-encode (P2), nên giữ nguyên chất lượng của camera và không thêm độ trễ encode.
- **Bằng chứng.** Recorder (hệ thống VMS ghi hình tại trung tâm) lưu video sạch (P5). Cùng metadata đó được lưu trong Metadata store và vẽ lại khi playback, nên có thể hiện hoặc ẩn overlay mà không đụng đến bằng chứng.
- **Tính linh hoạt.** Mỗi người xem có thể ẩn overlay, lọc hoặc hiện nhãn mà không cần đổi gì phía server. External consumer (hệ thống bên ngoài nhận video hoặc metadata) nhận cùng dữ liệu ở dạng máy đọc được ([06](06-integration-interfaces.md)).

Luồng burned-in (bbox vẽ sẵn vào hình) chỉ tồn tại cho các consumer không thể vẽ overlay (P4, [05](05-burned-in-streams-and-gpu-server.md)). Các luồng này dùng cùng các bản tin phát hiện.

## 2. Cấu trúc topic

| Topic | Bên publish | Bên subscribe | Nội dung và tần suất |
|-------|-------------|---------------|----------------------|
| `site/{site_id}/cam/{camera_id}/detections` | Edge AI unit, hoặc Central inference (dịch vụ suy luận tại trung tâm) cho các camera của nó | Viewer client, External consumer, Overlay renderer (dịch vụ vẽ bbox vào hình trên GPU server), Metadata store | Một bản tin phát hiện cho mỗi frame được suy luận, F_inf cho mỗi camera |
| `site/{site_id}/cam/{camera_id}/detections/backfill` | Edge AI unit | Chỉ Metadata store | Các bản tin phát hiện được đệm trong lúc mất kết nối uplink, publish sau khi khôi phục với tốc độ có giới hạn |
| `site/{site_id}/cam/{camera_id}/events` | Chỉ Event service (dịch vụ quản lý sự kiện vi phạm) | Viewer client, External consumer, Verification service (dịch vụ xác minh trên GPU server) | Sự kiện vi phạm đã hợp nhất, mang `rev` của Event service (mục 4), khi bắt đầu, cập nhật, kết thúc, đổi cảnh báo, có kết quả xác minh. Khi chính sách chọn `alert.action` là `none`, sự kiện không có đối tượng `alert`. |
| `site/{site_id}/cam/{camera_id}/events/edge` | Edge AI unit, hoặc Central inference cho các camera của nó | Chỉ Event service | Sự kiện vi phạm như được tạo tại edge, với bộ đếm `rev` riêng của edge, qua outbox. Viewer client và External consumer không bao giờ đọc topic này. |
| `site/{site_id}/edge/{edge_id}/health` | Edge AI unit | Hệ thống giám sát vận hành; Event service (chỉ để biết Edge AI unit có liên lạc được không, mục 4.2) | Bản tin health theo chu kỳ cố định (cần đặt) và khi trạng thái thay đổi |
| `site/{site_id}/edge/{edge_id}/log` | Edge AI unit | Chỉ Event service | Bản ghi log của edge (mục 5.1), ví dụ mỗi lần kiểm tra thiết bị cảnh báo; QoS 1 qua outbox |
| `site/{site_id}/edge/{edge_id}/commands` | Event service | Chỉ Edge AI unit đó | Báo nhận (acknowledge) cảnh báo thực hiện trong ứng dụng (mục 4.2) |

Quy tắc:

- `site_id`, `camera_id`, `edge_id`, id của thiết bị cảnh báo và id của nút bấm tại công trường là các định danh ổn định, được gán khi cấp phát, gồm chữ thường, chữ số, `-` và `_`. `camera_id` là duy nhất trên toàn hệ thống triển khai; `site_id` trong topic dùng cho định tuyến và phân quyền.
- Một Edge AI unit chỉ publish dưới `site_id` của mình và cho các camera của mình, chỉ publish sự kiện vi phạm lên `events/edge`, và chỉ subscribe topic `commands` của chính nó. Broker thực thi điều này bằng thông tin xác thực theo từng thiết bị và quy tắc truy cập topic.
- Client xem trực tiếp không bao giờ subscribe `detections/backfill`. Broker từ chối mọi định danh trừ bộ ghi của kho, để một công trường kết nối lại không làm ngập người xem live bằng bbox cũ.
- Chỉ Event service publish lên `events`: nó hợp nhất các lần publish của edge từ `events/edge` với các trường do nó sở hữu và publish kết quả với `rev` của chính nó (mục 4). Central inference publish giống một Edge AI unit, cho các camera được gán cho nó ([05](05-burned-in-streams-and-gpu-server.md), mục 1).
- Bên subscribe chọn camera theo topic: client đang xem hai camera chỉ nhận bản tin phát hiện của hai camera đó.

## 3. Bản tin phát hiện

Một bản tin cho mỗi frame được suy luận. Protocol Buffers (mục 6), schema phiên bản 1.

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
|--------|------|----------|---------|
| `v` | integer | có | Phiên bản schema, `1`. |
| `site_id` | string | có | Công trường của camera, giống trong topic. |
| `camera_id` | string | có | Camera tạo ra frame, giống trong topic. |
| `ts_capture` | integer | có | Thời điểm UTC epoch tính bằng mili giây khi frame được ghi hình. Khóa nối giữa metadata và video (mục 7.1). |
| `frame_seq` | integer | có | Bộ đếm frame được suy luận của camera này, tăng 1 cho mỗi bản tin, đặt lại khi pipeline tại edge khởi động lại. Dùng để phát hiện khoảng trống và sai thứ tự; consumer cần đủ mọi bản tin thì đọc khoảng còn thiếu từ Metadata store (mục 11). |
| `w` | integer | có | Chiều rộng tính bằng pixel của frame nguồn. |
| `h` | integer | có | Chiều cao tính bằng pixel của frame nguồn. |
| `objects` | array | có | Các đối tượng được phát hiện. Mảng rỗng nghĩa là "không phát hiện gì" và báo cho client xóa bbox. |
| `objects[].track_id` | integer | có | Định danh của tracker, ổn định giữa các frame khi còn được theo dõi, duy nhất theo camera cho đến khi pipeline tại edge khởi động lại. |
| `objects[].cls` | string | có | Lớp lấy từ danh sách lớp của model, ví dụ `person`. Danh sách được đánh phiên bản cùng model. |
| `objects[].conf` | number | có | Độ tin cậy, 0..1. |
| `objects[].bbox` | array of 4 numbers | có | `[x, y, w, h]` chuẩn hóa 0..1 theo toàn bộ frame nguồn, gốc ở góc trên bên trái; `x, y` là góc trên bên trái của bbox. Khi truyền, đề xuất dùng số nguyên 16 bit đã chuẩn hóa (mục 6). |
| `objects[].flags` | array of strings | có | Mã vi phạm của đối tượng này trong frame này, ví dụ `NO_HELMET`; rỗng khi tuân thủ. Cùng bộ từ vựng với `rule` trong sự kiện. |

Quy tắc: bản tin được gửi cho mọi frame được suy luận, kể cả frame rỗng, để client phân biệt được "không có gì" với "không có dữ liệu". Tọa độ quy chiếu theo toàn bộ frame của camera; nếu edge suy luận trên ảnh đã đổi kích thước hoặc đã cắt thì phải quy đổi ngược trước khi publish. Một lần publish MQTT mang một bản tin.

Ví dụ, trình bày dưới dạng JSON cho dễ đọc; định dạng truyền là Protocol Buffers (mục 6). Định danh, mã và giá trị trong mọi ví dụ chỉ để minh họa:

```json
{
  "v": 1,
  "site_id": "site-017", "camera_id": "site-017-cam-04",
  "ts_capture": 1767225600123, "frame_seq": 482910,
  "w": 1920, "h": 1080,
  "objects": [
    { "track_id": 311, "cls": "person", "conf": 0.91, "bbox": [0.412, 0.188, 0.071, 0.302], "flags": ["NO_HELMET"] },
    { "track_id": 312, "cls": "person", "conf": 0.86, "bbox": [0.655, 0.240, 0.064, 0.281], "flags": [] }
  ]
}
```

## 4. Sự kiện vi phạm

Một vi phạm do một hoặc nhiều đối tượng được theo dõi gây ra trong một khoảng thời gian. Edge AI unit tạo sự kiện khi một quy tắc được giữ đủ thời gian duy trì tối thiểu của quy tắc đó, đồng thời đánh giá và kích hoạt cảnh báo tại công trường theo chính sách cảnh báo (P7, [02](02-edge-ai-unit.md)), và cập nhật sự kiện khi vi phạm và cảnh báo thay đổi. Sau đó Event service lưu sự kiện, liên kết bằng chứng, thông báo cho giám sát công trường và ghi lại kết quả xác minh ([05](05-burned-in-streams-and-gpu-server.md), mục 8).

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
|--------|------|----------|---------|
| `v` | integer | có | Phiên bản schema, `1`. |
| `event_id` | string | có | Id duy nhất toàn cục được tạo tại edge (ví dụ UUID), để sự kiện có thể được tạo khi offline. |
| `rev` | integer | có | Số hiệu phiên bản, tăng lên mỗi lần publish cùng một `event_id`. Consumer giữ `rev` cao nhất. Trên `events/edge` đây là bộ đếm của edge; trên `events` đây là bộ đếm của Event service (mục 2). |
| `site_id` | string | có | Công trường của camera. |
| `camera_id` | string | có | Camera thấy vi phạm. |
| `rule` | string | có | Mã vi phạm, ví dụ `NO_HELMET`, `NO_HARNESS`, `RESTRICTED_ZONE`. Cùng bộ từ vựng với `flags`. |
| `severity` | string | có | Các giá trị đề xuất `low`, `medium`, `high`; bộ giá trị cuối cùng cần xác nhận với đội an toàn. |
| `ts_start` | integer | có | `ts_capture` của frame đầu tiên mà điều kiện của quy tắc đúng trên track (thời điểm bắt đầu đếm thời gian duy trì). |
| `ts_end` | integer or null | có | `ts_capture` của frame cuối cùng của vi phạm; `null` khi vi phạm còn đang diễn ra. |
| `track_ids` | array of integers | có | Các track liên quan, giống trong bản tin phát hiện của cùng camera. |
| `zone_id` | string | không | Vùng của quy tắc đã kích hoạt, theo cấu hình trên Edge AI unit; không có với quy tắc không gắn vùng. Do Edge AI unit đặt. |
| `model_version` | string | có | Phiên bản model phát hiện và danh sách lớp đã tạo ra sự kiện; cùng giá trị với `model_version` trong health. Do Edge AI unit đặt. |
| `snapshot_ref` | string or null | có | Tham chiếu đến snapshot do edge upload, được phân giải qua Event service. Do Event service đặt sau khi đã lưu bản upload; edge luôn gửi `null`. |
| `clip_ref` | string or null | có | Tham chiếu đến clip do edge upload (hoặc một khoảng ghi của Recorder làm phương án dự phòng). Do Event service đặt sau khi đã lưu bản upload; edge luôn gửi `null`. |
| `verification` | string | có | `pending`, `confirmed`, `rejected` hoặc `not_required`. Edge gửi `pending` cho các quy tắc nằm trong danh sách xác minh và `not_required` cho các quy tắc còn lại. Chỉ Verification service (dịch vụ xác minh trên GPU server), thông qua Event service, mới đặt `confirmed` hoặc `rejected`. |
| `alert` | object or absent | không | Bản ghi cảnh báo tại công trường. Không có khi chính sách cảnh báo chọn hành động `none` cho quy tắc và mức độ nghiêm trọng này. |
| `alert.raised` | boolean | có, trong `alert` | Cho biết Site alert device (thiết bị cảnh báo tại công trường: còi, đèn chớp, loa) có thật sự được kích hoạt hay không. `false` khi một hành động đã được chọn nhưng bị chặn (ví dụ do cooldown hoặc lịch). |
| `alert.ts_alert` | integer or null | có, trong `alert` | Thời điểm UTC epoch tính bằng mili giây khi Edge AI unit ra lệnh cho Site alert device; `null` khi `raised` là false. `ts_alert − ts_start` là phần tại edge của T_alert và vì vậy bao gồm cả thời gian duy trì tối thiểu. |
| `alert.action` | string | có, trong `alert` | Hành động từ chính sách cảnh báo: `light`, `siren`, `voice`, hoặc mã kết hợp được định nghĩa cùng lựa chọn thiết bị cảnh báo. |
| `alert.devices` | array of strings | có, trong `alert` | Id của các Site alert device đã được kích hoạt; rỗng khi `raised` là false. |
| `alert.ack` | object or null | có, trong `alert` | `null` cho đến khi được báo nhận; sau đó là `{ "ts": UTC epoch ms, "by": "site-button:{button_id}" or a user id }`, trong đó `button_id` là id ổn định của nút bấm, được gán khi cấp phát và được liệt kê trong ánh xạ thiết bị của chính sách cảnh báo. |
| `alert.ts_stop` | integer | không | Thời điểm UTC epoch tính bằng mili giây khi thiết bị cảnh báo được tắt; không có khi cảnh báo còn đang bật. |
| `alert.stop_reason` | string | không | Lý do thiết bị cảnh báo dừng: `ack`, `timeout` hoặc `restart`. Được đặt cùng với `alert.ts_stop`. |
| `alert.suppressed_by` | string | không | Lý do một hành động đã chọn không được thực hiện, khi `raised` là false: `cooldown`, `schedule`, `already_active` hoặc `no_device`. |

Quy tắc:

- Mỗi lần publish mang đầy đủ sự kiện, không phải phần chênh lệch. Việc publish diễn ra ít nhất khi tạo và khi kết thúc, và mỗi khi `alert`, các tham chiếu hoặc `verification` thay đổi.
- **Quyền sở hữu trường và `rev`.** Edge AI unit sở hữu mọi trường, trừ `snapshot_ref` và `clip_ref` (do Event service đặt sau khi đã lưu các bản upload; edge gửi `null`), kết quả `verification` và báo nhận thực hiện trong ứng dụng. Edge AI unit publish lên `events/edge` với bộ đếm `rev` riêng. Chỉ Event service publish lên `events`: nó gộp theo quyền sở hữu và publish sự kiện đã hợp nhất với `rev` của chính nó, tăng lên ở mỗi lần publish, để Viewer client và External consumer thấy một chuỗi chuẩn duy nhất. Một lần publish từ edge có `rev` không cao hơn `rev` cuối cùng mà Event service đã thấy từ edge là bản trùng và bị bỏ qua.
- Khi chính sách cảnh báo chọn `alert.action` là `none`, sự kiện không có đối tượng `alert`; ngược lại `alert` có mặt, với `raised` là false nếu hành động bị chặn.
- Sự kiện không được mất (mục 7.2).

### 4.1 Ví dụ

Như được Event service publish sau khi xác minh và sau khi báo nhận tại công trường:

```json
{
  "v": 1,
  "event_id": "0f6c2a7e-6a51-4d0b-9a4e-3c1d2b7f9e10",
  "rev": 5,
  "site_id": "site-017", "camera_id": "site-017-cam-04",
  "rule": "NO_HELMET", "severity": "high",
  "ts_start": 1767225598040, "ts_end": 1767225631870,
  "track_ids": [311], "model_version": "ppe-det-2026.11",
  "snapshot_ref": "evt/0f6c2a7e-6a51-4d0b-9a4e-3c1d2b7f9e10/snapshot.jpg",
  "clip_ref": "evt/0f6c2a7e-6a51-4d0b-9a4e-3c1d2b7f9e10/clip.mp4",
  "verification": "confirmed",
  "alert": { "raised": true, "ts_alert": 1767225598410, "action": "siren", "devices": ["site-017-siren-02"],
             "ack": { "ts": 1767225612200, "by": "site-button:site-017-btn-01" }, "ts_stop": 1767225612200, "stop_reason": "ack" }
}
```

### 4.2 Báo nhận từ ứng dụng

Báo nhận thực hiện tại công trường (một nút bấm nối với Edge AI unit) được xử lý cục bộ: edge dừng thiết bị cảnh báo và publish sự kiện với `alert.ack` đã được đặt. Báo nhận do giám sát công trường thực hiện trong ứng dụng phải đi ngược về công trường. Đã xem xét hai đường đi:

| Đường đi | Cách làm | Đánh giá |
|----------|----------|----------|
| Lệnh qua Metadata bus (được chọn) | Event service kiểm tra quyền của người dùng, ghi log hành động và publish bản tin lệnh (các trường `v`, `cmd` = `alert_ack`, `event_id`, `by`, `ts`; Protocol Buffers, mục 6) với QoS 1 lên topic `commands` của edge. Edge AI unit vốn đã kết nối và đã subscribe, nên dừng thiết bị cảnh báo và publish lại sự kiện với `alert.ack`. | Độ trễ thấp trên kết nối đi ra sẵn có; không cần thêm gì tại công trường. |
| Device management service (dịch vụ quản lý thiết bị biên) | Báo nhận được đưa vào hàng đợi như một hành động quản lý và được chuyển cùng cấu hình. | Được xây dựng cho cấu hình với rollout theo từng đợt, không dành cho hành động lúc chạy; độ trễ phụ thuộc vào chu kỳ chuyển giao của nó. |

Quyết định: lệnh qua Metadata bus. Device management service tiếp tục giữ chính sách cảnh báo, quy tắc và model. Lệnh có tính idempotent theo `event_id` và mang thời hạn: message expiry interval của MQTT, và Edge AI unit bỏ lệnh có `ts` cũ hơn một tuổi tối đa (cần đặt). Edge AI unit bỏ qua `alert_ack` của một cảnh báo không còn hoạt động và khi đó không đặt `alert.ack`. Event service chỉ báo việc báo nhận là thành công khi sự kiện được publish lại với `alert.ack` về đến trong một thời gian chờ (cần đặt), nếu không thì báo "không chuyển được" ("not delivered"); Event service coi Edge AI unit là không liên lạc được khi có last-will hoặc health đã cũ (các dịch vụ trung tâm, Event service và hệ thống giám sát vận hành, được đọc health và last-will của edge; Viewer client thì không bao giờ) và khi đó báo ngay "không chuyển được". Nếu uplink đang ngắt, lệnh không được chuyển đến và cảnh báo tại công trường dừng theo timeout tự động hoặc theo nút bấm tại công trường. External consumer không thể publish lệnh trong phiên bản đầu.

## 5. Bản tin health

Do mỗi Edge AI unit publish theo chu kỳ cố định và khi trạng thái thay đổi, phục vụ giám sát vận hành. Viewer client không đọc health; nó lấy trạng thái camera (live, offline, live nhưng không có bản tin phát hiện) từ "List cameras" ([06](06-integration-interfaces.md), mục 5).

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
|--------|------|----------|---------|
| `v` | integer | có | Phiên bản schema, `1`. |
| `edge_id` | string | có | Edge AI unit. |
| `site_id` | string | có | Công trường của Edge AI unit. |
| `ts` | integer | có | Thời điểm UTC epoch tính bằng mili giây khi bản tin được tạo. |
| `cameras` | array | có | Một phần tử cho mỗi camera được gán cho Edge AI unit này. |
| `cameras[].camera_id` | string | có | Camera. |
| `cameras[].stream_state` | string | có | `ok` (frame đang đến và được chuyển tiếp), `degraded` (có lỗi hoặc mất frame), `down` (không có frame). |
| `cameras[].inference_fps` | number | có | Tốc độ suy luận đo được trong chu kỳ vừa qua; so sánh với F_inf. |
| `cameras[].last_frame_ts` | integer or null | có | `ts_capture` của frame cuối cùng nhận từ camera; `null` trước frame đầu tiên. |
| `cameras[].dropped_frames` | integer | không | Số frame của camera này bị bỏ trong chu kỳ vừa qua. |
| `alert_devices` | array | có | Một phần tử cho mỗi Site alert device do Edge AI unit này điều khiển; rỗng nếu không có. |
| `alert_devices[].id` | string | có | Id của thiết bị cảnh báo. |
| `alert_devices[].state` | string | có | `ok`, `unreachable` hoặc `fault`. |
| `alert_devices[].last_test_ts` | integer or null | có | Thời điểm UTC epoch tính bằng mili giây của lần kiểm tra cảnh báo định kỳ thành công gần nhất; `null` nếu chưa từng kiểm tra. |
| `temperature_c` | number | có | Nhiệt độ module, độ Celsius, theo báo cáo của thiết bị. |
| `cpu_pct` | number | không | Mức sử dụng CPU trong chu kỳ vừa qua, phần trăm. |
| `gpu_pct` | number | không | Mức sử dụng GPU trong chu kỳ vừa qua, phần trăm. |
| `mem_pct` | number | không | Mức sử dụng bộ nhớ (dùng chung cho CPU và GPU), phần trăm. |
| `disk_free_bytes` | integer | không | Dung lượng trống trên ổ đĩa buffer, byte. |
| `throttled` | boolean | không | Cho biết module có đang tự giảm hiệu năng (throttling) vì nhiệt độ hoặc nguồn điện hay không. |
| `buffer_backlog_s` | number | có | Số giây video và metadata đã được đệm nhưng chưa chuyển đi; bằng 0 khi uplink theo kịp. |
| `buffer_backlog_bytes` | integer | không | Số byte trong buffer cục bộ chưa được chuyển đi. |
| `buffer_oldest_age_s` | number | không | Tuổi tính bằng giây của mục cũ nhất chưa được chuyển đi trong buffer cục bộ. |
| `uplink_state` | string | có | Trạng thái Site uplink của Edge AI unit: `connected`; `degraded` (thiếu băng thông, hoặc một kênh, MQTT hoặc đẩy video, mất trong khi kênh kia vẫn hoạt động, và dữ liệu của kênh bị mất đang được đệm); `down` (cả hai kênh đều mất, store-and-forward); hoặc `recovering` (backlog đã đệm của một kênh đang được gửi). |
| `last_outage` | object or null | có | Tóm tắt lần mất uplink gần nhất; `null` nếu chưa có lần nào kể từ khi Edge AI unit khởi động. |
| `last_outage.ts_start` | integer | có, trong `last_outage` | Thời điểm bắt đầu mất uplink, UTC epoch mili giây. |
| `last_outage.ts_end` | integer | có, trong `last_outage` | Thời điểm uplink được khôi phục, UTC epoch mili giây. |
| `last_outage.bytes_buffered` | integer | có, trong `last_outage` | Số byte đã ghi vào buffer cục bộ trong thời gian mất uplink. |
| `last_outage.bytes_dropped` | integer | có, trong `last_outage` | Số byte bị bỏ khỏi buffer cục bộ khi buffer đầy (thứ tự bỏ ở tài liệu 02, mục 8). |
| `clock_synced` | boolean | có | Cho biết NTP client có báo đồng hồ đã được đồng bộ hay không. |
| `clock_offset_ms` | number | không | Độ lệch ước tính của đồng hồ edge so với nguồn NTP, mili giây. |
| `sw_version` | string | có | Bản phát hành phần mềm tại edge. |
| `model_version` | string | có | Phiên bản model phát hiện và danh sách lớp. |
| `alert_policy_version` | string | có | Phiên bản chính sách cảnh báo đang có hiệu lực trên Edge AI unit, theo phân phối của Device management service. |
| `alarms` | array of strings | không | Các mã báo động đang hoạt động, từ vựng mở (mục 6); không có hoặc rỗng khi không có báo động nào. Các mã tối thiểu: `NO_VALID_ALERT_POLICY`, `ALERT_DEVICE_UNEXPECTED_ACTIVATION`, `ANCHOR_RESET`, `DISK_FULL_CLASS_A`, `DISK_NEAR_FULL`, `SEI_INSERTION_FAILED`, `LOAD_SHEDDING_ACTIVE`, `ROLLBACK_DONE`. |

Ví dụ:

```json
{
  "v": 1,
  "edge_id": "site-017-edge-02", "site_id": "site-017", "ts": 1767225600000,
  "cameras": [
    { "camera_id": "site-017-cam-03", "stream_state": "ok", "inference_fps": 4.9, "last_frame_ts": 1767225599960 },
    { "camera_id": "site-017-cam-04", "stream_state": "degraded", "inference_fps": 3.1, "last_frame_ts": 1767225599870 }
  ],
  "alert_devices": [
    { "id": "site-017-siren-02", "state": "ok", "last_test_ts": 1767139200000 },
    { "id": "site-017-speaker-01", "state": "unreachable", "last_test_ts": 1767139200000 }
  ],
  "temperature_c": 61.5, "buffer_backlog_s": 0, "clock_synced": true, "uplink_state": "connected",
  "last_outage": { "ts_start": 1767171600000, "ts_end": 1767173400000, "bytes_buffered": 2150000000, "bytes_dropped": 0 },
  "sw_version": "1.4.2", "model_version": "ppe-det-2026.11", "alert_policy_version": "site-017-ap-12"
}
```

Giá trị `alert_devices[].state` khác `ok` sẽ phát báo động bảo trì tại trung tâm.

### 5.1 Bản ghi log của edge

Do Edge AI unit publish trên `site/{site_id}/edge/{edge_id}/log` cho các bản ghi mà trung tâm lưu trong audit log. QoS 1 qua cùng outbox bền vững với sự kiện (buffer lớp A, [02](02-edge-ai-unit.md), mục 8). Event service lưu từng bản ghi và khử trùng lặp theo `edge_id`, `kind`, `device_id` và `ts`. Phiên bản 1 định nghĩa một loại, `alert_test`.

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
|--------|------|----------|---------|
| `v` | integer | có | Phiên bản schema, `1`. |
| `edge_id` | string | có | Edge AI unit. |
| `ts` | integer | có | Thời điểm UTC epoch tính bằng mili giây của hành động được ghi; với `alert_test` là thời điểm kiểm tra. |
| `kind` | string | có | Loại bản ghi, từ vựng mở; `alert_test` ở phiên bản 1. |
| `device_id` | string | có, với `alert_test` | Thiết bị cảnh báo được kiểm tra. |
| `result` | string | có, với `alert_test` | `pass` hoặc `fail`. |
| `trigger` | string | có, với `alert_test` | `schedule` hoặc `on_site`. |

## 6. Mã hóa và đánh phiên bản schema

**Quyết định.** Mọi bản tin trên Metadata bus (bản tin phát hiện, sự kiện, health, lệnh, bản ghi log của edge, cùng request và response đọc bản tin phát hiện đã lưu ở mục 11) được mã hóa bằng Protocol Buffers; không bản tin nào trên đường metadata dùng JSON. Giao thức truyền là MQTT 5 qua TCP với TLS, và MQTT 5 qua WebSocket với TLS cho trình duyệt; HTTP chỉ xuất hiện trong bước bắt tay WebSocket. Các bảng trường trong tài liệu này là hợp đồng logic: tên trường, tính bắt buộc hay tùy chọn và ý nghĩa không đổi theo cách mã hóa, và các ví dụ JSON là cách trình bày dễ đọc của cùng các bản tin, không phải định dạng truyền. Bbox được đề xuất truyền dưới dạng số nguyên 16 bit đã chuẩn hóa (0 đến 65535 ứng với 0..1); cách mã hóa cuối cùng được chốt trong đặc tả giao diện. Bản tin phát hiện giữ QoS 0 cho mọi consumer, kể cả consumer phía backend, và sự kiện vi phạm giữ QoS 1 (mục 7.2). Mức giảm kích thước so với JSON là ước tính, sẽ đo trong prototype; S_det giữ định nghĩa là kích thước lưu trữ đo được.

Quy tắc cho mọi loại bản tin (phát hiện, sự kiện, health, lệnh, bản ghi log của edge):

1. Mọi bản tin đều mang `v`; consumer đọc trường này trước.
2. **Thay đổi mang tính bổ sung giữ nguyên phiên bản:** một trường tùy chọn mới, hoặc một giá trị mới trong bộ từ vựng mở (`cls`, `flags`, `rule`, `alert.action`, `alarms`, `kind`). Schema phiên bản 1 chưa được phát hành; tập trường của nó, gồm các trường bắt buộc `rev`, `alert_devices`, `model_version`, `uplink_state` và `last_outage`, được chốt ở lần phát hành đầu tiên. Sau lần phát hành đầu tiên, trường mới chỉ được là tùy chọn và nhận một số hiệu trường (field number) mới; số hiệu trường không bao giờ được dùng lại.
3. **Thay đổi phá vỡ tương thích thì tăng phiên bản:** xóa hoặc đổi tên một trường, đổi kiểu, đơn vị, ý nghĩa hoặc số hiệu trường, hoặc biến một trường tùy chọn thành bắt buộc.
4. **Consumer bỏ qua các trường không biết** và không bao giờ từ chối một bản tin vì có trường như vậy.
5. **Mã không biết được xử lý như mã chung:** một `flags` hoặc `rule` không biết được vẽ như một vi phạm có nhãn là mã gốc; một `cls` không biết được vẽ như một bbox trung tính.
6. **Phiên bản chính không biết thì bỏ qua** và đếm trong một metric, không đoán.
7. **Thay đổi phá vỡ tương thích được publish song song hai phiên bản** (bởi edge hoặc một bộ chuyển đổi trung tâm) cho đến khi mọi consumer đã chuyển sang.
8. Schema nằm dưới dạng các tệp `.proto` của Protocol Buffers trong repository phần mềm edge, với một số hiệu trường cho mọi trường trong các bảng của tài liệu này; bộ test của edge kiểm tra các bản tin mẫu theo các schema này.

## 7. Đường đi của metadata

```mermaid
flowchart LR
    CAM["Camera"] -->|"RTSP, LAN công trường"| EDGE["Edge AI unit"]
    EDGE -->|"ngõ ra rơ-le hoặc LAN công trường"| SAD["Site alert device"]
    EDGE -->|"MQTT 5 qua Site uplink, chiều đi ra"| BUS["Metadata bus"]
    EDGE -.->|"khi mất kết nối"| BUF["Buffer cục bộ trên Edge AI unit"]
    BUF -.->|"detections/backfill sau khi khôi phục"| BUS
    BUS -->|"detections, backfill"| STORE["Metadata store"]
    BUS -->|"events"| EVT["Event service"]
    EVT -->|"commands"| BUS
    BUS -->|"health"| OPS["Giám sát vận hành"]
    BUS -->|"WebSocket, subscribe theo từng camera"| VC["Viewer client"]
    BUS -->|"subscribe theo từng camera"| EXT["External consumer"]
    BUS -->|"bản tin phát hiện của các camera được render"| OVR["Overlay renderer"]
    SAS["Stream access service"] -.->|"token có phạm vi camera"| VC
    STORE -->|"request và response của MQTT 5 theo camera và khoảng, qua bus"| VC
```

Cảnh báo tại công trường được quyết định và kích hoạt ngay trên edge trước khi bất cứ dữ liệu nào rời công trường (P7); phần còn lại của đường đi này chỉ ghi nhận và hiển thị cảnh báo.

### 7.1 Time base (các phụ thuộc đã thống nhất)

Việc đồng bộ và playback dựa trên các yêu cầu sau, do các tài liệu khác chịu trách nhiệm:

- Edge AI unit đóng dấu thời gian cho `ts_capture` và cho video chuyển tiếp từ cùng một đồng hồ và một điểm neo theo từng luồng, đồng bộ bằng NTP ([02](02-edge-ai-unit.md), mục 4).
- Stream relay (tầng phân phối luồng video) và phần đóng gói HLS của nó giữ nguyên timing theo thời điểm ghi hình và không thay bằng đồng hồ riêng.
- Mọi chặng từ edge đến player chuyển nguyên vẹn SEI mang thời điểm ghi hình, trừ việc Recorder làm mất SEI của frame đầu tiên trong mỗi file ghi; quy tắc của trình đọc ở mục 8.2 xử lý trường hợp này (mục 8.2; đã đo trong một lần kiểm thử SEI đi xuyên qua).
- Recorder cung cấp timeline của mình theo giờ thực (wall-clock) cho playback.
- Stream relay báo cho Stream access service (dịch vụ cấp quyền truy cập luồng) thời điểm bắt đầu và kết thúc session của người xem ([05](05-burned-in-streams-and-gpu-server.md)).
- Edge AI unit kết nối đi ra đến Metadata bus qua MQTT 5 với TLS, với payload Protocol Buffers (mục 6); không cần kết nối đi vào công trường.

### 7.2 Bảo đảm chuyển giao

| Bản tin | Bảo đảm | Cơ chế |
|---------|---------|--------|
| Phát hiện, live | Best effort cho mọi consumer, kể cả consumer phía backend; có thể bị bỏ khi quá tải. | MQTT QoS 0. Hàng đợi gửi nhỏ, có giới hạn tại edge, bỏ bản tin cũ nhất khi đầy. Bbox live cũ hơn vài giây là vô dụng. Consumer cần đủ mọi bản tin thì phát hiện khoảng trống trong `frame_seq` theo từng camera và đọc khoảng còn thiếu từ Metadata store (mục 11); nó không dựa vào việc MQTT gửi lại. |
| Phát hiện, backfill | Được giữ trong lúc mất kết nối uplink trong phạm vi dung lượng buffer cục bộ. | Được đệm cục bộ, publish theo thứ tự trên `detections/backfill` sau khi khôi phục, giới hạn tốc độ và đứng sau video live và sự kiện ([02](02-edge-ai-unit.md), mục 8). |
| Sự kiện vi phạm | Không được mất. Ít nhất một lần, loại trùng theo `event_id` và `rev`. | Ghi vào outbox bền vững tại edge trước khi publish, QoS 1, chỉ xóa sau khi broker báo nhận. Consumer upsert theo `event_id`, giữ `rev` cao nhất. |
| Lệnh | Ít nhất một lần khi uplink còn hoạt động và trước khi lệnh hết hạn; idempotent. | QoS 1 đến session bền vững của Edge AI unit, với message expiry interval của MQTT (cần đặt); Edge AI unit cũng bỏ lệnh cũ hơn tuổi tối đa tính theo `ts` (mục 4.2). |
| Bản ghi log của edge | Không được mất. Ít nhất một lần, khử trùng lặp theo `edge_id`, `kind`, `device_id` và `ts`. | Ghi vào cùng outbox bền vững với sự kiện, QoS 1 (mục 5.1). |
| Health | Best effort; giá trị mới nhất mới quan trọng. | QoS 0 với cờ retained, để bên subscribe mới nhận ngay giá trị cuối cùng. |
| Time mapping | Best effort; giá trị mới nhất mới quan trọng. Một bản tin bị mất được bản tin kế tiếp bù lại. | QoS 1 với cờ retained trên `site/{site_id}/cam/{camera_id}/timemap`, gửi từ bộ nhớ, không qua outbox: bản tin mới nhất thắng, và mỗi bản tin gửi lại các anchor còn trong anchor ring của edge. Bên đọc subscribe với Retain Handling 0, nên subscriber mới nhận ngay ánh xạ mới nhất ([19](19-nvr-ingest-and-time-sync.md), mục 4.4). |

Hai topic mang cờ retained: health và topic `timemap` của camera. Mọi bản tin khác được publish không có cờ này.

Thứ tự hy sinh khi quá tải: trên uplink, Edge AI unit giảm tải trước tiên là backfill, rồi sub-stream, rồi giảm F_inf xuống mức sàn đã cấu hình, rồi đến các camera ưu tiên thấp nhất (thứ tự giảm tải duy nhất ở [02](02-edge-ai-unit.md), mục 5.1); sự kiện và bản tin phát hiện được ưu tiên hơn video live. Bản tin phát hiện live chỉ mất các bản tin cũ nhất trong hàng đợi khi hàng đợi gửi có giới hạn bị tràn; sự kiện không bao giờ bị bỏ. Trên edge, đường cảnh báo tại công trường được ưu tiên hơn mọi việc publish và upload.

### 7.3 Subscribe theo từng camera cho Viewer client

- Viewer client nhận từ Stream access service một metadata token có thời hạn ngắn. Một token liệt kê các camera mà người dùng được đọc và chỉ được trình một lần, khi mở kết nối ([12](12-consumer-interface-specification.md), mục 5).
- Client mở một WebSocket đến endpoint hướng trình duyệt của Metadata bus và subscribe theo từng camera khi một ô hiển thị trở nên nhìn thấy được, hủy subscribe khi ô đóng hoặc bị ẩn. Một grid 16 ô nhận bản tin phát hiện của 16 camera, không phải của cả công trường.
- Endpoint kiểm tra mọi subscription theo token của kết nối, từ chối các camera không có trong token, và không bao giờ cấp topic backfill. Endpoint kết thúc kết nối khi token hết hạn; client lấy token mới và kết nối lại.
- Endpoint là MQTT 5 qua WebSocket với TLS, trên broker hoặc trên một dịch vụ fan-out mỏng đặt phía trước (còn mở). Nội dung và cách mã hóa bản tin giống như trên bus.
- Hàng đợi theo từng client có giới hạn: client chậm sẽ mất các bản tin phát hiện cũ của chính nó, không ảnh hưởng ai khác.

## 8. Đồng bộ overlay

### 8.1 Phương pháp: thời điểm ghi hình nằm trong video, bản tin phát hiện đi theo kênh phụ

Video (WebRTC hoặc HLS, qua Stream relay) và bản tin phát hiện (WebSocket, qua Metadata bus) đi theo các đường khác nhau với độ trễ khác nhau. Nếu vẽ mỗi bản tin phát hiện ngay khi nó đến, bbox sẽ nằm ở chỗ đối tượng đã ở tại một thời điểm khác. Vì vậy Edge AI unit đặt thời điểm ghi hình của mọi frame vào bên trong video dưới dạng SEI (8.2), và các bản tin phát hiện đi trên Metadata bus, khóa theo cùng `ts_capture` đó. Với mỗi ô camera, client:

1. **Đệm metadata** theo `ts_capture` trong một cửa sổ có giới hạn (cần đặt; dài hơn độ trễ video lớn nhất dự kiến).
2. **Tìm `t_frame`**, là thời điểm ghi hình tính bằng mili giây UTC của mỗi frame vừa được hiển thị, đọc từ SEI của frame đó (8.2).
3. **Chọn** bản tin có `ts_capture` lớn nhất mà không muộn hơn `t_frame`. Bản tin muộn hơn không bao giờ được vẽ tại vị trí của chính nó, nhưng có thể là điểm cuối của một phép nội suy (bước 5).
4. **Vẽ** các đối tượng của nó (mục 9).
5. **Nội suy.** Nếu một bản tin có `ts_capture` muộn hơn `t_frame` đã đến cho cùng `track_id`, client nội suy bbox giữa hai bản tin, vì F_inf có thể thấp hơn tốc độ frame của video.
6. **Ngoại suy, rồi ẩn.** Nếu chưa có bản tin muộn hơn nào đến, client ngoại suy bbox theo chuyển động gần đây của track, giới hạn bởi thời gian hết hạn dữ liệu (staleness timeout); client chỉ giữ nguyên bbox với track quá mới chưa có ước lượng chuyển động. Client ẩn bbox khi `t_frame − ts_capture` vượt quá staleness timeout (cần đặt; lớn hơn 1 / F_inf, và đủ ngắn để bbox không bao giờ bám theo một người đã rời đi).

**Bbox khớp với frame.** Bản tin nhỏ và chỉ đi một chặng, trong khi video đi qua buffer truyền tải trên uplink, Ingest gateway (cổng tiếp nhận video tại trung tâm), Stream relay và một jitter buffer, nên trong điều kiện bình thường bản tin đã nằm sẵn trong buffer của client khi frame được hiển thị, và edge không giữ video. Nếu prototype cho thấy độ trễ từ ghi hình đến bản tin lớn hơn độ trễ của đường video, Edge AI unit giữ video chuyển tiếp đúng phần thiếu ([02](02-edge-ai-unit.md), mục 3), vì ngoại suy không vẽ được bbox cho một đối tượng chưa có track. Khi mạng làm metadata trễ, việc ngoại suy (bước 6) bù cho khoảng trống. Sai số còn lại cần đo ở prototype. SEI mang thời điểm ghi hình (8.2) cho client biết chính xác frame đang hiển thị được ghi hình lúc nào; cơ chế này xử lý các bản tin phát hiện đến muộn và các frame không được suy luận.

### 8.2 Thời điểm ghi hình trong SEI và cách client đọc

**Nội dung SEI.** Edge AI unit chèn vào mỗi access unit của luồng H.264 được chuyển tiếp một bản tin SEI loại "user data unregistered" (payload type 5). Bố cục payload đề xuất, bản cuối nằm trong đặc tả giao diện:

| Trường | Kích thước | Ý nghĩa |
|--------|------------|---------|
| UUID | 16 byte | Định danh SEI của dự án này; giá trị cần gán. Bên đọc bỏ qua user-data SEI có UUID khác. |
| Phiên bản | 1 byte | Phiên bản bố cục payload, `1`. |
| `ts_capture` | 8 byte | Thời điểm ghi hình của frame này, UTC epoch tính bằng mili giây, số nguyên 64 bit không dấu, big-endian. Cùng giá trị với trong bản tin phát hiện của frame này. |

**Quy tắc chèn.**

- Một SEI trên mọi frame, dù có được suy luận hay không, để mọi frame được hiển thị đều có thời điểm ghi hình.
- Không decode hay re-encode. Edge phân tích luồng đến ranh giới access unit và thêm đơn vị SEI; dữ liệu hình ảnh không bị đụng đến ([02](02-edge-ai-unit.md), mục 3).
- Edge đóng dấu thời gian cho SEI và các bản tin phát hiện từ cùng một đồng hồ edge và cùng một điểm neo theo từng luồng ([02](02-edge-ai-unit.md), mục 4), nên cả hai mang cùng `ts_capture` cho cùng một frame.
- Bbox không được mang trong SEI (8.3).

**Chuyển nguyên vẹn.** Mọi chặng phải chuyển SEI nguyên vẹn: truyền tải trên uplink, Ingest gateway, Recorder, Stream relay (kể cả phần đóng gói WebRTC) và đóng gói HLS. Điều này đã đo với ZLMediaKit và SRS theo cấu hình của VMS hiện có: fMP4 live giữ SEI trên mọi frame; bản ghi MP4 mất SEI của frame đầu tiên trong mỗi file ghi, và không có tùy chọn cấu hình nào khắc phục được; với ingest RTMP, hai frame đầu của một session bị lệch trừ khi đặt ZLMediaKit `modify_stamp=0`; WebRTC qua SRS đúng khi không có B-frame và cần SRS `keep_bframe on` (PROPOSED) khi camera gửi B-frame. Các file ghi bắt đầu lại từ thời điểm 0 với thời điểm bắt đầu tính bằng số giây nguyên của server, nên trong bản ghi thời điểm ghi hình chỉ lấy được từ SEI. Chưa đo: chặng WebSocket uplink thực, ingest GB28181, đóng gói HLS, trình duyệt, publisher ngắt đột ngột và segment 300 s. Sản phẩm nào loại bỏ SEI ở một chặng không cấu hình được thì không đảm nhận được vai trò đó.

**Đọc `t_frame` trong Viewer client.** Phần tử video không cung cấp SEI cho script của trang, nên client đọc SEI từ luồng đã encode trước khi decode. Hỗ trợ của trình duyệt cho cả hai phương pháp cần kiểm chứng ở prototype trên các trình duyệt đích.

| Giao thức | Phương pháp |
|-----------|-------------|
| WebRTC | Một transform trên các frame đã encode phía nhận đọc SEI của từng frame đã encode cùng với timestamp RTP của nó trước khi decode, và giữ một bảng ánh xạ ngắn từ timestamp RTP sang `ts_capture`. Với mỗi frame được trình chiếu, `requestVideoFrameCallback` báo timestamp RTP; client tra trong bảng để có `t_frame`. Client khớp SEI với hình ảnh theo access unit và chấp nhận access unit không có SEI hoặc có nhiều SEI. |
| HLS / low-latency HLS | Một player xây trên Media Source Extensions phân tích SEI từ các segment trước khi append, và ánh xạ từng `ts_capture` theo presentation timestamp. Với mỗi frame được trình chiếu, client tra thời điểm trình chiếu của nó để có `t_frame`. |

**Phương án dự phòng.** Khi không đọc được SEI (ví dụ phát HLS native không có Media Source Extensions, hoặc trình duyệt không có transform cho frame đã encode), client dùng các phương pháp sau theo thứ tự. Cả hai là chế độ suy giảm, được hiển thị trong chẩn đoán của client.

| Thứ tự | Giao thức | Phương pháp | Điều kiện phải đúng từ đầu đến cuối |
|--------|-----------|-------------|--------------------------------------|
| 1 | WebRTC | `requestVideoFrameCallback` báo metadata theo từng frame cho các frame đã được trình chiếu; timestamp RTP được ánh xạ sang giờ thực của bên gửi bằng time base của RTCP sender report. Các trình duyệt đích điền những trường nào cần kiểm chứng ở prototype. | Stream relay giữ timing RTP gắn với time base ghi hình của edge (7.1). |
| 1 | HLS / low-latency HLS | Program date time trong playlist cho giờ thực của điểm bắt đầu mỗi segment; vị trí bên trong segment cho độ lệch. | Bước đóng gói ghi program date time từ time base ghi hình (7.1). |
| 2 | Cả hai | `t_frame` = thời gian của client trừ đi độ trễ theo từng luồng do client đo. Chỉ gần đúng. | Không cần gì ngoài đồng hồ của chính client. |

**Bên đọc khác.** Overlay renderer ([05](05-burned-in-streams-and-gpu-server.md)) và External consumer ([06](06-integration-interfaces.md)) đọc cùng SEI này để biết thời điểm ghi hình của một frame. Video đã ghi chứa SEI, trừ frame đầu tiên trong mỗi file ghi, frame này lấy thời điểm ghi hình của frame kế tiếp trừ khoảng cách giữa hai frame (quy tắc của trình đọc, PROPOSED), nên playback khớp bbox theo cùng cách (mục 10). Vì dữ liệu hình ảnh không bị đụng đến, video đã ghi vẫn là video sạch (P5).

**Chi phí.** Khoảng 30 byte mỗi frame, tức khoảng 6 kbit/s mỗi camera ở 25 frame mỗi giây; là ước tính cần xác nhận. Edge phải phân tích mỗi luồng đến ranh giới access unit; chi phí CPU cần đo trong benchmark của edge ([02](02-edge-ai-unit.md), mục 6.1).

### 8.3 Các phương án đã xem xét

Ba cách gắn bbox với frame đã được so sánh:

- **A. Timestamp trong SEI, bản tin phát hiện đi theo kênh phụ** (được chọn): mô tả ở 8.1 và 8.2.
- **B. Chỉ kênh phụ**, với `t_frame` ánh xạ từ RTCP sender report (WebRTC) hoặc program date time (HLS): trước đây là mặc định, nay là phương án dự phòng (8.2).
- **C. Chính các bản tin phát hiện nằm trong SEI**: edge sẽ chèn bbox của từng frame vào luồng H.264. Không được chọn: kết quả cho một frame chưa tồn tại vào lúc frame được chuyển tiếp, không phải frame nào cũng được suy luận, và nó sẽ thay đổi hợp đồng bản tin, Metadata store và khả năng hiện hoặc ẩn overlay.

| Khía cạnh | A. Timestamp trong SEI (được chọn) | B. Chỉ kênh phụ | C. Bản tin phát hiện trong SEI |
|-----------|------------------------------------|-----------------|-------------------------|
| Độ chính xác đồng bộ | Chính xác thời điểm ghi hình cho từng frame đang hiển thị khi client đọc được SEI. | Phụ thuộc vào ánh xạ thời gian frame, cần kiểm chứng theo từng trình duyệt. | Chính xác theo từng frame cho các frame được suy luận. |
| Hỗ trợ trình duyệt | Cần truy cập luồng đã encode (transform cho frame đã encode với WebRTC, player Media Source Extensions với HLS); cần kiểm chứng theo từng trình duyệt. B là phương án dự phòng khi thiếu. | Sự kiện player chuẩn; ánh xạ cần kiểm chứng. | Cùng cách truy cập như A, và không có bbox nào ở nơi không đọc được SEI. |
| Các chặng từ edge đến player | Mọi chặng phải chuyển SEI nguyên vẹn và giữ timing; cần kiểm chứng theo từng sản phẩm. | Chỉ cần giữ nguyên timing. | Như A, với payload SEI lớn hơn. |
| Tải của Edge AI unit | Phân tích mỗi luồng đến ranh giới access unit và thêm khoảng 30 byte mỗi frame, không re-encode; publish các bản tin nhỏ. | Publish các bản tin nhỏ. | Phải giữ mỗi frame cho đến khi có kết quả, hoặc gắn kết quả vào các frame sau; ghi lại bitstream theo từng frame. |
| Ghi hình | Bitstream mang thêm các đơn vị SEI, trừ frame đầu tiên trong mỗi file ghi; dữ liệu hình ảnh là của camera (P5). | Bitstream được ghi là bitstream gốc của camera. | Bản ghi mang bbox; dữ liệu hình ảnh không đổi, nhưng bản tin phát hiện bị cố định vào file bằng chứng. |
| Subscribe theo từng camera | Không đổi: bản tin phát hiện trên một topic cho mỗi camera. | Tự nhiên: một topic cho mỗi camera. | Metadata luôn đi cùng video; không có kiểm soát truy cập riêng. |
| Playback | Truy vấn Metadata store theo khoảng thời gian; `t_frame` lấy từ SEI trong bản ghi (frame đầu tiên của mỗi file lấy từ frame kế tiếp). | Truy vấn Metadata store theo khoảng thời gian; `t_frame` lấy từ timeline của Recorder. | Đi cùng bản ghi; áp lại các quy tắc đã đổi lên dữ liệu cũ nghĩa là phải ghi lại video. |
| External consumer | Video sạch kèm một feed riêng; SEI cho thời điểm chính xác của frame. | Video sạch kèm một feed riêng. | Phải phân tích SEI. |
| Suy luận chậm hơn video | Mỗi frame mang timestamp của nó; client nội suy, ngoại suy, rồi ẩn bbox do hết hạn; nếu độ thiếu đo được kéo dài thường xuyên, việc giữ chuyển tiếp tại edge sẽ bù cho nó. | Như A, với `t_frame` lấy từ ánh xạ. | Các frame nằm giữa các frame được suy luận không mang gì hoặc lặp lại. |
| Hiện hoặc ẩn overlay | Theo từng người xem, qua subscribe (mục 9). | Theo từng người xem, qua subscribe. | Client phải bỏ qua dữ liệu luôn đến. |

**Quyết định.** Phương án A. Thời điểm ghi hình của mọi frame đi bên trong video dưới dạng SEI; bản tin phát hiện vẫn ở kênh phụ, khóa theo `ts_capture`. Phương án B còn lại làm phương án dự phòng khi không đọc được SEI. Phương án C không được dùng.

### 8.4 Tiêu chí nghiệm thu cho đồng bộ

Một camera thử nghiệm quay một mục tiêu di chuyển mà model phát hiện được (ví dụ một người đi bộ đều trên một đường đã đánh dấu) với một đồng hồ độ phân giải cao trong khung hình. Với mỗi trình duyệt đích và mỗi giao thức live, Viewer client ghi log `t_frame` và `ts_capture` của bản tin được vẽ cho từng frame hiển thị, trong khi màn hình được quay lại.

- **Sai số timestamp:** `t_frame − ts_capture` của bản tin được vẽ; kỳ vọng nằm giữa 0 và 1 / F_inf khi ánh xạ hoạt động.
- **Sai số ánh xạ:** `t_frame` trừ đi đồng hồ nhìn thấy trong frame đang hiển thị, đọc từ bản quay màn hình.
- **Sai số không gian:** khoảng cách tính bằng pixel hiển thị giữa tâm bbox và tâm mục tiêu.

Đạt: phân vị 95 của sai số ánh xạ ≤ T_sync và của sai số không gian ≤ S_sync, trên một lần chạy có độ dài đã thống nhất, theo từng trình duyệt và giao thức. **T_sync và S_sync cần đặt** sau lần chạy prototype đầu tiên.

## 9. Quy tắc vẽ trong Viewer client

**Ánh xạ tọa độ.** Canvas phủ lên phần tử video. Với `video_width`, `video_height` là kích thước gốc của video đã decode:

- `scale = min(element_width / video_width, element_height / video_height)`
- `offset_x = (element_width − video_width × scale) / 2`, `offset_y = (element_height − video_height × scale) / 2` (letterbox hoặc pillarbox)
- Bbox `[x, y, w, h]` được vẽ tại `offset_x + x × video_width × scale`, `offset_y + y × video_height × scale`, kích thước `w × video_width × scale` nhân `h × video_height × scale`.

Tọa độ chuẩn hóa làm cho `w`, `h` của bản tin không phụ thuộc vào độ phân giải hiển thị, miễn là tỷ lệ khung hình khớp và không có gì bị cắt; nếu không khớp là lỗi cấu hình, được ghi log, và overlay bị ẩn thay vì vẽ sai vị trí. Kích thước backing của canvas theo device pixel ratio.

**Trạng thái bbox.** Một bbox được khớp với một sự kiện khi cùng camera, `track_id` của nó nằm trong `track_ids`, và `t_frame` nằm trong khoảng của sự kiện.

| Trạng thái | Điều kiện | Kiểu vẽ |
|------------|-----------|---------|
| Tuân thủ | `flags` rỗng | Màu trung tính, viền mảnh |
| Vi phạm | `flags` không rỗng; không có sự kiện khớp, hoặc `verification` là `pending` hoặc `not_required` | Màu cảnh báo, viền dày, nhãn mã; "chưa xác minh" trong bảng sự kiện |
| Đã xác nhận vi phạm | Sự kiện khớp có `confirmed` | Màu báo động, viền dày, nhãn mã |
| Bị bác bỏ | Sự kiện khớp có `rejected` | Màu trung tính, viền nét đứt |

**Trạng thái cảnh báo.** Hiển thị trên ô và trong bảng sự kiện, bổ sung cho trạng thái bbox:

| Trạng thái | Điều kiện | Hiển thị |
|------------|-----------|----------|
| Cảnh báo đang bật | `alert.raised` true, `alert.ack` null | Banner trên ô nêu hành động và thiết bị cảnh báo, giữ cho đến khi `alert.ts_stop` được đặt; bbox được vẽ kèm một dấu hiệu phụ. Người dùng có quyền thấy nút "Báo nhận". |
| Đã báo nhận | `alert.ack` đã đặt | Banner đổi thành một thông báo thường, nêu ai và khi nào; dấu hiệu phụ được gỡ bỏ. |
| Cảnh báo bị chặn | `alert.raised` false | Chỉ hiển thị trong bảng sự kiện, kèm lý do lấy từ `alert.suppressed_by`. |

Màu không bao giờ là tín hiệu duy nhất: trạng thái vi phạm và cảnh báo còn đi kèm văn bản. Màu cụ thể theo hệ thống thiết kế frontend.

- **Bật tắt.** Theo từng ô, được nhớ theo từng người dùng: bật hoặc tắt overlay, bật hoặc tắt nhãn, chỉ hiện vi phạm. Ẩn overlay sẽ hủy subscribe bản tin phát hiện của camera đó; banner cảnh báo vẫn giữ, vì cảnh báo không thuộc phạm vi bật tắt overlay.
- **Đổi kích thước.** Hình chữ nhật hiển thị được tính lại mỗi khi phần tử hoặc kích thước gốc của video thay đổi (đổi layout, toàn màn hình, đổi độ phân giải), và canvas được vẽ lại ngay.
- **Tạm dừng.** Bbox giữ nguyên như đã vẽ cho frame đang tạm dừng; `t_frame` không tiến, nên staleness timeout không kích hoạt.
- **Tua.** Client xóa canvas và buffer, tải metadata cho vị trí mới (mục 10) và không vẽ gì cho đến khi có một bản tin thỏa bước 3 trong phạm vi staleness timeout.

## 10. Overlay khi playback

Video đã ghi là video sạch (P5) và chứa cùng SEI mang thời điểm ghi hình như video live, trừ frame đầu tiên trong mỗi file ghi, vì SEI là một phần của luồng được chuyển tiếp mà Recorder lưu (8.2). Khi playback:

1. Client yêu cầu Metadata store cho một camera và một khoảng `ts_capture` bằng request và response của MQTT 5 trên kết nối metadata của mình (mục 11), từ ngay trước vị trí phát đến một cửa sổ nhìn trước (cần đặt); kết quả trả về theo thứ tự `ts_capture` và được phân trang, và cửa sổ kế tiếp được tải trước.
2. `t_frame` được đọc từ SEI của frame đang hiển thị, như khi xem live (8.2); với frame đầu tiên trong mỗi file ghi, vốn không có SEI, giá trị này là thời điểm ghi hình của frame kế tiếp trừ khoảng cách giữa hai frame. Đồng hồ file của Recorder bắt đầu lại từ 0 trong mỗi file và thời điểm bắt đầu chỉ chính xác đến giây nguyên, nên timeline giờ thực của Recorder (7.1) chỉ là phương án dự phòng.
3. Các bước 3 đến 6 của 8.1 và toàn bộ mục 9 áp dụng không đổi: live và playback dùng chung một đường mã vẽ; chỉ khác nguồn bản tin. Playback ở tốc độ khác hoạt động tương tự, vì việc chọn bản tin dựa trên thời gian.
4. Các sự kiện trong khoảng thời gian, kèm bản ghi cảnh báo, lấy từ Event service và được hiển thị trên timeline.

## 11. Metadata store

**Vai trò.** Các bản tin phát hiện được đánh chỉ mục theo thời gian cho từng camera, phục vụ overlay khi playback và tìm kiếm (ví dụ "mọi frame có `NO_HARNESS` trên camera X vào thứ Ba tuần trước"). Sự kiện do Event service sở hữu và lưu trong cùng cluster cơ sở dữ liệu, nên truy vấn kết hợp không cần bản sao trong Metadata store.

**Bố cục.** Khóa `(camera_id, ts_capture)`, phân vùng theo thời gian (ví dụ theo ngày) để thời gian lưu giữ xóa được cả partition, cộng thêm một chỉ mục trên mã vi phạm.

**Công nghệ.** Sự kiện vi phạm, dù do Edge AI unit tạo hay do Verification service cập nhật, được Event service lưu trong một bộ bảng quan hệ thông thường trong PostgreSQL: khối lượng thấp, các bản ghi được cập nhật tại chỗ (kết quả xác minh, báo nhận) và được nối với camera, công trường và người dùng. Các bản tin phát hiện được lưu trong cùng cluster PostgreSQL, trong một hypertable của TimescaleDB với khóa nêu trên, mỗi chunk một ngày và bật nén, vì chúng được ghi liên tục, không bao giờ cập nhật, được đọc theo khoảng thời gian và bị xóa theo từng chunk khi hết thời gian lưu giữ. Snapshot và clip bằng chứng là các file trong object storage; cơ sở dữ liệu chỉ giữ tham chiếu đến chúng. Phương án đã xem xét, các chunk nén theo từng camera trong object storage kèm một chỉ mục nhỏ, không được chọn. Nếu hệ thống phát triển đến vài nghìn camera với việc tìm kiếm phân tích nặng trên các bản tin phát hiện, một kho theo cột (column-oriented) cho các bản tin phát hiện sẽ được đánh giá khi đó, dựa trên tải đo được; sự kiện vẫn nằm trong PostgreSQL.

**Không nằm trên đường live.** Overlay live không bao giờ đọc từ Metadata store. Các bản tin phát hiện đi từ Metadata bus đến Viewer client và song song đến bộ ghi của kho (mục 7), nên một Metadata store chậm hoặc không khả dụng không thể làm trễ hay dừng bbox khi xem live. Metadata store chỉ được đọc cho playback (mục 10), tìm kiếm và lấp các khoảng trống `frame_seq`.

**Nạp dữ liệu.** Một bộ ghi subscribe mọi topic `detections` và `detections/backfill`, gom batch theo camera, ghi hàng loạt và upsert theo `(camera_id, ts_capture)`, nên một bản tin xuất hiện trên cả hai topic chỉ được lưu một lần. Bộ ghi giữ hàng đợi riêng trên đĩa, có giới hạn, giữa bus và cơ sở dữ liệu (mục 12).

**Đọc qua Metadata bus.** Consumer đọc một khoảng bản tin phát hiện đã lưu, để playback, tìm kiếm hoặc lấp một khoảng trống `frame_seq`, bằng request và response của MQTT 5 trên chính kết nối đang có: nó publish một request nêu `camera_id` và một khoảng `ts_capture` hoặc `frame_seq` lên một request topic, có đặt các thuộc tính Response Topic và Correlation Data, và Metadata store trả lời trên response topic đó bằng các bản tin phát hiện dạng Protocol Buffers, chia trang. Không có giao diện HTTP nào phục vụ metadata phát hiện. Áp dụng cùng phạm vi camera như với subscription live. Overlay live vẫn không bao giờ đọc từ Metadata store. Bản tin request, bản tin response và tên topic cụ thể được chốt trong đặc tả giao diện.

**Thời gian lưu giữ.** Metadata phát hiện được giữ trong R_meta. Khuyến nghị: R_meta = R_video, để mỗi phút video đã ghi đều phát lại được cùng overlay của nó và không có metadata nào tồn tại lâu hơn video của nó. Sự kiện, snapshot và clip được giữ lâu hơn, theo quy định của đội an toàn và đội pháp lý.

**Dung lượng.** Với S_det là kích thước lưu trữ trung bình của một bản tin phát hiện (ký hiệu được định nghĩa ở [tài liệu 01](01-requirements-and-assumptions.md), mục 6; cần đo trên các cảnh đông đúc, sau mọi bước nén):

- Số bản tin mỗi giây, toàn hệ thống: `N_cam × F_inf`
- Tốc độ nạp: `N_cam × F_inf × S_det` byte mỗi giây
- Dung lượng lưu: `N_cam × F_inf × S_det × R_meta` (R_meta tính bằng giây), cộng chi phí phụ của chỉ mục (cần đo)
- Site uplink cho mỗi Edge AI unit, chỉ tính bản tin phát hiện: `C_edge × F_inf × S_det`, dự kiến nhỏ so với `C_edge × B`, cần xác nhận so với U_site.

## 12. Hành vi khi có sự cố

| Sự cố | Người xem thấy gì | Hành vi của hệ thống |
|-------|-------------------|----------------------|
| Kênh metadata ngắt trong khi video vẫn phát | Video tiếp tục; bbox biến mất sau staleness timeout; ô hiện "không có dữ liệu phát hiện". | Client kết nối lại với backoff và subscribe lại; không bao giờ vẽ bbox cũ hơn timeout. Health (hoặc việc không có health) cho biết edge có phải nguyên nhân hay không. Cảnh báo tại công trường không bị ảnh hưởng (P7). |
| Video đứng hình trong khi metadata vẫn đến | Frame đóng băng cùng bbox của nó. | `t_frame` không tiến; buffer vẫn giữ trong giới hạn; việc chọn bản tin tiếp tục khi video chạy lại. |
| Metadata đến muộn hơn video | Bbox được vẽ ở vị trí ngoại suy, rồi bị ẩn do hết hạn. | Metric phía client: tỷ lệ frame không có bản tin trong phạm vi timeout. Nếu chậm kéo dài thì là vấn đề suy luận tại edge hoặc uplink. |
| Metadata store chậm hoặc ngừng hoạt động | Chế độ xem live không đổi, vẫn có bbox. Playback chỉ có video không có bbox trong khoảng thời gian bị ảnh hưởng. | Bộ ghi của kho có hàng đợi riêng trên đĩa, có giới hạn, được nạp từ bus, và thử lại từ hàng đợi đó, nên khi cơ sở dữ liệu ngừng, không mất bản tin phát hiện nào trong phạm vi dung lượng hàng đợi (cần đặt); khi chính bộ ghi ngừng, các bản tin phát hiện live publish trong lúc đó bị mất (QoS 0), và khoảng trống hiện ra trong `frame_seq`. Sự cố được cảnh báo. Client live không phụ thuộc vào Metadata store (mục 11). |
| Đồng hồ edge bị trôi | Dùng chung đồng hồ: overlay vẫn khớp, giờ tuyệt đối sai. Dùng đồng hồ riêng: bbox lệch. | NTP trên mọi Edge AI unit; `clock_synced` trong health; bộ ghi của kho cảnh báo khi `ts_capture` so với thời điểm nhận vượt ra ngoài một dải kỳ vọng (cần đặt). |
| Uplink ngắt khi đang có cảnh báo | Cảnh báo không hiện tại trung tâm cho đến khi khôi phục. | Cảnh báo tại công trường đã được kích hoạt cục bộ; sự kiện được chuyển từ outbox khi khôi phục; báo nhận từ ứng dụng không đến được công trường, nên cảnh báo dừng theo timeout hoặc nút bấm tại công trường. |
| Khoảng trống trong `frame_seq` | Bbox vắng mặt ngắn. | Được tính là bản tin phát hiện bị bỏ; dự kiến xảy ra khi quá tải. Consumer cần đủ mọi bản tin thì đọc khoảng còn thiếu từ Metadata store (mục 11). Việc `frame_seq` đặt lại sau khi pipeline khởi động lại không phải là khoảng trống. |
| Phiên bản schema không biết | Không có bbox cho camera đó. | Bỏ qua và đếm (mục 6). |
| SEI thiếu hoặc không đọc được trong player | Bbox vẫn được vẽ, với độ chính xác đồng bộ suy giảm. | Client chuyển sang phương án dự phòng theo 8.2 và báo chế độ suy giảm trong chẩn đoán của client. Một chặng loại bỏ SEI trên các frame khác ngoài frame đầu tiên của một file ghi là báo động vận hành. |

## Điểm còn mở

- SEI được chuyển nguyên vẹn qua mọi chặng (truyền tải trên uplink, Ingest gateway, Recorder, Stream relay kể cả đóng gói WebRTC, đóng gói HLS): đã đo với ZLMediaKit và SRS theo cấu hình của VMS hiện có; còn cần kiểm chứng: chặng WebSocket thực, ingest GB28181, đóng gói HLS, trình duyệt, publisher ngắt đột ngột và segment 300 s.
- Đọc SEI trên các trình duyệt đích, với WebRTC (transform cho frame đã encode cùng `requestVideoFrameCallback`) và HLS (player Media Source Extensions): cần kiểm chứng ở prototype; các ánh xạ dự phòng (8.2) được kiểm chứng cùng lúc.
- UUID của SEI và bố cục payload cuối cùng: cần chốt trong đặc tả giao diện.
- Kích thước SEI mỗi frame và chi phí CPU của edge khi phân tích đến ranh giới access unit: cần đo trong benchmark của edge.
- T_sync, S_sync, staleness timeout, cửa sổ buffer metadata, cửa sổ nhìn trước khi playback, chu kỳ health, dải trôi đồng hồ: cần đặt.
- Các giá trị `severity` cuối cùng, bộ từ vựng mã vi phạm và các mã `alert.action` (cùng lựa chọn thiết bị cảnh báo): cần xác nhận.
- Kích thước của các bản tin Protocol Buffers so với cách trình bày JSON (hiện mới là ước tính), S_det và chi phí phụ của chỉ mục: cần đo trên các cảnh đông đúc.
- Endpoint hướng trình duyệt cho MQTT 5 qua WebSocket: trên broker hoặc trên một dịch vụ fan-out đặt phía trước.
- Metadata store: tốc độ nạp, tỷ lệ nén và thời gian truy vấn trên dữ liệu phát hiện thật, cần đo ở prototype.
- Độ chính xác của nội suy và ngoại suy, và tỷ lệ frame được vẽ từ bbox ngoại suy: cần đo ở prototype.
- Độ trễ của đường video từ edge đến frame được hiển thị, so với độ trễ từ ghi hình đến bản tin: cần đo ở prototype.

## Tài liệu liên quan

- [00. Tổng quan giải pháp](00-solution-overview.md)
- [01. Yêu cầu và giả định](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [05. Luồng burned-in và GPU server](05-burned-in-streams-and-gpu-server.md)
- [06. Giao diện tích hợp](06-integration-interfaces.md)
- [11. Giải pháp Edge AI](11-edge-ai-solution.md)
- [12. Đặc tả giao diện cho consumer](12-consumer-interface-specification.md)
