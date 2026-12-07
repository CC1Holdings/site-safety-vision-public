# 02. Edge AI unit

## Mục đích

Tài liệu này định nghĩa Edge AI unit (thiết bị AI tại công trường): thiết bị loại Jetson đặt tại mỗi công trường xây dựng, kéo luồng từ camera, chạy phát hiện, áp dụng quy tắc vi phạm, phát cảnh báo thời gian thực tại công trường, phát metadata phát hiện và sự kiện vi phạm, đồng thời chuyển tiếp video của camera về trung tâm. Tài liệu nêu pipeline nội bộ, thời điểm ghi hình (capture timestamp), cảnh báo thời gian thực (P7), lựa chọn phần cứng, xử lý bằng chứng, store-and-forward khi mất kết nối uplink, báo cáo health, quản lý từ xa và hành vi khi lỗi, với mức chi tiết đủ để đội kỹ thuật bắt đầu thiết kế chi tiết và benchmark phần cứng.

Hai nguyên tắc được hiện thực ở đây. P1: suy luận chạy một lần cho mỗi camera, tại edge, không bao giờ chạy một lần cho mỗi người xem; mọi thao tác của người xem tại trung tâm không làm thay đổi khối lượng công việc trên edge. P7: cảnh báo an toàn được quyết định và phát ngay tại công trường bởi Edge AI unit, không phụ thuộc vào Site uplink (đường truyền Internet của công trường), trung tâm dữ liệu hay bước xác minh.

## 1. Trách nhiệm

| # | Trách nhiệm | Đầu ra |
|---|-------------|--------|
| R1 | Kéo luồng chính của từng camera được giao qua RTSP trên LAN của công trường, và sub-stream khi sub-stream được dùng cho suy luận hoặc được chuyển tiếp (mục 2.1) | Gói H.264 đã encode trong bộ nhớ |
| R2 | Chuyển tiếp luồng encode gốc của camera tới Ingest gateway (cổng tiếp nhận video tại trung tâm), theo chiều đi ra từ công trường | Một luồng video cho mỗi camera trên Site uplink |
| R3 | Decode luồng suy luận (sub-stream của camera, do camera gửi ở F_inf, mục 2.1) và chạy phát hiện ở F_inf frame mỗi giây cho mỗi camera | Các đối tượng được phát hiện trên mỗi frame được suy luận |
| R4 | Theo dõi đối tượng qua các frame | `track_id` ổn định cho mỗi người hoặc đối tượng |
| R5 | Áp dụng quy tắc vi phạm (thiếu mũ bảo hộ, thiếu dây an toàn, vào vùng cấm, các quy tắc khác theo từng công trường) | Cờ vi phạm trên mỗi đối tượng, sự kiện vi phạm |
| R6 | Phát cảnh báo thời gian thực tại công trường qua Site alert device (thiết bị cảnh báo tại công trường: còi, đèn chớp, loa), theo chính sách cảnh báo | Còi báo động, đèn chớp hoặc thông điệp giọng nói; khối `alert` trong sự kiện vi phạm |
| R7 | Publish bản tin phát hiện, sự kiện vi phạm và bản ghi log của edge lên Metadata bus (kênh truyền metadata) qua MQTT 5 với payload Protocol Buffers, và chỉ subscribe topic lệnh của chính nó trên cùng kết nối đi ra | Các topic `.../detections`, `.../events/edge`; `site/{site_id}/edge/{edge_id}/log`; `site/{site_id}/edge/{edge_id}/commands` |
| R8 | Tạo bằng chứng cho mỗi sự kiện vi phạm: snapshot và clip ngắn | Upload snapshot và clip; Event service đặt `snapshot_ref` và `clip_ref` |
| R9 | Đệm sự kiện, bằng chứng, metadata và video khi uplink mất; upload lại khi phục hồi | Buffer cục bộ trên đĩa |
| R10 | Báo cáo health, gồm trạng thái của các Site alert device | `site/{site_id}/edge/{edge_id}/health` |
| R11 | Nhận cấu hình, model, quy tắc và chính sách cảnh báo từ Device management service (dịch vụ quản lý thiết bị biên), có rollback | Cấu hình có phiên bản trên thiết bị |

Edge AI unit không re-encode video (mục 3), không vẽ bbox vào video (luồng burned-in (bbox vẽ sẵn vào hình) được tạo tại trung tâm, tài liệu 05), không phục vụ người xem, và không nhận kết nối đi vào từ internet: mọi kết nối đều do công trường mở theo chiều đi ra, vì công trường nằm sau NAT.

## 2. Pipeline nội bộ

```mermaid
flowchart LR
    CAM["Camera (luồng chính H.264 và sub-stream)"] -->|"RTSP pull trên LAN công trường"| RX["Bộ nhận luồng"]
    RX -->|"gói đã encode, frame giữ nguyên"| FWD["Bộ chuyển tiếp video"]
    RX -->|"gói đã encode"| RING["Ring buffer trước sự kiện (đã encode)"]
    RX -->|"gói sub-stream ở F_inf, keyframe luồng chính cho snapshot"| DEC["Bộ decode phần cứng"]
    DEC -->|"frame ở F_inf, đã scale về kích thước đầu vào của model"| DET["Bộ phát hiện (batch nhiều camera)"]
    DET --> TRK["Bộ theo dõi"]
    TRK --> RULES["Bộ xử lý quy tắc vi phạm"]
    RULES --> ALERT["Bộ điều khiển cảnh báo (đường ưu tiên)"]
    ALERT -->|"LAN công trường hoặc ngõ ra rơ-le"| SAD["Site alert device"]
    RULES --> META["Bộ dựng bản tin phát hiện"]
    RULES --> EVT["Bộ dựng sự kiện"]
    ALERT -->|"bản ghi cảnh báo"| EVT
    RING --> EVID["Bộ dựng bằng chứng (snapshot, clip)"]
    EVT --> EVID
    FWD -->|"push đi ra"| SUP["Site uplink"]
    META -->|"MQTT"| SUP
    EVT -->|"MQTT"| SUP
    EVID -->|"upload"| SUP
    FWD -.->|"uplink mất"| BUF["Buffer store-and-forward (đĩa)"]
    META -.->|"uplink mất"| BUF
    EVT -.->|"uplink mất"| BUF
    EVID -.->|"uplink mất"| BUF
    SUP --> CENTER["Ingest gateway và Metadata bus tại trung tâm"]
```

Các bước, cho mỗi camera:

1. **Pull.** Một session RTSP tới luồng chính của camera, nên camera không bị yêu cầu cấp bản sao thứ hai. Để suy luận, một session RTSP tới sub-stream của camera, do camera gửi ở F_inf (mục 2.1). Nếu sub-stream cũng được dùng cho các chế độ xem dạng grid, nó được chuyển tiếp thành một luồng riêng, không bị decode hay re-encode, và được chèn SEI từ điểm neo riêng của nó.
2. **Tách.** Các gói đã encode của luồng chính đi tới bộ chuyển tiếp video và ring buffer trước sự kiện, không thay đổi; luồng chính không được decode trên đường xử lý frame. Các gói đã encode của sub-stream đi tới bộ decode (và tới bộ chuyển tiếp của nó khi sub-stream được chuyển tiếp).
3. **Decode và lấy mẫu.** Bộ decode video phần cứng của module decode mọi frame của sub-stream (camera đã gửi sub-stream ở F_inf) và scale frame về kích thước đầu vào của model bằng phần cứng; các frame được chuyển cho bộ phát hiện ở F_inf. Bộ phát hiện chạy trên các batch gồm frame của nhiều camera (mục 2.1).
4. **Phát hiện và theo dõi.** Bộ phát hiện trả về lớp đối tượng, độ tin cậy và bbox; bộ theo dõi gán `track_id` ổn định khi đối tượng còn hiển thị, nên một người không đội mũ bảo hộ trong thời gian dài chỉ tạo một sự kiện, không phải một sự kiện cho mỗi frame.
5. **Quy tắc.** Quy tắc theo từng công trường (vùng, thiết bị bảo hộ bắt buộc, thời gian duy trì tối thiểu, ngưỡng độ tin cậy) đặt mã vi phạm trong `flags` của từng đối tượng. Một quy tắc kích hoạt khi điều kiện của nó đã đúng trên một track trong suốt thời gian duy trì tối thiểu của quy tắc đó.
6. **Cảnh báo.** Khi một quy tắc kích hoạt, bộ điều khiển cảnh báo áp dụng chính sách cảnh báo và điều khiển Site alert device (mục 5). Việc này diễn ra trước khi bất kỳ bản tin nào rời công trường.
7. **Phát.** Một bản tin phát hiện cho mỗi frame được suy luận trên topic detections; sự kiện vi phạm trên topic sự kiện của edge `.../events/edge`, từ đó Event service publish sự kiện đã hợp nhất (mục 7).
8. **Chuyển tiếp.** Bộ chuyển tiếp video chèn bản tin SEI mang `ts_capture` vào từng access unit (mục 3), rồi push luồng đã encode tới Ingest gateway, sau thời gian giữ chuyển tiếp (forwarding hold time) nếu có cấu hình (mục 3; mặc định bằng 0).

Định dạng bản tin được định nghĩa trong [tài liệu 04](04-detection-metadata-and-overlay.md): schema phiên bản 1, Protocol Buffers (tài liệu 04, mục 6). Bbox được chuẩn hóa 0..1, gốc ở góc trên bên trái, tương đối so với kích thước frame nguồn `w` x `h` (khi truyền, đề xuất dùng số nguyên 16 bit đã chuẩn hóa).

### 2.1 Suy luận trên sub-stream

Để tăng số camera mà một unit có thể phân tích, suy luận đọc sub-stream của camera ở tốc độ frame thấp thay vì decode luồng chính. Mọi camera có AI đều đi qua Edge AI unit.

- **Thiết lập camera.** Camera gửi sub-stream ở F_inf frame mỗi giây (ví dụ 5), cùng góc nhìn với luồng chính (không cắt khung), được đặt khi nghiệm thu lắp đặt. Vì vậy bbox đã chuẩn hóa (tài liệu 04, mục 3) áp dụng cho cả luồng chính lẫn sub-stream.
- **Luồng chính giữ nguyên.** Luồng chính được chuyển tiếp về data center đúng như hiện nay: không decode, không re-encode, với SEI mang `ts_capture` của chính nó (mục 3). Ring buffer trước sự kiện và các clip vẫn dùng luồng chính.
- **Decode bằng phần cứng.** Unit decode các sub-stream trên bộ decode video phần cứng của module và scale frame về kích thước đầu vào của model bằng phần cứng, nên CPU không phải xử lý frame đầy đủ.
- **Suy luận theo batch.** Bộ phát hiện chạy trên các batch gồm frame của nhiều camera. Một frame không chờ batch lâu hơn một hạn chờ đã cấu hình (dưới 1 / F_inf); mỗi camera góp nhiều nhất một frame cho mỗi batch, nên không camera nào bị bỏ đói.
- **Mốc thời gian.** Bản tin phát hiện mang `ts_capture` của frame sub-stream được suy luận, trên cùng đồng hồ edge với luồng chính (mục 4.1). Client xem vẫn khớp bản tin với frame luồng chính đang hiển thị theo `ts_capture` như trước (tài liệu 04, mục 8.1: `ts_capture` lớn nhất không muộn hơn frame, có nội suy). Chênh lệch giữa thời điểm chụp của luồng chính và sub-stream được đo trên board.
- **Snapshot.** Snapshot được tạo bằng cách decode theo yêu cầu keyframe của luồng chính gần `ts_start` nhất; nếu được cấu hình, dùng frame sub-stream đã decode gần `ts_start` nhất (mục 7.2).
- **Giảm tải.** Giảm tải sub-stream (mục 5.1) chỉ dừng việc chuyển tiếp chúng; sub-stream dùng cho suy luận vẫn được pull và decode, và việc suy luận của nó chỉ bị giảm ở các bước sau (sàn F_inf, các camera ưu tiên thấp nhất).
- **Năng lực.** Số camera mỗi unit với thiết kế này không được giả định: nó được đo trên board bằng benchmark ở mục 6.1.

## 3. Video chuyển tiếp là luồng gốc của camera

Quy tắc: **video chuyển tiếp về trung tâm là luồng H.264 đã encode gốc của camera. Edge AI unit không decode rồi re-encode luồng này.**

- Các gói được sao chép từ bộ nhận sang bộ chuyển tiếp. Được phép đổi container (ví dụ RTP sang MPEG-TS cho SRT) vì không động tới frame đã encode.
- Không có bbox, chữ hay mặt nạ nào được vẽ vào video chuyển tiếp, nên video ghi hình luôn là video sạch (không vẽ bbox) (P5).
- Thiết lập encoder (độ phân giải, bitrate B, khoảng cách keyframe, B-frame, âm thanh) được đặt trên camera. Stream relay (tầng phân phối luồng video) đặc biệt cần luồng không có B-frame để WebRTC pass-through; với SRS `keep_bframe on` (PROPOSED), camera có B-frame cũng giữ được SEI trên đường WebRTC.

| Lý do | Chi tiết |
|-------|----------|
| Chi phí | Re-encode trên edge sẽ chiếm năng lực encoder hoặc CPU mà việc suy luận cần, và làm giảm C_edge. |
| Phần cứng | Jetson Orin Nano không có bộ encode video bằng phần cứng (mục 6). Thiết kế cần encode tại edge sẽ không chạy được trên thiết bị này ở quy mô có ích. |
| Chất lượng | Mỗi lần re-encode làm mất chất lượng; bằng chứng nên càng gần đầu ra của camera càng tốt. |
| Đơn giản | Pass-through có ít kiểu lỗi hơn và ít thiết lập hơn cho mỗi công trường. |

Dữ liệu encode mới duy nhất mà edge tạo ra là snapshot bằng chứng (mục 7) và timestamp SEI. Edge chèn vào mỗi access unit của luồng chuyển tiếp một bản tin SEI loại "user data unregistered" (payload type 5) mang một UUID của dự án và `ts_capture` của frame đó. Bố cục payload đề xuất gồm UUID 16 byte (sẽ được cấp), 1 byte phiên bản, và `ts_capture` là giá trị UTC mili giây 64 bit không dấu, big-endian; bố cục cuối cùng nằm trong đặc tả giao diện (tài liệu 04, mục 8.2). Bản tin được chèn ở mọi frame, dù có được suy luận hay không, mà không decode hay re-encode: nó thêm một đơn vị dữ liệu vào bitstream còn dữ liệu hình ảnh không bị chạm đến, nên quy tắc trên vẫn đúng và video được ghi vẫn sạch (P5). Bản tin phát hiện không đi trong SEI; chúng ở lại Metadata bus, khóa theo `ts_capture`. Chi phí khoảng 30 byte mỗi frame, tức khoảng 6 kbit/s mỗi camera ở 25 frame mỗi giây (ước tính, cần xác nhận). Edge phải phân tích luồng đến ranh giới access unit để chèn bản tin; chi phí CPU cần đo trong benchmark (mục 6.1).

**Giữ chuyển tiếp.** Việc giữ chuyển tiếp là tùy chọn và mặc định bằng 0: bộ chuyển tiếp video push các gói đã encode của từng camera tới Ingest gateway ngay, không giữ lại, nên độ trễ live thấp nhất có thể. Thông thường không cần giữ, vì đường video vốn đã làm trễ video (buffer truyền tải trên uplink, Stream relay, jitter buffer trong trình duyệt) trong khi bản tin phát hiện chỉ đi một chặng, nên bản tin thường đến client trước. Việc giữ chỉ được bật khi prototype đo được độ trễ từ ghi hình đến bản tin khi đầy tải (mục 6.1) lớn hơn độ trễ của đường video từ edge đến frame được hiển thị, và khi đó chỉ giữ đúng phần thiếu giữa hai giá trị. Khi được bật, bộ chuyển tiếp giữ các gói đã encode của từng camera trong khoảng thời gian cố định đó, cấu hình cho từng Edge AI unit. Các gói chỉ bị trễ, không bị decode hay re-encode, nên quy tắc của mục này vẫn đúng. `ts_capture` và thông tin thời gian đi kèm trong video không đổi, vì chúng mô tả thời điểm ghi hình. Việc giữ là một độ trễ cố định, không phải một cổng chặn: bộ chuyển tiếp không bao giờ chờ một bản tin phát hiện cụ thể, và video không bao giờ bị dừng vì suy luận. Đường cảnh báo tại công trường không đi qua bộ chuyển tiếp (P7), nên cảnh báo không bị trễ. Khi được bật, việc giữ tốn thêm bộ nhớ cho mỗi camera khoảng `B x hold time`.

## 4. Thời điểm ghi hình và đồng bộ đồng hồ

`ts_capture` là thời gian epoch UTC tính bằng mili giây tại thời điểm một frame được ghi hình. Viewer client (ứng dụng xem trên trình duyệt) dùng nó để khớp bbox với frame video (P3, tài liệu 04); Recorder (hệ thống VMS ghi hình tại trung tâm) và Metadata store (kho lưu metadata) đánh chỉ mục theo nó; sự kiện dùng nó cho `ts_start` và `ts_end`.

**Yêu cầu: Edge AI unit đóng dấu thời gian cho `ts_capture` trong metadata và cho thông tin thời gian của video chuyển tiếp từ cùng một đồng hồ, đồng hồ của edge.** Các thành phần phía sau giữ nguyên time base này: Stream relay và phần đóng gói HLS của nó không thay bằng đồng hồ riêng, và Recorder cung cấp timeline của mình theo giờ thực (wall-clock) để playback.

### 4.1 Cách gán ts_capture

| Nguồn | Cách làm | Điều kiện | Điểm yếu |
|-------|----------|-----------|----------|
| A. Đồng hồ camera | Ánh xạ timestamp RTP của từng frame sang giờ thực bằng các RTCP sender report của camera | Camera đồng bộ NTP; sender report mang giờ thực hợp lệ | Phụ thuộc firmware của camera; cần kiểm chứng theo từng model. Đưa vào đồng hồ thứ hai |
| B. Đồng hồ edge (mặc định) | Neo theo từng luồng vào đồng hồ edge, khoảng cách giữa các frame lấy từ timestamp RTP | Edge đồng bộ NTP | Độ trễ encode của camera và độ trễ LAN phải được loại bỏ bằng một độ lệch, cần đo cho từng model camera |

Mặc định là B, tính từ một điểm neo theo từng luồng thay vì theo thời điểm đến của từng gói:

- Khi luồng bắt đầu và sau mỗi lần kết nối lại, ghi lại điểm neo (timestamp RTP của frame đầu tiên, giờ thực của edge).
- Với mỗi frame: `ts_capture = anchor_wallclock + (rtp_ts - anchor_rtp_ts) / clock_rate - camera_offset`. Khoảng cách giữa các frame lấy từ đồng hồ riêng của camera; jitter mạng không đi vào phép tính.
- Điểm neo được so sánh định kỳ với đồng hồ edge; khi vượt ngưỡng (cần đặt) thì điểm neo được đặt lại và `ANCHOR_RESET` được báo trong `alarms` trong health.
- Video chuyển tiếp mang `ts_capture` của từng frame dưới dạng SEI (mục 3), nên Viewer client đọc thời điểm ghi hình của frame đang hiển thị ngay từ video, trừ frame đầu tiên trong mỗi file ghi: Recorder làm mất SEI của frame đó và client suy ra thời điểm của nó từ frame kế tiếp (tài liệu 04, mục 8.2). Thông tin thời gian của luồng cũng giữ cùng time base, nên các phương án dự phòng vẫn khả dụng ở nơi player không đọc được SEI: time base của RTCP sender report cho WebRTC, program date time cho HLS, rồi đến thời gian của client trừ độ trễ đã đo (tài liệu 04, mục 8). Việc đọc SEI trên các trình duyệt đích cần kiểm chứng ở prototype.

### 4.2 Đồng bộ đồng hồ và lỗi đồng hồ

Mỗi Edge AI unit chạy một client NTP; camera dùng cùng nguồn khi hỗ trợ NTP. Nguồn (máy chủ đặt tại trung tâm, public pool, hoặc nguồn cục bộ tại công trường) cần quyết định. Edge báo cáo `clock_synced` và độ lệch ước tính, `clock_offset_ms`, trong health (mục 9). Trước lần đồng bộ đầu tiên sau khi khởi động, edge hoặc chờ hoặc publish (chọn trong thiết kế chi tiết). Cờ độ không chắc chắn về thời gian cho từng bản tin không có trong schema phiên bản 1; trạng thái ở mức Edge AI unit là `clock_synced` trong health. Cảnh báo không bao giờ chờ đồng bộ đồng hồ: chúng không phụ thuộc vào thời gian tuyệt đối.

| Tình huống | Ảnh hưởng | Hành vi |
|------------|-----------|---------|
| Độ lệch nhỏ | Thời gian tuyệt đối sai nhẹ | Chấp nhận; đo ở prototype |
| Độ lệch vượt ngưỡng (cần đặt) | Thời gian sự kiện và tìm kiếm sai khi playback | `clock_synced` false; báo động tới bộ phận vận hành; sự kiện vẫn được tạo |
| Nhảy đồng hồ (NTP sửa một lỗi lớn cùng lúc) | `ts_capture` bị gián đoạn | Đặt lại điểm neo trên mọi luồng; ghi log độ lớn bước nhảy; không sắp xếp lại các bản tin đã gửi |
| Đồng hồ camera sai, đồng hồ edge đúng | Chỉ ảnh hưởng nguồn A | Một lý do để mặc định chọn B |

Vì video và metadata dùng chung một đồng hồ edge và một điểm neo, lỗi đồng hồ edge đồng đều làm lệch cả hai cùng lúc: overlay vẫn khớp và chỉ có thời gian tuyệt đối bị sai.

## 5. Cảnh báo thời gian thực tại công trường

### 5.1 Vì sao cảnh báo chạy hoàn toàn trên edge

Mục đích của cảnh báo là ngăn tai nạn trước khi xảy ra, nên phải hành động trong vài giây và phải hoạt động được khi công trường bị cắt kết nối. Theo P7, toàn bộ quyết định chạy trên Edge AI unit: đánh giá quy tắc, chính sách cảnh báo, và điều khiển Site alert device qua LAN công trường hoặc ngõ ra rơ-le. Không bước nào chờ Site uplink, Ingest gateway, Metadata bus, Event service (dịch vụ quản lý sự kiện vi phạm) hay Verification service (dịch vụ xác minh trên GPU server).

Bên trong Edge AI unit, đường cảnh báo được ưu tiên hơn việc chuyển tiếp video và upload:

- Bộ điều khiển cảnh báo chạy như một process riêng (hoặc thread ưu tiên cao) với phần CPU được dành riêng; nó không bao giờ bị xếp hàng sau việc publish MQTT, upload bằng chứng, chuyển tiếp video hay backfill.
- Lệnh điều khiển thiết bị được gửi trước khi sự kiện vi phạm được dựng và publish. Việc ghi cảnh báo vào sự kiện diễn ra sau khi điều khiển thiết bị.
- Khi quá tải về tính toán, nhiệt độ hoặc Site uplink (mục 11), Edge AI unit giảm tải theo một thứ tự duy nhất: backfill, sub-stream, giảm F_inf xuống mức sàn đã cấu hình, rồi đến suy luận trên các camera ưu tiên thấp nhất (video vẫn được chuyển tiếp), không bao giờ bỏ đường cảnh báo của các camera vẫn đang được suy luận. Giảm tải sub-stream chỉ dừng việc chuyển tiếp chúng; sub-stream dùng cho suy luận vẫn được pull và decode (mục 2.1).

Cảnh báo được phát trước khi xác minh. Việc xác minh (tài liệu 05) về sau chỉ cập nhật bản ghi sự kiện; nó không bao giờ làm chậm hoặc hủy một cảnh báo đã phát. Các sự kiện bị bác bỏ được dùng để tinh chỉnh quy tắc và theo dõi tỷ lệ cảnh báo sai (mục 5.8).

### 5.2 Đường cảnh báo

```mermaid
flowchart TD
    FIRE["Điều kiện quy tắc trên một track"] --> PERS{"Đã đạt thời gian duy trì tối thiểu?"}
    PERS -->|"chưa"| WAIT["Tiếp tục đếm ở frame được suy luận kế tiếp"]
    PERS -->|"rồi"| POL{"Kiểm tra chính sách cảnh báo: lịch, cooldown theo track và vùng, đã đang hoạt động"}
    POL -->|"bị chặn"| EVONLY["Chỉ tạo sự kiện, alert.raised false"]
    POL -->|"được phép"| SEL["Chọn hành động và thiết bị theo quy tắc, mức độ nghiêm trọng, camera, vùng"]
    SEL --> ACT["Điều khiển Site alert device"]
    ACT --> STOP["Chạy đến khi được báo nhận hoặc hết thời gian tự động dừng"]
    ACT --> REC["Ghi khối alert vào sự kiện vi phạm"]
    REC --> PUB["Publish sự kiện (outbox, đệm nếu uplink mất)"]
    PUB -.->|"đường phụ, cần uplink"| ESC["Event service chuyển cấp tới giám sát"]
```

### 5.3 Chính sách cảnh báo

Chính sách cảnh báo được cấu hình tập trung, lưu và thực thi trên edge.

| Trường | Ý nghĩa |
|--------|---------|
| Hành động theo quy tắc và mức độ nghiêm trọng | `light`, `siren`, `voice` (kèm mã định danh thông điệp giọng nói), hoặc mã kết hợp được định nghĩa cùng lựa chọn thiết bị cảnh báo (mục 5.4), như trong `alert.action` (tài liệu 04). `none` nghĩa là không cảnh báo: khi đó sự kiện không mang đối tượng `alert` |
| Ánh xạ thiết bị | Site alert device nào phục vụ từng camera và từng vùng |
| Thời gian duy trì tối thiểu | Không do chính sách đặt. Nó thuộc về quy tắc (mục 2, bước 5): khi điều kiện đã đúng trên một track trong suốt thời gian duy trì tối thiểu của quy tắc, sự kiện vi phạm được mở và chính sách được đánh giá cùng thời điểm đó. Nó hạn chế cảnh báo sai và là một phần của T_alert |
| Cooldown | Theo track và theo vùng: không có cảnh báo mới cho cùng quy tắc trong thời gian cooldown |
| Lịch | Thời điểm cảnh báo hoạt động theo vùng hoặc quy tắc (ví dụ giờ làm việc, ca làm); ngoài các khung này, sự kiện vẫn được tạo. Cũng là lịch của việc kiểm tra tự động Site alert device (mục 5.9) |
| Tự động dừng | Thời lượng cảnh báo tối đa, sau đó thiết bị bị tắt dù chưa được báo nhận |
| Báo nhận | Chấp nhận các nguồn báo nhận nào: nút bấm tại công trường, giám sát trong ứng dụng |
| Chuyển cấp | Event service có chuyển cấp hay không, và chuyển tới ai, khi cảnh báo không được báo nhận (đường phụ, phụ thuộc uplink) |
| Phiên bản chính sách | Được báo trong health dưới dạng `alert_policy_version`, để một cảnh báo có thể truy ngược về chính sách đang áp dụng lúc đó |

Phân phối và hoạt động offline:

- Device management service phân phối chính sách giống như quy tắc và model (mục 10): có phiên bản, có chữ ký, theo từng đợt, có thể hoàn tác.
- Edge lưu chính sách đang dùng và chính sách trước đó trên đĩa cục bộ và nạp chúng khi khởi động mà không cần liên lạc với trung tâm. Nhờ vậy cảnh báo vẫn hoạt động khi mất kết nối uplink và sau khi khởi động lại trong lúc mất kết nối.
- Chính sách mới được kiểm tra tính hợp lệ trên edge (tham chiếu tới camera, vùng và thiết bị hiện có) trước khi kích hoạt; chính sách không hợp lệ bị từ chối và chính sách hiện tại vẫn được giữ.
- Edge AI unit không có chính sách hợp lệ sẽ không phát cảnh báo nào và báo mã báo động `NO_VALID_ALERT_POLICY` trong trường health `alarms`. Trạng thái này phải hiển thị được tại trung tâm.

### 5.4 Site alert device

Site alert device là còi báo động, đèn chớp hoặc loa tại công trường, chỉ do Edge AI unit điều khiển qua mạng công trường tách biệt hoặc qua ngõ ra rơ-le.

| Phương án | Đấu nối | Phát hiện lỗi | Ưu điểm | Nhược điểm |
|-----------|---------|---------------|---------|------------|
| Ngõ ra rơ-le từ chân output của chính Edge AI unit qua bo rơ-le | GPIO của Edge AI unit tới bo rơ-le tới mạch nguồn của còi và đèn chớp; chiều dài cáp bị giới hạn bởi mặt bằng công trường | Mặc định không có phản hồi: đèn hỏng hoặc dây đứt không được phát hiện. Cần một ngõ vào phản hồi (cảm biến dòng hoặc tiếp điểm) để phát hiện lỗi | Đơn giản; không phụ thuộc mạng; vẫn hoạt động nếu switch LAN của công trường hỏng | Thiết bị cảnh báo phải ở gần Edge AI unit; mỗi thiết bị một tuyến cáp; cần thi công điện tại công trường |
| Module rơ-le mạng | LAN công trường tới module rơ-le tới còi và đèn chớp | Module trả lời yêu cầu trạng thái, nên phát hiện được "unreachable"; lỗi mạch đầu ra vẫn cần ngõ vào phản hồi | Thiết bị cảnh báo có thể đặt ở bất kỳ đâu trên LAN công trường; nhiều Edge AI unit có thể dùng chung một module | Phụ thuộc LAN công trường và nguồn của module; thêm một thiết bị mạng cần bảo mật |
| Loa mạng với thông điệp giọng nói ghi sẵn | LAN công trường (có thể cấp nguồn qua cáp mạng) | Loa trả lời yêu cầu trạng thái; việc xác nhận đã phát hay chưa phụ thuộc vào giao diện của thiết bị (cần xác nhận) | Chỉ dẫn bằng giọng nói ("hãy đội mũ bảo hộ", "rời khỏi vùng") cho công nhân biết phải làm gì, không chỉ biết là có sự cố | Tiếng ồn tại công trường có thể át giọng nói; cần ghi âm thông điệp cho từng ngôn ngữ; cấu hình nhiều hơn |
| Cả hai (còi và đèn chớp qua rơ-le cộng với loa) | Cả hai cách trên | Cả hai cách trên | Đèn chớp và còi tạo mức khẩn cấp, giọng nói dùng khi chỉ dẫn có ích | Chi phí và việc lắp đặt hai loại thiết bị |
| Cảnh báo đeo trên người (về sau) | Liên kết vô tuyến tới thiết bị công nhân đeo | Cần thiết kế | Đến đúng người liên quan, kể cả khi ồn | Cần nhận diện công nhân và mạng vô tuyến; không có trong phiên bản đầu |

Khuyến nghị: còi và đèn chớp điều khiển qua rơ-le làm nền tảng (qua module rơ-le mạng khi thiết bị cảnh báo không đặt cạnh Edge AI unit), cộng thêm loa mạng ở nơi chỉ dẫn bằng giọng nói có ích. Trước hết cần xác nhận mỗi công trường đã có hoặc đang dự kiến những thiết bị cảnh báo nào. Nên có ngõ vào phản hồi để phát hiện lỗi cho các thiết bị điều khiển qua rơ-le.

### 5.5 T_alert và cách đo

T_alert là thời gian từ lúc vi phạm hiện ra trước camera đến lúc Site alert device hành động. Mục tiêu: cần đặt. Giá trị: cần đo.

| Giai đoạn | Phụ thuộc vào | Giá trị | Phương pháp đo |
|-----------|---------------|---------|----------------|
| 1. Camera ghi hình và encode | Model camera và thiết lập encoder | Cần đo | Hiển thị một đồng hồ đang chạy trước camera; so sánh đồng hồ trong frame nhận được với thời điểm edge nhận |
| 2. Pull và decode trên edge | LAN, bộ decode, khoảng cách keyframe | Cần đo | Log trên edge theo từng frame: thời điểm nhận gói, thời điểm decode xong |
| 3. Chờ frame được suy luận kế tiếp | F_inf: tối đa một khoảng suy luận (1 / F_inf) | Cần đo | Log trên edge: từ decode xong đến bắt đầu suy luận |
| 4. Suy luận và thời gian duy trì quy tắc | Model, tải C_edge; thời gian duy trì tối thiểu của quy tắc | Cần đo; thời gian duy trì là phần được cấu hình | Log trên edge: bắt đầu suy luận, suy luận xong, quy tắc kích hoạt |
| 5. Điều khiển thiết bị | Phản hồi của rơ-le hoặc thiết bị mạng | Cần đo | Log trên edge về lệnh đã gửi; quan sát phản hồi của thiết bị từ bên ngoài |

Phương pháp đầu-cuối: dàn dựng một vi phạm trước camera (ví dụ một người bước vào vùng đã đánh dấu) trong khi một camera độc lập có tốc độ frame cao quay cả hiện trường lẫn Site alert device. T_alert là thời gian giữa vi phạm trong bản quay đó và lúc thiết bị hành động. Lặp lại ở tải C_edge và ở F_inf đã chọn. Log theo từng giai đoạn trên edge giải thích tổng thời gian. Prototype Giai đoạn 1 đo T_alert tại một công trường.

### 5.6 Báo nhận và tự động dừng

- **Nút bấm tại công trường.** Một nút vật lý nối vào ngõ vào của Edge AI unit hoặc của module rơ-le, có id ổn định riêng được cấp khi provisioning và được liệt kê trong ánh xạ thiết bị của chính sách cảnh báo. Hoạt động không cần uplink. Dừng cảnh báo đang chạy của vùng và ghi `alert.ack.ts` và `alert.ack.by` dưới dạng `site-button:{button_id}`.
- **Giám sát trong ứng dụng.** Event service kiểm tra quyền của người dùng, ghi log thao tác và publish lệnh `alert_ack` với QoS 1 trên `site/{site_id}/edge/{edge_id}/commands` ([tài liệu 04, mục 4.2](04-detection-metadata-and-overlay.md)). Edge AI unit, chỉ subscribe topic lệnh của chính nó qua kết nối MQTT đi ra sẵn có, sẽ dừng thiết bị cảnh báo và publish lại sự kiện kèm `alert.ack`; `alert.ack.by` là id người dùng. Lệnh là idempotent theo `event_id`. Lệnh phụ thuộc uplink: nếu uplink mất, cảnh báo dừng bằng nút bấm tại công trường hoặc bằng tự động dừng. Lệnh mang thời hạn; Edge AI unit bỏ qua lệnh khi lệnh đã hết hạn hoặc cảnh báo không còn hoạt động, và Event service chỉ báo lệnh báo nhận đã chuyển tới nơi khi sự kiện kèm `alert.ack` quay về (tài liệu 04, mục 4.2).
- **Tự động dừng.** Nếu không được báo nhận, thiết bị cảnh báo bị tắt sau thời gian timeout của chính sách; sự kiện giữ `alert.ack` là null và đặt `alert.ts_stop` với `alert.stop_reason` là `timeout`, để có thể báo cáo các cảnh báo chưa được báo nhận.
- Việc báo nhận được ghi log trên edge và trong sự kiện. Báo nhận chỉ dừng thiết bị cảnh báo; không đóng sự kiện vi phạm, sự kiện đóng khi điều kiện không còn.

### 5.7 Bản ghi cảnh báo trong sự kiện vi phạm

Sự kiện vi phạm mang một khối `alert` tùy chọn (định nghĩa chính thức ở tài liệu 04): `raised`, `ts_alert` (thời gian epoch UTC tính bằng mili giây khi thiết bị được điều khiển), `action`, `devices` (danh sách mã định danh thiết bị cảnh báo), `ack` (`ts`, `by`) hoặc null, cùng các trường tùy chọn `ts_stop`, `stop_reason` (`ack`, `timeout`, `restart`) và `suppressed_by` (`cooldown`, `schedule`, `already_active`, `no_device`); khi `raised` là false, `ts_alert` là null và `devices` rỗng. Edge publish lại sự kiện với `rev` cao hơn khi cảnh báo được báo nhận hoặc bị dừng.

### 5.8 Kiểm soát nhờn cảnh báo

Cảnh báo sai thường xuyên khiến công nhân quen với việc phớt lờ còi. Các biện pháp kiểm soát:

- Thời gian duy trì tối thiểu theo từng quy tắc (mục 2) và cooldown theo từng track và từng vùng (mục 5.3).
- Lịch, để các vùng không bị cảnh báo ngoài thời gian làm việc.
- Chỉ cảnh báo với những quy tắc và mức độ nghiêm trọng mà phản ứng tại công trường là hữu ích; các quy tắc khác chỉ tạo sự kiện.
- Giám sát tại trung tâm: số cảnh báo mỗi vùng mỗi ngày, và tỷ lệ sự kiện đã cảnh báo nhưng sau đó bị Verification service bác bỏ. Ngưỡng kích hoạt việc rà soát quy tắc cần đặt.
- Các sự kiện bị bác bỏ được dùng để tinh chỉnh quy tắc và model; thay đổi được đưa ra qua rollout theo từng đợt (mục 10).

### 5.9 Tự kiểm tra và trạng thái thiết bị

- Mỗi Site alert device được Edge AI unit tự động kiểm tra theo lịch trong chính sách cảnh báo (chu kỳ cần đặt; kiểm tra bằng âm thanh cần lịch thống nhất với công trường). Kiểm tra thủ công, ví dụ sau khi sửa chữa, chỉ được bắt đầu tại công trường, bằng một nút bấm hoặc ngõ vào bảo trì trên Edge AI unit hoặc trên module rơ-le. Không có lệnh kiểm tra từ xa (FR-36). Edge AI unit publish từng kết quả kèm nguồn kích hoạt (`schedule` hoặc `on_site`) dưới dạng bản ghi log của edge trên `site/{site_id}/edge/{edge_id}/log` (tài liệu 04, mục 5.1) và ghi thời điểm của lần kiểm tra thành công gần nhất dưới dạng `last_test_ts`.
- Thiết bị mạng được polling trạng thái; ngõ ra rơ-le có ngõ vào phản hồi được kiểm tra khi được điều khiển và trong các lần kiểm tra.
- Trạng thái thiết bị tới trung tâm trong bản tin health dưới dạng `alert_devices` (mục 9): `ok`, `unreachable` hoặc `fault`. Thiết bị không ở trạng thái `ok` sẽ phát báo động bảo trì tại trung tâm.

### 5.10 Khoảng trống an toàn và phạm vi của hệ thống

- **Khoảng trống an toàn.** Nếu một Edge AI unit ngừng hoạt động, các camera của nó không có cảnh báo. Biện pháp giảm thiểu: watchdog khởi động lại pipeline và Edge AI unit; báo động heartbeat tại trung tâm khi bản tin health ngừng (cần uplink); giữ một Edge AI unit dự phòng cho mỗi công trường hoặc mỗi khu vực địa lý để thay nhanh Edge AI unit hỏng. Giám sát công trường phải được thông báo khi cảnh báo không khả dụng ở khu vực của họ.
- **Phạm vi.** Hệ thống này hỗ trợ việc giám sát an toàn tại công trường. Nó không thay thế giám sát, bảo vệ vật lý hay các khóa liên động an toàn đã được chứng nhận, và không được dùng làm khóa liên động an toàn.

## 6. Cân nhắc phần cứng

Các dữ kiện đã biết:

- Jetson Nano gốc (4 GB) có bộ encode và decode H.264/H.265 bằng phần cứng; software stack của nó đã hết vòng đời hỗ trợ.
- Jetson Orin Nano không có bộ encode video bằng phần cứng.
- Module đang lắp tại các công trường chưa được xác nhận.
- Trên các module Jetson, bộ nhớ được dùng chung giữa CPU và GPU: model, bộ theo dõi, buffer của bộ decode, ring buffer và hệ điều hành cùng cạnh tranh bộ nhớ này.

Vì edge không re-encode video và không tạo luồng burned-in, bộ encode video bằng phần cứng không cần cho đường chính. Suy luận dùng bộ decode video phần cứng (sub-stream ở F_inf và keyframe luồng chính cho snapshot, mục 2.1) và suy luận theo batch trên GPU (và trên các bộ tăng tốc deep learning khi module có và model chạy được trên đó). Module cần: decode C_edge luồng ở bitrate B (khả năng decode cần xác nhận theo từng module); năng lực GPU cho model ở F_inf trên C_edge camera, còn dư địa cho đường cảnh báo; bộ nhớ dùng chung cho C_edge pipeline và các ring buffer; ổ lưu trữ chịu được ghi liên tục cho buffer (mục 8); dư địa nhiệt cho vỏ tủ tại công trường; I/O cho ngõ ra rơ-le và ngõ vào báo nhận nếu đấu trực tiếp (mục 5.4); và software stack còn được hỗ trợ trong suốt vòng đời vận hành.

| Phương án phần cứng | Ưu điểm | Nhược điểm |
|--------------|---------|------------|
| Giữ Jetson Nano gốc ở nơi đã lắp | Không phải mua mới; có bộ encode và decode bằng phần cứng | Stack hết vòng đời: không có cập nhật bảo mật, hạn chế với các runtime model mới hơn; bộ nhớ dùng chung 4 GB giới hạn C_edge |
| Module đời mới hơn (ví dụ Orin Nano) cho các lần mua mới | Stack còn được hỗ trợ; dự kiến nhiều năng lực tính toán hơn | Không có bộ encode bằng phần cứng (chấp nhận được ở đây); chi phí; phải xác nhận lại model |
| Đội thiết bị hỗn hợp | Tận dụng thiết bị đã lắp | Hai image, hai bộ benchmark, hai luồng rollout |

Khuyến nghị: xác nhận module đã lắp tại từng công trường; mua module thế hệ hiện tại, vì stack của Nano gốc đã hết vòng đời. Các Nano gốc tiếp tục sử dụng tạo thành một hạng phần cứng riêng với C_edge, image và ngày thay thế theo kế hoạch của riêng nó.

### 6.1 Xác định C_edge bằng benchmark

C_edge không được giả định. Nó được đặt theo từng hạng phần cứng và phiên bản model bằng benchmark trên module thật với luồng camera thật của công trường: cố định thiết lập camera (gồm độ phân giải và tốc độ frame của sub-stream, mục 2.1), model và kích thước đầu vào, F_inf, kích thước batch và hạn chờ batch, bộ theo dõi và quy tắc; thêm từng camera một; ở mỗi bước chạy đến trạng thái ổn định nhiệt trong vỏ tủ đích (thời lượng cần quyết định). C_edge là số camera lớn nhất mà mọi tiêu chí còn đạt, trừ đi một biên an toàn (cần quyết định). Công cụ benchmark của phần mềm edge báo cáo, cho từng bước, số camera mỗi unit, tốc độ suy luận đạt được của từng camera, mức sử dụng CPU, GPU, bộ tăng tốc deep learning và bộ decode phần cứng, bộ nhớ, nhiệt độ và phần độ trễ cảnh báo diễn ra trên unit.

| Phép đo | Lý do |
|---------|-------|
| Tốc độ suy luận đạt được cho mỗi camera so với F_inf | Phát hiện không được lặng lẽ tụt lại phía sau |
| Độ trễ từ ghi hình đến bản tin, và các giai đoạn 2 đến 4 của T_alert | Đặt thời gian hết hạn dữ liệu (staleness timeout) của overlay và, khi so với độ trễ của đường video, quyết định có cần giữ chuyển tiếp hay không; cảnh báo phải nằm trong mục tiêu khi đầy tải |
| Mức dùng GPU, CPU, bộ nhớ, đỉnh và ổn định | Dư địa cho các lần cập nhật model |
| Mức sử dụng bộ decode phần cứng (sub-stream và keyframe cho snapshot) | Decode có thể là giới hạn trước khi đến năng lực tính toán |
| Kích thước batch và thời gian chờ batch | Batch tăng thông lượng nhưng không được kéo dài đường cảnh báo quá hạn chờ batch |
| Nhiệt độ và các sự kiện throttling | Vỏ tủ tại công trường nóng |
| Frame bị rớt hoặc trễ trong video chuyển tiếp | Việc chuyển tiếp không được chịu ảnh hưởng từ tải suy luận |
| Chi phí CPU của việc chèn SEI (phân tích luồng đến ranh giới access unit) ở C_edge luồng | Việc chèn chạy trên mọi frame của mọi luồng và cạnh tranh CPU với suy luận và decode |
| Tốc độ ghi đĩa khi store-and-forward đang hoạt động | Buffer không được làm pipeline thiếu tài nguyên |
| Độ chính xác phát hiện trên cảnh quay thực tế của công trường ở F_inf đã chọn | F_inf thấp hơn tiết kiệm tính toán nhưng có thể bỏ sót vi phạm ngắn và kéo dài T_alert |

Mọi bản cập nhật model làm đổi model hoặc kích thước đầu vào đều chạy lại benchmark trước khi rollout.

## 7. Sự kiện vi phạm và bằng chứng

### 7.1 Vòng đời sự kiện

Một sự kiện vi phạm (định dạng ở tài liệu 04) được tạo khi một điều kiện quy tắc đúng trên một đối tượng được theo dõi trong thời gian duy trì tối thiểu của quy tắc. Cảnh báo tại công trường được đánh giá cùng thời điểm đó (mục 5.2).

```mermaid
sequenceDiagram
    participant R as Bộ xử lý quy tắc
    participant A as Bộ điều khiển cảnh báo
    participant E as Bộ dựng sự kiện
    participant V as Bộ dựng bằng chứng
    participant B as Metadata bus
    participant S as Event service
    R->>A: quy tắc kích hoạt (track, quy tắc, vùng)
    A->>A: kiểm tra chính sách, điều khiển Site alert device
    R->>E: mở sự kiện
    A->>E: bản ghi cảnh báo
    E->>V: yêu cầu snapshot và clip quanh ts_start
    E->>B: publish sự kiện rev 1, ts_end null
    V->>S: upload snapshot, rồi clip
    R->>E: điều kiện hết hoặc mất track
    E->>B: publish sự kiện có ts_end, rev cao hơn
    Note over S: gắn các ref, yêu cầu xác minh cho các quy tắc cần
```

- **Mở.** `event_id` được tạo trên edge (ví dụ UUID) để sự kiện có thể được tạo khi offline. `ts_start` là `ts_capture` của frame đầu tiên mà điều kiện đúng. Với quy tắc có vùng, `zone_id` nêu vùng của quy tắc đã kích hoạt. `verification` là `pending` với các quy tắc được gửi đi xác minh và `not_required` với các quy tắc còn lại.
- **Cập nhật.** Mỗi lần publish mang đầy đủ sự kiện với `rev` được tăng; consumer giữ `rev` cao nhất cho mỗi `event_id`. Cập nhật xảy ra khi có `ts_end`, khi `track_ids` đổi, và khi cảnh báo được báo nhận hoặc dừng.
- **Chuyển giao.** Mỗi sự kiện được ghi vào một outbox bền vững trước khi publish và chỉ bị xóa sau khi broker báo nhận (tài liệu 04, mục 7.2). Consumer khử trùng lặp theo `event_id` và `rev`.
- **Đóng.** `ts_end` được đặt khi điều kiện dừng trong một khoảng hold-off (theo từng quy tắc) hoặc khi mất track.
- **Chặn trùng.** Cùng một quy tắc trên cùng một track không mở sự kiện mới trong thời gian cooldown (theo từng quy tắc).
- **Xác minh.** Edge không bao giờ đặt `confirmed` hay `rejected`; Verification service làm việc đó, thông qua Event service (tài liệu 05).

### 7.2 Snapshot và clip

- **Snapshot.** Một ảnh tĩnh sạch (không có bbox, P5) tại hoặc gần `ts_start`, lấy từ keyframe của luồng chính gần `ts_start` nhất, được decode theo yêu cầu (hoặc, nếu được cấu hình, frame sub-stream đã decode gần `ts_start` nhất, mục 2.1), encode thành JPEG trên edge (chi phí encode cần đo), được băm trên edge bằng một hàm băm mật mã và mã băm được gửi kèm khi upload, upload lên Event service, nơi kiểm tra mã băm, lưu ảnh và đặt `snapshot_ref`.
- **Clip.** Từ `ts_start - pre` đến `ts_start + post` (theo từng quy tắc, giá trị cần quyết định), cắt từ luồng đã encode mà không re-encode, được băm trên edge theo cùng cách, upload lên Event service, nơi kiểm tra mã băm, lưu clip và đặt `clip_ref`. Edge luôn publish `snapshot_ref` và `clip_ref` là `null` (tài liệu 04, mục 4). Ring buffer chứa ít nhất `pre` cộng một khoảng keyframe để clip bắt đầu ở keyframe; bộ nhớ cho mỗi camera xấp xỉ `B x (pre + keyframe interval)`, được tính trong benchmark.
- Verification service lấy đầu vào từ clip và snapshot đã upload (`clip_ref`, `snapshot_ref`). Recorder chỉ là nguồn dự phòng để lấy thêm ngữ cảnh (tài liệu 05).

## 8. Store-and-forward khi mất kết nối uplink

Trong thời gian mất kết nối, Edge AI unit tiếp tục chạy phát hiện, quy tắc và cảnh báo, và đệm những gì lẽ ra đã gửi.

| Lớp | Nội dung | Thứ tự khi phục hồi | Thứ tự bỏ khi buffer đầy |
|-----|----------|---------------------|--------------------------|
| A | Sự kiện vi phạm, gồm bản ghi cảnh báo và báo nhận, cùng bản ghi log của edge | Đầu tiên | Không bao giờ bị bỏ theo chính sách; nếu đĩa đầy bởi lớp A, báo động health nghiêm trọng |
| B | Snapshot bằng chứng | Thứ hai | Sau E, D và C |
| C | Clip bằng chứng | Thứ ba | Sau E và D |
| D | Bản tin phát hiện | Thứ tư | Cũ nhất trước, sau E |
| E | Video liên tục không nằm trong clip của sự kiện | Cuối cùng, chạy nền | Đầu tiên, cũ nhất trước |

Khi phục hồi:

1. Thiết lập lại session MQTT và publish trước tiên các sự kiện lớp A đã đệm từ outbox, theo thứ tự `ts_start`, để Event service biết về các cảnh báo đã phát trong thời gian mất kết nối.
2. Tiếp tục ngay việc push video live và các bản tin phát hiện live, song song với bước 1.
3. Upload bằng chứng lớp B và C, sự kiện cũ nhất trước.
4. Publish các bản tin phát hiện lớp D, cũ nhất trước, trên `site/{site_id}/cam/{camera_id}/detections/backfill`. Chỉ Metadata store tiêu thụ topic này; client live không bao giờ subscribe vào đó.
5. Backfill video lớp E cho khoảng trống, cũ nhất trước, cho Recorder, dưới dạng một luồng backfill riêng cho từng camera.

Backfill bị giới hạn tốc độ theo từng Edge AI unit: Device management service đặt giới hạn cho mỗi Edge AI unit sao cho tổng của các Edge AI unit trong một công trường nằm trong phần băng thông còn trống của U_site (một phần chia cố định ở phiên bản 1). Khi thiếu băng thông, sự kiện và bản tin phát hiện được ưu tiên hơn video live và Edge AI unit giảm tải theo thứ tự ở mục 5.1 (mục 11). Lịch sử health không được đệm; chỉ gửi trạng thái hiện tại và một bản tóm tắt đợt mất kết nối, trong các trường health `uplink_state` và `last_outage` (bắt đầu, kết thúc, số byte đã đệm, số byte đã bỏ; tài liệu 04, mục 5). Thời lượng buffer video xấp xỉ `disk_available_for_video / (C_edge x B)`; thời lượng mất kết nối cần bao phủ do chủ dự án quyết định và xác định dung lượng đĩa.

## 9. Báo cáo health

Edge publish trên `site/{site_id}/edge/{edge_id}/health` theo chu kỳ cố định và khi trạng thái thay đổi. Tài liệu 04 là nguồn chính thức cho schema; nội dung từ Edge AI unit này gồm:

| Nhóm | Nội dung (tên trường theo tài liệu 04 nếu đã định nghĩa) |
|------|-----------------------------------------------------------|
| Định danh và phiên bản | `edge_id`, `site_id`, `sw_version`, `model_version`, `alert_policy_version`; đề xuất: hạng phần cứng, phiên bản bộ quy tắc và cấu hình |
| Thời gian | `ts`, `clock_synced`, `clock_offset_ms` |
| Theo từng camera | `cameras[]`: `camera_id`, `stream_state`, `inference_fps`, `last_frame_ts`, `dropped_frames`; đề xuất: trạng thái bộ chuyển tiếp |
| Tài nguyên và uplink | `temperature_c`, `cpu_pct`, `gpu_pct`, `mem_pct`, `disk_free_bytes`, `throttled`, `buffer_backlog_s`, `buffer_backlog_bytes`, `buffer_oldest_age_s`, `uplink_state`, `last_outage` |
| Site alert device | `alert_devices[]`: `id`, `state` (`ok`, `unreachable`, `fault`), `last_test_ts` |
| Báo động | `alarms`: các mã báo động đang hoạt động (mục 11; danh sách ở tài liệu 04, mục 5), gồm `NO_VALID_ALERT_POLICY` |

Kết nối MQTT dùng bản tin last-will để trung tâm biết về các lần ngắt kết nối không bình thường; trung tâm phát báo động "edge unreachable" khi health ngừng quá một timeout (cần đặt).

## 10. Quản lý từ xa

Device management service tại trung tâm đăng ký các Edge AI unit và phân phối cấu hình, model, quy tắc và chính sách cảnh báo bằng rollout theo từng đợt và rollback. Mọi lưu lượng quản lý đều do công trường khởi tạo theo chiều đi ra.

| Hạng mục | Ví dụ |
|----------|-------|
| Cấu hình | Danh sách camera và URL RTSP, tham chiếu thông tin xác thực, sub-stream được chuyển tiếp luôn hoặc không bao giờ theo từng camera (phiên bản 1 không có điều khiển theo yêu cầu), luồng suy luận và nguồn snapshot theo từng camera (mục 2.1), F_inf, kích thước batch và hạn chờ batch, thiết lập truyền tải, giới hạn tốc độ |
| Quy tắc | Vùng theo từng camera, thiết bị bảo hộ bắt buộc, ngưỡng, thời gian duy trì tối thiểu, `pre` và `post` của clip |
| Chính sách cảnh báo | Mục 5.3 |
| Model | Tệp model phát hiện và thiết lập đầu vào; inference engine được build theo từng hạng phần cứng trên module |
| Software image | Hệ điều hành, runtime, phần mềm pipeline |

Mọi hạng mục đều có phiên bản; phiên bản đang dùng được báo trong health, để một lần phát hiện hoặc một cảnh báo có thể truy ngược về thứ đã tạo ra nó.

Rollout:

1. **Đóng gói.** Gói có chữ ký, có phiên bản; edge xác minh chữ ký trước khi cài.
2. **Bench.** Cập nhật model và phần mềm phải qua benchmark (mục 6.1) theo từng hạng phần cứng.
3. **Thí điểm.** Một Edge AI unit tại một công trường; so sánh tốc độ suy luận, nhiệt độ, tần suất sự kiện, tần suất cảnh báo và tỷ lệ bị bác bỏ khi xác minh với phiên bản trước trong một thời gian quan sát (cần đặt).
4. **Các đợt.** Một nhóm công trường, rồi toàn bộ, mỗi đợt đều được kiểm soát bằng cùng các chỉ số.
5. **Cài đặt.** Phiên bản trước vẫn được giữ trên đĩa. Sau khi chuyển, một lần tự kiểm tra chạy: luồng đã kết nối, tốc độ suy luận trong dung sai, chính sách cảnh báo đã nạp, các Site alert device truy cập được, MQTT đã kết nối.
6. **Rollback.** Khi tự kiểm tra thất bại, Edge AI unit tự động hoàn về phiên bản trước ngay tại chỗ, không cần uplink, và báo cáo việc đó. Operator cũng có thể ra lệnh rollback.

Thay đổi ngưỡng, vùng và chính sách cảnh báo có thể đi theo đường ngắn hơn (camera hoặc vùng thí điểm, rồi cả công trường), vẫn có phiên bản và có thể hoàn tác.

## 11. Các kiểu lỗi

| Lỗi | Phát hiện | Hành vi |
|-----|-----------|---------|
| Camera offline | RTSP lỗi hoặc không có frame trong một timeout; `stream_state` là `down` | Kết nối lại với backoff; báo động health; không có phát hiện hay cảnh báo cho camera đó; Viewer client ẩn các bbox cũ; các camera khác không bị ảnh hưởng |
| Edge AI unit ngừng hoạt động (crash, mất điện, hỏng phần cứng) | Health ngừng; MQTT last-will; push video ngừng | **Không có cảnh báo cho các camera của nó (khoảng trống an toàn, mục 5.10).** Watchdog khởi động lại; khi khởi động nạp chính sách cục bộ và tiếp tục cảnh báo ngay; trung tâm báo động "edge unreachable" và thông báo cho giám sát công trường; Edge AI unit dự phòng thay phần cứng hỏng |
| Edge AI unit quá nhiệt | `temperature_c`, throttling; `inference_fps` thấp hơn F_inf | Báo động; giảm tải theo thứ tự: backfill, sub-stream, hạ F_inf xuống mức sàn đã cấu hình, suy luận trên các camera ưu tiên thấp nhất (video vẫn được chuyển tiếp). Đường cảnh báo của các camera đang được suy luận được giữ nguyên |
| Site alert device không truy cập được hoặc lỗi | Polling trạng thái, ngõ vào phản hồi hoặc tự kiểm tra; `alert_devices[].state` | Báo động bảo trì tại trung tâm; cảnh báo cho các vùng bị ảnh hưởng chuyển sang các thiết bị còn lại đã ánh xạ nếu có; sự kiện ghi lại các thiết bị thực sự đã được điều khiển |
| Site uplink mất | Push và MQTT lỗi | Phát hiện, quy tắc và cảnh báo vẫn tiếp tục; buffer theo mục 8; chuyển cấp tới giám sát và báo nhận trong ứng dụng không khả dụng đến khi phục hồi; trung tâm báo động khi thiếu health |
| Site uplink suy giảm | Truyền lại, hàng đợi gửi tăng | SRT phục hồi mất gói trong cửa sổ latency của nó; nếu thiếu băng thông, sự kiện và bản tin phát hiện được ưu tiên hơn video live, và Edge AI unit giảm tải theo thứ tự ở mục 5.1 (trước tiên là backfill, rồi sub-stream, rồi giảm F_inf, rồi đến các camera ưu tiên thấp nhất); báo động `LOAD_SHEDDING_ACTIVE` |
| Chèn SEI thất bại trên một luồng (lỗi phân tích, cấu trúc luồng bất thường) | Bộ đếm lỗi chèn; `stream_state` hoặc trạng thái bộ chuyển tiếp trong health | Video vẫn được chuyển tiếp nhưng không có SEI; người xem chuyển sang đồng bộ suy giảm (tài liệu 04, mục 8); báo động `SEI_INSERTION_FAILED`; phát hiện và cảnh báo không bị ảnh hưởng |
| Đồng hồ trôi hoặc không đồng bộ NTP | `clock_synced`, độ lệch, kiểm tra điểm neo | Mục 4.2; cảnh báo không bị ảnh hưởng |
| Đĩa đầy | Dung lượng đĩa trống; lỗi ghi | Bỏ theo mục 8 (lớp E trước); báo động `DISK_NEAR_FULL` trước khi đầy (ngưỡng cần đặt); không bao giờ chặn pipeline live hay đường cảnh báo vì việc ghi đĩa |
| Cập nhật không qua tự kiểm tra | Tự kiểm tra | Tự động rollback cục bộ; báo động `ROLLBACK_DONE` |
| Cạn bộ nhớ | Mức dùng bộ nhớ; process bị kill | Watchdog khởi động lại; báo động; C_edge hoặc kích thước model quá cao; chạy lại benchmark |

## Điểm còn mở

- Module Jetson đã lắp tại từng công trường; khả năng decode của các module đã lắp và các module ứng viên cho C_edge luồng ở B.
- C_edge theo từng hạng phần cứng và phiên bản model; F_inf theo từng quy tắc và độ chính xác phát hiện ở tốc độ đó: cần đo.
- Với suy luận trên sub-stream (mục 2.1): độ phân giải và tốc độ frame của sub-stream theo từng model camera, độ chính xác phát hiện ở độ phân giải đó, chênh lệch thời điểm chụp giữa luồng chính và sub-stream, kích thước batch và hạn chờ batch, và số camera mỗi unit: cần đo trên board.
- Nguồn của `ts_capture` theo từng model camera và độ lệch độ trễ của camera: cần kiểm chứng ở prototype.
- UUID dự án của SEI và bố cục payload, bản cuối nằm trong đặc tả giao diện (tài liệu 04).
- Chi phí CPU của việc chèn SEI ở C_edge luồng, và kích thước SEI mỗi frame: cần đo.
- Nguồn NTP; ngưỡng độ lệch; việc edge chờ lần đồng bộ đầu tiên hay publish trước đó.
- Thời gian duy trì tối thiểu, hold-off, cooldown theo từng quy tắc, `pre` và `post` của clip.
- Chi phí encode JPEG trên module: cần đo.
- Thời lượng mất kết nối cần bao phủ, quyết định dung lượng đĩa của edge; việc Recorder có nhận video backfill hay không.
- Chu kỳ health và các trường health đề xuất chưa có trong tài liệu 04.
- Các thiết bị cảnh báo đã có hoặc đang dự kiến tại từng công trường (thông tin từ chủ dự án) và lựa chọn thiết bị cảnh báo.
- Mục tiêu T_alert: cần đặt; T_alert theo từng giai đoạn: cần đo tại công trường Giai đoạn 1.
- Giá trị chính sách cảnh báo: cooldown, lịch, timeout tự động dừng, chu kỳ và lịch tự kiểm tra.
- Hành vi của Edge AI unit không có chính sách cảnh báo hợp lệ ngoài việc báo động (ví dụ một chính sách mặc định): cần quyết định.
- Ngưỡng về số cảnh báo mỗi vùng mỗi ngày và về tỷ lệ bị bác bỏ để kích hoạt việc rà soát quy tắc.
- Chính sách Edge AI unit dự phòng (theo công trường hay theo khu vực địa lý) và thời gian thay thế.
- Thời gian quan sát và ngưỡng chấp nhận cho rollout theo từng đợt.
- Thời gian giữ chuyển tiếp: mặc định bằng 0; chỉ bật nếu độ trễ từ ghi hình đến bản tin đo được khi đầy tải lớn hơn độ trễ đường video đo được.

## Tài liệu liên quan

- [00. Tổng quan giải pháp](00-solution-overview.md)
- [01. Yêu cầu và giả định](01-requirements-and-assumptions.md)
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md)
- [05. Luồng burned-in và GPU server](05-burned-in-streams-and-gpu-server.md)
- [06. Giao diện tích hợp](06-integration-interfaces.md)
- [11. Giải pháp Edge AI](11-edge-ai-solution.md)
