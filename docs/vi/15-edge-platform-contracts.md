# 15. Hợp đồng giữa edge và platform

## Mục đích

Tài liệu này chốt các hợp đồng giữa Edge AI unit và các dịch vụ trung tâm mà các tài liệu 02, 04 và 11 để "đặt trong đặc tả giao diện". Mỗi hợp đồng này ban đầu được xây theo hai dạng khác nhau, một dạng trên unit và một dạng ở các dịch vụ trung tâm; tài liệu này chọn một dạng cho từng hợp đồng và chốt chính xác hình dạng trên đường truyền.

Với mỗi hợp đồng, tài liệu nêu dạng được chọn, hình dạng chính xác trên đường truyền và các conformance test vector mà cả hai phía phải đạt. Trong văn bản, "dạng của edge" là dạng được xây trước trên unit, còn "dạng của platform" là dạng được xây trước ở các dịch vụ trung tâm. Việc giữ khóa, giao diện đăng ký thiết bị và việc chuyển secret chỉ được mô tả ở mức nguyên tắc.

Cách chọn, theo thứ tự sau:

1. Dạng mà các tài liệu đã quy định, nếu có quy định.
2. Nếu không, dạng an toàn hơn: chữ ký trên đúng các byte, chống replay, kích thước có giới hạn.
3. Giữa các dạng an toàn như nhau, dạng có tổng thay đổi nhỏ hơn.

Mọi giá trị mà không tài liệu nào chốt đều được đánh dấu **PROPOSED**. Giá trị PROPOSED là giá trị cả hai phía xây theo ngay bây giờ; một đặc tả giao diện về sau sẽ sửa tài liệu này trước, rồi mới sửa hai bản hiện thực. Từ khóa: "phải" là yêu cầu của hợp đồng; "có thể" là được phép và không bắt buộc.

## 1. Tóm tắt

| Số | Hợp đồng | Dạng được chọn | Lý do |
|----|----------|----------------|-------|
| C1 | Last-will trên `site/{site_id}/edge/{edge_id}/health` | Dạng của edge: một bản tin `Health` hợp lệ với `uplink_state` = `down`, retained, QoS 0 | Tài liệu: mọi bản tin trên bus là Protocol Buffers (tài liệu 04 mục 6); health là retained để subscriber mới nhận được giá trị cuối (tài liệu 04 mục 7.2) |
| C2 | Upload bằng chứng | Dạng của platform: `PUT /v1/evidence/{event_id}/{kind}`, `X-Content-SHA256`, kích thước có giới hạn, bảng status đầy đủ. Media type của clip là `video/mp2t` | An toàn hơn (bắt buộc độ dài, kiểm tra giới hạn trước khi đọc body, quy tắc conflict); clip không bị re-encode trên unit (tài liệu 02 mục 7.2) |
| C3 | Pull quản lý thiết bị và các item có chữ ký | Dạng của platform: các route dưới `/v1/device/`, mỗi kind một envelope có chữ ký, chữ ký trên đúng các byte của payload. Thêm: gắn với unit và số thứ tự trong payload được ký, artifact do Device management phục vụ qua mutual TLS, trust store có kinds | An toàn hơn (đúng byte, phân tích chặt); thêm chống replay vì cả hai dạng đều chưa có; artifact đi qua Device management vì lưu lượng quản lý đi theo mutual TLS tới Device management |
| C4 | Profile chứng chỉ thiết bị và đăng ký | Dạng của platform: SAN URI `urn:site-safety:edge:{site_id}:{edge_id}` | An toàn như nhau; bên cấp chứng chỉ quyết định tên; tổng thay đổi nhỏ hơn |
| C5 | Bài kiểm tra nghiệm thu với hợp đồng thật | Vector dùng chung; mỗi phía kiểm thử theo chúng; các bài nghiệm thu mới chỉ chạy với stand-in được đánh dấu như vậy cho tới khi chạy với dịch vụ thật | Các stand-in đã lệch khỏi dịch vụ thật |

## 2. Quy tắc chung cho mọi hợp đồng

1. **Danh tính.** Trên mọi kết nối mutual TLS, unit là subject common name của chứng chỉ client đã được xác minh, tức `edge_id` của nó (mục 6). Không header và không thành viên nào của body được dùng làm danh tính. Một header hoặc thành viên lặp lại một định danh thì được đối chiếu với chứng chỉ và không bao giờ được tin riêng nó.
2. **Định danh.** `site_id`, `edge_id` và `camera_id` theo tài liệu 04 mục 2: chữ thường, chữ số, `-` và `_`. **PROPOSED**: `edge_id` dài tối đa 64 ký tự (giới hạn X.509 của common name) và không bắt đầu bằng `svc-`.
3. **TLS.** TLS 1.2 trở lên (mức sàn **PROPOSED**). Unit xác minh server theo root certificate được cấp lúc đăng ký, không bao giờ đi theo redirect và không dùng proxy từ môi trường.
4. **Lỗi HTTP.** Mọi câu trả lời lỗi của platform mang envelope của tài liệu 06 mục 6: `{"error":"<code>","message":"<text>","request_id":"<id>"}` với `Content-Type: application/json`. Unit đọc tối đa 64 KiB của một câu trả lời (**PROPOSED**), dùng status và mã `error`, và không bao giờ ghi log body.
5. **JSON chặt.** Payload được ký và envelope là các JSON object ở UTF-8. Bên đọc từ chối thành viên không biết, thành viên trùng lặp và dữ liệu sau object. Các số mang kích thước hoặc số thứ tự là số nguyên từ 0 đến 2^53 - 1.
6. **Hash.** SHA-256, viết thành 64 chữ số thập lục phân chữ thường.
7. **Giới hạn** là cấu hình bắt buộc ở cả hai phía. Các giá trị PROPOSED trong tài liệu này là giá trị khởi đầu; trong mã không có giá trị mặc định dựng sẵn.

## 3. C1: last-will trên topic health

### 3.1 Lựa chọn

Dạng của edge. Các tài liệu không mô tả payload của will, nhưng có chốt topic health mang gì: mọi bản tin trên metadata bus là một bản tin Protocol Buffers có `v` (tài liệu 04 mục 6, quy tắc 1), và health là retained "để subscriber mới nhận được giá trị cuối ngay" (tài liệu 04 mục 7.2). Payload độ dài 0 không phải là bản tin `Health`, và một bản tin retained độ dài 0 xóa giá trị retained trong MQTT 5 (mục 3.3.1.3 của chuẩn MQTT 5), nên một dịch vụ khởi động sau khi unit chết sẽ không biết gì về unit đó. Dạng của edge giữ được cả hai quy tắc.

Dấu hiệu phân biệt will với bản tin sống lấy từ tài liệu 04 mục 5: `uplink_state` = `down` nghĩa là cả hai kênh, MQTT và push video, đều down. Unit ở trạng thái đó không thể publish. Vì vậy một bản tin `Health` có `uplink_state` = `down` đến được subscriber chỉ có thể do broker publish làm will.

### 3.2 Hợp đồng

**CONNECT của unit** (MQTT 5):

| Trường | Giá trị | Trạng thái |
|--------|---------|------------|
| Will Flag | 1 | tài liệu 11 EDGE-HL-03 |
| Will Topic | `site/{site_id}/edge/{edge_id}/health` | tài liệu 04 mục 2 |
| Will QoS | 0 | tài liệu 04 mục 7.2 |
| Will Retain | 1 | tài liệu 04 mục 7.2 |
| Will Delay Interval | không có (0) | **PROPOSED** |
| Các will property khác | không có | **PROPOSED** |
| Will Payload | `sitesafety.v1.Health`, xem bên dưới | **PROPOSED** |

**Payload của will.** Một bản tin `Health` hợp lệ (tài liệu 04 mục 5; `proto/sitesafety/v1/health.proto`):

| Trường | Giá trị trong will |
|--------|--------------------|
| `v` | 1 |
| `site_id`, `edge_id` | Bằng với topic |
| `ts` | UTC epoch mili giây lúc dựng gói CONNECT. Đây không phải thời điểm unit chết |
| `uplink_state` | `down`. Đây là dấu hiệu của will |
| `cameras` | Một mục cho mỗi camera được cấu hình, `stream_state` `down`, `inference_fps` 0, `last_frame_ts` và `dropped_frames` lấy từ bản tin health cuối hoặc không có |
| Mọi trường khác | Lấy từ bản tin health cuối được publish trước CONNECT, hoặc rỗng nếu chưa có bản nào |

**Quy tắc cho unit.**

1. Unit không bao giờ được publish một bản tin health sống có `uplink_state` = `down`. MQTT session từ chối nó.
2. Sau mỗi CONNACK, unit publish ngay một bản tin health mới (**PROPOSED**: trong vòng 1 giây), retained, để thay thế will đang retained.
3. Khi dừng có kế hoạch, unit gửi DISCONNECT với reason code 0x04 (Disconnect with Will Message), để will cũng được publish khi dừng có kế hoạch (**PROPOSED**, giữ từ edge).

**Cờ retained.** Unit chỉ đặt cờ retained trên hai loại topic: topic health của nó (contract này) và topic `timemap` của từng camera của nó, `site/{site_id}/cam/{camera_id}/timemap` (tài liệu 19 mục 4.4; tài liệu 04 mục 7.2). Session từ chối mọi publish có retained trên topic khác. Will vẫn chỉ nằm trên topic health.

**Quy tắc cho mọi bên đọc health ở trung tâm** (reachability của Event service, health bridge của Operations bridge):

1. Một bản tin health giải mã được, qua kiểm tra định danh so với topic và có `uplink_state` = `down` là last-will. Unit được Event service coi là không liên lạc được và được Operations bridge coi là down (lý do last-will) kể từ thời điểm nhận, cho tới khi nhận được sau đó một bản tin health không phải will.
2. Quy tắc áp dụng cả cho will retained được giao khi subscribe: một dịch vụ khởi động sau khi unit chết đánh dấu unit không liên lạc được ngay.
3. `ts` của will không bao giờ được dùng để xét độ mới hay thứ tự. Thứ tự theo thời điểm nhận. Will và bản tin sống nhận cùng một thời điểm: will thắng.
4. Payload độ dài 0 trên topic health không phải là will. Nó được đếm và bỏ qua. Vận hành chỉ dùng nó để xóa giá trị retained của một unit đã ngừng sử dụng.
5. Một will đến sau khi unit đã kết nối lại (session takeover, broker chậm) đánh dấu unit down cho tới bản tin health kế tiếp của nó, tối đa một chu kỳ health. Điều này được chấp nhận.

### 3.3 Conformance vector

| Id | Vector | Kết quả mong đợi |
|----|--------|------------------|
| LW-1 | Will dựng trước khi có health nào: hai camera được cấu hình, các phiên bản rỗng | Giải mã thành `Health`; bên đọc đánh dấu unit không liên lạc được |
| LW-2 | Will dựng từ một health cuối có alarm và phiên bản | Như trên; alarm và phiên bản được giữ |
| LW-3 | Health sống với `uplink_state` `degraded`, nhận sau LW-1 | Unit liên lạc được trở lại |
| LW-4 | LW-1 được giao với cờ retain khi subscribe, không có bản tin nào trước đó | Unit được biết và không liên lạc được |
| LW-5 | Payload độ dài 0 | Bị bỏ qua và được đếm; trạng thái không đổi |
| LW-6 | Health sống, rồi LW-1 có `ts` cũ hơn bản tin sống | Unit không liên lạc được (thứ tự theo thời điểm nhận) |
| LW-7 | Phía unit: publish một health có `uplink_state` `down` | Session từ chối |

## 4. C2: upload bằng chứng

### 4.1 Lựa chọn

Dạng của platform cho route, header hash và bảng status: nó bắt buộc độ dài, kiểm tra giới hạn trước khi đọc body, từ chối tệp thứ hai khác nội dung cho cùng sự kiện và kind, và chỉ lấy danh tính từ chứng chỉ. Cả hai dạng đều đã dùng mutual TLS, chỉ nhận camera của chính unit, và tính hash trên unit rồi xác minh khi nhận.

Media type của clip là `video/mp2t`, **PROPOSED**. Tài liệu 02 mục 7.2 và EDGE-EV-09 yêu cầu clip được cắt từ luồng đã mã hóa mà không re-encode và được hash trên unit; không tài liệu nào chốt container. Unit đang cắt ra MPEG-TS; nhận định dạng đó là thay đổi một dòng ở platform, còn MP4 cần một muxer mới trên unit. Dấu vết duy nhất của MP4 trong các tài liệu là giá trị ví dụ `clip.mp4` ở tài liệu 04 mục 4.1, đó là ví dụ về một tham chiếu chứ không phải quy tắc về định dạng. Trình duyệt không phát trực tiếp MPEG-TS, nên lựa chọn này có cái giá ở phía xem: một điểm còn mở (mục 8).

### 4.2 Hợp đồng

**Request.**

```
PUT /v1/evidence/{event_id}/{kind}        qua mutual TLS, tới endpoint upload bằng chứng của Event service
Content-Type: image/jpeg                   kind = snapshot
Content-Type: video/mp2t                   kind = clip (PROPOSED)
Content-Length: <bytes>                    bắt buộc; upload dạng chunked bị từ chối
X-Content-SHA256: <64 lowercase hex>       SHA-256 tính trên unit khi tệp được tạo
body: các byte của tệp, đúng bằng Content-Length
```

| Thành phần | Quy tắc | Trạng thái |
|------------|---------|------------|
| `event_id` | 1 đến 128 ký tự từ `A-Z`, `a-z`, `0-9`, `-`, `_`. Nó trở thành một phần của object key | **PROPOSED** |
| `kind` | `snapshot` hoặc `clip` | tài liệu 11 mục 6 |
| Kích thước | Từ 1 byte đến mức tối đa của kind. Tối đa: snapshot 8 MiB, clip 256 MiB | Giá trị **PROPOSED**, cấu hình bắt buộc ở cả hai phía |
| Header khác | Unit không gửi `X-Camera-Id`, `X-Edge-Id`, `X-Ts-From`, `X-Ts-To`. Platform bỏ qua header không biết | **PROPOSED** |
| Danh tính | Common name của chứng chỉ = `edge_id`; unit phải đang active; `site_id` và `camera_id` của sự kiện phải thuộc về unit | - |
| Đồng thời | Trên unit, mỗi sự kiện và kind chỉ một upload tại một thời điểm | **PROPOSED** |

**Câu trả lời và việc unit làm.** Lớp quyết định hành vi của unit; "dứt khoát" nghĩa là không retry, ghi log lỗi với `event_id`, `kind`, status và mã, và tệp được giữ trên unit.

| Status | Mã `error` | Ý nghĩa | Lớp ở unit |
|--------|------------|---------|------------|
| 201 | không có; body `{"ref","sha256","size"}` | Đã lưu | Đã xác nhận |
| 200 | không có; cùng body | Đúng các byte đó đã được lưu trước đây | Đã xác nhận |
| 400 | `invalid_request` | Path hoặc header sai dạng, body rỗng hoặc bị cắt | Dứt khoát |
| 403 | `not_authorized` | Unit không được biết hoặc đã bị thu hồi, hoặc không phải unit của sự kiện | Dứt khoát |
| 404 | `event_unknown` | Sự kiện chưa tới Event service | Retry |
| 404 | mã khác | Sai path hoặc sai endpoint | Dứt khoát |
| 409 | `conflict` | Đã có một tệp khác được lưu cho sự kiện và kind này | Dứt khoát; tệp đã lưu được giữ nguyên |
| 411 | `invalid_request` | Không có `Content-Length` | Dứt khoát |
| 413 | `invalid_request` | Lớn hơn mức tối đa của kind | Dứt khoát |
| 415 | `invalid_request` | Sai `Content-Type` cho kind | Dứt khoát |
| 422 | `hash_mismatch` | Body không hash ra giá trị trong header; không lưu gì | Hash lại; nếu tệp không đổi thì retry ngay một lần, ngược lại là dứt khoát. Cả hai trường hợp bỏ cuộc đều bật alarm `EVIDENCE_HASH_MISMATCH` (**PROPOSED**, giữ từ edge) |
| 408, 429, 500 đến 599 | bất kỳ (`busy` với 503) | Tạm thời | Retry |
| Lỗi mạng hoặc TLS | | | Retry |
| Status khác, mọi redirect | | | Dứt khoát |

**Quy tắc retry cho unit** (**PROPOSED**):

1. Retry dùng backoff theo cấp số nhân của unit (giá trị đầu, giá trị tối đa và số lần thử cho mỗi lần giao là cấu hình bắt buộc). `Retry-After` có thể được tuân theo tới mức backoff tối đa và có thể bị bỏ qua.
2. Một item thuộc lớp retry quay về store-and-forward buffer khi hết số lần thử (class B cho snapshot, class C cho clip).
3. `event_unknown` được retry tối đa 24 giờ kể từ lần thử đầu (giá trị **PROPOSED**, cấu hình bắt buộc), sau đó là dứt khoát.
4. Một item liên tục lỗi không được chặn các item phía sau: sau số lần thử của nó trong một lượt, unit chuyển sang item kế tiếp và quay lại sau. Điều này cũng áp dụng cho class D và quyền backfill của class E.
5. Tệp không bao giờ bị xóa khỏi unit trước khi có câu trả lời xác nhận.

### 4.3 Conformance vector

Mỗi vector là một request (path, header, các byte của body) cùng status và mã `error` mong đợi. Platform chạy chúng với handler; phía unit chạy chúng với stand-in của mình và kiểm tra lớp mà uploader chọn.

| Id | Vector | Kết quả mong đợi |
|----|--------|------------------|
| EV-1 | Snapshot, 3 byte `abc`, header `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`, sự kiện đã biết | 201, `sha256` trong body bằng giá trị đó, `size` 3 |
| EV-2 | EV-1 lần nữa | 200 |
| EV-3 | Path của EV-1 với body khác và hash đúng của body đó | 409 `conflict`; unit: dứt khoát |
| EV-4 | Request đúng cho một sự kiện chưa được biết | 404 `event_unknown`; unit: retry |
| EV-5 | Path cũ của edge `/evidence/v1/events/{event_id}/snapshot` | 404 `not_found`; unit: dứt khoát |
| EV-6 | Body không khớp header | 422 `hash_mismatch`; unit: hash lại, retry một lần |
| EV-7 | Clip với `Content-Type: video/mp4` | 415 |
| EV-8 | Clip với `Content-Type: video/mp2t` | 201 |
| EV-9 | Không có `Content-Length` (chunked) | 411 |
| EV-10 | `Content-Length` lớn hơn mức tối đa một byte | 413, body không được đọc |
| EV-11 | Sự kiện của camera thuộc unit khác | 403 `not_authorized`, có bản ghi audit |
| EV-12 | Unit đã bị thu hồi | 403 |
| EV-13 | Mọi slot upload đang được dùng | 503 `busy`; unit: retry |
| EV-14 | `event_id` chứa `/` hoặc dài hơn 128 ký tự | 400 hoặc 404 từ router; unit: dứt khoát |
| EV-15 | Header hash viết hoa | Platform chấp nhận; unit không bao giờ gửi |

## 5. C3: pull quản lý thiết bị và các item có chữ ký

### 5.1 Lựa chọn

Các route và envelope của platform. Chữ ký phủ đúng các byte của payload với kind làm domain separator, việc phân tích là chặt (từ chối thành viên không biết và trùng lặp), và một request trả về một đối tượng có chữ ký tự chứa đủ kèm ETag. Các tài liệu chỉ chốt "có chữ ký, có phiên bản, được pull qua mutual TLS chiều đi ra, giữ phiên bản trước, rollback" (tài liệu 02 mục 10; EDGE-MG-01 đến MG-06).

Bốn điểm đến từ ngoài dạng của platform:

1. **Thêm chống replay (PROPOSED).** Cả hai dạng đều chưa có. Giờ đây mỗi payload được ký nêu tên unit và mang một số thứ tự; rollback là một lần gán mới có chữ ký.
2. **Artifact do Device management phục vụ qua mutual TLS**, không phải bằng địa chỉ ngắn hạn của object store. Lưu lượng quản lý đi theo mutual TLS chiều đi ra tới Device management service, và endpoint phía edge trong vùng ingest thuộc Device management, không thuộc object store.
3. **Trust store có kinds được giữ từ edge.** Nó cho phép chính sách cảnh báo được ký bằng khóa riêng, đó là dạng an toàn hơn.
4. **Nội dung chính sách cảnh báo và cấu hình là định dạng tệp của edge.** Việc kiểm tra hợp lệ chỉ tồn tại ở một nơi, trong `edge-config-check`, với các trường không biết bị từ chối; các cấu trúc của platform được khai báo là tối thiểu và để lại cho đặc tả này.

### 5.2 Các route

Mọi route nằm trên device listener của Device management: mutual TLS, common name = `edge_id`, serial của chứng chỉ bằng serial đã đăng ký lúc đăng ký thiết bị, unit đang active.

| Route | Câu trả lời 200 | Câu trả lời khác |
|-------|------------------|------------------|
| `GET /v1/device/policy` | Envelope kind `alert_policy` | Xem bên dưới |
| `GET /v1/device/config` | Envelope kind `config` | |
| `GET /v1/device/manifest` | Envelope kind `manifest` | |
| `GET /v1/device/artifacts/{sha256}` | Các byte của artifact, `Content-Type: application/octet-stream`, `Content-Length` bằng `size` trong manifest, `ETag` = `sha256` đặt trong dấu nháy | 404 `not_found` khi hash không nằm trong manifest được gán cho unit này |

Quy tắc cho ba route envelope:

- 200: `Content-Type: application/json`, body = các byte của envelope, `ETag` = SHA-256 thập lục phân chữ thường của các byte envelope, đặt trong dấu nháy, `Cache-Control: no-store`.
- `If-None-Match` bằng ETag: 304 không có body. Unit gửi ETag của envelope cuối cùng mà nó đã chấp nhận hoặc đã từ chối dứt khoát, nên một lần gán không đổi không tốn truyền tải.
- 404 `not_found`: không có gì thuộc kind này được gán. Unit giữ thứ đang chạy. Với chính sách cảnh báo trên một unit chưa từng có chính sách, đây là trạng thái `NO_VALID_ALERT_POLICY` (EDGE-AL-11).
- 403 `not_authorized`: unit không được biết hoặc đã bị thu hồi, hoặc serial chứng chỉ khác. Unit giữ thứ đang chạy và ghi log lỗi.
- 5xx, 429, lỗi mạng hoặc TLS: unit thử lại ở lần poll kế tiếp.
- Route `GET /v1/device/artifacts` (danh sách kèm địa chỉ tải) bị bỏ.

Unit poll ba route envelope mỗi chu kỳ poll (cấu hình bắt buộc, "sẽ xác định"), theo thứ tự cấu hình, chính sách cảnh báo, manifest, và áp dụng theo thứ tự đó: chính sách cảnh báo được kiểm tra hợp lệ theo cấu hình đang active (EDGE-AL-10), và software đi sau cùng vì nó khởi động lại các process.

| Giới hạn | Giá trị | Trạng thái |
|----------|---------|------------|
| Kích thước envelope | Tối đa 1 MiB | **PROPOSED** |
| Kích thước artifact | Tối đa 4 GiB; giới hạn object store của platform là 5 GiB | **PROPOSED**, cấu hình bắt buộc |
| Kích thước sau khi giải nén của một archive | Cấu hình bắt buộc trên unit | "sẽ xác định" |
| Range request | Không dùng ở phiên bản 1; lần tải bị ngắt sẽ bắt đầu lại | **PROPOSED** |

### 5.3 Envelope

```json
{"kind":"<kind>","kid":"<key id>","alg":"Ed25519","payload":"<base64>","sig":"<base64>"}
```

| Thành viên | Quy tắc |
|------------|---------|
| `kind` | `alert_policy`, `config` hoặc `manifest`; phải bằng kind của route |
| `kid` | 1 đến 64 ký tự từ `A-Z`, `a-z`, `0-9`, `.`, `_`, `-` |
| `alg` | Đúng bằng `Ed25519` |
| `payload` | Các byte của payload ở dạng base64, bảng chữ cái chuẩn có padding (RFC 4648 mục 4); không rỗng |
| `sig` | Chữ ký 64 byte ở cùng dạng base64 |

Object có đúng năm thành viên này, mỗi thành viên một lần. `kid` và `alg` không được ký.

**Đầu vào của chữ ký.** Ed25519 (RFC 8032, Ed25519 thuần, không context) trên chuỗi byte

```
"site-safety-envelope-v1" 0x0A  kind  0x0A  payload-bytes
```

trong đó `kind` là văn bản ASCII của thành viên `kind` và `payload-bytes` là các byte đã giải mã của `payload`, giữ nguyên. Bên kiểm tra không bao giờ serialise lại payload: nó kiểm tra các byte nhận được rồi mới phân tích chúng. Tất cả những điều này là **PROPOSED**; thuật toán Ed25519 đã được chốt.

**Ví dụ (vector EN-1).** Khóa: test key thứ nhất của RFC 8032 mục 7.1, public key `d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a` (base64 `11qYAYKxCrfVS/7TyWQHOg7hcvPapiMlrwIaaPcHURo=`). Khóa này là dữ liệu kiểm thử công khai và không bao giờ được nằm trong trust store ngoài môi trường kiểm thử.

Payload, 282 byte, một dòng:

```json
{"site_id":"site-017","edge_id":"site-017-edge-02","seq":7,"version":"rel-2026.12.1","created_at":"2026-12-06T00:00:00Z","artifacts":[{"kind":"model","name":"ppe-det","version":"ppe-det-2026.11","sha256":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad","size":3}]}
```

Đầu vào của chữ ký: 315 byte, SHA-256 `73d46c4539512f053cfc4c26a3052b6cd06f757d5bf4ba18f115e1a0ff3dd7e2`. Chữ ký (thập lục phân):

```
5a21f96b1b2add9d975e9deb2a136f21d2d23d49fc1eaa9451447de0545622279e7e7de0c0531d4bc9e2779af2de567e21468c043a8422f8d59a811c73e98e08
```

Envelope, một dòng; SHA-256 của nó, tức giá trị ETag, là `1a2c1a251c24f6f7a93f0215a85d475909113b3064fd9d0841ab8efff57508bd`:

```json
{"kind":"manifest","kid":"test-rfc8032-1","alg":"Ed25519","payload":"eyJzaXRlX2lkIjoic2l0ZS0wMTciLCJlZGdlX2lkIjoic2l0ZS0wMTctZWRnZS0wMiIsInNlcSI6NywidmVyc2lvbiI6InJlbC0yMDI2LjEyLjEiLCJjcmVhdGVkX2F0IjoiMjAyNi0xMi0wNlQwMDowMDowMFoiLCJhcnRpZmFjdHMiOlt7ImtpbmQiOiJtb2RlbCIsIm5hbWUiOiJwcGUtZGV0IiwidmVyc2lvbiI6InBwZS1kZXQtMjAyNi4xMSIsInNoYTI1NiI6ImJhNzgxNmJmOGYwMWNmZWE0MTQxNDBkZTVkYWUyMjIzYjAwMzYxYTM5NjE3N2E5Y2I0MTBmZjYxZjIwMDE1YWQiLCJzaXplIjozfV19","sig":"WiH5axsq3Z2XXp3rKhNvIdLSPUn8HqqUUUR94FRWIieefn3gwFMdS8nid5ry3lZ+IUaMBDqEIvjVmoEcc+mOCA=="}
```

Các giá trị được tính cho tài liệu này bằng một bản hiện thực Ed25519 độc lập và đã được kiểm tra bằng phép verify.

### 5.4 Các payload được ký

Mỗi payload là một JSON object (mục 2 quy tắc 5). Ba thành viên chung cho mọi kind (**PROPOSED**):

| Thành viên | Kiểu | Quy tắc |
|------------|------|---------|
| `site_id` | string | Site của unit |
| `edge_id` | string | Unit mà payload được ký cho. Một envelope được ký cho một unit |
| `seq` | integer | Số thứ tự của lần gán, từ 1 trở lên (mục 5.5) |

**Kind `alert_policy`.**

| Thành viên | Kiểu | Quy tắc |
|------------|------|---------|
| `alert_policy_version` | string | Giá trị unit báo trong health (tài liệu 04 mục 5). Dạng **PROPOSED** `{site_id}-ap-{n}`, n = 1, 2, ... theo từng site |
| `policy` | object | Chính sách cảnh báo theo định dạng tệp của edge (`alert-policy.json`, định dạng `json-v1`). Thành viên `version` của nó phải bằng `alert_policy_version` |

Payload không mang tác giả hay người phê duyệt (chính sách trên unit không chứa dữ liệu cá nhân). Chỉ phiên bản đã được phê duyệt mới được ký.

**Kind `config`.**

| Thành viên | Kiểu | Quy tắc |
|------------|------|---------|
| `version` | string | Phiên bản cấu hình (quy tắc phiên bản bên dưới) |
| `config` | object | Cấu hình unit theo định dạng tệp của edge (`edge-config.json`, định dạng `json-v1`). `config.unit.site_id` và `config.unit.edge_id` phải bằng các thành viên chung. Rules là một phần của object này (`config.rules`); không có item `rules` riêng |

Giới hạn tốc độ backfill mà Device management đặt cho từng unit (tài liệu 02 mục 8) là `config.unit.backfill_rate_bytes_per_s`, tính bằng byte mỗi giây (tên và đơn vị **PROPOSED**, lấy từ edge).

**Kind `manifest`.**

| Thành viên | Kiểu | Quy tắc |
|------------|------|---------|
| `version` | string | Phiên bản manifest |
| `created_at` | string | Thời điểm RFC 3339 ở UTC |
| `artifacts` | array | Mỗi kind tối đa một mục; ít nhất một mục |
| `artifacts[].kind` | string | `model` hoặc `software` (**PROPOSED**: cấu hình và rules không phải artifact) |
| `artifacts[].name` | string | 1 đến 128 ký tự, cho người đọc |
| `artifacts[].version` | string | Được báo trong health là `model_version` hoặc `sw_version` |
| `artifacts[].sha256` | string | Hash của các byte artifact |
| `artifacts[].size` | integer | Từ 1 đến giới hạn kích thước artifact |

`min_previous_version` không thuộc phiên bản 1: không có thứ tự nào được định nghĩa trên chuỗi phiên bản, và `seq` đã ngăn việc hạ phiên bản ngoài ý muốn. Manifest mang thành viên đó bị từ chối như một thành viên không biết.

**Chuỗi phiên bản** (**PROPOSED**): 1 đến 64 ký tự từ chữ thường, chữ số, `.`, `_` và `-`, bắt đầu bằng chữ cái hoặc chữ số. Các ví dụ của tài liệu 04 mục 5 (`1.4.2`, `ppe-det-2026.11`, `site-017-ap-12`) đều phù hợp. Version store của edge phải chấp nhận `.` trong tên phiên bản.

**Artifact** (**PROPOSED**, giữ từ edge): một artifact `model` hoặc `software` là một tar archive không nén, chỉ chứa thư mục và tệp thường, không có đường dẫn tuyệt đối, không có phần tử `..`, không có link, không có device và không có mục trùng. Tính toàn vẹn của nó đến từ manifest được ký: unit kiểm tra kích thước, rồi SHA-256, trước khi giải nén bất kỳ thứ gì.

### 5.5 Kiểm tra trên unit và quy tắc số thứ tự

Với mỗi envelope, unit chạy các bước sau theo thứ tự và dừng ở lỗi đầu tiên. Một lần từ chối không bao giờ thay đổi thứ unit đang chạy.

| Bước | Kiểm tra | Lý do từ chối (giá trị log **PROPOSED**) |
|------|----------|-------------------------------------------|
| 1 | Body không vượt giới hạn envelope; dạng envelope chặt; `alg` | `envelope_malformed` |
| 2 | `kind` bằng kind của route | `kind_mismatch` |
| 3 | `kid` có trong trust store | `unknown_kid` |
| 4 | Khóa được phép dùng cho kind này | `key_not_allowed` |
| 5 | Chữ ký Ed25519 verify được trên đầu vào của chữ ký | `bad_signature` |
| 6 | Payload phân tích được ở chế độ chặt và có các thành viên của kind | `payload_malformed` |
| 7 | `site_id` và `edge_id` bằng danh tính của unit | `wrong_unit` |
| 8 | Quy tắc số thứ tự, bên dưới | `replayed` |
| 9 | Kiểm tra theo kind: `edge-config-check` cho cấu hình và policy (policy được kiểm tra theo cấu hình đang active); với mỗi artifact của manifest chưa được cài: tải, kích thước, SHA-256, quy tắc archive | `validation_failed`, `artifact_too_large`, `artifact_size_mismatch`, `artifact_digest_mismatch` |
| 10 | Cài, chuyển, self-check; tự động rollback cục bộ khi lỗi (tài liệu 11 mục 10) | Alarm `ROLLBACK_DONE` |

**Quy tắc số thứ tự** (**PROPOSED**).

1. Device management lấy một `seq` mới mỗi khi lần gán của một kind cho một unit thay đổi, kể cả rollback do operator hoặc do một rollout bị dừng. `seq` tăng nghiêm ngặt theo từng unit và kind; một bộ đếm cho mỗi kind trên toàn bộ hệ thống là đủ. Device management lưu `seq` cùng với lần gán, nên envelope của một lần gán là cùng các byte ở mọi lần pull và ETag ổn định.
2. Unit lưu, theo từng kind, `seq` cao nhất nó đã chấp nhận ở bước 8 và SHA-256 của envelope đó, trên đĩa, ghi trước khi bắt đầu cài.
3. Envelope có `seq` thấp hơn giá trị đã lưu bị từ chối. Envelope có cùng `seq` phải là cùng các byte, nếu không sẽ bị từ chối. Envelope có `seq` cao hơn được xử lý tiếp.
4. Unit chưa lưu gì cho một kind thì chấp nhận mọi `seq`.
5. Rollback là một lần gán mới bình thường, nêu một phiên bản cũ hơn. Khi phiên bản đó vẫn còn trên unit với cùng nội dung, unit chuyển sang nó mà không cần tải. Danh sách `rollback` không có chữ ký của dạng edge không còn tồn tại.
6. Một `seq` cài thất bại (kiểm tra hợp lệ, hoặc self-check kèm tự động rollback) được ghi nhớ và không được cài lại chừng nào Device management còn đưa ra nó.

Điều quy tắc số thứ tự không bao phủ: một server cứ trả lời bằng envelope hiện tại và giấu đi envelope mới hơn. Điều đó đòi hỏi kênh mutual TLS bị phá và nằm ngoài phạm vi của phiên bản 1.

### 5.6 Trust store trên unit

Unit giữ một trust store gồm các khóa công khai Ed25519, được cài lúc đăng ký thiết bị. Mỗi khóa được liệt kê kèm `kid` và các kind envelope mà nó được phép kiểm tra, và chỉ kiểm tra envelope thuộc các kind đó, nhờ vậy chính sách cảnh báo có thể được ký bằng một khóa riêng. Trong lúc xoay vòng khóa, trust store giữ cả khóa cũ và khóa mới. Cách giữ và phê duyệt các khóa ký ở phía trung tâm thuộc thiết kế bảo mật và không được mô tả ở đây.
### 5.7 Conformance vector

| Id | Vector | Kết quả mong đợi trên unit |
|----|--------|----------------------------|
| EN-1 | Envelope của mục 5.3 với test key được phép cho `manifest` | Chữ ký verify được; payload phân tích được |
| EN-2 | EN-1 với một byte payload bị đổi | `bad_signature` |
| EN-3 | EN-1 với `kind` đổi thành `config`, payload giữ nguyên | `bad_signature` (kind được ký) |
| EN-4 | EN-1 lấy từ `/v1/device/config` | `kind_mismatch` |
| EN-5 | EN-1 có thành viên thứ sáu, có thành viên trùng, có dữ liệu sau object | `envelope_malformed`, ba trường hợp |
| EN-6 | EN-1 với `alg` là `ed25519` viết thường | `envelope_malformed` |
| EN-7 | EN-1 với `kid` không có trong trust store | `unknown_kid` |
| EN-8 | EN-1 với trust store chỉ cho phép khóa dùng cho `alert_policy` | `key_not_allowed` |
| EN-9 | Một payload có chữ ký hợp lệ với `edge_id` của unit khác | `wrong_unit` |
| EN-10 | Một payload có chữ ký hợp lệ với một thành viên không biết | `payload_malformed` |
| EN-11 | `seq` 7 được chấp nhận, rồi `seq` 6 | `replayed` |
| EN-12 | `seq` 7 được chấp nhận, rồi đúng các byte đó lần nữa | Chấp nhận, không làm gì |
| EN-13 | `seq` 7 được chấp nhận, rồi `seq` 7 với các byte khác | `replayed` |
| EN-14 | `seq` 8 nêu phiên bản đang active trước `seq` 7 | Rollback không cần tải |
| EN-15 | Một artifact dài hơn `size` một byte; một artifact đúng kích thước nhưng hash khác | `artifact_size_mismatch`; `artifact_digest_mismatch`; không giải nén gì |
| EN-16 | Một tar archive có đường dẫn `..`, có symbolic link | `validation_failed` |
| EN-17 | `If-None-Match` với ETag hiện tại | 304 từ platform |
| EN-18 | Không có gì được gán; unit đã bị thu hồi; serial chứng chỉ khác | 404; 403; 403 |
| EN-19 | `GET /v1/device/artifacts/{sha256}` cho một hash ngoài manifest của unit | 404 |

Phía platform của mỗi vector: signer tạo ra EN-1 đúng từng byte từ test key và payload (Ed25519 là tất định), và handler trả về status đã liệt kê.

## 6. C4: profile chứng chỉ thiết bị và đăng ký

### 6.1 Lựa chọn

Dạng URI của platform. Chứng chỉ phải nêu `edge_id` và `site_id`; cả hai dạng đều làm vậy, với mức an toàn như nhau. Bên cấp lấy tên từ bản ghi tài sản đã được phê duyệt, không bao giờ lấy từ request, và dạng này khớp với các tên khác của hệ thống (`site-safety-envelope-v1`).

### 6.2 Hợp đồng

**Chứng chỉ thiết bị** (leaf):

| Thành phần | Quy tắc | Trạng thái |
|------------|---------|------------|
| Subject common name | `edge_id`. Đây là tên đăng nhập broker và là danh tính trên mọi endpoint mutual TLS | **PROPOSED** (cả hai phía) |
| Subject alternative name | Đúng một URI, `urn:site-safety:edge:{site_id}:{edge_id}`; không có tên DNS, IP hay e-mail | **PROPOSED** |
| Public key | ECDSA P-256. Platform chấp nhận Ed25519; mọi loại khóa khác bị từ chối. Khóa được tạo trên unit và không bao giờ rời khỏi unit | thuật toán **PROPOSED** |
| Extended key usage | Phải có client authentication. **PROPOSED**: chỉ client authentication | **PROPOSED** |
| Thời hạn hiệu lực | Cấu hình bắt buộc của Device management | "cần xác nhận" |
| Serial | Được Device management ghi lại lúc cấp; các device route chỉ chấp nhận serial này | **PROPOSED** |
| Chain | PEM, leaf trước, rồi các intermediate; phải verify được theo root đã cấp trên unit | |

Cách đọc URI, ở cả hai phía: phần văn bản sau prefix `urn:site-safety:edge:` chứa đúng một dấu `:`; phần trước nó là `site_id`, phần sau là `edge_id`; cả hai theo tài liệu 04 mục 2; `edge_id` bằng common name.

**Certificate request:** PKCS#10, một khối PEM `CERTIFICATE REQUEST`, tối đa 16 KiB (**PROPOSED**), chữ ký tự ký hợp lệ, subject common name = `edge_id`, đúng một tên URI bằng URI ở trên, không có tên nào khác.

**Đăng ký thiết bị** diễn ra ở một nơi được kiểm soát trước khi unit được chuyển đi: unit tự tạo khóa và certificate request, một operator phê duyệt request theo bản ghi tài sản, rồi chain đã cấp được cài lên unit. Bản thân giao diện đăng ký không thuộc tài liệu này.
**Các kiểm tra của unit lúc cài**: khóa của chứng chỉ là khóa thiết bị; common name và URI bằng với request; chain verify được tới root đã cấp cho mục đích client authentication.

### 6.3 Conformance vector

| Id | Vector | Kết quả mong đợi |
|----|--------|------------------|
| CP-1 | Certificate request tạo trên unit cho `site-017` và `site-017-edge-02` với một test key P-256 cố định | Bên cấp chấp nhận; sau khi phê duyệt, chứng chỉ được cấp có common name và đúng một URI của mục 6.2 |
| CP-2 | Chứng chỉ của CP-1, do một certificate authority dùng cho test cấp | Unit chấp nhận lúc cài |
| CP-3 | Một chứng chỉ có URI `urn:sitesafety:edge:site-017:site-017-edge-02` | Unit từ chối |
| CP-4 | Một request có tên DNS; có hai URI; có khóa RSA | 400 khi submit |
| CP-5 | Một chứng chỉ có URI nêu `site_id` khác với request | Unit từ chối |
| CP-6 | Một chứng chỉ không có usage client authentication | Unit từ chối |
| CP-7 | Một URI có ba định danh (`a:b:c` sau prefix) | Bị từ chối ở cả hai phía |

## 7. C5: conformance vector và bài kiểm tra nghiệm thu

1. **Một bộ vector** (**PROPOSED**): các vector của mục 3.3, 4.3, 5.7 và 6.3 được giữ dưới dạng tệp (mô tả request và câu trả lời bằng JSON, payload nhị phân, trust store dùng cho test và các test key). Mỗi bản hiện thực giữ một bản sao giống từng byte, được kiểm tra bằng hash trong lượt verify của nó.
2. **Phía trung tâm**: mọi vector có phía trung tâm đều chạy với handler hoặc reader thật.
3. **Phía unit**: mọi vector có phía unit đều chạy với mã client thật. Các stand-in của simulator được dựng từ tài liệu này và phải đạt các kỳ vọng phía trung tâm của cùng các vector, để stand-in không thể lệch khỏi hợp đồng.
4. **Các bài kiểm tra nghiệm thu** mới chỉ chạy với stand-in được đánh dấu "đạt chỉ với stand-in" cho tới khi chúng chạy với các dịch vụ trung tâm thật và broker thật.

## 8. Các mục còn mở

| Số | Mục |
|----|-----|
| 1 | Các giá trị được đánh dấu PROPOSED ở mục 3 đến 6, trước hết là các giới hạn kích thước và giới hạn 24 giờ của `event_unknown` |
| 2 | Cách đưa một trust store mới tới các unit ngoài hiện trường (xoay vòng khóa). Cho tới khi được định nghĩa, trust store cài lúc đăng ký phải chứa sẵn khóa kế tiếp |
| 3 | Gia hạn chứng chỉ trước khi hết hạn, và chính thời hạn hiệu lực ("cần xác nhận"; tài liệu 11 mục 15) |
| 4 | Bản tin health không có trường cho phiên bản cấu hình (tài liệu 04 mục 5), nên một rollout kind `config` không thể được quan sát như rollout của software, model và policy. Một trường tùy chọn mới cần được thêm vào tài liệu 04 trước |

## 9. Tài liệu liên quan

- [02. Edge AI unit](02-edge-ai-unit.md), mục 7.2, 8, 9 và 10
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md), mục 2, 4.2, 5, 6 và 7.2
- [06. Giao diện tích hợp](06-integration-interfaces.md), mục 6
- [11. Giải pháp Edge AI](11-edge-ai-solution.md), mục 2, 6, 10, 13, 14 và 15
- [12. Đặc tả giao diện cho consumer](12-consumer-interface-specification.md), mục 7 (mã hóa payload)
- [Các tệp hợp đồng bản tin](../../proto/sitesafety/v1/)
