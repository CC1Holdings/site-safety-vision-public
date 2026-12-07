# 11. Giải pháp Edge AI

## Mục đích

Tài liệu này là thiết kế phục vụ việc xây dựng Edge AI unit (thiết bị AI tại công trường): thiết bị loại Jetson đặt tại mỗi công trường xây dựng. Tài liệu nêu chính xác những gì Edge AI unit làm, các giao diện, các module nội bộ, trình tự xử lý cho mỗi frame, các đầu ra, các máy trạng thái, cảnh báo tại công trường, cấu hình, giới hạn tài nguyên, hành vi khi lỗi và các bài kiểm tra nghiệm thu mà một bản build edge phải đạt trước khi rollout tới công trường. Tài liệu được viết cho đội kỹ thuật edge và cho những người kiểm thử nghiệm thu bản build edge.

Quan hệ với các tài liệu khác:

- [02. Edge AI unit](02-edge-ai-unit.md) giải thích edge ở mức kiến trúc và nêu lý do. Tài liệu này không nhắc lại các lý do; nó chuyển chúng thành các yêu cầu kiểm thử được và dẫn ngược về đó.
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md) sở hữu mọi hợp đồng bản tin: topic, bản tin phát hiện, sự kiện vi phạm, bản tin health, lệnh, QoS và bố cục SEI. Tài liệu này chỉ liệt kê những gì người triển khai cần nắm nhanh. **Khi có mâu thuẫn về một hợp đồng, tài liệu 04 được ưu tiên.**
- Các ký hiệu (N_cam, n_s, C_edge, B, U_site, F_inf, T_alert, S_det ...) và id yêu cầu (FR-n, QR-n, A-n, C-n) được định nghĩa trong [01. Yêu cầu và giả định](01-requirements-and-assumptions.md). Các nguyên tắc P1 đến P7 nằm trong [00. Tổng quan giải pháp](00-solution-overview.md).

Các yêu cầu trong tài liệu này có id EDGE-xx-nn và dùng từ "phải". Các nhóm: IN đầu vào, VD video, TM thời gian, DT phát hiện, AL cảnh báo, EV sự kiện và bằng chứng, SF store-and-forward, HL health, MG quản lý, SC bảo mật, RS tài nguyên. Mỗi yêu cầu nêu nguồn của nó khi nguồn đó thuộc bộ tài liệu này. Các mục do tài liệu này bổ sung ngoài các tài liệu nguồn được liệt kê ở mục 16.

## 1. Phạm vi

| Edge AI unit làm | Edge AI unit không làm |
|------------------|------------------------|
| Pull luồng chính (và sub-stream nếu dùng cho suy luận hoặc được chuyển tiếp) của từng camera được giao qua RTSP trên LAN công trường | Re-encode video (02 mục 3) |
| Chuyển tiếp luồng H.264 đã encode gốc của từng camera tới Ingest gateway (cổng tiếp nhận video tại trung tâm), theo chiều đi ra | Vẽ bbox, chữ hoặc mặt nạ vào video; luồng burned-in được tạo tại trung tâm |
| Chèn một bản tin SEI mang `ts_capture` vào mọi access unit của luồng chuyển tiếp | Mang kết quả phát hiện trong SEI (tài liệu 04 mục 8.3, phương án C không được dùng) |
| Decode luồng suy luận (sub-stream, do camera gửi ở F_inf; 02 mục 2.1) trên bộ decode phần cứng, phát hiện ở F_inf với suy luận theo batch, theo dõi, áp dụng quy tắc vi phạm | Phục vụ trực tiếp người xem hoặc External consumer (hệ thống bên ngoài nhận video hoặc metadata) |
| Quyết định và phát cảnh báo tại công trường qua các Site alert device (thiết bị cảnh báo tại công trường: còi, đèn chớp, loa), không cần uplink (P7) | Chờ uplink, trung tâm dữ liệu hoặc bước xác minh rồi mới cảnh báo |
| Tạo sự kiện vi phạm kèm bản ghi cảnh báo, và tạo snapshot sạch và clip | Đặt `verification` thành `confirmed` hoặc `rejected` |
| Publish bản tin phát hiện, sự kiện và health qua MQTT; nhận lệnh `alert_ack` | Nhận kết nối đi vào từ internet; mọi kết nối đều theo chiều đi ra (C-2) |
| Đệm sự kiện, bằng chứng, bản tin phát hiện và video khi mất kết nối uplink, và backfill khi phục hồi | Ghi hình lâu dài; Recorder (hệ thống VMS ghi hình tại trung tâm) là nơi lưu bản ghi chính thức |
| Nhận cấu hình, quy tắc, chính sách cảnh báo, model và phần mềm từ Device management service (dịch vụ quản lý thiết bị biên), có rollback cục bộ | Cho phép trung tâm, một External consumer hoặc một lệnh kích hoạt Site alert device (FR-36) |
| Báo cáo health, gồm trạng thái của từng Site alert device | Thay thế việc giám sát, bảo vệ vật lý hay các khóa liên động an toàn đã được chứng nhận (C-10) |

## 2. Bối cảnh và giao diện bên ngoài

```mermaid
flowchart LR
    subgraph SITE["LAN công trường, phân đoạn cô lập"]
        CAM["Camera"]
        SAD["Site alert device"]
        BTN["Nút báo nhận tại công trường"]
        EDGE["Edge AI unit"]
    end
    subgraph DC["Trung tâm dữ liệu, vùng tiếp nhận"]
        ING["Ingest gateway"]
        BUS["Metadata bus, endpoint phía edge"]
        EVU["Event service, endpoint upload bằng chứng"]
        DMS["Device management service, endpoint phía edge"]
    end
    NTP["Nguồn thời gian, cần quyết định"]
    CAM -->|"RTSP pull, luồng chính và sub-stream tùy chọn"| EDGE
    EDGE -->|"ngõ ra rơ-le hoặc lệnh qua LAN công trường"| SAD
    SAD -.->|"polling trạng thái hoặc ngõ vào phản hồi"| EDGE
    BTN -->|"ngõ vào trên Edge AI unit hoặc module rơ-le"| EDGE
    EDGE -->|"push video, chiều đi ra"| ING
    EDGE -->|"MQTT 5 qua TLS, Protocol Buffers, detections, backfill, events/edge, health, log"| BUS
    BUS -->|"topic commands, alert_ack, cùng kết nối"| EDGE
    EDGE -->|"upload snapshot và clip, mutual TLS"| EVU
    EDGE -->|"kéo cấu hình, quy tắc, chính sách, model, phần mềm"| DMS
    EDGE -->|"client NTP"| NTP
```

| Bên kết nối | Chiều | Giao thức | Nội dung | Bên mở kết nối | Khi bên kia không khả dụng |
|-------------|-------|-----------|----------|----------------|----------------------------|
| Camera | Từ camera tới edge | RTSP, thông tin xác thực camera theo từng công trường | Luồng chính H.264; sub-stream cho suy luận, do camera gửi ở F_inf với cùng góc nhìn (02 mục 2.1), và cho chế độ xem grid nếu được chuyển tiếp | Edge | `stream_state` là `down`; kết nối lại với backoff; không có phát hiện hay cảnh báo cho camera đó; các camera khác không bị ảnh hưởng (02 mục 11) |
| Site alert device | Từ edge tới thiết bị cảnh báo; trạng thái gửi ngược lại | Ngõ ra rơ-le (GPIO của Edge AI unit qua bo rơ-le), module rơ-le mạng, hoặc loa mạng (còn mở) | Lệnh điều khiển; trạng thái và phản hồi | Edge | Trạng thái thiết bị là `unreachable` hoặc `fault` trong health; cảnh báo chuyển sang các thiết bị cảnh báo còn lại đã ánh xạ nếu có; sự kiện ghi lại các thiết bị cảnh báo thực sự đã được điều khiển (02 mục 11) |
| Nút báo nhận tại công trường | Từ nút bấm tới edge | Ngõ vào trên Edge AI unit hoặc trên module rơ-le | Báo nhận cảnh báo đang chạy của một vùng | Không phải kết nối | Cảnh báo dừng bằng tự động dừng hoặc bằng báo nhận trong ứng dụng |
| Ingest gateway | Từ edge tới trung tâm | SRT push, edge là bên gọi (khuyến nghị); RTMP qua TLS làm dự phòng | Một luồng cho mỗi camera, H.264 gốc có SEI, MPEG-TS qua SRT; sau khi mất kết nối, một luồng backfill riêng cho mỗi camera kèm khoảng thời gian của nó | Edge | Video vào buffer store-and-forward (lớp E); kết nối lại với backoff, tới cùng địa chỉ hoặc địa chỉ khác |
| Metadata bus (kênh truyền metadata) | Hai chiều trên một kết nối | MQTT 5 qua TLS, xác thực hai chiều; payload Protocol Buffers | Publish bản tin phát hiện, backfill, sự kiện edge, health, bản ghi log; subscribe topic lệnh của chính nó | Edge | Sự kiện và bản ghi log ở lại trong outbox; bản tin phát hiện và video được đệm; health không được đệm (02 mục 8) |
| Event service (dịch vụ quản lý sự kiện vi phạm), endpoint upload bằng chứng | Từ edge tới trung tâm | Mutual TLS; giao thức upload sẽ được đặt trong đặc tả giao diện; endpoint nằm trong vùng tiếp nhận | Snapshot (JPEG) và clip cho mỗi sự kiện | Edge | Snapshot (lớp B) và clip (lớp C) được đệm và upload khi phục hồi |
| Device management service | Edge kéo từ trung tâm | Mutual TLS | Cấu hình, quy tắc, chính sách cảnh báo, model, software image có chữ ký | Edge | Edge AI unit tiếp tục chạy các phiên bản đã áp dụng gần nhất |
| Nguồn thời gian | Từ edge tới nguồn | NTP | Thời gian | Edge | `clock_synced` false; cảnh báo không bị ảnh hưởng (02 mục 4.2) |

| ID | Yêu cầu | Nguồn |
|----|---------|-------|
| EDGE-IN-01 | Edge AI unit phải pull luồng chính của từng camera được giao bằng một session RTSP trên LAN công trường, để camera không bị yêu cầu cấp bản sao thứ hai. | 02 mục 1 R1, mục 2 bước 1 |
| EDGE-IN-02 | Khi cấu hình của một camera đặt sub-stream của nó là được chuyển tiếp, Edge AI unit phải pull sub-stream đó và chuyển tiếp liên tục thành một luồng riêng, không decode hay re-encode, với SEI được chèn như với luồng chính (EDGE-VD-03, TM-02). Ở phiên bản 1, việc chuyển tiếp là luôn luôn hoặc không bao giờ theo từng camera; không có bản tin điều khiển theo yêu cầu. Khi cấu hình của một camera đặt suy luận trên sub-stream, Edge AI unit phải pull sub-stream liên tục và cấp nó cho bộ decode, dù sub-stream có được chuyển tiếp hay không. | 02 các mục 2 bước 1, 2.1, 10 |
| EDGE-IN-03 | Edge AI unit phải đặt `stream_state` của camera thành `down` khi RTSP lỗi hoặc không có frame nào đến trong một timeout (cần đặt), kết nối lại với backoff, và giữ mọi camera khác tiếp tục chạy. | 02 mục 11 |
| EDGE-IN-04 | Cùng các gói đã encode của luồng chính phải được cấp cho bộ chuyển tiếp video và ring buffer trước sự kiện, không thay đổi. Bộ decode phải nhận luồng suy luận (sub-stream, hoặc luồng chính khi camera được cấu hình như vậy) và, cho snapshot, các keyframe của luồng chính; luồng chính không được decode trên đường xử lý frame khi suy luận chạy trên sub-stream. | 02 mục 2 bước 2, mục 2.1 |
| EDGE-IN-05 | Edge AI unit phải chấp nhận báo nhận từ một nút bấm tại công trường nối vào ngõ vào của Edge AI unit hoặc của module rơ-le, không phụ thuộc vào uplink. | 02 mục 5.6; FR-31 |

## 3. Các module nội bộ

Tên module theo tài liệu 02 mục 2 ở những chỗ tài liệu đó đã đặt tên. Các tên mà tài liệu 02 không dùng (dịch vụ đồng hồ, bộ báo cáo health, agent quản lý, watchdog, session MQTT) là một phần của thiết kế (mục 16).

```mermaid
flowchart LR
    CAM["Camera"] --> RX["Bộ nhận luồng"]
    CLK["Dịch vụ đồng hồ"] -.->|"điểm neo, ts_capture"| RX
    RX --> FWD["Bộ chuyển tiếp video, có bộ chèn SEI và giữ chuyển tiếp tùy chọn"]
    RX --> RING["Ring buffer trước sự kiện"]
    RX --> DEC["Bộ decode"]
    DEC -->|"frame ở F_inf"| DET["Bộ phát hiện"]
    DET --> TRK["Bộ theo dõi"]
    TRK --> RULES["Bộ xử lý quy tắc vi phạm"]
    RULES --> ALERT["Bộ điều khiển cảnh báo"]
    ALERT --> SAD["Các Site alert device"]
    RULES --> META["Bộ dựng bản tin phát hiện"]
    RULES --> EVT["Bộ dựng sự kiện có outbox"]
    ALERT -->|"bản ghi cảnh báo"| EVT
    EVT --> EVID["Bộ dựng bằng chứng"]
    RING --> EVID
    DEC -->|"keyframe luồng chính đã decode cho snapshot"| EVID
    META --> MQ["Session MQTT"]
    EVT --> MQ
    HLTH["Bộ báo cáo health"] --> MQ
    MQ -->|"alert_ack"| ALERT
    FWD --> UP["Site uplink"]
    MQ --> UP
    EVID --> UP
    FWD -.-> SF["Buffer store-and-forward"]
    MQ -.-> SF
    EVID -.-> SF
    MGMT["Agent quản lý"] -.->|"cấu hình, quy tắc, chính sách, model"| RULES
    WD["Watchdog"] -.-> RX
```

| Module | Trách nhiệm | Đầu vào | Đầu ra | Mức ưu tiên | Trạng thái lưu giữ | Khi lỗi |
|--------|-------------|---------|--------|-------------|--------------------|---------|
| Bộ nhận luồng | Một session RTSP cho mỗi luồng; tách gói tới bộ chuyển tiếp, ring buffer và bộ decode | RTSP từ camera | Gói đã encode kèm `ts_capture` từ dịch vụ đồng hồ | Cao (cấp dữ liệu cho đường cảnh báo) | Trạng thái session, `stream_state`, thời điểm của frame cuối | Kết nối lại với backoff; `down` trong health; đặt lại điểm neo khi kết nối lại |
| Bộ chuyển tiếp video (bộ chèn SEI, giữ chuyển tiếp tùy chọn) | Phân tích đến ranh giới access unit, chèn SEI, đổi container nếu cần, push tới Ingest gateway, giữ trong một khoảng thời gian cố định nếu có cấu hình | Gói đã encode, `ts_capture` | Luồng đi ra cho mỗi camera; dữ liệu lớp E vào buffer khi uplink mất | Dưới đường cảnh báo; trên suy luận của các camera ưu tiên thấp (02 mục 11) | Session push, bộ đếm lỗi chèn, hàng đợi giữ (kích thước khoảng `B x hold time`) | Chèn SEI lỗi: chuyển tiếp không có SEI, báo động; push lỗi: đệm, kết nối lại |
| Ring buffer trước sự kiện | Giữ các gói đã encode của khoảng `pre` cộng một khoảng keyframe gần nhất cho mỗi camera | Gói đã encode | Gói cho clip | Bình thường | Một ring cho mỗi camera, khoảng `B x (pre + keyframe interval)` | Không tạo được clip; sự kiện vẫn được publish |
| Bộ decode | Decode luồng suy luận trên bộ decode phần cứng và scale frame về kích thước đầu vào của model bằng phần cứng; chuyển frame cho bộ phát hiện ở F_inf; decode theo yêu cầu một keyframe luồng chính cho snapshot (02 mục 2.1) | Gói đã encode của luồng suy luận; keyframe luồng chính | Frame đã decode | Cao với các camera được suy luận | Context của bộ decode cho từng luồng suy luận | Khởi động lại việc decode luồng; tốc độ suy luận giảm thể hiện trong `inference_fps` |
| Bộ phát hiện | Chạy model trên các batch gồm frame của nhiều camera, mỗi frame chờ không quá hạn chờ batch; lớp, độ tin cậy và bbox | Frame đã decode | Đối tượng trên mỗi frame được suy luận | Cao; khi quá tải, trước tiên hạ F_inf xuống mức sàn, rồi bỏ suy luận theo từng camera ưu tiên thấp | Model engine đã nạp và danh sách lớp | Watchdog khởi động lại; báo động cạn bộ nhớ |
| Bộ theo dõi | Gán `track_id` ổn định khi đối tượng còn hiển thị | Đối tượng | Đối tượng được theo dõi | Cao | Các track theo từng camera; đặt lại khi pipeline khởi động lại | Khởi động lại làm đặt lại các track; sự kiện đang mở được đóng do mất track (mục 16) |
| Bộ xử lý quy tắc vi phạm | Áp dụng vùng, thiết bị bảo hộ bắt buộc, ngưỡng độ tin cậy, thời gian duy trì tối thiểu; đặt `flags`; kích hoạt quy tắc | Đối tượng được theo dõi, quy tắc | Cờ trên mỗi đối tượng; quy tắc kích hoạt, hết kích hoạt | Cao | Bộ đếm thời gian duy trì theo từng track và quy tắc; bộ định thời hold-off | Khởi động lại làm đặt lại các bộ đếm |
| Bộ điều khiển cảnh báo | Áp dụng chính sách cảnh báo, điều khiển Site alert device, xử lý báo nhận và tự động dừng, chạy tự kiểm tra, polling trạng thái thiết bị | Quy tắc kích hoạt, chính sách, ngõ vào nút bấm, `alert_ack` | Điều khiển thiết bị cảnh báo; bản ghi cảnh báo; trạng thái thiết bị | Cao nhất; process riêng hoặc thread ưu tiên cao với phần CPU dành riêng (02 mục 5.1) | Cảnh báo đang chạy, cooldown theo track và vùng, chính sách đang dùng và chính sách trước đó, trạng thái thiết bị, `last_test_ts`, log báo nhận cục bộ | Watchdog khởi động lại; các ngõ ra được đặt về tắt khi khởi động (mục 16) |
| Bộ dựng bản tin phát hiện | Dựng một bản tin phát hiện cho mỗi frame được suy luận; quy đổi bbox về toàn bộ frame nguồn | Đối tượng được theo dõi kèm cờ | Bản tin phát hiện tới session MQTT; lớp D vào buffer khi mất kết nối | Trên video live; hàng đợi có giới hạn bỏ bản tin cũ nhất (04 mục 7.2) | `frame_seq` theo từng camera; hàng đợi gửi nhỏ, có giới hạn | Bỏ bản tin cũ nhất khi hàng đợi đầy |
| Bộ dựng sự kiện có outbox | Mở, cập nhật, đóng sự kiện vi phạm; ghi mỗi lần publish vào outbox bền vững trước khi publish | Quy tắc kích hoạt và hết kích hoạt, bản ghi cảnh báo, báo nhận | Các lần publish sự kiện trên `events/edge` (lớp A), yêu cầu bằng chứng | Trên mọi việc publish, trừ đường cảnh báo; sự kiện không bao giờ bị hy sinh | Sự kiện đang mở, `rev`, outbox trên đĩa | Outbox vẫn còn sau khi khởi động lại; việc publish tiếp tục từ đó |
| Bộ dựng bằng chứng | Snapshot từ keyframe luồng chính gần `ts_start` nhất, decode theo yêu cầu, hoặc frame sub-stream khi được cấu hình (JPEG); clip từ `ts_start - pre` đến `ts_start + post` lấy từ ring buffer, không re-encode | Yêu cầu bằng chứng, ring buffer, frame đã decode | Upload snapshot và clip; lớp B và C vào buffer | Bình thường | Các upload đang chờ | Thử lại; đệm khi mất uplink |
| Session MQTT | Một kết nối MQTT 5 qua TLS đi ra, có last-will; publish bản tin phát hiện, backfill, sự kiện edge, health, bản ghi log; chỉ subscribe topic lệnh của chính nó | Bản tin | Các lần publish; `alert_ack` tới bộ điều khiển cảnh báo | Theo mức ưu tiên của từng bên gửi | Session bền vững cho lệnh | Kết nối lại với backoff; sự kiện chờ trong outbox |
| Buffer store-and-forward | Giữ lớp A đến E trên đĩa khi mất kết nối; bỏ theo thứ tự lớp khi đầy; điều khiển thứ tự phục hồi và tốc độ backfill | Dữ liệu không gửi được | Các lần publish và upload khi phục hồi | Thấp nhất (backfill bị bỏ trước tiên) | Các mục đã đệm, bản tóm tắt đợt mất kết nối | Đĩa đầy: bỏ theo thứ tự lớp, báo động; không bao giờ chặn pipeline live hay đường cảnh báo |
| Bộ báo cáo health | Publish health theo chu kỳ cố định và khi trạng thái thay đổi | Trạng thái của mọi module | Bản tin health | Bình thường | Trạng thái đã publish gần nhất, các báo động đang hoạt động | Thiếu health sẽ phát báo động "edge unreachable" tại trung tâm |
| Agent quản lý | Kéo về, xác minh chữ ký, xác thực, chuẩn bị, kích hoạt và rollback cấu hình, quy tắc, chính sách, model và phần mềm | Gói từ Device management service | Các phiên bản đang dùng; kết quả tự kiểm tra | Bình thường | Phiên bản đang dùng và phiên bản trước của từng hạng mục | Tự kiểm tra thất bại: tự động rollback cục bộ |
| Dịch vụ đồng hồ | Client NTP; điểm neo theo từng luồng; `ts_capture`; kiểm tra điểm neo; xử lý nhảy đồng hồ | NTP, timestamp RTP | `ts_capture`, `clock_synced`, độ lệch | Cao (mọi frame) | Điểm neo theo từng luồng, độ lệch | `clock_synced` false; cảnh báo không bị ảnh hưởng |
| Watchdog | Khởi động lại pipeline và Edge AI unit khi chúng ngừng | Tình trạng hoạt động của các module | Khởi động lại, báo động | Độc lập | Số lần khởi động lại | Watchdog phần cứng khởi động lại Edge AI unit |

## 4. Xử lý cho mỗi frame

```mermaid
sequenceDiagram
    participant CAM as Camera
    participant RX as Bộ nhận luồng
    participant CLK as Dịch vụ đồng hồ
    participant FWD as Bộ chuyển tiếp video
    participant DEC as Bộ decode
    participant DET as Bộ phát hiện và bộ theo dõi
    participant RUL as Bộ xử lý quy tắc
    participant ALR as Bộ điều khiển cảnh báo
    participant MSG as Bộ dựng bản tin phát hiện
    participant EVT as Bộ dựng sự kiện
    participant ING as Ingest gateway
    participant BUS as Metadata bus
    CAM->>RX: các gói RTP của một access unit
    RX->>CLK: rtp_ts
    CLK-->>RX: ts_capture từ điểm neo của luồng
    RX->>FWD: gói và ts_capture
    FWD->>FWD: chèn SEI mang ts_capture, giữ nếu có cấu hình
    FWD->>ING: push access unit, chiều đi ra
    RX->>DEC: gói của luồng suy luận (sub-stream ở F_inf)
    opt Frame được chọn ở F_inf
        DEC->>DET: frame đã decode
        DET->>RUL: đối tượng được theo dõi
        opt Quy tắc giữ đủ thời gian duy trì tối thiểu
            RUL->>ALR: quy tắc kích hoạt, track, quy tắc, vùng
            ALR->>ALR: kiểm tra chính sách, điều khiển Site alert device
        end
        RUL->>MSG: đối tượng kèm cờ
        MSG->>BUS: bản tin phát hiện, QoS 0
        opt Quy tắc kích hoạt, hết kích hoạt, hoặc cảnh báo thay đổi
            RUL->>EVT: mở hoặc cập nhật sự kiện
            ALR->>EVT: bản ghi cảnh báo
            EVT->>EVT: ghi vào outbox
            EVT->>BUS: sự kiện trên events/edge, QoS 1
        end
    end
```

| Bước | Mọi frame | Chỉ frame được suy luận |
|------|-----------|-------------------------|
| Nhận gói, gán `ts_capture` | Có | |
| Sao chép gói vào ring buffer | Có | |
| Chèn SEI, chuyển tiếp (hoặc đệm thành lớp E) | Có | |
| Decode | Luồng suy luận: mọi frame trên bộ decode phần cứng (camera gửi sub-stream ở F_inf, 02 mục 2.1). Luồng chính: không decode, trừ một keyframe cho mỗi snapshot | Có |
| Phát hiện, theo dõi, đánh giá quy tắc | | Có |
| Publish bản tin phát hiện | | Có, kể cả bản tin rỗng |
| Cảnh báo, mở hoặc cập nhật sự kiện | | Chỉ khi một quy tắc kích hoạt, hết kích hoạt, hoặc cảnh báo thay đổi |

| ID | Yêu cầu | Nguồn |
|----|---------|-------|
| EDGE-VD-01 | Video chuyển tiếp phải là luồng H.264 đã encode gốc của camera. Edge AI unit không được decode rồi re-encode luồng này. Được phép đổi container (ví dụ RTP sang MPEG-TS cho SRT). | 02 mục 3; P2 |
| EDGE-VD-02 | Edge AI unit không được vẽ bbox, chữ hay mặt nạ vào video chuyển tiếp. | 02 mục 3; P5 |
| EDGE-VD-03 | Edge AI unit phải chèn vào mỗi access unit của mọi luồng chuyển tiếp, gồm luồng chính và sub-stream được chuyển tiếp, dù được suy luận hay không, một bản tin SEI loại user data unregistered (payload type 5) mang `ts_capture` của frame đó; trên luồng được suy luận, đây là cùng giá trị với trong bản tin phát hiện của frame đó. Khi suy luận chạy trên sub-stream, bản tin phát hiện mang `ts_capture` của frame sub-stream trên cùng đồng hồ edge, và client khớp nó với các frame luồng chính theo `ts_capture` (04 mục 8.1). | 02 các mục 2.1, 3; 04 mục 8.2 |
| EDGE-VD-04 | Edge AI unit phải push từng luồng theo chiều đi ra tới Ingest gateway bằng phương thức truyền đã chọn, dùng thông tin xác thực gắn với chính thiết bị. | 02 mục 2 bước 8 |
| EDGE-VD-05 | Thời gian giữ chuyển tiếp mặc định phải bằng 0. Khi được cấu hình, nó phải là một độ trễ cố định cho mỗi Edge AI unit, không bao giờ được chờ một bản tin phát hiện, và không được làm trễ đường cảnh báo. | 02 mục 3 |
| EDGE-VD-06 | Nếu chèn SEI thất bại trên một luồng, Edge AI unit vẫn phải chuyển tiếp video không có SEI, đếm lỗi và phát báo động; phát hiện và cảnh báo không được bị ảnh hưởng. | 02 mục 11 |
| EDGE-VD-07 | Tải suy luận không được gây rớt frame hoặc trễ frame trong video chuyển tiếp vượt quá giới hạn benchmark (cần đặt). | 02 mục 6.1 |
| EDGE-DT-01 | Edge AI unit phải decode luồng suy luận (mặc định là sub-stream của camera, do camera gửi ở F_inf) và chạy phát hiện ở F_inf cho mỗi camera, và báo tốc độ đạt được dưới dạng `inference_fps`. | 02 mục 1 R3, mục 2.1; 04 mục 5 |
| EDGE-DT-02 | Bộ theo dõi phải giữ `track_id` ổn định khi đối tượng còn hiển thị và duy nhất theo camera cho đến khi pipeline khởi động lại. | 02 mục 1 R4; 04 mục 3 |
| EDGE-DT-03 | Edge AI unit phải publish một bản tin phát hiện cho mỗi frame được suy luận, kể cả frame không có đối tượng, mỗi lần publish MQTT một bản tin, QoS 0, trên `site/{site_id}/cam/{camera_id}/detections`. | 04 các mục 2, 3, 7.2 |
| EDGE-DT-04 | Bbox phải được chuẩn hóa 0..1 theo toàn bộ frame nguồn, gốc ở góc trên bên trái; nếu suy luận chạy trên ảnh đã đổi kích thước hoặc đã cắt, Edge AI unit phải quy đổi ngược bbox trước khi publish. Khi truyền, bbox được mã hóa như định nghĩa ở 04 mục 6 (đề xuất dùng số nguyên 16 bit đã chuẩn hóa). Khi suy luận chạy trên sub-stream, sub-stream phải có cùng góc nhìn với luồng chính (kiểm tra khi nghiệm thu lắp đặt), để bbox áp dụng cho cả hai. | 04 mục 3; 02 mục 2.1 |
| EDGE-DT-05 | `frame_seq` phải tăng 1 cho mỗi bản tin của mỗi camera và đặt lại khi pipeline khởi động lại. | 04 mục 3 |
| EDGE-DT-06 | Bản tin phát hiện live phải dùng một hàng đợi gửi nhỏ, có giới hạn, bỏ bản tin cũ nhất khi đầy. | 04 mục 7.2 |
| EDGE-DT-07 | Edge AI unit phải decode các luồng suy luận trên bộ decode video phần cứng của module và có thể chạy bộ phát hiện trên các batch gồm frame của nhiều camera; một frame không được chờ batch lâu hơn hạn chờ batch đã cấu hình (cần đặt, dưới 1 / F_inf), và mỗi camera góp nhiều nhất một frame cho mỗi batch. | 02 các mục 2.1, 6 |
| EDGE-DT-07 | Không thao tác nào của người xem hay consumer tại trung tâm được làm thay đổi công việc trên Edge AI unit. | P1 |

## 5. Thời gian

**Quy tắc một đồng hồ.** Edge AI unit gán `ts_capture` trong bản tin phát hiện, trong SEI và trong timing của video chuyển tiếp từ một đồng hồ, đồng hồ edge, và một điểm neo cho mỗi luồng (02 mục 4, QR-12). Khi đó lỗi đồng hồ edge đồng đều làm lệch video và metadata cùng lúc: overlay vẫn khớp và chỉ có thời gian tuyệt đối bị sai.

**Cách gán (nguồn B, mặc định).** Khi luồng bắt đầu và sau mỗi lần kết nối lại, dịch vụ đồng hồ ghi lại điểm neo (timestamp RTP của frame đầu tiên, giờ thực (wall-clock) của edge). Với mỗi frame: `ts_capture = anchor_wallclock + (rtp_ts - anchor_rtp_ts) / clock_rate - camera_offset`. `camera_offset` loại bỏ độ trễ encode của camera và độ trễ LAN, và cần đo cho từng model camera. Nguồn A (đồng hồ camera qua RTCP sender report) cần kiểm chứng ở prototype theo từng model camera (02 mục 4.1).

**SEI.** Bố cục nằm trong [tài liệu 04, mục 8.2](04-detection-metadata-and-overlay.md): UUID (16 byte, giá trị sẽ được cấp), phiên bản (1 byte, `1`), `ts_capture` (8 byte, UTC epoch mili giây, số nguyên 64 bit không dấu, big-endian). Bố cục cuối cùng được chốt trong đặc tả giao diện.

**Lỗi đồng hồ.**

| Tình huống | Hành vi của Edge AI unit |
|------------|----------------------|
| Độ lệch nhỏ | Chấp nhận |
| Độ lệch vượt ngưỡng (cần đặt) | `clock_synced` false trong health; sự kiện vẫn được tạo |
| Nhảy đồng hồ (NTP sửa một lỗi lớn cùng lúc) | Đặt lại điểm neo trên mọi luồng; ghi log độ lớn bước nhảy; không sắp xếp lại các bản tin đã gửi |
| Điểm neo trôi so với đồng hồ edge vượt ngưỡng (cần đặt) | Đặt lại điểm neo; cảnh báo health |
| Trước lần đồng bộ đầu tiên sau khi khởi động | Chờ hoặc publish: chọn trong thiết kế chi tiết (còn mở, mục 15) |

| ID | Yêu cầu | Nguồn |
|----|---------|-------|
| EDGE-TM-01 | `ts_capture` trong bản tin phát hiện, sự kiện (`ts_start`, `ts_end`), SEI và timing của video chuyển tiếp phải lấy từ một đồng hồ edge và một điểm neo cho mỗi luồng. | 02 mục 4; 04 mục 8.2; QR-12 |
| EDGE-TM-02 | Cách gán mặc định phải là nguồn B, với điểm neo theo từng luồng được ghi khi luồng bắt đầu và sau mỗi lần kết nối lại; khoảng cách giữa các frame phải lấy từ timestamp RTP, không lấy từ thời điểm gói đến. Một sub-stream được chuyển tiếp có điểm neo riêng trên cùng đồng hồ edge; chênh lệch thời điểm ghi hình giữa luồng chính và sub-stream được đo trong prototype. | 02 mục 4.1 |
| EDGE-TM-03 | Edge AI unit phải định kỳ so sánh mỗi điểm neo với đồng hồ edge và đặt lại nó khi vượt ngưỡng (cần đặt), báo mã báo động `ANCHOR_RESET` trong `alarms` của health. | 02 mục 4.1 |
| EDGE-TM-04 | Khi đồng hồ nhảy, Edge AI unit phải đặt lại điểm neo trên mọi luồng, ghi log độ lớn bước nhảy và không sắp xếp lại các bản tin đã gửi. | 02 mục 4.2 |
| EDGE-TM-05 | Edge AI unit phải chạy client NTP và báo `clock_synced` trong health. | 02 mục 4.2; 04 mục 5 |
| EDGE-TM-06 | Cảnh báo không bao giờ được chờ đồng bộ đồng hồ. | 02 mục 4.2 |

## 6. Đầu ra

| Đầu ra | Khi nào tạo | Tần suất | Bảo đảm chuyển giao | Topic hoặc kênh | Định nghĩa tại |
|--------|-------------|----------|---------------------|-----------------|----------------|
| Bản tin phát hiện | Mọi frame được suy luận | F_inf cho mỗi camera | Best effort, QoS 0, hàng đợi có giới hạn | `site/{site_id}/cam/{camera_id}/detections` | 04 mục 3 |
| Bản tin phát hiện backfill | Sau khi mất kết nối, từ lớp D | Giới hạn tốc độ theo từng Edge AI unit (EDGE-SF-05) | Được giữ trong phạm vi dung lượng buffer | `site/{site_id}/cam/{camera_id}/detections/backfill` | 04 các mục 2, 7.2; 02 mục 8 |
| Sự kiện vi phạm | Khi tạo, khi kết thúc, mỗi khi `alert` hoặc `track_ids` thay đổi | Theo tần suất sự kiện | Không được mất; outbox, QoS 1, xóa sau khi broker báo nhận | `site/{site_id}/cam/{camera_id}/events/edge` | 04 các mục 2, 4, 7.2 |
| Bản tin health | Chu kỳ cố định (cần đặt) và khi trạng thái thay đổi | Một bản tin mỗi chu kỳ | Best effort, QoS 0, retained; last-will trên kết nối | `site/{site_id}/edge/{edge_id}/health` | 04 mục 5; 02 mục 9 |
| Bản ghi log của edge | Mỗi lần kiểm tra thiết bị cảnh báo, theo lịch hoặc được khởi động tại công trường | Theo tần suất kiểm tra | Không được mất; outbox, QoS 1 | `site/{site_id}/edge/{edge_id}/log` | 04 mục 5.1 |
| SEI | Mọi access unit của mọi luồng chuyển tiếp | Tốc độ frame; khoảng 30 byte mỗi frame, khoảng 6 kbit/s mỗi camera ở 25 frame mỗi giây (ước tính) | Đi cùng video | Bên trong luồng H.264 chuyển tiếp | 04 mục 8.2 |
| Snapshot | Một lần cho mỗi sự kiện, tại hoặc gần `ts_start` | Theo tần suất sự kiện | Được đệm thành lớp B cho đến khi upload xong | Endpoint upload bằng chứng của Event service | 02 mục 7.2 |
| Clip | Một lần cho mỗi sự kiện, từ `ts_start - pre` đến `ts_start + post` | Theo tần suất sự kiện | Được đệm thành lớp C cho đến khi upload xong | Endpoint upload bằng chứng của Event service | 02 mục 7.2 |
| Video chuyển tiếp | Liên tục cho mỗi camera | B cho mỗi camera, cộng sub-stream nếu được chuyển tiếp | Push live; backfill lớp E cho các khoảng trống dưới dạng một luồng backfill riêng cho mỗi camera | Push tới Ingest gateway | 02 mục 3 |

Đầu vào từ trung tâm: lệnh `alert_ack` (các trường `v`, `cmd`, `event_id`, `by`, `ts`; Protocol Buffers, 04 mục 6), QoS 1 kèm thời hạn hết hạn của bản tin (message expiry), trên `site/{site_id}/edge/{edge_id}/commands` (04 mục 4.2).

Các trường edge phải điền (kiểu, phạm vi giá trị và quy tắc nằm trong tài liệu 04):

- **Bản tin phát hiện:** `v`, `site_id`, `camera_id`, `ts_capture`, `frame_seq`, `w`, `h`, `objects[]` gồm `track_id`, `cls`, `conf`, `bbox`, `flags`.
- **Sự kiện vi phạm:** `v`, `event_id`, `rev`, `site_id`, `camera_id`, `rule`, `severity`, `ts_start`, `ts_end`, `track_ids`, `zone_id` (với quy tắc có vùng), `model_version`, `snapshot_ref` và `clip_ref` (luôn là `null` từ Edge AI unit; Event service đặt chúng sau khi đã lưu các upload), `verification` (chỉ `pending` hoặc `not_required`), và `alert` gồm `raised`, `ts_alert`, `action`, `devices`, `ack` (`ts`, `by`) và, khi áp dụng, `ts_stop`, `stop_reason`, `suppressed_by`, hoặc không có đối tượng `alert` khi chính sách chọn `none`.
- **Bản tin health:** `v`, `edge_id`, `site_id`, `ts`, `cameras[]` gồm `camera_id`, `stream_state`, `inference_fps`, `last_frame_ts`; `alert_devices[]` gồm `id`, `state`, `last_test_ts`; `temperature_c`, `buffer_backlog_s`, `uplink_state`, `last_outage` (`ts_start`, `ts_end`, `bytes_buffered`, `bytes_dropped`, hoặc `null`), `clock_synced`, `sw_version`, `model_version`, `alert_policy_version`; khi có, các trường tùy chọn `clock_offset_ms`, `cpu_pct`, `gpu_pct`, `mem_pct`, `disk_free_bytes`, `throttled`, `buffer_backlog_bytes`, `buffer_oldest_age_s`, `cameras[].dropped_frames`, và `alarms` chứa các mã báo động đang hoạt động (04 mục 5). Tài liệu 02 mục 9 đề xuất thêm các trường (hạng phần cứng, phiên bản bộ quy tắc và cấu hình, trạng thái bộ chuyển tiếp); chúng không có trong schema phiên bản 1 và chỉ được thêm qua tài liệu 04 (thay đổi mang tính bổ sung, 04 mục 6).
- **Bản ghi log của edge:** `v`, `edge_id`, `ts`, `kind` (`alert_test`), `device_id`, `result`, `trigger` (04 mục 5.1).

| ID | Yêu cầu | Nguồn |
|----|---------|-------|
| EDGE-EV-01 | Edge AI unit phải mở một sự kiện vi phạm khi điều kiện của một quy tắc đúng trên một đối tượng được theo dõi trong thời gian duy trì tối thiểu của quy tắc, cùng thời điểm cảnh báo được đánh giá, với `event_id` được tạo trên Edge AI unit và `ts_start` bằng `ts_capture` của frame đầu tiên mà điều kiện đúng. | 02 mục 7.1; 04 mục 4 |
| EDGE-EV-02 | Mỗi lần publish phải mang đầy đủ sự kiện với `rev` được tăng; việc publish phải diễn ra ít nhất khi tạo và khi kết thúc, và mỗi khi `alert` hoặc `track_ids` thay đổi. | 04 mục 4; 02 mục 7.1 |
| EDGE-EV-03 | Mỗi lần publish sự kiện phải được ghi vào một outbox bền vững trước khi publish với QoS 1 và chỉ bị xóa sau khi broker báo nhận. | 04 mục 7.2 |
| EDGE-EV-04 | Edge AI unit phải đặt `verification` là `pending` cho các quy tắc nằm trong danh sách xác minh và `not_required` cho các quy tắc còn lại, và không bao giờ được đặt `confirmed` hay `rejected`. | 04 mục 4; 05 mục 8 |
| EDGE-EV-05 | Khi chính sách chọn hành động `none`, sự kiện không được mang đối tượng `alert`; khi một hành động đã được chọn nhưng bị chặn, `alert.raised` phải là `false`, `ts_alert` là null, `devices` rỗng và `alert.suppressed_by` được đặt. | 04 mục 4 |
| EDGE-EV-06 | Edge AI unit phải đặt `ts_end` khi điều kiện đã dừng trong suốt khoảng hold-off của quy tắc hoặc khi mất track. | 02 mục 7.1 |
| EDGE-EV-07 | Edge AI unit không được mở sự kiện mới cho cùng quy tắc trên cùng track trong thời gian cooldown của quy tắc. | 02 mục 7.1 |
| EDGE-EV-08 | Edge AI unit phải tạo một snapshot sạch (không có bbox) tại hoặc gần `ts_start` từ keyframe luồng chính gần `ts_start` nhất, decode theo yêu cầu (hoặc, khi được cấu hình, frame sub-stream đã decode gần `ts_start` nhất), encode thành JPEG, tính mã băm mật mã của nó trên Edge AI unit và upload cả hai lên Event service. | 02 mục 7.2; FR-12 |
| EDGE-EV-09 | Edge AI unit phải cắt clip từ `ts_start - pre` đến `ts_start + post` từ luồng đã encode mà không re-encode, bắt đầu ở một keyframe, tính mã băm mật mã của nó trên Edge AI unit và upload cả hai lên Event service. | 02 mục 7.2; FR-12 |
| EDGE-EV-10 | Mỗi lần publish sự kiện phải mang `model_version`, là phiên bản model phát hiện và danh sách lớp đã tạo ra sự kiện, và phải mang `snapshot_ref` và `clip_ref` có giá trị `null`. | 04 mục 4 |
| EDGE-HL-01 | Edge AI unit phải publish health trên topic health của nó theo chu kỳ cố định (cần đặt) và khi trạng thái thay đổi, QoS 0 với cờ retained. | 02 mục 9; 04 các mục 5, 7.2 |
| EDGE-HL-02 | Mỗi bản tin health phải chứa mọi trường mà tài liệu 04 mục 5 đánh dấu là bắt buộc, kể cả `uplink_state` và `last_outage`. | 04 mục 5; FR-25 |
| EDGE-HL-03 | Kết nối MQTT phải mang một bản tin last-will để trung tâm biết về các lần ngắt kết nối không bình thường. | 02 mục 9 |
| EDGE-HL-04 | Mọi Site alert device do Edge AI unit điều khiển phải xuất hiện trong `alert_devices` với `state` là `ok`, `unreachable` hoặc `fault`, kèm `last_test_ts`. | 02 mục 5.9; FR-34; FR-35 |

## 7. Máy trạng thái

### 7.1 Trạng thái luồng camera

Các trạng thái là các giá trị của `stream_state` (04 mục 5).

```mermaid
stateDiagram-v2
    state "down" as DOWN
    state "ok" as OK
    state "degraded" as DEG
    [*] --> DOWN
    DOWN --> OK: session RTSP hoạt động, frame đang đến, đã đặt điểm neo
    OK --> DEG: có lỗi hoặc khoảng trống
    DEG --> OK: hết lỗi và khoảng trống
    OK --> DOWN: RTSP lỗi hoặc không có frame trong timeout
    DEG --> DOWN: RTSP lỗi hoặc không có frame trong timeout
    DOWN --> DOWN: kết nối lại với backoff
```

Khi camera ở trạng thái `down`, nó không tạo phát hiện và không tạo cảnh báo. Mỗi lần chuyển từ `down` sang `ok`, điểm neo được ghi lại (EDGE-TM-02).

### 7.2 Vòng đời sự kiện vi phạm

```mermaid
stateDiagram-v2
    state "Ứng viên, đang đếm thời gian duy trì" as CAND
    state "Đang mở, ts_end null" as OPEN
    state "Đã đóng, ts_end đã đặt" as CLOSED
    state "Bị chặn do cooldown sự kiện" as COOL
    [*] --> CAND: điều kiện quy tắc trên một track
    CAND --> [*]: điều kiện hết trước thời gian duy trì tối thiểu
    CAND --> OPEN: đạt thời gian duy trì tối thiểu, cảnh báo được đánh giá, publish rev 1
    CAND --> COOL: cùng quy tắc và track trong thời gian cooldown
    COOL --> [*]
    OPEN --> OPEN: track_ids, alert hoặc ack thay đổi, publish rev cộng 1
    OPEN --> CLOSED: điều kiện dừng suốt khoảng hold-off, hoặc mất track, publish rev cộng 1
    CLOSED --> [*]
```

Edge AI unit luôn publish `snapshot_ref` và `clip_ref` là `null`; Event service đặt chúng sau khi đã lưu các upload (04 mục 4). Kết quả xác minh do Event service ghi, không bao giờ do Edge AI unit ghi.

### 7.3 Trạng thái cảnh báo tại công trường

Cho mỗi cảnh báo được phát cho một quy tắc trên một track trong một vùng (02 các mục 5.2, 5.6).

```mermaid
stateDiagram-v2
    state "Không hoạt động" as IDLE
    state "Đang hoạt động, đang điều khiển thiết bị cảnh báo" as ACTIVE
    state "Dừng do báo nhận" as ACKED
    state "Dừng do tự động dừng" as TIMEOUT
    state "Cooldown theo track và vùng" as COOLDOWN
    [*] --> IDLE
    IDLE --> ACTIVE: đạt thời gian duy trì, chính sách cho phép, lịch đang hiệu lực
    IDLE --> IDLE: bị chặn, chỉ tạo sự kiện, alert.raised false
    ACTIVE --> ACKED: nút bấm tại công trường hoặc lệnh alert_ack
    ACTIVE --> TIMEOUT: hết timeout của chính sách, ack vẫn null
    ACKED --> COOLDOWN
    TIMEOUT --> COOLDOWN
    COOLDOWN --> IDLE: hết cooldown
```

Mỗi lần chuyển ra khỏi trạng thái đang hoạt động sẽ publish lại sự kiện với `rev` cao hơn, có đặt `alert.ts_stop` và `alert.stop_reason`. Báo nhận dừng thiết bị cảnh báo; nó không đóng sự kiện.

### 7.4 Trạng thái uplink

Các trạng thái là các giá trị của `uplink_state` trong health (04 mục 5): `connected`, `degraded`, `down`, `recovering`. Hành vi trong từng trạng thái lấy từ tài liệu 02 các mục 8 và 11. Các trường hợp một phần: khi chỉ một kênh (MQTT hoặc push video) mất, Edge AI unit báo `degraded` và đệm các lớp do kênh đó mang; khi kênh đó trở lại, nó báo `recovering` trong lúc backlog của kênh đó đang được gửi, và thứ tự phục hồi của EDGE-SF-03 áp dụng theo từng kênh.

```mermaid
stateDiagram-v2
    state "connected" as CONN
    state "degraded" as DEGR
    state "down, store-and-forward" as DOWNSF
    state "recovering, backfill" as RECOV
    [*] --> DOWNSF
    CONN --> DEGR: truyền lại, hàng đợi gửi tăng, hoặc một kênh mất
    DEGR --> CONN: hàng đợi đã xả hết
    CONN --> DOWNSF: push và MQTT lỗi
    DEGR --> DOWNSF: push và MQTT lỗi
    DEGR --> RECOV: kênh bị lỗi được thiết lập lại, còn backlog cần gửi
    DOWNSF --> RECOV: MQTT và push video được thiết lập lại
    RECOV --> CONN: buffer_backlog_s bằng 0
    RECOV --> DOWNSF: push và MQTT lỗi
```

| Trạng thái | Video live | Bản tin phát hiện | Sự kiện | Bằng chứng | Cảnh báo |
|------------|------------|------------|---------|------------|----------|
| `connected` | Push live | Topic live | Qua outbox, đã publish | Đã upload | Không đổi |
| `degraded` | SRT phục hồi mất gói trong cửa sổ latency của nó; nếu thiếu băng thông, Edge AI unit giảm tải theo thứ tự của 02 mục 5.1 (backfill, rồi sub-stream, rồi giảm F_inf, rồi các camera ưu tiên thấp nhất), giữ sự kiện và bản tin phát hiện trước video live; báo động | Live, trước video live; bản tin cũ nhất bị bỏ khỏi hàng đợi | Được publish, trước video live | Được upload | Không đổi |
| `down` | Lớp E vào buffer | Lớp D vào buffer | Lớp A trong outbox | Lớp B và C vào buffer | Không đổi; báo nhận trong ứng dụng và chuyển cấp không khả dụng |
| `recovering` | Live tiếp tục ngay, song song với lớp A; backfill lớp E sau cùng, có giới hạn tốc độ | Live tiếp tục ngay; lớp D trên topic backfill sau các lớp B và C | Lớp A trước, theo thứ tự `ts_start`, ngay khi session MQTT hoạt động | Lớp B rồi C, sự kiện cũ nhất trước, sau lớp A | Không đổi |

## 8. Cảnh báo tại công trường

**Đường đi.** Quy tắc kích hoạt trên một track, kiểm tra thời gian duy trì, kiểm tra chính sách (lịch, cooldown theo track và vùng, đã đang hoạt động), chọn hành động và thiết bị cảnh báo theo quy tắc, mức độ nghiêm trọng, camera và vùng, điều khiển các thiết bị đó, chạy đến khi báo nhận hoặc tự động dừng, ghi khối alert, publish sự kiện qua outbox (02 mục 5.2). Chuyển cấp lên giám sát công trường do Event service thực hiện và phụ thuộc uplink; đó là đường phụ. **Cảnh báo không bao giờ phụ thuộc vào uplink, trung tâm dữ liệu, GPU server hay bước xác minh (P7, QR-18).** Việc xác minh về sau chỉ cập nhật bản ghi sự kiện (FR-33).

**Nội dung chính sách cảnh báo** (02 mục 5.3): hành động theo quy tắc và mức độ nghiêm trọng (`light`, `siren`, `voice` kèm mã định danh thông điệp, một mã kết hợp được định nghĩa cùng lựa chọn thiết bị cảnh báo, hoặc `none`); ánh xạ thiết bị theo camera và vùng; cooldown theo track và theo vùng; lịch theo vùng hoặc quy tắc, và lịch của lần kiểm tra thiết bị cảnh báo tự động; timeout tự động dừng; các nguồn báo nhận được chấp nhận; chuyển cấp (do Event service dùng, không phải Edge AI unit); phiên bản chính sách, được báo dưới dạng `alert_policy_version`. Chính sách không định nghĩa lại thời gian duy trì: chính sách được đánh giá khi đạt thời gian duy trì tối thiểu của quy tắc, vào lúc sự kiện được mở (EDGE-EV-01).

**Lưu trữ.** Chính sách được cấu hình tập trung, được ký sau khi một người thứ hai phê duyệt, được Device management service phân phối, và được lưu trên đĩa cục bộ thành phiên bản đang dùng và phiên bản trước đó (02 mục 5.3). Edge AI unit nạp chính sách khi khởi động mà không cần liên lạc với trung tâm.

**Không có chính sách hợp lệ.** Edge AI unit không phát cảnh báo nào và báo mã báo động `NO_VALID_ALERT_POLICY` trong `alarms` của health; trạng thái này phải hiển thị được tại trung tâm. Việc có áp dụng một chính sách mặc định thay thế hay không vẫn còn mở (điểm còn mở của tài liệu 02).

**Các đường báo nhận.**

| Đường | Cần uplink | Hành động của edge | `alert.ack.by` |
|-------|------------|--------------------|----------------|
| Nút bấm tại công trường | Không | Dừng cảnh báo đang chạy của vùng; ghi log; publish lại sự kiện | `site-button:{button_id}` |
| Giám sát công trường trong ứng dụng | Có | Khi nhận `alert_ack` cho một `event_id` có cảnh báo đang chạy, trong thời hạn của lệnh: dừng thiết bị cảnh báo, ghi log, publish lại sự kiện; lệnh đã hết hạn, lệnh cho một cảnh báo không còn hoạt động, hoặc lệnh lặp lại không có tác dụng và không đặt `alert.ack` | Id người dùng |
| Tự động dừng | Không | Tắt thiết bị cảnh báo sau timeout của chính sách; `alert.ack` vẫn là `null` | Không đặt |

**Các biện pháp kiểm soát nhờn cảnh báo (alarm fatigue) trên Edge AI unit:** thời gian duy trì tối thiểu theo từng quy tắc, cooldown theo track và theo vùng, lịch, hành động `none` cho các quy tắc mà phản ứng tại công trường không hữu ích. Việc giám sát số cảnh báo mỗi vùng mỗi ngày và tỷ lệ bị bác bỏ được thực hiện tại trung tâm (02 mục 5.8).

**Tự kiểm tra và trạng thái thiết bị.** Edge AI unit tự động kiểm tra từng thiết bị cảnh báo theo lịch trong chính sách cảnh báo (chu kỳ cần đặt; kiểm tra bằng âm thanh cần lịch thống nhất với công trường). Một lần kiểm tra thủ công, ví dụ sau khi sửa chữa, chỉ được khởi động tại công trường, bằng nút bấm hoặc ngõ vào bảo trì trên Edge AI unit hoặc module rơ-le. Không có lệnh kiểm tra từ xa: `alert_ack` vẫn là lệnh duy nhất (FR-36), và Operator lên lịch và xem lại các lần kiểm tra nhưng không kích hoạt chúng (02 mục 5.9). Thiết bị mạng được polling trạng thái; ngõ ra rơ-le có ngõ vào phản hồi được kiểm tra khi được điều khiển và trong các lần kiểm tra. Kết quả được báo trong `alert_devices`; mỗi kết quả được publish cùng nguồn kích hoạt (`schedule` hoặc `on_site`) dưới dạng bản ghi log của edge trên topic log, cho audit log (04 mục 5.1).

**Các giai đoạn của T_alert** (02 mục 5.5): 1 camera ghi hình và encode; 2 pull và decode trên edge; 3 chờ frame được suy luận kế tiếp (tối đa 1 / F_inf); 4 suy luận và thời gian duy trì của quy tắc; 5 điều khiển thiết bị cảnh báo. Giai đoạn 2 đến 5 được ghi log trên Edge AI unit theo từng frame và từng cảnh báo (nhận gói, decode xong, bắt đầu và kết thúc suy luận, quy tắc kích hoạt, lệnh đã gửi). `ts_alert - ts_start` trong sự kiện là phần tại edge của T_alert (04 mục 4). Mục tiêu: cần đặt. Giá trị: cần đo.

| ID | Yêu cầu | Nguồn |
|----|---------|-------|
| EDGE-AL-01 | Edge AI unit phải quyết định và phát cảnh báo tại công trường ngay cục bộ, với cùng hành vi và cùng T_alert khi Site uplink (đường truyền Internet của công trường), trung tâm dữ liệu hoặc GPU server ngừng hoạt động. | P7; FR-26; QR-18; C-9 |
| EDGE-AL-02 | Lệnh điều khiển thiết bị cảnh báo phải được gửi trước khi sự kiện vi phạm được dựng và publish. | 02 mục 5.1 |
| EDGE-AL-03 | Bộ điều khiển cảnh báo phải chạy như một process riêng hoặc thread ưu tiên cao với phần CPU dành riêng và không bao giờ được xếp hàng sau việc publish MQTT, upload bằng chứng, chuyển tiếp video hay backfill. | 02 mục 5.1; QR-17 |
| EDGE-AL-04 | Edge AI unit phải đánh giá cảnh báo khi đạt thời gian duy trì tối thiểu của quy tắc, vào lúc sự kiện được mở (EDGE-EV-01), áp dụng lịch, cooldown theo track và theo vùng, kiểm tra đã đang hoạt động, và chọn hành động và thiết bị cảnh báo theo quy tắc, mức độ nghiêm trọng, camera và vùng. | 02 các mục 5.2, 5.3; FR-27; FR-28; FR-29 |
| EDGE-AL-05 | Một cảnh báo chưa được báo nhận phải được tắt sau timeout tự động dừng của chính sách, để `alert.ack` là null. | 02 mục 5.6; FR-29 |
| EDGE-AL-06 | Báo nhận bằng nút bấm tại công trường phải dừng cảnh báo đang chạy của vùng mà không cần uplink và ghi `alert.ack.ts` và `alert.ack.by` dưới dạng `site-button:{button_id}`, là id của nút trong ánh xạ thiết bị của chính sách cảnh báo. | 02 mục 5.6; FR-31 |
| EDGE-AL-07 | Edge AI unit phải xử lý `alert_ack` từ topic lệnh của chính nó, idempotent theo `event_id`, dừng thiết bị cảnh báo và publish lại sự kiện kèm `alert.ack`; nó phải bỏ một lệnh đã quá thời hạn và phải bỏ qua một `alert_ack` mà cảnh báo của nó không còn hoạt động, không đặt `alert.ack`. | 04 mục 4.2 |
| EDGE-AL-08 | Báo nhận phải dừng thiết bị cảnh báo và không được đóng sự kiện vi phạm. | 02 mục 5.6 |
| EDGE-AL-09 | Edge AI unit phải lưu chính sách cảnh báo đang dùng và chính sách trước đó trên đĩa cục bộ và nạp chính sách đang dùng khi khởi động mà không cần liên lạc với trung tâm. | 02 mục 5.3; FR-30 |
| EDGE-AL-10 | Edge AI unit chỉ được áp dụng chính sách đã ký, phải xác thực tham chiếu tới camera, vùng và thiết bị trước khi kích hoạt, và phải giữ chính sách hiện tại khi chính sách mới không hợp lệ. | 02 mục 5.3 |
| EDGE-AL-11 | Khi không có chính sách hợp lệ, Edge AI unit không được phát cảnh báo nào và phải báo mã báo động `NO_VALID_ALERT_POLICY` trong `alarms` của health. | 02 mục 5.3 |
| EDGE-AL-12 | Edge AI unit phải tự động kiểm tra từng Site alert device đã ánh xạ theo lịch trong chính sách cảnh báo và khi một lần kiểm tra được khởi động tại công trường (nút bấm hoặc ngõ vào bảo trì trên Edge AI unit hoặc module rơ-le), không được chấp nhận kích hoạt kiểm tra từ xa, phải publish mỗi kết quả dưới dạng bản ghi log của edge cùng nguồn kích hoạt (04 mục 5.1), và phải ghi thời điểm của lần kiểm tra thành công gần nhất dưới dạng `last_test_ts`. | 02 mục 5.9; FR-34; FR-36 |
| EDGE-AL-13 | Edge AI unit phải polling các thiết bị mạng, kiểm tra ngõ vào phản hồi của rơ-le ở nơi có lắp, và báo `ok`, `unreachable` hoặc `fault`. | 02 mục 5.9; FR-35 |
| EDGE-AL-14 | Khi một Site alert device đã ánh xạ không ở trạng thái `ok`, Edge AI unit phải điều khiển các thiết bị cảnh báo còn lại đã ánh xạ cho vùng, nếu có, và chỉ liệt kê trong `alert.devices` các thiết bị cảnh báo thực sự đã được điều khiển. | 02 mục 11 |
| EDGE-AL-15 | Không giao diện nào trên Edge AI unit được cho phép trung tâm, một lệnh hay một consumer kích hoạt Site alert device; `alert_ack` chỉ được dừng một cảnh báo đang chạy. | FR-36 |
| EDGE-AL-16 | Việc báo nhận phải được ghi log trên Edge AI unit và ghi trong sự kiện. | 02 mục 5.6; FR-31 |
| EDGE-AL-17 | Các lần kích hoạt Site alert device ngoài dự kiến phải được báo trong health dưới dạng mã báo động `ALERT_DEVICE_UNEXPECTED_ACTIVATION` trong `alarms`. | - |

## 9. Store-and-forward và phục hồi

Các lớp buffer và thứ tự bỏ được định nghĩa trong tài liệu 02 mục 8: A sự kiện (không bao giờ bị bỏ theo chính sách), B snapshot, C clip, D bản tin phát hiện, E video liên tục; thứ tự bỏ khi đầy là E, D, C, B. Thời lượng buffer video xấp xỉ `disk_available_for_video / (C_edge x B)`; thời lượng mất kết nối cần bao phủ là thông tin từ chủ dự án và quyết định dung lượng đĩa.

| ID | Yêu cầu | Nguồn |
|----|---------|-------|
| EDGE-SF-01 | Trong thời gian mất kết nối uplink, Edge AI unit phải tiếp tục chạy phát hiện, quy tắc và cảnh báo, và đệm các lớp A đến E. | 02 mục 8; FR-10 |
| EDGE-SF-02 | Khi buffer đầy, Edge AI unit phải bỏ theo thứ tự E (cũ nhất trước), D (cũ nhất trước), C, B, không bao giờ bỏ A theo chính sách, và báo mã báo động `DISK_FULL_CLASS_A` trong `alarms` nếu đĩa đầy bởi lớp A. | 02 mục 8 |
| EDGE-SF-03 | Khi phục hồi, Edge AI unit trước hết phải thiết lập lại session MQTT và publish lớp A từ outbox theo thứ tự `ts_start`, đồng thời tiếp tục ngay video live và bản tin phát hiện live song song; sau đó upload B và C, sự kiện cũ nhất trước; sau đó publish D, cũ nhất trước; sau đó backfill E, cũ nhất trước. | 02 mục 8 |
| EDGE-SF-04 | Bản tin phát hiện đã đệm chỉ được publish trên `site/{site_id}/cam/{camera_id}/detections/backfill`, không bao giờ trên topic live. | 02 mục 8; 04 mục 2; FR-10 |
| EDGE-SF-05 | Backfill phải được giới hạn tốc độ theo từng Edge AI unit, với giới hạn do Device management service đặt sao cho tổng của các Edge AI unit trong một công trường nằm trong phần băng thông còn trống của U_site (một phần chia cố định ở phiên bản 1). | 02 mục 8 |
| EDGE-SF-06 | Việc ghi đĩa không bao giờ được chặn pipeline live hay đường cảnh báo; Edge AI unit phải báo mã báo động `DISK_NEAR_FULL` trong `alarms` trước khi đĩa đầy (ngưỡng cần đặt). | 02 mục 11 |
| EDGE-SF-07 | Buffer cục bộ phải được mã hóa khi lưu và được ghi đè theo vòng. | - |
| EDGE-SF-08 | Lịch sử health không được đệm; sau khi mất kết nối, Edge AI unit phải báo trạng thái hiện tại trong `uplink_state` và bản tóm tắt đợt mất kết nối trong `last_outage` (`ts_start`, `ts_end`, `bytes_buffered`, `bytes_dropped`) trong bản tin health của nó. | 02 mục 8; 04 mục 5 |

## 10. Cấu hình

Nguồn chuẩn của mọi hạng mục dưới đây là Device management service, trừ những chỗ có ghi chú khác; mọi hạng mục đều có phiên bản và được báo trong health ở nơi có trường tương ứng (02 mục 10).

| Phạm vi | Tham số | Nguồn chuẩn | Mặc định | Tài liệu nguồn |
|---------|---------|-------------|----------|----------------|
| Edge AI unit | `edge_id`, `site_id` | Gán khi cấp phát và đăng ký | Không có | 04 mục 2 |
| Edge AI unit | Danh sách camera, URL RTSP, tham chiếu thông tin xác thực | Device management service | Cần đặt theo từng công trường | 02 mục 10 |
| Edge AI unit | Thiết lập truyền tải, gồm cửa sổ latency của SRT và địa chỉ Ingest gateway (nhiều hơn một) | Device management service | Cần đặt | 02 mục 10 |
| Edge AI unit | Giới hạn tốc độ, gồm tốc độ backfill (theo từng Edge AI unit, một phần chia cố định của phần băng thông còn trống của công trường) | Device management service | Cần đặt | 02 các mục 8, 10 |
| Edge AI unit | Thời gian giữ chuyển tiếp | Device management service | 0 | 02 mục 3 |
| Edge AI unit | Nguồn NTP | Device management service | Cần quyết định | 02 mục 4.2 |
| Edge AI unit | Ngưỡng độ lệch đồng hồ; ngưỡng đặt lại điểm neo | Device management service | Cần đặt | 02 các mục 4.1, 4.2 |
| Edge AI unit | Chờ lần đồng bộ NTP đầu tiên rồi mới publish, hay publish ngay | Thiết kế phần mềm | Cần quyết định | 02 mục 4.2 |
| Edge AI unit | Chu kỳ health | Device management service | Cần đặt | 04 mục 2 |
| Edge AI unit | Ngưỡng báo động đĩa | Device management service | Cần đặt | 02 mục 11 |
| Edge AI unit | Kích thước hàng đợi gửi bản tin phát hiện live | Thiết kế phần mềm | Cần đặt ("nhỏ") | 04 mục 7.2 |
| Edge AI unit | Mức sàn F_inf khi quá tải | Device management service | Cần đặt | 02 mục 11 |
| Camera | F_inf | Device management service | Cần đặt (A-12) | 02 mục 10 |
| Camera | Mức ưu tiên khi giảm tải (camera ưu tiên thấp bị bỏ trước) | Device management service | Cần đặt | 02 các mục 5.1, 11 |
| Camera | Sub-stream được chuyển tiếp luôn luôn hoặc không bao giờ (phiên bản 1 không có điều khiển theo yêu cầu) | Device management service | Cần đặt theo từng camera | 02 mục 10 |
| Camera | Luồng suy luận: sub-stream hoặc luồng chính | Device management service | Sub-stream cho mọi camera có AI (mục 17) | 02 mục 2.1 |
| Camera | Nguồn snapshot: keyframe luồng chính hoặc frame sub-stream | Device management service | Keyframe luồng chính | 02 các mục 2.1, 7.2 |
| Camera | `camera_offset` theo từng model camera | Device management service | Cần đo | 02 mục 4.1 |
| Camera | Timeout không có frame; backoff khi kết nối lại | Thiết kế phần mềm | Cần đặt | 02 mục 11 |
| Camera | Thiết lập encoder: B, khoảng cách keyframe, không dùng B-frame, tắt âm thanh; sub-stream ở F_inf frame mỗi giây với cùng góc nhìn như luồng chính | Camera, khi đưa vào vận hành (Edge AI unit không đặt) | Cần đặt theo từng model | 02 các mục 2.1, 3 |
| Unit | Kích thước batch và hạn chờ batch của bộ phát hiện | Device management service | Cần đặt theo benchmark | 02 các mục 2.1, 6.1 |
| Quy tắc | Vùng theo từng camera, thiết bị bảo hộ bắt buộc, ngưỡng độ tin cậy, thời gian duy trì tối thiểu | Device management service | Cần đặt | 02 các mục 2, 10 |
| Quy tắc | Hold-off, cooldown sự kiện, `pre` và `post` của clip | Device management service | Cần đặt | 02 các mục 7.1, 7.2 |
| Quy tắc | Các giá trị mức độ nghiêm trọng | Đội an toàn | Đề xuất `low`, `medium`, `high` | 04 mục 4 |
| Quy tắc | Có nằm trong danh sách xác minh hay không | Danh sách của đội an toàn (05 mục 8); việc chuyển xuống Edge AI unit cùng với quy tắc (mục 16) | Cần đặt | 04 mục 4; 05 mục 8 |
| Chính sách cảnh báo | Hành động theo quy tắc và mức độ nghiêm trọng; ánh xạ thiết bị; cooldown theo track và vùng; lịch; tự động dừng; nguồn báo nhận; chuyển cấp; phiên bản | Device management service, có chữ ký | Cần đặt | 02 mục 5.3 |
| Chính sách cảnh báo | Chu kỳ và lịch tự kiểm tra | Device management service | Cần đặt | 02 mục 5.9 |
| Model | Tệp model, thiết lập đầu vào, phiên bản danh sách lớp; inference engine được build theo từng hạng phần cứng trên module | Device management service | Cần đặt | 02 mục 10; 04 mục 3 |
| Phần mềm | Hệ điều hành, runtime, phần mềm pipeline | Device management service | Theo hạng phần cứng | 02 mục 10 |

**Cách bản cập nhật đến và được áp dụng** (02 mục 10): agent quản lý kéo gói về qua mutual TLS theo chiều đi ra; xác minh chữ ký trước khi cài; xác thực (chính sách cảnh báo được đối chiếu với camera, vùng và thiết bị); giữ phiên bản trước trên đĩa; chuyển phiên bản; chạy tự kiểm tra (luồng đã kết nối, tốc độ suy luận trong dung sai, chính sách cảnh báo đã nạp, các Site alert device truy cập được, MQTT đã kết nối); khi thất bại thì tự động rollback cục bộ mà không cần uplink và báo cáo việc đó. Operator cũng có thể ra lệnh rollback. Cập nhật model và phần mềm phải qua benchmark theo từng hạng phần cứng trước khi rollout; thay đổi ngưỡng, vùng và chính sách có thể đi theo đường rollout theo từng đợt ngắn hơn.

| ID | Yêu cầu | Nguồn |
|----|---------|-------|
| EDGE-MG-01 | Mọi lưu lượng quản lý phải do Edge AI unit kéo về qua mutual TLS theo chiều đi ra. | 02 mục 10 |
| EDGE-MG-02 | Edge AI unit chỉ được cài các gói có chữ ký hợp lệ và phải xác minh chữ ký trước khi cài. | 02 mục 10 |
| EDGE-MG-03 | Edge AI unit phải giữ phiên bản trước của mọi hạng mục trên đĩa và chạy tự kiểm tra sau mỗi lần chuyển phiên bản. | 02 mục 10 |
| EDGE-MG-04 | Khi tự kiểm tra thất bại, Edge AI unit phải tự động rollback cục bộ, không cần uplink, và báo cáo việc đó; nó cũng phải rollback theo lệnh của Operator. | 02 mục 10 |
| EDGE-MG-05 | Các phiên bản đang dùng phải được báo trong health để mỗi lần phát hiện hoặc cảnh báo có thể truy ngược về thứ đã tạo ra nó. | 02 mục 10 |
| EDGE-MG-06 | Khi Device management service không khả dụng, Edge AI unit phải tiếp tục chạy các phiên bản đã áp dụng gần nhất. | - |

## 11. Ngân sách tài nguyên và giới hạn

| Tài nguyên | Thành phần sử dụng trên Edge AI unit | Công thức hoặc kích thước | Xác định bởi |
|------------|----------------------------------|---------------------------|--------------|
| GPU (và các bộ tăng tốc deep learning nếu dùng) | Bộ phát hiện theo batch cho C_edge camera ở F_inf | Cần đo | Benchmark C_edge (02 mục 6.1) |
| Bộ decode phần cứng | C_edge sub-stream ở F_inf, cộng một keyframe luồng chính cho mỗi snapshot (02 mục 2.1) | Cần đo; decode có thể là giới hạn trước khi đến năng lực tính toán | Benchmark, mức sử dụng bộ decode |
| CPU | RTSP, chèn SEI (phân tích đến ranh giới access unit trên mọi frame), đổi container, bộ theo dõi, quy tắc, encode JPEG, MQTT, phần CPU dành riêng cho bộ điều khiển cảnh báo | Cần đo | Benchmark: chi phí CPU của việc chèn SEI, chi phí encode JPEG |
| Bộ nhớ (dùng chung giữa CPU và GPU) | Model, bộ theo dõi, buffer của bộ decode, ring buffer, hàng đợi giữ, hệ điều hành | Ring buffer cho mỗi camera khoảng `B x (pre + keyframe interval)`; hàng đợi giữ cho mỗi camera khoảng `B x hold time` (B tính bằng bit/s thì kết quả tính bằng bit) | Benchmark, bộ nhớ đỉnh và ổn định |
| Đĩa | Buffer store-and-forward, outbox, phiên bản đang dùng và phiên bản trước | Thời lượng buffer video khoảng `disk_available_for_video / (C_edge x B)`; đĩa chịu được ghi liên tục | Thông tin từ chủ dự án về thời lượng mất kết nối; benchmark tốc độ ghi đĩa khi store-and-forward đang hoạt động |
| Uplink, cho mỗi Edge AI unit | Video, SEI, bản tin phát hiện, sự kiện, bằng chứng, backfill | Video khoảng `C_edge x B` cộng sub-stream; SEI khoảng 6 kbit/s mỗi camera ở 25 frame mỗi giây; bản tin phát hiện `C_edge x F_inf x S_det` | Đo U_site; S_det đo trên các cảnh đông đúc |
| Uplink, cho mỗi công trường | Mọi Edge AI unit của công trường | `n_s x B` cộng phần dành cho metadata, bằng chứng và backfill, dưới U_site với hệ số dư địa h | - |
| Số Edge AI unit mỗi công trường | | `ceil(n_s / C_edge)`; một Edge AI unit không phục vụ hai công trường | - |
| Nhiệt | Tất cả các thành phần trên trong vỏ tủ tại công trường | Nhiệt độ và các sự kiện throttling | Benchmark ở trạng thái ổn định nhiệt |

**Giảm tải** (02 các mục 5.1 và 11):

- Quá tải tính toán hoặc quá nhiệt: bỏ backfill, rồi sub-stream, rồi hạ F_inf xuống mức sàn đã cấu hình, rồi dừng suy luận trên các camera ưu tiên thấp nhất trong khi vẫn chuyển tiếp video của chúng. Đường cảnh báo của các camera vẫn đang được suy luận không bao giờ bị bỏ.
- Giảm tải sub-stream chỉ dừng việc chuyển tiếp chúng. Sub-stream dùng cho suy luận vẫn được pull và decode; việc suy luận của nó chỉ bị giảm ở các bước sau (sàn F_inf, các camera ưu tiên thấp nhất) (02 mục 2.1).
- Thiếu băng thông uplink: cùng thứ tự (02 mục 5.1): bỏ backfill, rồi sub-stream, rồi hạ F_inf xuống mức sàn đã cấu hình, rồi các camera ưu tiên thấp nhất; sự kiện và bản tin phát hiện được ưu tiên hơn video live; báo động. Trong các hàng đợi metadata, bản tin phát hiện live chỉ mất các bản tin cũ nhất trong hàng đợi khi hàng đợi gửi có giới hạn bị tràn, và sự kiện không bao giờ bị bỏ (04 mục 7.2).

| ID | Yêu cầu | Nguồn |
|----|---------|-------|
| EDGE-RS-01 | Khi quá tải tính toán hoặc quá nhiệt, Edge AI unit phải giảm tải theo thứ tự backfill, sub-stream, hạ F_inf xuống mức sàn đã cấu hình, suy luận trên các camera ưu tiên thấp nhất, trong khi vẫn giữ video được chuyển tiếp và đường cảnh báo của các camera được suy luận. | 02 các mục 5.1, 11 |
| EDGE-RS-02 | Khi thiếu băng thông uplink, Edge AI unit phải giữ sự kiện và bản tin phát hiện trước video live, giảm tải theo thứ tự của EDGE-RS-01 (backfill, sub-stream, giảm F_inf, các camera ưu tiên thấp nhất) và báo mã báo động `LOAD_SHEDDING_ACTIVE` trong `alarms`. | 02 các mục 8, 11 |
| EDGE-RS-03 | C_edge phải được đặt theo từng hạng phần cứng và phiên bản model bằng benchmark; một bản cập nhật model làm đổi model hoặc kích thước đầu vào phải chạy lại benchmark trước khi rollout. | 02 mục 6.1 |
| EDGE-RS-04 | Một watchdog phải khởi động lại pipeline và Edge AI unit khi chúng ngừng. | 02 các mục 5.10, 11 |
| EDGE-RS-05 | Số camera gán cho một Edge AI unit không được vượt quá C_edge của hạng phần cứng của Edge AI unit đó. | - |

## 12. Hành vi khi lỗi

| Lỗi | Phát hiện | Hành vi của Edge AI unit | Người xem thấy | Công trường thấy |
|-----|-----------|----------------------|----------------|------------------|
| Camera offline | RTSP lỗi hoặc không có frame trong timeout | `down`; kết nối lại với backoff; báo động | Camera offline; bbox cũ bị ẩn | Không có cảnh báo cho camera đó |
| Edge AI unit ngừng hoạt động (crash, mất điện, hỏng phần cứng) | Tại trung tâm: health ngừng, last-will, video ngừng | Watchdog khởi động lại; khi khởi động nạp chính sách cục bộ và tiếp tục cảnh báo ngay | Các camera offline | **Không có cảnh báo cho các camera của Edge AI unit đó (khoảng trống an toàn)**; trung tâm thông báo cho giám sát công trường |
| Quá nhiệt | `temperature_c`, throttling, `inference_fps` thấp hơn F_inf | Báo động; giảm tải theo EDGE-RS-01 | Bbox trên một số camera thưa hơn hoặc không có | Cảnh báo được giữ cho các camera được suy luận |
| Site alert device không truy cập được hoặc lỗi | Polling trạng thái, ngõ vào phản hồi, tự kiểm tra | Trạng thái trong health; điều khiển các thiết bị cảnh báo còn lại đã ánh xạ | Báo động bảo trì (Operator) | Thiết bị cảnh báo đó im lặng cho đến khi được sửa |
| Uplink mất | Push và MQTT lỗi | Store-and-forward; cảnh báo không đổi | Công trường offline; sự kiện đến muộn với thời gian gốc | Cảnh báo không đổi; báo nhận trong ứng dụng không khả dụng |
| Uplink suy giảm | Truyền lại, hàng đợi gửi tăng | SRT phục hồi trong cửa sổ latency; giảm tải theo EDGE-RS-02; báo động | Lỗi hình ngắn; độ trễ bị giới hạn bởi latency của SRT | Không đổi |
| Chèn SEI thất bại | Bộ đếm lỗi chèn | Chuyển tiếp không có SEI; báo động `SEI_INSERTION_FAILED` | Đồng bộ suy giảm, hiển thị trong chẩn đoán của client | Không đổi |
| Đồng hồ trôi hoặc không đồng bộ NTP | `clock_synced`, độ lệch, kiểm tra điểm neo | Mục 5 | Overlay vẫn khớp, thời gian tuyệt đối sai | Không đổi |
| Đĩa đầy | Dung lượng đĩa trống, lỗi ghi | Bỏ theo thứ tự lớp; báo động trước khi đầy | Khoảng trống sau khi phục hồi | Không đổi |
| Cập nhật không qua tự kiểm tra | Tự kiểm tra | Tự động rollback cục bộ; báo động `ROLLBACK_DONE` | Không có | Không đổi sau khi rollback |
| Cạn bộ nhớ | Mức dùng bộ nhớ, process bị kill | Watchdog khởi động lại; báo động; chạy lại benchmark | Khoảng trống ngắn | Khoảng trống ngắn trong cảnh báo cho các camera bị ảnh hưởng trong lúc khởi động lại |
| Không có chính sách cảnh báo hợp lệ | Xác thực khi khởi động hoặc khi cập nhật | Không có cảnh báo; `NO_VALID_ALERT_POLICY` trong health | Không có | **Không có cảnh báo**; phải hiển thị được tại trung tâm |

**Thứ tự khởi động** (mục 16). Theo P7 và quy tắc chính sách được nạp khi khởi động mà không cần trung tâm (02 mục 5.3):

1. Khởi động watchdog và dịch vụ đồng hồ (client NTP).
2. Nạp cấu hình, quy tắc, model và chính sách cảnh báo đang dùng từ đĩa cục bộ; xác thực chính sách; nếu không có chính sách hợp lệ, đặt báo động `NO_VALID_ALERT_POLICY`.
3. Khởi động bộ điều khiển cảnh báo; đặt mọi ngõ ra cảnh báo về tắt; polling trạng thái thiết bị.
4. Khởi động bộ nhận luồng, bộ decode, bộ phát hiện, bộ theo dõi và bộ xử lý quy tắc; cảnh báo hoạt động từ frame được suy luận đầu tiên, dù đồng hồ đã đồng bộ hay chưa.
5. Mở session MQTT, push video và kết nối quản lý khi uplink cho phép; publish outbox trước, với video live và bản tin phát hiện live bắt đầu ngay song song, rồi theo thứ tự phục hồi của EDGE-SF-03.

**Hành vi khi khởi động lại.** Khi pipeline khởi động lại, `frame_seq` và `track_id` được đặt lại (04 mục 3). Các mục outbox chưa được báo nhận trước khi khởi động lại sẽ được publish lại; consumer khử trùng lặp theo `event_id` và `rev`. Các sự kiện còn mở lúc khởi động lại được đóng vì track của chúng đã mất (EDGE-EV-06), với `ts_end` đặt bằng `ts_capture` cuối cùng mà Edge AI unit đã ghi nhận cho chúng. Một cảnh báo đang chạy lúc khởi động lại không được tiếp tục; các ngõ ra khởi động ở trạng thái tắt và quy tắc sẽ cảnh báo lại nếu vi phạm vẫn tiếp diễn (mục 16).

## 13. Bảo mật trên Edge AI unit

Đặc tả bảo mật (không thuộc phần công bố này) là nguồn chính thức. Tóm tắt cho việc xây dựng:

- **Danh tính và đăng ký**: khóa riêng của chính Edge AI unit được tạo trên Edge AI unit, không bao giờ rời khỏi nó; dùng kho khóa gắn với phần cứng khi module hỗ trợ; chứng chỉ do tổ chức cấp chứng chỉ (certificate authority) của công ty cấp, ghi `edge_id` và `site_id`; đăng ký ở nơi được kiểm soát trước khi giao Edge AI unit; danh tính không bao giờ được dùng lại; khi thu hồi, Metadata bus, Ingest gateway, Device management service và endpoint upload bằng chứng từ chối Edge AI unit.
- **Thông tin xác thực:** chỉ khóa thiết bị của chính Edge AI unit và secret của chính công trường, do Device management service chuyển xuống; thông tin xác thực camera và thiết bị cảnh báo riêng cho từng công trường.
- **Mạng công trường**: giao diện phía công trường nằm trên phân đoạn cô lập chỉ có camera và thiết bị cảnh báo; giao diện uplink chỉ cho phép kết nối đi ra tới các endpoint của trung tâm dữ liệu.
- **Kết nối**: MQTT 5 qua TLS với xác thực hai chiều; SRT với passphrase hoặc khóa riêng cho từng thiết bị (hoặc RTMP qua TLS) cho luồng live và luồng backfill; mutual TLS tới Device management service và endpoint upload bằng chứng.
- **Tính toàn vẹn của bản cập nhật và chính sách**: chỉ gói có chữ ký và chính sách có chữ ký; giữ phiên bản trước; rollback; bản sao chính sách trên Edge AI unit là chỉ đọc và không thể đẩy ngược lại.

| ID | Yêu cầu | Nguồn |
|----|---------|-------|
| EDGE-SC-01 | Khóa riêng của thiết bị phải được tạo trên Edge AI unit và không được rời khỏi nó; phải dùng kho khóa gắn với phần cứng khi module hỗ trợ. | - |
| EDGE-SC-02 | Edge AI unit không được nhận kết nối đi vào nào từ internet; mọi kết nối phải do Edge AI unit mở theo chiều đi ra. | C-2; A-8 |
| EDGE-SC-03 | Edge AI unit chỉ được publish dưới `site_id`, các `camera_id` và `edge_id` của chính nó, và chỉ được subscribe topic lệnh của chính nó. | 04 mục 2 |
| EDGE-SC-04 | Giao diện phía công trường phải nằm trên phân đoạn cô lập và giao diện uplink chỉ được cho phép kết nối đi ra tới các endpoint của trung tâm dữ liệu. | - |
| EDGE-SC-05 | Mọi kênh từ Edge AI unit đi qua uplink phải được mã hóa. | QR-14 |
| EDGE-SC-06 | Edge AI unit chỉ được giữ khóa thiết bị của chính nó và secret của chính công trường của nó. | - |

## 14. Bài kiểm tra nghiệm thu

Một bản build edge phải đạt mọi bài kiểm tra dưới đây trên hạng phần cứng đích trước khi rollout tới công trường. Các tiêu chí đạt được đánh dấu "cần đặt" được thống nhất cùng với các mục tiêu chất lượng trong tài liệu 01. EDGE-DT-07 được kiểm tra bằng việc xem xét thiết kế.

| Bài kiểm tra | Phương pháp | Yêu cầu | Phép đo làm cơ sở | Tiêu chí đạt |
|--------------|-------------|---------|-------------------|--------------|
| AT-01 Cảnh báo tại chỗ, khi uplink đang kết nối và khi bị ngắt | Dàn dựng một vi phạm trước camera có đồng hồ tham chiếu; quay hiện trường và thiết bị cảnh báo bằng một camera độc lập có tốc độ frame cao; lặp lại khi ngắt uplink; so sánh thời điểm gửi lệnh điều khiển thiết bị cảnh báo với thời điểm publish sự kiện trong log của edge | EDGE-AL-01, AL-02 | T_alert (02 mục 5.5) | T_alert nằm trong mục tiêu (cần đặt); không có khác biệt khi ngắt uplink; lệnh điều khiển thiết bị cảnh báo được gửi trước khi sự kiện được publish |
| AT-02 T_alert khi đầy tải | AT-01 ở C_edge camera, F_inf đã chọn, với chuyển tiếp và backfill đang hoạt động; đọc log theo từng giai đoạn trên edge | EDGE-AL-03 | Các giai đoạn 2 đến 4 của T_alert (02 mục 6.1) | Nằm trong mục tiêu (cần đặt) |
| AT-03 Benchmark C_edge | Thêm từng camera một đến trạng thái ổn định nhiệt trong vỏ tủ đích, với chuyển tiếp, buffer và đường cảnh báo đang hoạt động | EDGE-RS-03, RS-05, DT-01, DT-02, VD-07, IN-01, IN-04 | Mọi phép đo của 02 mục 6.1 | F_inf duy trì được, nhiệt độ tối đa, số frame rớt tối đa: cần đặt; một session RTSP cho mỗi luồng chính, các gói của nó cấp cho bộ chuyển tiếp, ring buffer và bộ giải mã; `track_id` ổn định với một đối tượng đang được theo dõi; số camera gán cho Edge AI unit không vượt quá C_edge đo được |
| AT-04 SEI trên mọi frame | Thu luồng chính được chuyển tiếp và một sub-stream được chuyển tiếp; kiểm tra mỗi access unit có một SEI với UUID dự án, phiên bản và `ts_capture`; so sánh với bản tin phát hiện của các frame được suy luận; so sánh dữ liệu hình ảnh với luồng camera | EDGE-VD-01, VD-02, VD-03, VD-04, TM-01, IN-02 | Chi phí CPU của việc chèn SEI và kích thước mỗi frame (02 mục 6.1) | Mọi access unit đều mang SEI; giá trị bằng nhau; dữ liệu hình ảnh không đổi; sub-stream được chuyển tiếp liên tục và có SEI; cả hai luồng được nhận tại Ingest gateway do Edge AI unit push lên bằng thông tin xác thực của chính nó |
| AT-05 Đồng bộ overlay, phần edge | Chạy bài kiểm tra của tài liệu 04 mục 8.4 với bản build | EDGE-TM-01, TM-02 | Độ chính xác đồng bộ overlay | T_sync và S_sync: cần đặt |
| AT-06 Hợp đồng bản tin | Kiểm tra các bản tin phát hiện, sự kiện, health và bản ghi log của edge mẫu và đã ghi lại theo các tệp `.proto` | EDGE-DT-03, DT-04, DT-05, EV-02, EV-04, EV-10, HL-01, HL-02 | 04 mục 6 quy tắc 8 | Mọi bản tin hợp lệ; một bản tin phát hiện cho mỗi frame được suy luận, kể cả frame không có đối tượng, QoS 0, trên topic phát hiện của camera, `frame_seq` tăng 1, bbox theo toàn bộ frame nguồn; `rev` của sự kiện tăng ở mỗi lần publish, có publish khi tạo, khi kết thúc và mỗi khi `alert` hoặc `track_ids` thay đổi; `verification` là `pending` hoặc `not_required` theo danh sách xác minh; `model_version` được đặt, `snapshot_ref` và `clip_ref` là null; health đến đúng chu kỳ đã cấu hình và khi trạng thái thay đổi, QoS 0, retained |
| AT-07 Cắt và phục hồi uplink | Cắt uplink trong một khoảng thời gian định trước khi đang có hoạt động; khôi phục | EDGE-SF-01, SF-03, SF-04, SF-05, SF-08, EV-03, DT-06 | Hành vi khi uplink mất gói; QR-9 | Không mất sự kiện nào; thứ tự phục hồi đúng như quy định; backfill chỉ trên topic backfill; live cộng backfill nằm trong U_site; hàng đợi gửi live luôn có giới hạn và bỏ bản tin cũ nhất; `uplink_state` và `last_outage` được báo trong health sau khi phục hồi |
| AT-08 Đĩa đầy | Làm đầy buffer trong lúc mất kết nối | EDGE-SF-02, SF-06 | Tốc độ ghi đĩa (02 mục 6.1) | Thứ tự bỏ E, D, C, B; giữ A; báo động trước khi đầy; cảnh báo và pipeline live không bị ảnh hưởng |
| AT-09 Báo nhận | Nút bấm tại công trường khi uplink mất; `alert_ack` khi uplink hoạt động; lặp lại cùng lệnh; để một cảnh báo không được báo nhận cho đến khi tự động dừng | EDGE-AL-05 đến AL-08, AL-16, IN-05 | Không có | Thiết bị cảnh báo dừng; `alert.ack` được đặt như quy định; lệnh lặp lại không có tác dụng; sự kiện vẫn mở; cảnh báo không được báo nhận: thiết bị cảnh báo tắt, `alert.ack` là null |
| AT-10 Xử lý chính sách cảnh báo | Đẩy một chính sách không ký, một chính sách không hợp lệ, rồi gỡ mọi chính sách hợp lệ; khởi động lại trong lúc mất kết nối | EDGE-AL-09, AL-10, AL-11 | Không có | Chính sách không hợp lệ và không ký bị từ chối; không có cảnh báo và có báo động khi không có chính sách hợp lệ; chính sách cục bộ có hiệu lực sau khi khởi động lại |
| AT-11 Lỗi thiết bị cảnh báo và tự kiểm tra | Ngắt một thiết bị mạng và một mạch phản hồi rơ-le; để lần kiểm tra theo lịch chạy; khởi động một lần kiểm tra tại công trường bằng nút bấm hoặc ngõ vào bảo trì; thử khởi động một lần kiểm tra qua topic lệnh; ép kích hoạt một thiết bị cảnh báo từ bên ngoài Edge AI unit | EDGE-AL-12, AL-13, AL-14, AL-15, AL-17, HL-04 | Không có | Trạng thái `unreachable` hoặc `fault` trong health; các thiết bị cảnh báo còn lại được điều khiển; `last_test_ts` được cập nhật; mỗi kết quả được nhận tại trung tâm dưới dạng bản ghi log của edge trên topic log với `trigger` là `schedule` hoặc `on_site`, kể cả một lần kiểm tra thất bại; không có lần kiểm tra nào khởi động từ topic lệnh; lần kích hoạt bị ép được báo dưới dạng `ALERT_DEVICE_UNEXPECTED_ACTIVATION` |
| AT-12 Quy tắc của chính sách | Dàn dựng vi phạm để thử thời gian duy trì, hold-off, cooldown, lịch và hành động `none` | EDGE-AL-04, EV-01, EV-05, EV-06, EV-07 | Không có | Cảnh báo và sự kiện đúng như cấu hình; `ts_end` được đặt sau hold-off; hành động `none` cho sự kiện không có đối tượng `alert`; cảnh báo bị chặn cho `alert.raised` là `false` và `alert.suppressed_by` được đặt |
| AT-13 Đồng hồ | Chặn NTP; ép một lần nhảy đồng hồ; để điểm neo của một luồng trôi vượt ngưỡng đặt lại (cần đặt); ngắt rồi kết nối lại một camera | EDGE-TM-02 đến TM-06, IN-03 | Độ lệch đồng hồ (QR-12) | `clock_synced` false; điểm neo được đặt lại; có `ANCHOR_RESET` trong `alarms` sau khi trôi; `stream_state` là `down` trong lúc camera bị ngắt và các camera khác vẫn chạy; cảnh báo không bị ảnh hưởng |
| AT-14 Cập nhật và rollback | Cài một bản cập nhật có chữ ký nhưng không qua tự kiểm tra, khi uplink mất; làm cho Device management service không khả dụng; đưa một gói không ký; Operator ra lệnh rollback | EDGE-MG-01 đến MG-06 | Không có | Tự động rollback cục bộ; được báo cáo khi kết nối lại; gói không ký không được cài; rollback theo lệnh của Operator; các phiên bản đang dùng trong health khớp với phiên bản đang chạy sau mỗi thay đổi; lưu lượng quản lý do Edge AI unit kéo về qua mutual TLS theo chiều đi ra; Edge AI unit tiếp tục chạy các phiên bản đã áp dụng gần nhất trong lúc Device management service không khả dụng |
| AT-15 Quá tải | Tăng tải hoặc nhiệt độ vượt điều kiện C_edge | EDGE-RS-01 | Benchmark | Giảm tải đúng thứ tự quy định; giữ đường cảnh báo |
| AT-16 Khởi động lại | Kill pipeline và tắt bật nguồn Edge AI unit trong lúc có cảnh báo và khi còn mục outbox đang chờ | EDGE-RS-04, EV-03, HL-01, HL-03 | Không có | Watchdog khởi động lại; outbox được chuyển đi; `frame_seq` và `track_id` được đặt lại; các sự kiện đang mở lúc khởi động lại được đóng do mất track với `ts_end` được đặt; cảnh báo đang chạy lúc khởi động lại không được tiếp tục, các ngõ ra ở trạng thái tắt khi khởi động; nhận được last-will và health được publish lại |
| AT-17 Lỗi SEI | Đưa vào một luồng làm hỏng việc phân tích access unit | EDGE-VD-06 | Không có | Video vẫn được chuyển tiếp; báo động; phát hiện và cảnh báo không bị ảnh hưởng |
| AT-18 Giữ chuyển tiếp | Chạy với thời gian giữ bằng 0 và với thời gian giữ đã cấu hình | EDGE-VD-05 | Độ trễ từ ghi hình đến bản tin và độ trễ của đường video | Video chỉ bị trễ đúng bằng thời gian giữ; thời điểm cảnh báo không đổi |
| AT-19 Bằng chứng | Dàn dựng vi phạm; kiểm tra các upload | EDGE-EV-08, EV-09 | Chi phí encode JPEG (02 mục 6.1) | Snapshot sạch; clip từ `ts_start - pre` đến `ts_start + post`, bắt đầu ở keyframe, không re-encode |
| AT-20 Bảo mật | Quét cổng trên giao diện uplink; publish dưới một công trường khác; subscribe topic lệnh của Edge AI unit khác; kiểm tra mã hóa trên mọi kênh; kiểm tra buffer cục bộ có được mã hóa khi lưu hay không; kiểm tra kho khóa và các secret Edge AI unit đang giữ; kiểm tra giao diện phía công trường nằm trên phân đoạn cô lập; thử kích hoạt một thiết bị cảnh báo từ trung tâm qua topic commands | EDGE-SC-01 đến SC-06, AL-15, SF-07 | Danh mục kiểm tra bảo mật trước go-live | Không có dịch vụ nào lắng nghe trên uplink; các yêu cầu bị từ chối; mọi kênh được mã hóa; buffer cục bộ được mã hóa; khóa riêng được tạo trên Edge AI unit, không xuất ra được, nằm trong kho khóa gắn với phần cứng khi module hỗ trợ; Edge AI unit chỉ giữ khóa thiết bị của chính nó và secret của chính công trường của nó; giao diện phía công trường chỉ nằm trên phân đoạn cô lập; lệnh kích hoạt thiết bị cảnh báo bị từ chối |
| AT-21 Uplink suy giảm | Giới hạn băng thông uplink xuống dưới mức công trường cần trong lúc đang có hoạt động | EDGE-RS-02 | Hành vi khi uplink mất gói | Giảm tải theo thứ tự của EDGE-RS-01; sự kiện và bản tin phát hiện trước video live; có báo `LOAD_SHEDDING_ACTIVE`; cảnh báo không bị ảnh hưởng |

## 15. Các giá trị còn mở

| Giá trị | Bên phụ trách | Theo dõi tại |
|---------|---------------|--------------|
| Module đã lắp tại từng công trường và các hạng phần cứng | Thông tin từ chủ dự án | - |
| C_edge theo từng hạng phần cứng và phiên bản model; biên an toàn; thời lượng chạy đến ổn định nhiệt | Đo ở prototype | 02 mục 6.1 |
| Với suy luận trên sub-stream: độ phân giải và tốc độ frame của sub-stream theo từng model camera, độ chính xác phát hiện ở độ phân giải đó, chênh lệch thời điểm chụp giữa luồng chính và sub-stream, kích thước batch và hạn chờ batch, số camera mỗi unit | Đo trên board bằng công cụ benchmark | 02 các mục 2.1, 6.1 |
| F_inf theo từng camera hoặc quy tắc; độ chính xác phát hiện ở F_inf đó; mức sàn F_inf | Đo ở prototype, đội AI và model | 02, điểm còn mở |
| B, khoảng cách keyframe, thiết lập camera theo từng model | Thông tin từ chủ dự án | - |
| U_site theo từng công trường; hệ số dư địa h của uplink | Thông tin từ chủ dự án, đo | - |
| Thời lượng mất kết nối cần bao phủ (quyết định dung lượng đĩa) | Thông tin từ chủ dự án | 02 mục 8 |
| Mục tiêu T_alert; T_alert theo từng giai đoạn | Thông tin từ chủ dự án (đội an toàn); đo ở prototype | QR-17; 02 mục 5.5 |
| Thiết bị cảnh báo tại từng công trường; lựa chọn thiết bị cảnh báo | Thông tin từ chủ dự án | - |
| Giá trị chính sách cảnh báo: cooldown, lịch, tự động dừng, chu kỳ và lịch tự kiểm tra | Thông tin từ chủ dự án (đội an toàn) | 02 mục 5.3 |
| Hành vi khi không có chính sách hợp lệ, ngoài việc báo động | Quyết định của chủ dự án | 02, điểm còn mở |
| Giá trị quy tắc: thời gian duy trì tối thiểu, hold-off, cooldown, `pre` và `post` của clip, ngưỡng độ tin cậy | Đội AI và model | 02, điểm còn mở |
| Các giá trị `severity` cuối cùng, mã vi phạm, mã `alert.action` | Đặc tả giao diện, cùng đội an toàn | 04, điểm còn mở |
| UUID của SEI và bố cục payload cuối cùng | Đặc tả giao diện | 04 mục 8.2 |
| Chi phí CPU của việc chèn SEI và kích thước mỗi frame; chi phí encode JPEG | Đo ở prototype | 02 mục 6.1 |
| Nguồn `ts_capture` theo từng model camera; `camera_offset` | Đo ở prototype | 02 mục 4.1 |
| Nguồn NTP; ngưỡng độ lệch và ngưỡng điểm neo; chờ hay publish trước lần đồng bộ đầu tiên | Thiết kế chi tiết | 02 mục 4.2 |
| Chu kỳ health; các trường health đề xuất | Đặc tả giao diện | 04 mục 5; 02 mục 9 |
| Timeout không có frame của camera; backoff khi kết nối lại; ngưỡng báo động đĩa; kích thước hàng đợi gửi | Thiết kế chi tiết | 02 mục 11 |
| Thời gian giữ chuyển tiếp (bằng 0 trừ khi phép đo đòi hỏi) | Đo ở prototype | 04 mục 8.1 |
| S_det | Đo ở prototype | 01 mục 6; 04 mục 11 |
| Giao thức upload bằng chứng | Đặc tả giao diện | - |
| Phương thức truyền video và cửa sổ latency của SRT | Đo ở prototype, chủ dự án | - |
| Thời gian quan sát và ngưỡng cho rollout theo từng đợt và rollback | Thông tin từ chủ dự án | 02 mục 10 |
| Thời hạn hiệu lực của chứng chỉ; kho khóa gắn với phần cứng | Đặc tả bảo mật | 07, điểm còn mở |

## 16. Bổ sung trong tài liệu này

Bảy mục dưới đây vượt ra ngoài các tài liệu nguồn. Các mục này là một phần của thiết kế.

1. Các tên module không dùng trong tài liệu 02: dịch vụ đồng hồ, bộ báo cáo health, agent quản lý, watchdog, session MQTT (mục 3).
2. Cột mức ưu tiên của bảng module dùng như một thứ hạng (mục 3), suy ra từ 02 các mục 5.1 và 11 và 04 mục 7.2.
3. Các chuyển tiếp giữa các giá trị `uplink_state` và điều kiện `buffer_backlog_s` bằng 0 để rời trạng thái `recovering` (mục 7.4). Bản thân tên các trạng thái đã được chốt: chúng là các giá trị `uplink_state` của tài liệu 04 mục 5.
4. Thứ tự khởi động ở mục 12, gồm việc đặt mọi ngõ ra cảnh báo về tắt khi khởi động.
5. Khi khởi động lại: các sự kiện còn mở được đóng do mất track với `ts_end` đặt bằng `ts_capture` cuối cùng đã ghi nhận; một cảnh báo đang chạy lúc khởi động lại không được tiếp tục (mục 12).
6. Chuyển thông tin quy tắc nào nằm trong danh sách xác minh xuống Edge AI unit cùng với các quy tắc (mục 10).
7. Phương pháp của các bài kiểm tra nghiệm thu AT-04 (so sánh dữ liệu hình ảnh với luồng camera), AT-16, AT-17 và AT-20 (mục 14), vốn không được mô tả trong các tài liệu nguồn.

## 17. Suy luận trên sub-stream

Các thay đổi dưới đây nhằm tăng số camera mà một unit có thể phân tích (02 mục 2.1). Chúng là một phần của thiết kế.

1. Suy luận đọc sub-stream của camera, do camera gửi ở F_inf; luồng chính vẫn được chuyển tiếp về data center không thay đổi và không decode, kèm SEI thời điểm chụp. Mọi camera có AI đều đi qua Edge AI unit.
2. Edge AI unit decode các luồng suy luận trên bộ decode phần cứng của module và scale frame bằng phần cứng; bộ decode phát triển chỉ dùng cho phát triển và kiểm thử.
3. Bộ phát hiện chạy suy luận theo batch qua nhiều camera trên inference runtime của module, với độ chính xác giảm (reduced precision) và các bộ tăng tốc deep learning là tùy chọn được chọn theo benchmark.
4. Snapshot lấy từ keyframe luồng chính gần `ts_start` nhất, decode theo yêu cầu, hoặc frame sub-stream khi được cấu hình.
5. Số camera mỗi unit được đo trên board bằng một công cụ benchmark báo cáo số camera mỗi unit, tốc độ suy luận của từng camera, mức sử dụng CPU, GPU, bộ tăng tốc và bộ decode, bộ nhớ, nhiệt độ và độ trễ cảnh báo. Không giả định con số năng lực nào trước phép đo đó.

## Tài liệu liên quan

- [00. Tổng quan giải pháp](00-solution-overview.md)
- [01. Yêu cầu và giả định](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md)
- [05. Luồng burned-in và GPU server](05-burned-in-streams-and-gpu-server.md)
