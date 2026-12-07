# 05. Luồng burned-in và GPU server

## Mục đích

Tài liệu này xác định GPU server tại trung tâm dữ liệu làm gì và không làm gì. Tài liệu bao gồm Overlay renderer (dịch vụ vẽ bbox vào hình trên GPU server) tạo ra luồng burned-in (bbox vẽ sẵn vào hình) cho các consumer không tự vẽ được overlay (P4), nơi tạo các luồng này, vòng đời theo yêu cầu, giới hạn K về số luồng chạy đồng thời, mô hình chi phí, benchmark cần để đặt giới hạn K, và Verification service (dịch vụ xác minh trên GPU server) xác nhận hoặc bác bỏ các vi phạm do edge gắn cờ. Tài liệu nêu rõ cảnh báo tại công trường không bao giờ chờ GPU server (P7). Phần cuối nói về chia sẻ tài nguyên trên GPU server và hành vi khi có sự cố. Bản tin phát hiện và sự kiện vi phạm dùng trong tài liệu này được định nghĩa ở [04](04-detection-metadata-and-overlay.md).

## 1. Các tác vụ của GPU server

| Tác vụ | Dịch vụ | Điều kiện kích hoạt | Tải tăng theo |
|--------|---------|---------------------|---------------|
| Xác nhận hoặc bác bỏ các vi phạm do edge gắn cờ | Verification service | Một sự kiện vi phạm cần xác minh ở giai đoạn hai | Tốc độ phát sinh các sự kiện đó |
| Tạo luồng burned-in | Overlay renderer | Một consumer không tự vẽ được overlay yêu cầu một camera | Số camera riêng biệt ở chế độ burned-in, tối đa K |
| Chạy phát hiện cho các camera có video về đến trung tâm nhưng không được suy luận tại công trường | Central inference (chạy phát hiện tại trung tâm, đường ngoại lệ) | Liên tục, theo từng camera, theo cấu hình | Số camera đó × F_inf |

Central inference là đường ngoại lệ cho các camera mà video vẫn về đến trung tâm nhưng không được suy luận tại công trường: camera được chuyển sang một Edge AI unit khác chuyển tiếp nó mà không suy luận, hoặc camera bị bỏ suy luận khi quá tải (tài liệu 02, mục 5.1). Edge AI unit (thiết bị AI tại công trường) bị hỏng mà không có bộ chuyển tiếp nào khác khiến các camera của nó không có video và không có bản tin phát hiện ở trung tâm, nên Central inference không thể bao phủ trường hợp đó. Central inference lấy luồng video sạch (không vẽ bbox) của camera từ Stream relay (tầng phân phối luồng video), chạy cùng model như ở edge, rồi publish bản tin phát hiện và sự kiện vi phạm với cùng hợp đồng dữ liệu lên các topic mà Edge AI unit dùng ([04](04-detection-metadata-and-overlay.md), mục 2), nên mọi consumer không biết suy luận chạy ở đâu. Central inference vẫn chỉ chạy một lần cho mỗi camera (tinh thần của P1 được giữ: một lần cho mỗi camera, không bao giờ theo từng người xem), nhưng nó chuyển tải decode video và suy luận về trung tâm và chỉ nên là giải pháp tạm thời. Central inference cũng không có đường cảnh báo tại công trường: P7 yêu cầu cảnh báo được quyết định và phát ra tại công trường bởi Edge AI unit, nên các camera chạy Central inference chỉ tạo sự kiện và thông báo cho giám sát công trường, không có cảnh báo tại chỗ (còi, đèn). Đây là một khoảng trống an toàn cần nêu rõ với công trường và khắc phục bằng cách khôi phục suy luận trên một Edge AI unit.

### GPU server không làm gì

- **Không xử lý theo từng người xem.** Không có thao tác decode, vẽ, encode hay suy luận nào được khởi động chỉ vì một người xem mở camera. Người xem dùng chế độ live thông thường không tốn tài nguyên GPU server.
- **Không đóng gói lại cho người xem.** Việc chuyển từ H.264 của camera sang WebRTC, HLS hoặc RTSP do Stream relay thực hiện, không re-encode (P2), chạy trên CPU.
- **Không ghi hình.** Recorder (hệ thống VMS ghi hình tại trung tâm) lưu video sạch (P5). Luồng burned-in không bao giờ được ghi làm bằng chứng.
- **Không tham gia cảnh báo tại công trường.** Site alert device (thiết bị cảnh báo tại công trường: còi, đèn chớp, loa) do Edge AI unit điều khiển trước khi bất kỳ sự kiện nào đến trung tâm (P7). Không có gì trên GPU server có thể làm chậm, chặn hay kích hoạt thiết bị này.
- **Không có lần suy luận thứ hai của edge.** Các camera đã có Edge AI unit không bị suy luận lại ở trung tâm, trừ trên các clip hoặc frame được chọn từ sự kiện vi phạm để xác minh.

## 2. Pipeline của Overlay renderer

Mỗi camera ở chế độ burned-in có một pipeline. Cùng pipeline đó phục vụ mọi subscriber của camera.

```mermaid
flowchart LR
    RELAY_IN["Stream relay, luồng video sạch của camera X"] -->|"H.264, không re-encode"| DEC["Decode, engine decode phần cứng"]
    BUS["Metadata bus (kênh truyền metadata), bản tin phát hiện của camera X"] --> MBUF["Metadata buffer, sắp theo ts_capture"]
    DEC -->|"frame có thời điểm ghi hình (capture timestamp) t_frame"| DRAW["Vẽ bbox"]
    MBUF -->|"bản tin mới nhất không muộn hơn t_frame"| DRAW
    DRAW --> ENC["Encode một lần, engine encode phần cứng"]
    ENC -->|"H.264, không có B-frame"| RELAY_OUT["Stream relay, luồng burned-in của camera X"]
    RELAY_OUT --> C1["Consumer 1"]
    RELAY_OUT --> C2["Consumer 2"]
    RELAY_OUT --> CN["Consumer n"]
```

Các bước:

1. **Lấy luồng video sạch.** Overlay renderer subscribe luồng video sạch của camera trên Stream relay, giống mọi consumer khác. Overlay renderer không kéo luồng từ công trường; Site uplink (đường truyền Internet của công trường) mang mỗi camera đúng một lần.
2. **Decode.** Decode bằng phần cứng trên decode engine của GPU.
3. **Ghép metadata.** Renderer subscribe `site/{site_id}/cam/{camera_id}/detections` và đệm các bản tin theo `ts_capture`. Với mỗi frame đã decode, renderer đọc thời điểm ghi hình của frame, `ts_capture`, từ bản tin SEI của frame đó trong luồng sạch (bố cục ở [04](04-detection-metadata-and-overlay.md), mục 8.2; cùng yêu cầu về time base như ở [04](04-detection-metadata-and-overlay.md), mục 7.1) và áp dụng các quy tắc chọn bản tin, nội suy và ngoại suy ở [04](04-detection-metadata-and-overlay.md), mục 8.1: nội suy giữa các bản tin, ngoại suy khi bản tin kế tiếp đến muộn, và ẩn bbox sau thời gian hết hạn dữ liệu (staleness timeout). Đây là cùng các quy tắc mà Viewer client (ứng dụng xem trên trình duyệt) sử dụng, nên chế độ live và luồng burned-in hiển thị cùng các bbox.
4. **Vẽ.** Bbox, nhãn và màu theo quy tắc hiển thị ở [04](04-detection-metadata-and-overlay.md), mục 9, để frame burned-in trông giống overlay trên client. Trạng thái xác minh lấy từ topic events của camera.
5. **Encode một lần.** Encode bằng phần cứng, H.264 không có B-frame để Stream relay có thể chuyển sang WebRTC mà không re-encode. Độ phân giải và tốc độ frame đầu ra cấu hình được theo từng lần triển khai; độ phân giải đầu ra thấp hơn nguồn làm giảm tải encode và là một đòn bẩy để tăng K. Âm thanh bị loại bỏ.
6. **Publish.** Renderer đẩy kết quả trở lại Stream relay dưới dạng một luồng riêng, đặt tên sao cho không thể nhầm với luồng video sạch. Đầu ra giữ nguyên timestamp của đầu vào, nên luồng burned-in và luồng video sạch của một camera dùng chung một timeline.
7. **Phân phối.** Stream relay chuyển luồng burned-in đến mọi subscriber qua cùng các giao thức như luồng video sạch. Thêm một subscriber là việc của relay, không phải việc của GPU.

Metadata thường đến trước frame tương ứng (xem [04](04-detection-metadata-and-overlay.md), mục 8.1). Renderer có thể giữ mỗi frame một khoảng chờ ngắn, cấu hình được, để metadata đến muộn có cơ hội được ghép; cách này đánh đổi thêm độ trễ để giảm số bbox bị thiếu. Giá trị này cần đặt từ benchmark.

## 3. Nơi tạo luồng burned-in

| Khía cạnh | A. GPU server, theo yêu cầu (khuyến nghị) | B. Edge AI unit, luồng thứ hai | C. GPU server, luôn bật cho mọi camera |
|-----------|-------------------------------------------|--------------------------------|------------------------------------------|
| Chi phí GPU | Tỷ lệ với số camera ở chế độ burned-in, tối đa K. Bằng không khi không ai cần. | Không có ở trung tâm. | Tỷ lệ với N_cam mọi lúc, dù có người xem hay không. |
| Chi phí Site uplink | Không phát sinh thêm. Mỗi camera đi qua uplink một lần. | Thêm một luồng cho mỗi camera burned-in, cỡ B mỗi luồng; phải nằm vừa trong U_site cùng các luồng sạch. | Không phát sinh thêm. |
| Tải ở edge | Không phát sinh thêm. | Vẽ và encode trên Edge AI unit bên cạnh suy luận. Jetson Orin Nano không có bộ encode video phần cứng, nên encode phải chạy bằng phần mềm trên CPU; Jetson Nano gốc có bộ encode nhưng bộ phần mềm đã hết vòng đời hỗ trợ (tài liệu 02, mục 6). | Không phát sinh thêm. |
| Độ trễ tăng thêm | Decode, vẽ và encode tại trung tâm, cộng thời gian chờ metadata tùy chọn. Cần đo. | Vẽ và encode tại edge; không có chặng thêm ở trung tâm. Cần đo. | Giống A khi đã chạy. |
| Thời gian khởi động | Thời gian từ lúc yêu cầu đến frame đầu tiên (kết nối, keyframe đầu tiên, khởi động encoder). Cần đo. | Cần đường điều khiển đến edge để khởi động luồng theo yêu cầu, rồi qua uplink. Cần đo. | Không có; luôn chạy. |
| Hành vi khi mất kết nối uplink | Giống luồng sạch: không có video live. | Giống vậy. | Giống vậy. |
| Vận hành | Một dịch vụ trung tâm để triển khai và giám sát. | Một tính năng trong mọi Edge AI unit, trên nhiều thế hệ phần cứng. | Một dịch vụ trung tâm, nhưng được định cỡ cho mọi camera. |

**Khuyến nghị.** Chọn phương án A. Phương án này giữ nguyên Site uplink và Edge AI unit, giữ chi phí GPU được giới hạn bởi K và độc lập với số người xem (P4, P6), và không phụ thuộc vào lựa chọn phần cứng edge còn mở. Phương án B chỉ được xem xét lại nếu không thể định cỡ GPU server cho K, hoặc nếu một công trường cần video burned-in tại chỗ mà không có trung tâm. Phương án C mâu thuẫn với P4 và P6.

## 4. Vòng đời theo yêu cầu

### 4.1 Máy trạng thái

Mỗi camera có một máy trạng thái, do Stream access service (dịch vụ cấp quyền truy cập luồng) quản lý.

```mermaid
flowchart LR
    IDLE["Idle"] -->|"yêu cầu hợp lệ đầu tiên, số luồng đang chạy dưới K"| STARTING["Starting"]
    IDLE -->|"yêu cầu, số luồng đang chạy đã bằng K"| REFUSED["Refused, trả về lý do"]
    REFUSED --> IDLE
    STARTING -->|"renderer báo đã publish frame đầu tiên"| RUNNING["Running, từ 1 subscriber trở lên"]
    STARTING -->|"hết thời gian khởi động hoặc renderer lỗi"| FAILED["Failed"]
    FAILED -->|"trả lỗi cho các bên yêu cầu đang chờ"| IDLE
    RUNNING -->|"subscriber vào hoặc ra, số lượng vẫn lớn hơn 0"| RUNNING
    RUNNING -->|"subscriber cuối cùng rời đi"| GRACE["Grace period"]
    GRACE -->|"có subscriber vào trước khi hết timer"| RUNNING
    GRACE -->|"timer grace kết thúc"| STOPPING["Stopping"]
    RUNNING -->|"renderer bị crash"| FAILED
    STOPPING -->|"renderer đã dừng, slot được giải phóng"| IDLE
```

Quy tắc:

- Một camera ở trạng thái `Starting` (đang khởi động), `Running` (đang chạy), `Grace` (thời gian chờ trước khi dừng) hoặc `Stopping` (đang dừng) chiếm một trong K slot. Slot chỉ được giải phóng khi camera quay về `Idle` (rỗi).
- Một yêu cầu cho camera đang ở `Starting`, `Running` hoặc `Grace` không bao giờ khởi động pipeline thứ hai. Bên yêu cầu tham gia vào luồng hiện có. Ở `Starting`, bên yêu cầu chờ cùng tín hiệu sẵn sàng; ở `Grace`, timer bị hủy.
- Thời gian chờ T_grace (cần đặt) tránh việc dừng rồi khởi động lại pipeline khi một consumer kết nối lại hoặc khi người dùng chuyển qua lại giữa các ô xem.
- Số lượng subscriber lấy từ báo cáo bắt đầu và kết thúc session của chính Stream relay cho luồng burned-in, không lấy từ việc client tự báo, nên một client biến mất mà không đóng kết nối vẫn được trừ khỏi số đếm. Cơ chế báo cáo cụ thể phụ thuộc vào relay được chọn và cần xác nhận.
- Khi khởi động lại, Stream access service dựng lại trạng thái từ danh sách pipeline đang chạy do Overlay renderer báo cáo và danh sách session của Stream relay.

### 4.2 Trình tự

```mermaid
sequenceDiagram
    participant C1 as Bên yêu cầu thứ nhất
    participant C2 as Bên yêu cầu thứ hai
    participant SAS as Stream access service
    participant OR as Overlay renderer
    participant SR as Stream relay
    C1->>SAS: Yêu cầu luồng burned-in của camera X
    SAS->>SAS: Kiểm tra quyền truy cập camera X
    SAS->>SAS: Camera X đang idle, số luồng đang chạy dưới K, giữ chỗ một slot
    SAS->>OR: Khởi động pipeline cho camera X
    OR->>SR: Subscribe luồng video sạch của camera X
    OR->>SR: Publish luồng burned-in của camera X
    OR->>SAS: Sẵn sàng, đã publish frame đầu tiên
    SAS->>C1: Stream token có thời hạn ngắn và địa chỉ luồng
    C1->>SR: Phát luồng burned-in bằng token
    SR->>SAS: Session bắt đầu, số đếm 1
    C2->>SAS: Yêu cầu luồng burned-in của camera X
    SAS->>SAS: Kiểm tra quyền truy cập, camera X đã chạy sẵn
    SAS->>C2: Token và địa chỉ của luồng hiện có
    C2->>SR: Phát luồng burned-in bằng token
    SR->>SAS: Session bắt đầu, số đếm 2
    C1->>SR: Dừng
    SR->>SAS: Session kết thúc, số đếm 1
    C2->>SR: Dừng
    SR->>SAS: Session kết thúc, số đếm 0
    SAS->>SAS: Bắt đầu timer grace T_grace
    SAS->>OR: Hết grace, dừng pipeline của camera X
    OR->>SAS: Đã dừng
    SAS->>SAS: Giải phóng slot
```

Bên yêu cầu thứ hai nhận luồng đã có sẵn. Không có thao tác decode hay encode mới nào được khởi động, và tải của GPU server không thay đổi.

## 5. Giới hạn K và hành vi khi vượt giới hạn

K là số camera tối đa ở chế độ burned-in cùng lúc, tính trên mọi consumer. K bảo vệ GPU server, và qua đó bảo vệ Verification service và Central inference, trước nhu cầu về luồng burned-in.

**Đặt K bằng benchmark.** K là số pipeline đồng thời lớn nhất thỏa mãn:

1. chạy ở độ phân giải và tốc độ frame đầu ra mục tiêu mà không rớt frame trong suốt thời gian chạy benchmark, và
2. nằm trong giới hạn số encode session của card được chọn (một số dòng card áp giới hạn này; cần kiểm tra giới hạn của card được chọn), và
3. không đụng đến phần năng lực dành riêng cho Verification service và Central inference (mục 8), và
4. giữ độ trễ tăng thêm của đường burned-in trong mức mục tiêu (cần đặt).

K sau đó được giảm đi một biên an toàn (cần đặt) và ghi vào cấu hình. K được đo lại mỗi khi đổi card, driver, độ phân giải đầu ra hoặc tốc độ frame.

**Hành vi khi vượt giới hạn (khuyến nghị).** Yêu cầu cho một camera chưa chạy, trong khi K slot đã dùng hết, bị từ chối ngay với lý do rõ ràng, đọc được bằng máy (ví dụ "burned-in capacity reached"), kèm giới hạn hiện tại và một gợi ý: dùng client có vẽ overlay, hoặc dùng luồng video sạch cùng metadata feed (xem [06](06-integration-interfaces.md)). Yêu cầu cho camera đã chạy sẵn không bao giờ bị từ chối vì hết năng lực, vì nó không tốn thêm gì.

Các phương án đã xem xét:

| Phương án | Cách hoạt động | Lợi ích | Chi phí |
|-----------|----------------|---------|---------|
| Từ chối (khuyến nghị) | Từ chối ngay kèm lý do. | Đơn giản, dự đoán được, không có thời gian chờ ẩn. | Một consumer có thể bị từ chối vào giờ cao điểm. |
| Xếp hàng đợi | Yêu cầu chờ đến khi có slot trống, trả về vị trí trong hàng đợi. | Consumer không cần logic thử lại. | Slot chỉ trống sau T_grace; thời gian chờ có thể dài và khó đoán; consumer phải xử lý được thời gian chờ dài. |
| Chiếm quyền theo mức ưu tiên | Mỗi consumer có một mức ưu tiên; yêu cầu có ưu tiên cao hơn sẽ dừng camera đang chạy có ưu tiên thấp nhất, và các subscriber của camera đó nhận thông báo. | Các nhu cầu quan trọng (ví dụ phòng xử lý sự cố) luôn có luồng. | Cần chính sách ưu tiên và người chịu trách nhiệm; các consumer bị chiếm quyền sẽ bị gián đoạn. |

Có thể thêm hạn mức theo từng consumer (ví dụ tối đa một số camera burned-in cho mỗi hệ thống bên ngoài) vào bất kỳ phương án nào để một consumer không dùng hết K slot.

## 6. Mô hình chi phí

Các ký hiệu dùng ở đây, ngoài các tham số định cỡ: M là số camera riêng biệt ở chế độ burned-in tại một thời điểm; L_cam là tải GPU của một pipeline overlay ở độ phân giải và tốc độ frame đầu ra đã chọn; L_ver là tải GPU để xác minh một sự kiện; E_ver là tốc độ sự kiện được gửi đi xác minh; N_cen là số camera chạy Central inference; L_inf là tải GPU để suy luận một frame. Mọi giá trị L đều cần đo.

- Overlay rendering: `GPU_overlay = M × L_cam`, với `M ≤ min(K, N_cam)`.
- Xác minh: `GPU_ver = E_ver × L_ver`.
- Central inference: `GPU_cen = N_cen × F_inf × L_inf`.
- Tổng: `GPU_total = GPU_overlay + GPU_ver + GPU_cen`, phải nhỏ hơn năng lực của card với biên an toàn đặt ở mục 5.

V không xuất hiện trong bất kỳ thành phần GPU nào. Người xem chỉ ảnh hưởng đến Stream relay và mạng:

- Egress của relay cho luồng sạch: khoảng `V × B`, trong đó V tính theo số luồng của người xem (một lưới n ô là n luồng, tài liệu 01, mục 6).
- Egress của relay cho luồng burned-in: số subscriber burned-in × bitrate đầu ra của luồng burned-in.

Vì L_cam được chia giữa decode, vẽ và encode, và các engine decode, encode tách biệt với phần compute dùng cho suy luận, nên giới hạn thắt cổ chai của overlay rendering có thể là encode engine hoặc giới hạn số session, không phải compute. Benchmark sẽ xác định điều này.

## 7. Kế hoạch benchmark

Chạy trên card, driver và phiên bản phần mềm đã chọn, với luồng camera thật ở độ phân giải nguồn và bitrate B như khi vận hành thật, và với bản tin phát hiện ở tốc độ F_inf được phát lại từ một công trường thật.

| STT | Đo gì | Phương pháp | Đạt hoặc ghi nhận |
|-----|-------|-------------|-------------------|
| 1 | Số luồng burned-in đồng thời ở độ phân giải và tốc độ frame mục tiêu trước khi rớt frame | Tăng từng pipeline một; ở mỗi bước chạy trong một khoảng thời gian cố định và đếm số frame đầu ra bị rớt hoặc trễ | Số lớn nhất không rớt frame nào |
| 2 | Giới hạn encode session của card được chọn | Kiểm tra tài liệu của nhà sản xuất cho card và driver, rồi xác nhận bằng cách mở các encode session cho đến khi bị từ chối | Giới hạn |
| 3 | Tải decode cho mỗi luồng | Mức sử dụng decode engine cho mỗi pipeline, ở độ phân giải nguồn | Mức sử dụng cho mỗi luồng |
| 4 | Tải encode cho mỗi luồng | Mức sử dụng encode engine cho mỗi pipeline, ở từng độ phân giải đầu ra ứng viên | Mức sử dụng cho mỗi luồng |
| 5 | Chi phí vẽ và mức dùng CPU cho mỗi luồng | Thời gian compute và CPU trên mỗi frame cho việc vẽ và chuyển đổi màu | Cho mỗi luồng |
| 6 | Bộ nhớ GPU cho mỗi pipeline | Bộ nhớ đang dùng với 1 pipeline, một nửa số tối đa và số tối đa | Cho mỗi luồng |
| 7 | Độ trễ tăng thêm của đường burned-in | Glass-to-glass: camera quay một chiếc đồng hồ; so sánh luồng sạch và luồng burned-in trong cùng một player | Chênh lệch trung vị và phân vị 95 |
| 8 | Thời gian khởi động | Từ lúc yêu cầu đến frame đầu tiên tại consumer, bắt đầu từ Idle | Trung vị và phân vị 95 |
| 9 | Ảnh hưởng lên xác minh | Chạy một khối lượng xác minh cố định riêng lẻ, rồi chạy cùng 1 đến số tối đa pipeline; ghi lại thông lượng và độ trễ xác minh | Mức suy giảm cho mỗi pipeline |
| 10 | Ảnh hưởng lên Central inference | Giống mục 9 nhưng với các camera chạy Central inference | Mức suy giảm cho mỗi pipeline |
| 11 | Hành vi tại K + 1 | Yêu cầu thêm một camera so với K | Bị từ chối với đúng lý do, không ảnh hưởng đến các luồng đang chạy |

Kết quả (cần điền bằng giá trị đo được):

| Card và driver | Độ phân giải đầu ra và tốc độ frame | Số luồng tối đa không rớt frame | Giới hạn encode session | Decode cho mỗi luồng | Encode cho mỗi luồng | Bộ nhớ cho mỗi luồng | Độ trễ tăng thêm p50 / p95 | Khởi động p50 / p95 | Suy giảm xác minh ở mức tối đa | K đề xuất |
|-----------------|----------------------------------|---------------------------------|-------------------------|----------------------|----------------------|----------------------|----------------------------|---------------------|---------------------------------|-----------|
| | | | | | | | | | | |
| | | | | | | | | | | |

## 8. Verification service

**Khuyến nghị.** Chạy xác minh giai đoạn hai trên GPU server, theo sự kiện, cho các quy tắc có mức độ nghiêm trọng cao. Các quy tắc và mức độ nghiêm trọng được xác minh là một danh sách cấu hình do đội an toàn quản lý. Edge AI unit đánh dấu sự kiện của các quy tắc trong danh sách là `pending` và tất cả các sự kiện còn lại là `not_required`; Verification service chỉ xử lý các sự kiện `pending`.

**Xác minh không bao giờ chặn cảnh báo tại công trường (P7).** Edge AI unit phát cảnh báo tại công trường ngay khi thời gian duy trì tối thiểu của quy tắc được đáp ứng, trước khi sự kiện rời khỏi công trường. Xác minh chạy sau đó và chỉ cập nhật bản ghi. Kết quả `rejected` không thu hồi một cảnh báo đã phát; nó chỉ đánh dấu cảnh báo đó là cảnh báo sai.

**Đầu vào.** Verification service subscribe các sự kiện vi phạm (qua Event service, dịch vụ quản lý sự kiện vi phạm). Với mỗi sự kiện `pending`, dịch vụ lấy bằng chứng mà Edge AI unit đã upload: clip tại `clip_ref` và snapshot tại `snapshot_ref` (các frame được lấy mẫu từ clip với tốc độ cần đặt). Recorder chỉ là phương án dự phòng: khi thiếu clip, hoặc khi cần thêm ngữ cảnh trước hoặc sau clip, các frame được lấy mẫu từ khoảng thời gian đã ghi. Cả hai nguồn đều là video sạch, nên xác minh nhìn thấy điểm ảnh gốc của camera. Các bản tin phát hiện cho cùng các track, lấy từ Metadata store (kho lưu metadata), cho biết các vùng ảnh cần kiểm tra.

**Xử lý.** Các model giai đoạn hai, lớn hơn hoặc chuyên biệt hơn model ở edge (ví dụ bộ phân loại chuyên cho mũ bảo hộ hoặc dây an toàn chạy trên ảnh cắt của người bị gắn cờ), quyết định vi phạm có tồn tại hay không. Việc chọn model và mục tiêu độ chính xác cần đặt cùng đội an toàn.

**Đầu ra.** Dịch vụ báo `confirmed` hoặc `rejected` cho Event service; Event service cập nhật `verification`, tăng `rev` và publish lại toàn bộ sự kiện lên `site/{site_id}/cam/{camera_id}/events` (xem [04](04-detection-metadata-and-overlay.md), mục 4). Điểm số và phiên bản model được Event service lưu thành các trường bổ sung. Xác minh có tính idempotent: xác minh cùng một `event_id` hai lần cho cùng một kết quả đã lưu.

**Hàng đợi và ưu tiên.**

- Các mục công việc được sắp theo mức độ nghiêm trọng, rồi theo thời gian đã chờ.
- Hàng đợi có giới hạn. Khi đầy, các mục cũ nhất có mức độ nghiêm trọng thấp nhất bị loại khỏi hàng đợi và sự kiện của chúng vẫn ở trạng thái `pending`.
- Mỗi mục có một timeout (cần đặt). Mục nào chưa được xác minh trong thời gian đó vẫn ở trạng thái `pending`, nên hàng đợi tồn đọng không bao giờ che giấu một sự kiện.
- Sự kiện được cập nhật (ví dụ đặt `ts_end`) khi đang nằm trong hàng đợi chỉ được xác minh một lần, dùng phiên bản mới nhất.

**Cảnh báo và thông báo.**

- **Cảnh báo tại công trường:** tức thời và cục bộ, do Edge AI unit phát ra, độc lập với Site uplink, trung tâm dữ liệu và xác minh (P7). Không thể cấu hình để chờ xác minh.
- **Thông báo cho giám sát công trường** (đường phụ qua Event service, phụ thuộc vào uplink): theo từng quy tắc, hoặc gửi ngay trên sự kiện từ edge, với xác minh bổ sung một cập nhật về sau, hoặc giữ lại đến khi có xác minh. Với các quy tắc bị giữ lại, một timeout dự phòng (cần đặt) sẽ gửi thông báo dưới dạng chưa xác minh nếu không có kết quả, để sự cố GPU không bao giờ chặn thông báo cho giám sát công trường. Các quy tắc đánh dấu `not_required` luôn được thông báo ngay.

**Tỷ lệ cảnh báo sai.** Mỗi kết quả `rejected` được tính vào quy tắc, camera, vùng và phiên bản model của sự kiện. Event service báo cáo tỷ lệ bị bác bỏ (số sự kiện bị bác bỏ chia cho số sự kiện đã xác minh) theo từng quy tắc và từng camera trong một cửa sổ trượt (cần đặt), cùng với tỷ lệ các cảnh báo tại công trường đã phát mà sau đó bị bác bỏ. Bộ phận vận hành theo dõi các chỉ số này so với một ngưỡng (cần đặt) để phát hiện nhờn cảnh báo (alarm fatigue). Các sự kiện bị bác bỏ cùng clip của chúng là đầu vào để tinh chỉnh thời gian duy trì của quy tắc, các vùng và các model, sau đó Device management service (dịch vụ quản lý thiết bị biên) phân phối đến các Edge AI unit. Tỷ lệ này chỉ bao gồm các quy tắc có xác minh; với các quy tắc `not_required`, tỷ lệ cảnh báo sai cần rà soát thủ công theo mẫu.

**Khi GPU server ngừng hoạt động.** Các sự kiện vẫn ở trạng thái `pending`. Cảnh báo tại công trường không bị ảnh hưởng. Phát hiện tại edge vẫn tiếp tục, sự kiện vẫn được lưu và thông báo đi theo cơ chế dự phòng ở trên. Khi GPU server hoạt động lại, hàng đợi được dựng lại từ các sự kiện pending vẫn còn trong thời hạn timeout.

## 9. Chia sẻ tài nguyên trên GPU server

Thứ tự ưu tiên, cao nhất trước:

1. **Central inference**, cho các camera trên đường ngoại lệ. Đây là nguồn phát hiện duy nhất cho các camera đó.
2. **Verification service.** Liên quan đến an toàn; được dành riêng một phần compute và bộ nhớ tối thiểu.
3. **Overlay renderer.** Là tiện ích cho các consumer không tự vẽ được overlay; được giới hạn bởi K.

Các cơ chế:

- **K** giới hạn tuyệt đối tải overlay. K được đặt sao cho các phần dành riêng cho mục 1 và 2 vẫn còn trống khi overlay chạy đầy tải (mục benchmark 9 và 10).
- **Các tiến trình riêng** với giới hạn bộ nhớ GPU riêng, để rò rỉ hoặc đột biến ở một tiến trình không làm các tiến trình khác thiếu tài nguyên.
- **Tách biệt engine.** Các pipeline overlay chủ yếu dùng decode engine và encode engine; xác minh và Central inference chủ yếu dùng compute. Decode engine được dùng chung (xác minh và Central inference cũng decode video) và được đo như một điểm nghẽn có thể xảy ra.
- **Tính năng phân vùng hoặc lập lịch ở cấp card** có trên một số card dành cho trung tâm dữ liệu. Card được chọn có hỗ trợ hay không, và chúng có hữu ích ở đây hay không, cần xác nhận.
- **Giám sát** compute, bộ nhớ, mức sử dụng decode và encode, độ dài hàng đợi xác minh và thời gian chờ của mục cũ nhất, và số K slot đang dùng, kèm cảnh báo.

Nếu phải giảm tải, overlay rendering bị giảm trước: không khởi động thêm luồng burned-in mới (giảm K hiệu dụng tạm thời), sau đó, nếu vẫn cần, dừng các pipeline đang chạy có ưu tiên thấp nhất. Xác minh chỉ bị giảm sau đó, bằng cách chỉ xác minh các sự kiện có mức độ nghiêm trọng cao nhất.

## 10. Hành vi khi có sự cố

| Sự cố | Ảnh hưởng | Hành vi |
|-------|-----------|---------|
| Pipeline của Overlay renderer bị crash | Luồng burned-in của camera đó dừng; các subscriber thấy bị gián đoạn. | Renderer tự động khởi động lại pipeline một lần nếu vẫn còn subscriber, và các consumer kết nối lại vào cùng địa chỉ luồng. Nếu khởi động lại thất bại, Stream access service chuyển camera sang `Failed`, trả lỗi cho các consumer và giải phóng slot. Luồng sạch và overlay trên client không bị ảnh hưởng. |
| Toàn bộ Overlay renderer ngừng hoạt động | Mọi luồng burned-in dừng; các yêu cầu mới bị từ chối với lý do "không khả dụng". | Các slot được giải phóng sau khi xác nhận renderer đã ngừng. Luồng sạch, overlay trên client, ghi hình và sự kiện không bị ảnh hưởng. |
| Thiếu metadata phát hiện cho camera đang được render | Video vẫn tiếp tục nhưng không có bbox. | Renderer áp dụng staleness timeout giống Viewer client và vẽ một dòng chữ trạng thái dễ thấy vào frame ("không có dữ liệu phát hiện") để consumer không hiểu việc không có bbox là "không có vi phạm". |
| Luồng sạch của camera không khả dụng (Site uplink bị đứt) | Luồng burned-in không có đầu vào. | Pipeline giữ ở `Running` mà không có đầu ra trong một khoảng thời gian giới hạn (cần đặt), rồi dừng; các consumer nhận cùng trạng thái "camera offline" như với luồng sạch. |
| Stream access service ngừng hoạt động | Không khởi động được luồng burned-in mới, không cấp được token mới. | Các pipeline đang chạy và các session hiện có vẫn tiếp tục; session mới không thể bắt đầu cho đến khi dịch vụ hoạt động lại. Khi khởi động lại, dịch vụ dựng lại trạng thái (mục 4.1). |
| GPU server ngừng hoạt động | Không có luồng burned-in, không có xác minh, không có Central inference. | Luồng sạch, overlay trên client và ghi hình không bị ảnh hưởng vì chúng không bao giờ đi qua GPU server. Cảnh báo tại công trường không bị ảnh hưởng (P7). Các sự kiện vẫn ở trạng thái `pending` và thông báo cho giám sát công trường đi theo timeout dự phòng. Các camera chạy Central inference không có phát hiện cho đến khi GPU server hoạt động lại; đây là lý do chính khiến Central inference chỉ nên là giải pháp tạm thời. |

## Điểm còn mở

- Độ phân giải và tốc độ frame đầu ra của luồng burned-in.
- Thời gian chờ metadata trong Overlay renderer: cần đặt từ benchmark.
- T_grace, thời gian chờ khởi động (start timeout) và thời gian chờ khi không có đầu vào (no-input timeout) của pipeline: cần đặt.
- Giới hạn encode session của card được chọn: cần kiểm tra giới hạn của card được chọn.
- Mọi kết quả benchmark và K cùng biên an toàn rút ra từ đó: cần đo.
- Từ chối, xếp hàng đợi hay chiếm quyền khi chạm giới hạn, và chính sách ưu tiên nếu chọn chiếm quyền.
- Hạn mức theo từng consumer cho luồng burned-in.
- Cách Stream relay báo cáo bắt đầu và kết thúc session cho Stream access service: phụ thuộc vào relay được chọn.
- Các quy tắc và mức độ nghiêm trọng được xác minh, các model giai đoạn hai, tốc độ lấy mẫu và mục tiêu độ chính xác cho việc xác minh.
- Cửa sổ trượt và ngưỡng nhờn cảnh báo cho tỷ lệ bị bác bỏ; mẫu rà soát cho các quy tắc `not_required`.
- Kích thước hàng đợi xác minh và timeout của mỗi mục; timeout dự phòng của thông báo theo từng quy tắc.
- Card được chọn có hỗ trợ các tính năng phân vùng hoặc lập lịch hữu ích ở đây hay không.
- GPU server có cần một bản standby cho các camera chạy Central inference hay không.

## Tài liệu liên quan

- [00. Tổng quan giải pháp](00-solution-overview.md)
- [01. Yêu cầu và giả định](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md)
- [06. Giao diện tích hợp](06-integration-interfaces.md)
