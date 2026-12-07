# 00. Tổng quan giải pháp

## Mục đích

Tài liệu này mô tả giải pháp ở mức vai trò và trách nhiệm. Tài liệu giải thích bài toán, các nguyên tắc thiết kế, các khối xây dựng, các luồng chính, cách giải pháp mở rộng và cách giải pháp duy trì hoạt động. Tài liệu dành cho người ra quyết định và cho bất kỳ ai cần nắm bức tranh toàn cảnh trước khi đọc chi tiết kỹ thuật. Công nghệ, giao diện và các lựa chọn còn mở được trình bày trong các tài liệu chi tiết ở cuối tài liệu này.

## 1. Bài toán

Công ty đang vận hành hệ thống giám sát an toàn lao động bằng AI tại các công trường xây dựng. Camera ở mỗi công trường quan sát các khu vực làm việc, và các thiết bị AI nhỏ đặt tại công trường phát hiện vi phạm an toàn, chẳng hạn công nhân không đội mũ bảo hộ, công nhân làm việc trên cao không đeo dây an toàn, hoặc người đi vào vùng cấm. Trung tâm dữ liệu đã ghi hình video và đã có một GPU server.

Giải pháp có hai nhiệm vụ:

- **Cảnh báo người tại công trường theo thời gian thực**, để có thể ngăn tai nạn trước khi xảy ra. Khi phát hiện vi phạm, còi báo động, đèn chớp hoặc thông điệp giọng nói tại công trường được kích hoạt trong vài khoảnh khắc. Đây là chức năng cốt lõi.
- **Hiển thị các công trường**: video live và video đã ghi, có vẽ bbox phát hiện lên trên, cho web frontend của công ty (do cán bộ an toàn, quản lý công trường và giám sát công trường sử dụng) và cho các hệ thống khác cần video, bản tin phát hiện, hoặc cả hai.

### Bẫy GPU theo từng người xem

Cách dựng phần xem video dễ nghĩ đến nhất là để GPU server decode từng stream, chạy phát hiện, vẽ bbox rồi encode một video mới cho mỗi người mở xem. Thiết kế này chạy được trong buổi trình diễn nhưng thất bại khi vận hành:

- Nếu 100 người xem, GPU server phải xử lý 100 stream, kể cả khi tất cả cùng xem một camera.
- Khi đó năng lực GPU, và chi phí, tăng theo số người xem, là thứ không ai dự đoán hay kiểm soát được. Một sự cố tại công trường, khi mọi người cùng mở một camera, lại chính là lúc hệ thống hết năng lực.
- Mỗi lần encode đều thêm độ trễ và làm giảm chất lượng hình ảnh.
- Cùng một phát hiện bị tính đi tính lại, dù kết quả giống nhau với mọi người xem.

Thiết kế trong tài liệu này tránh bẫy đó. Phát hiện được thực hiện một lần cho mỗi camera, ngay tại công trường. Video được sao chép tới người xem, không được tạo lại cho từng người. Các bbox đi dưới dạng bản tin dữ liệu nhỏ và màn hình của từng người xem tự vẽ chúng. Số người xem khi đó chỉ ảnh hưởng đến năng lực mạng và năng lực relay, là phần rẻ và dễ bổ sung.

### Vì sao cảnh báo được quyết định tại công trường

Một cảnh báo phải đi tới trung tâm dữ liệu rồi quay lại sẽ phụ thuộc vào kết nối internet của công trường và vào các hệ thống trung tâm. Cả hai đều có thể chậm hoặc ngừng đúng lúc cần đến. Vì vậy quyết định cảnh báo được đưa ra tại công trường, bởi chính thiết bị phát hiện vi phạm, và thiết bị cảnh báo được điều khiển qua mạng nội bộ của công trường.

## 2. Nguyên tắc

| Số | Nguyên tắc | Ý nghĩa trong thực tế |
|----|-----------|-----------------------|
| P1 | Suy luận chạy một lần cho mỗi camera, tại edge. Không bao giờ chạy một lần cho mỗi người xem. | Edge AI unit (thiết bị AI tại công trường) đặt tại công trường phân tích mỗi camera một lần. Không có thành phần nào ở trung tâm lặp lại công việc đó cho từng người xem. |
| P2 | Video được relay tới người xem mà không re-encode. | Trung tâm sao chép và đóng gói lại video gốc của camera. Relay là công việc của CPU và mạng, không phải công việc của GPU. |
| P3 | Bbox phát hiện là dữ liệu. | Bbox được gửi dưới dạng bản tin nhỏ kèm thời điểm ghi hình (capture timestamp) của frame. Viewer client (ứng dụng xem trên trình duyệt) vẽ bbox lên video sạch (không vẽ bbox), khớp theo thời điểm ghi hình đó. |
| P4 | Luồng burned-in (bbox vẽ sẵn vào hình) chỉ tồn tại cho các consumer không thể tự vẽ overlay. | Luồng này được tạo một lần cho mỗi camera, theo yêu cầu. Luồng bắt đầu khi có subscriber đầu tiên, dừng sau khi subscriber cuối cùng rời đi, và số luồng chạy cùng lúc bị giới hạn. |
| P5 | Video ghi hình luôn sạch. | Bản ghi không chứa bbox, nên vẫn dùng được làm bằng chứng. Dữ liệu phát hiện được lưu cạnh video và được vẽ lại khi playback. |
| P6 | Chi phí tăng theo số camera, không tăng theo số người xem. | Thêm camera thì thêm năng lực edge, ghi hình và relay. Thêm người xem chỉ thêm năng lực relay và mạng. |
| P7 | Cảnh báo an toàn được quyết định và kích hoạt tại công trường bởi Edge AI unit. | Cảnh báo không phụ thuộc vào Site uplink (đường truyền Internet của công trường), trung tâm dữ liệu hay bước xác minh giai đoạn hai. Trên edge, đường cảnh báo được ưu tiên hơn việc chuyển tiếp video và upload. |

Giải pháp hỗ trợ việc giám sát an toàn tại công trường. Giải pháp không thay thế việc giám sát của con người, các biện pháp bảo vệ vật lý hay các khóa liên động an toàn đã được chứng nhận.

## 3. Các khối xây dựng

| Khối xây dựng | Vị trí | Trách nhiệm |
|---------------|--------|-------------|
| Camera | Công trường | Tạo video của khu vực làm việc. |
| Edge AI unit | Công trường | Lấy video từ camera trên mạng công trường, chạy phát hiện, quyết định và kích hoạt cảnh báo tại công trường, phát metadata phát hiện và sự kiện vi phạm, upload bằng chứng, chuyển tiếp video về trung tâm, đệm dữ liệu khi mất kết nối uplink. |
| Site alert device (thiết bị cảnh báo tại công trường: còi, đèn chớp, loa) | Công trường | Cảnh báo người tại công trường: còi báo động, đèn chớp hoặc loa, chỉ được Edge AI unit điều khiển qua mạng công trường hoặc qua ngõ ra rơ-le. |
| Site uplink | Công trường | Kết nối internet của công trường. Mọi kết nối đều được mở theo chiều đi ra từ công trường, không có thành phần nào ở trung tâm kết nối vào công trường. |
| Ingest gateway (cổng tiếp nhận video tại trung tâm) | Trung tâm | Điểm vào duy nhất cho video đẩy lên từ các công trường. Chuyển video của từng camera cho Recorder (hệ thống VMS ghi hình tại trung tâm) và Stream relay (tầng phân phối luồng video). |
| Recorder | Trung tâm | Ghi liên tục mọi camera, video sạch, trong suốt thời gian lưu giữ. Phục vụ video đã ghi cho playback và bằng chứng. |
| Stream relay | Trung tâm | Đóng gói lại video của từng camera cho người xem mà không re-encode, và phân phối tới bất kỳ số lượng người xem nào. |
| Metadata bus (kênh truyền metadata) | Trung tâm | Truyền metadata phát hiện, sự kiện vi phạm và bản tin health từ edge về trung tâm và tiếp đến các bên subscribe. |
| Metadata store (kho lưu metadata) | Trung tâm | Lưu metadata phát hiện, được đánh chỉ mục theo camera và thời gian, phục vụ overlay khi playback và tìm kiếm. |
| Event service (dịch vụ quản lý sự kiện vi phạm) | Trung tâm | Quản lý sự kiện vi phạm, snapshot và clip bằng chứng của sự kiện, cùng việc thông báo và chuyển cấp tới giám sát công trường. |
| Device management service (dịch vụ quản lý thiết bị biên) | Trung tâm | Đăng ký Edge AI unit và phân phối cấu hình, model, quy tắc và chính sách cảnh báo cho chúng, với rollout theo từng đợt và rollback. |
| Verification service (dịch vụ xác minh trên GPU server) | GPU server | Xác nhận hoặc bác bỏ các vi phạm do edge gắn cờ, dùng các model giai đoạn hai trên clip và snapshot mà edge đã upload. Chạy theo từng sự kiện, không chạy theo từng người xem. |
| Overlay renderer (dịch vụ vẽ bbox vào hình trên GPU server) | GPU server | Tạo các luồng burned-in: decode, vẽ bbox, encode, một lần cho mỗi camera, chỉ khi có người cần. |
| Stream access service (dịch vụ cấp quyền truy cập luồng) | Trung tâm | Đăng nhập người dùng và hệ thống, quyết định ai được xem camera nào, cấp stream token có thời hạn ngắn, đếm subscriber, bật và tắt các luồng burned-in, và áp dụng giới hạn số luồng này. |
| Viewer client | Trình duyệt của người dùng | Phát video và vẽ bbox lên trên, cả live và playback. |
| External consumer (hệ thống bên ngoài nhận video hoặc metadata) | Hệ thống khác | Lấy video và/hoặc metadata để dùng cho mục đích riêng. |

## 4. Sơ đồ chính

```mermaid
flowchart LR
    subgraph SITE["Công trường xây dựng"]
        CAM["Camera"]
        EDGE["Edge AI unit"]
        ALR["Site alert device"]
        CAM -->|"video, mạng công trường"| EDGE
        EDGE -->|"cảnh báo, mạng công trường"| ALR
    end

    UPL["Site uplink, chỉ chiều đi ra"]
    EDGE -->|"video sạch"| UPL
    EDGE -->|"bản tin phát hiện, sự kiện, health"| UPL
    EDGE -->|"snapshot và clip"| UPL

    subgraph CENTER["Trung tâm dữ liệu"]
        ING["Ingest gateway"]
        REC["Recorder"]
        REL["Stream relay"]
        BUS["Metadata bus"]
        MST["Metadata store"]
        EVT["Event service"]
        DMS["Device management service"]
        SAS["Stream access service"]
        subgraph GPU["GPU server"]
            VER["Verification service"]
            OVR["Overlay renderer"]
        end
    end

    UPL --> ING
    UPL --> BUS
    UPL -->|"upload bằng chứng"| EVT
    DMS -.->|"cấu hình, model, quy tắc, chính sách cảnh báo"| UPL
    ING -->|"video sạch"| REC
    ING -->|"video sạch"| REL
    BUS --> MST
    BUS --> EVT
    EVT -->|"sự kiện bị gắn cờ kèm clip đã upload"| VER
    VER -->|"xác nhận hoặc bác bỏ"| EVT
    REC -.->|"thêm ngữ cảnh, dự phòng"| VER
    REL -->|"một bản sao cho mỗi camera, theo yêu cầu"| OVR
    BUS -->|"bbox"| OVR
    OVR -->|"video burned-in"| REL

    VC["Viewer client"]
    EXT["External consumer"]
    REL -->|"video sạch"| VC
    BUS -->|"bbox"| VC
    REC -->|"playback"| VC
    MST -->|"bbox cho playback"| VC
    REL -->|"video sạch hoặc burned-in"| EXT
    BUS -->|"metadata feed"| EXT
    SAS -.->|"token, giới hạn, bật và tắt"| REL
    VC -.->|"đăng nhập, xin token"| SAS
    EXT -.->|"đăng nhập, xin token"| SAS
```

Các đường nét đứt là lưu lượng điều khiển hoặc đường dự phòng. Cấu hình từ Device management service tới Edge AI unit đi qua một kết nối do công trường mở theo chiều đi ra. Đường cảnh báo từ Edge AI unit tới Site alert device nằm hoàn toàn trong công trường và không dùng bất cứ thành phần nào ở trung tâm. Mọi thứ ở phía bên phải của Ingest gateway và Metadata bus đều làm việc trên dữ liệu đã được tính một lần cho mỗi camera tại công trường.

## 5. Các luồng chính

### 5.1 Cảnh báo thời gian thực tại công trường

1. Edge AI unit phân tích từng camera và kiểm tra các quy tắc đã cấu hình cho từng người hoặc đối tượng đang được theo dõi.
2. Khi một quy tắc được duy trì đủ thời gian duy trì tối thiểu của nó (đặt theo từng quy tắc, để hạn chế cảnh báo sai), Edge AI unit mở sự kiện vi phạm và, cùng thời điểm đó, tra cứu trong chính sách cảnh báo hành động cảnh báo ứng với quy tắc và mức độ nghiêm trọng đó (không cảnh báo, đèn, còi hoặc thông điệp giọng nói) cùng các Site alert device được ánh xạ tới camera và vùng đó.
3. Trừ khi cooldown của track hoặc vùng đó, hoặc một lịch trình, chặn lại, Edge AI unit kích hoạt ngay các Site alert device. Cảnh báo tự dừng sau một timeout, hoặc dừng sớm hơn khi có người báo nhận (acknowledge) bằng nút bấm tại công trường hoặc khi giám sát công trường báo nhận trong ứng dụng.
4. Edge AI unit ghi cảnh báo vào sự kiện vi phạm: cảnh báo có được kích hoạt hay không, khi nào, hành động và thiết bị nào, và việc báo nhận. Khi uplink hoạt động, sự kiện được chuyển tới Event service, và Event service chuyển cấp tới giám sát công trường. Chuyển cấp là đường phụ và có phụ thuộc vào uplink.

```mermaid
sequenceDiagram
    participant CAM as Camera
    participant EDGE as Edge AI unit
    participant ALR as Site alert device
    participant EVT as Event service
    CAM->>EDGE: Frame video
    Note over EDGE: Quy tắc đã duy trì đủ thời gian tối thiểu, không có cooldown
    EDGE->>ALR: Hành động cảnh báo theo chính sách cảnh báo
    EDGE-->>EVT: Sự kiện vi phạm kèm bản ghi cảnh báo, khi uplink hoạt động
    Note over EVT: Chuyển cấp tới giám sát công trường
    ALR-->>EDGE: Được báo nhận tại công trường, hoặc dừng sau timeout
```

Chỉ bản tin gửi tới Event service cần đến Site uplink. Việc phát hiện, quyết định cảnh báo và chính cảnh báo đều diễn ra tại công trường. Thời gian từ lúc vi phạm hiện ra trước camera đến lúc Site alert device hoạt động là một thước đo chính của giải pháp. Mục tiêu của thước đo này cần đặt và giá trị cần đo ở prototype đầu tiên.

Cảnh báo được kích hoạt trước khi xác minh giai đoạn hai. Xác minh sau đó chỉ cập nhật bản ghi sự kiện. Các cảnh báo bị bác bỏ khi xác minh được dùng để tinh chỉnh quy tắc, và tỷ lệ cảnh báo sai được theo dõi, vì quá nhiều cảnh báo sai khiến người ta nhờn cảnh báo (alarm fatigue) và bỏ qua các lời cảnh báo.

Chính sách cảnh báo được cấu hình tập trung, được Device management service phân phối, và được lưu cũng như thực thi trên Edge AI unit, nên vẫn hoạt động khi công trường bị cắt kết nối.

### 5.2 Xem live kèm overlay

1. Người dùng mở một camera trong Viewer client. Client xin quyền truy cập từ Stream access service. Dịch vụ kiểm tra quyền của người dùng đối với công trường và camera đó, rồi trả về một video token có thời hạn ngắn cho camera đó.
2. Client dùng token để nhận video sạch của camera từ Stream relay. Nếu đã có người khác đang xem camera đó, relay gửi thêm một bản sao của cùng video đó, không có gì phải decode hay encode lại.
3. Song song, client subscribe các bản tin phát hiện của camera trên kết nối của nó tới Metadata bus; kết nối này được mở bằng một metadata token riêng, có thời hạn ngắn, liệt kê các camera mà người dùng được đọc. Mỗi bản tin mang thời điểm ghi hình của frame mà nó mô tả.
4. Với mỗi frame hiển thị, client đọc thời điểm ghi hình của frame đó từ một timestamp nhỏ nằm ngay trong video và vẽ các bbox từ bản tin có thời điểm ghi hình khớp. Vì phát hiện có thể chạy ở tốc độ frame thấp hơn video, client nội suy các bbox giữa các bản tin, ngoại suy chúng khi bản tin kế tiếp đến muộn, và ẩn chúng nếu không có bản tin nào đến trong thời gian hết hạn dữ liệu (staleness timeout) (tài liệu 04, mục 8.1).

```mermaid
sequenceDiagram
    participant VC as Viewer client
    participant SAS as Stream access service
    participant REL as Stream relay
    participant BUS as Metadata bus
    VC->>SAS: Xin quyền truy cập camera
    SAS-->>VC: Video token có thời hạn ngắn
    VC->>REL: Mở video sạch bằng token
    REL-->>VC: Frame video, cùng một bản sao với những người xem khác
    VC->>BUS: Subscribe bản tin phát hiện của camera trên kết nối metadata
    BUS-->>VC: Bbox kèm thời điểm ghi hình
    Note over VC: Vẽ bbox lên frame có thời điểm ghi hình khớp
```

Chi phí của luồng này là thêm một bản sao trên relay và thêm một subscription metadata. Không tốn gì trên GPU server.

### 5.3 Playback kèm overlay

1. Người dùng chọn một camera và một khoảng thời gian. Stream access service kiểm tra quyền của người dùng, giống như khi xem live.
2. Viewer client phát bản ghi sạch từ Recorder, nơi trình bày timeline theo giờ thực (wall-clock).
3. Client lấy metadata phát hiện của cùng camera và khoảng thời gian đó từ Metadata store. Trong đó có các bản tin phát hiện đã được giữ lại tại công trường trong lúc mất kết nối uplink và gửi đi sau đó.
4. Client vẽ bbox lên bản ghi đúng như khi xem live, khớp theo thời điểm ghi hình. Người dùng có thể tắt overlay để xem bằng chứng gốc.

```mermaid
sequenceDiagram
    participant VC as Viewer client
    participant REC as Recorder
    participant MST as Metadata store
    VC->>REC: Phát camera, khoảng thời gian
    REC-->>VC: Video đã ghi, sạch
    VC->>MST: Bản tin phát hiện của camera, khoảng thời gian
    MST-->>VC: Bbox kèm thời điểm ghi hình
    Note over VC: Cùng logic vẽ như khi xem live
```

### 5.4 Sự kiện vi phạm, từ phát hiện đến bằng chứng đã xác minh

1. Edge AI unit thấy một quy tắc bị vi phạm qua nhiều frame với cùng một người được theo dõi, kích hoạt cảnh báo tại công trường nếu chính sách cảnh báo yêu cầu (luồng 5.1), và publish một sự kiện vi phạm kèm quy tắc, mức độ nghiêm trọng, khoảng thời gian, các đối tượng được theo dõi và bản ghi cảnh báo.
2. Edge AI unit upload một snapshot sạch và một clip sạch ngắn của vi phạm lên Event service. Event service lưu sự kiện cùng bằng chứng và thông báo cho những người phụ trách công trường đó.
3. Với các quy tắc mà một cảnh báo sai gây tốn kém, Event service yêu cầu Verification service kiểm tra sự kiện. Verification service chạy các model giai đoạn hai trên clip và snapshot do edge upload. Dịch vụ này chỉ đọc bản ghi để dự phòng hoặc để lấy thêm ngữ cảnh. Dịch vụ trả về "confirmed" hoặc "rejected". Các quy tắc không được gửi đi xác minh được đánh dấu là không yêu cầu xác minh.
4. Event service ghi lại kết quả. Người dùng thấy sự kiện cùng trạng thái xác minh, clip sạch, và các bbox vẽ lên đó từ metadata đã lưu. Các sự kiện bị bác bỏ được dùng để tinh chỉnh quy tắc.

```mermaid
sequenceDiagram
    participant EDGE as Edge AI unit
    participant BUS as Metadata bus
    participant EVT as Event service
    participant VER as Verification service
    participant REC as Recorder
    EDGE->>BUS: Sự kiện vi phạm, pending, kèm bản ghi cảnh báo
    BUS->>EVT: Sự kiện vi phạm
    EDGE->>EVT: Upload snapshot và clip
    EVT->>VER: Kiểm tra sự kiện bằng clip đã upload
    VER-->>REC: Thêm ngữ cảnh, chỉ khi cần
    VER-->>EVT: Xác nhận hoặc bác bỏ
    Note over EVT: Thông báo cho người phụ trách, giữ sự kiện và bằng chứng
```

Công việc GPU trong luồng này tăng theo số sự kiện, không tăng theo số người xem.

### 5.5 Luồng burned-in cho External consumer

Một số hệ thống bên ngoài chỉ có thể hiển thị video mà không thể tự vẽ bbox. Với các hệ thống này:

1. External consumer xin Stream access service phiên bản burned-in của một camera.
2. Nếu luồng burned-in của camera đó đang chạy, dịch vụ chỉ đếm thêm một subscriber. Nếu chưa chạy và giới hạn số camera burned-in chưa đạt, dịch vụ yêu cầu Overlay renderer khởi động một luồng. Nếu đã đạt giới hạn, yêu cầu bị từ chối kèm thông báo rõ ràng.
3. Overlay renderer lấy một bản sao video của camera và các bản tin phát hiện của camera đó, vẽ bbox vào từng điểm ảnh, encode kết quả một lần, và chuyển cho Stream relay.
4. Stream relay phân phối luồng burned-in tới mọi subscriber của luồng đó.
5. Khi subscriber cuối cùng rời đi, Stream access service báo Overlay renderer dừng.

```mermaid
sequenceDiagram
    participant EXT as External consumer
    participant SAS as Stream access service
    participant OVR as Overlay renderer
    participant REL as Stream relay
    EXT->>SAS: Xin camera burned-in
    alt Đang chạy
        SAS-->>EXT: Token, số subscriber tăng thêm một
    else Chưa chạy và còn dưới giới hạn
        SAS->>OVR: Khởi động cho camera này
        OVR->>REL: Video burned-in, một lần encode
        SAS-->>EXT: Token
    else Đã đạt giới hạn
        SAS-->>EXT: Từ chối, đã đạt giới hạn
    end
    EXT->>REL: Mở video burned-in bằng token
    Note over SAS,OVR: Subscriber cuối cùng rời đi, renderer dừng
```

Công việc GPU ở đây tối đa là một lần encode cho mỗi camera và không bao giờ vượt quá giới hạn, bất kể có bao nhiêu consumer đang xem. External consumer không thể kích hoạt cảnh báo tại công trường.

## 6. Cách giải pháp mở rộng

| Tăng theo số camera | Tăng theo số người xem | Không tăng theo cả hai |
|---------------------|------------------------|------------------------|
| Edge AI unit tại công trường | Số bản sao trên Stream relay và băng thông mạng đi ra từ trung tâm | Công việc GPU cho xem live (không có công việc nào theo từng người xem) |
| Site alert device (theo số vùng được bao phủ) | Subscription metadata tới người xem | Bản thân việc phát hiện (thực hiện một lần cho mỗi camera tại công trường) |
| Băng thông Site uplink | Các yêu cầu truy cập luồng và token | Quyết định cảnh báo và độ trễ cảnh báo (đưa ra tại công trường, không bị ảnh hưởng bởi tải ở trung tâm) |
| Năng lực Ingest gateway | | Các luồng burned-in vượt quá giới hạn cố định |
| Dung lượng lưu trữ và năng lực ghi của Recorder | | |
| Lưu lượng Metadata bus từ các công trường và dung lượng Metadata store | | |
| Các luồng burned-in, tối đa bằng giới hạn | | |

Người xem được tính theo luồng xem: một màn hình hiển thị lưới nhiều camera được tính là nhiều luồng.

Công việc xác minh trên GPU server tăng theo số vi phạm bị gắn cờ, mà số này phụ thuộc vào số camera và mức độ hoạt động của công trường, không phụ thuộc vào người xem.

Vì vậy hai tài nguyên đắt, Edge AI unit và GPU server, được định cỡ theo số camera và tần suất sự kiện. Tài nguyên tăng theo lượng người xem là Stream relay, chỉ làm việc sao chép, và có thể bổ sung thêm năng lực relay song song khi lượng người xem tăng. Việc cảnh báo không làm tăng thêm gì ở trung tâm: mỗi công trường tự đảm nhận các quyết định cảnh báo của mình.

## 7. Cách giải pháp duy trì hoạt động

| Sự cố | Điều xảy ra | Người dùng thấy gì |
|-------|-------------|--------------------|
| Mất kết nối Site uplink | Việc phát hiện và cảnh báo tại công trường vẫn tiếp tục như cũ, vì được quyết định tại công trường. Edge AI unit giữ một buffer cục bộ ngắn gồm video, bản tin phát hiện, sự kiện và bằng chứng, và gửi đi khi uplink trở lại: các sự kiện đã đệm trước, còn video live tiếp tục ngay song song với chúng, rồi đến bằng chứng, sau đó đến các bản tin phát hiện và video đã đệm, để có thể bù đắp (backfill) bản ghi, overlay khi playback và lịch sử sự kiện. | Video live và bbox của công trường đó dừng lại và các camera hiển thị là offline. Việc chuyển cấp tới giám sát công trường và các sự kiện phát sinh trong lúc mất kết nối đến muộn, kèm thời gian gốc của chúng. |
| Site alert device không kết nối được hoặc bị lỗi | Edge AI unit báo trạng thái thiết bị trong các bản tin health, và trung tâm phát báo động bảo trì. Mỗi thiết bị được kiểm tra định kỳ, và thời điểm kiểm tra gần nhất được báo cáo. | Bộ phận vận hành thấy thiết bị bị lỗi. Cảnh báo cho các vùng mà thiết bị đó bao phủ không được nghe hoặc thấy tại công trường cho đến khi thiết bị được sửa. |
| Edge AI unit hỏng | Các camera gắn với Edge AI unit đó không có phát hiện, **không có cảnh báo tại công trường**, và không có chuyển tiếp. Đây là một khoảng trống an toàn. Biện pháp giảm thiểu: watchdog tự khởi động lại Edge AI unit, trung tâm phát báo động khi các bản tin health ngừng đến, và một Edge AI unit dự phòng, được chuẩn bị tập trung với phần mềm, model và chính sách cảnh báo hiện hành, sẽ thay thế. Như các phương án tạm thời, có thể chuyển các camera của nó sang một Edge AI unit khác tại công trường, và nếu Edge AI unit đó chuyển tiếp video của chúng mà không chạy suy luận, GPU server có thể chạy phát hiện cho chúng ở trung tâm (Central inference) cho đến khi có Edge AI unit thay thế. Một Edge AI unit hỏng mà không có bộ chuyển tiếp nào khác khiến các camera của nó không có video và không có phát hiện ở trung tâm. Không phương án nào khôi phục cảnh báo tại công trường trừ khi có một Edge AI unit điều khiển các Site alert device. | Các camera đó hiển thị là offline hoặc không có bản tin phát hiện cho đến khi Edge AI unit được khởi động lại hoặc thay thế. Phải thông báo cho giám sát công trường rằng cảnh báo tự động đang tắt ở các vùng bị ảnh hưởng. Các camera và công trường khác không bị ảnh hưởng. |
| GPU server hỏng | Xem live, overlay trong Viewer client, ghi hình, playback và cảnh báo tại công trường vẫn tiếp tục, vì không thành phần nào cần GPU server. Các sự kiện giữ trạng thái "pending", việc thông báo không bị giữ lại để chờ xác minh. Khi server trở lại, các sự kiện pending còn trong thời hạn sẽ được kiểm tra. Các luồng burned-in dừng, và mọi việc phát hiện tạm thời ở trung tâm cũng dừng. | Người xem trong web frontend không nhận ra gì. Các sự kiện hiển thị là chưa được xác minh. External consumer dùng luồng burned-in bị mất luồng đó và có thể chuyển sang dùng video sạch kèm metadata. |
| Stream relay hỏng | Stream relay chạy trên nhiều node với năng lực dự phòng. Người xem trên node bị hỏng kết nối lại sang node khác qua cùng luồng truy cập. Nếu phần trung tâm của relay hỏng, một bản dự phòng (standby) tiếp quản và mọi người xem live thấy bị gián đoạn ngắn. Việc ghi hình không phụ thuộc vào relay. | Gián đoạn ngắn, sau đó video tiếp tục. Không mất bản ghi nào. |

Thiết kế giữ bốn đường tách biệt: đường cảnh báo (chỉ tại công trường), đường bằng chứng (edge, Ingest gateway, Recorder, Metadata store, Event service), đường xem (Stream relay, Viewer client) và GPU server. Lỗi ở đường xem hoặc ở GPU server không làm mất bằng chứng, và không có gì ở trung tâm có thể chặn một cảnh báo tại công trường.

## 8. Chi tiết kỹ thuật

| Số | Tài liệu | Nội dung |
|----|----------|----------|
| 01 | [01. Yêu cầu và giả định](01-requirements-and-assumptions.md) | Người dùng, yêu cầu, phạm vi, giả định, tham số định cỡ, bảng thuật ngữ. |
| 02 | [02. Edge AI unit](02-edge-ai-unit.md) | Phần cứng, pipeline phát hiện, cảnh báo tại công trường, chuyển tiếp, đệm dữ liệu, health, quản lý từ xa. |
| 04 | [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md) | Hợp đồng bản tin, Metadata bus và Metadata store, đồng bộ thời gian overlay. |
| 05 | [05. Luồng burned-in và GPU server](05-burned-in-streams-and-gpu-server.md) | Overlay renderer, giới hạn và vòng đời, Verification service. |
| 06 | [06. Giao diện tích hợp](06-integration-interfaces.md) | Giao diện cho web frontend và External consumer. |
| 11 | [11. Giải pháp Edge AI](11-edge-ai-solution.md) | Yêu cầu edge dành cho việc xây dựng, các máy trạng thái và kiểm thử nghiệm thu. |

## Điểm còn mở

- Chưa xác nhận model thiết bị edge nào được lắp đặt tại các công trường. Điều này ảnh hưởng đến việc edge có thể chuyển tiếp video mà không tăng tải hay không, và thiết bị có thể được sử dụng trong bao lâu.
- Chưa biết các thiết bị cảnh báo nào đã có hoặc đã được lên kế hoạch tại từng công trường, và chúng được điều khiển bằng cách nào.
- Mục tiêu cho thời gian từ lúc vi phạm hiện ra đến lúc Site alert device hoạt động cần đặt, và giá trị cần đo ở prototype đầu tiên.
- Chưa biết băng thông của từng Site uplink. Băng thông này quyết định có thể chuyển tiếp live bao nhiêu camera cho mỗi công trường.
- Độ chính xác mà trình duyệt xác định được thời điểm ghi hình của frame đang hiển thị cần kiểm chứng ở prototype. Độ chính xác này quyết định bbox khớp với người đang di chuyển sát đến mức nào.
- Giới hạn số luồng burned-in phụ thuộc vào model GPU server và cần đặt sau một benchmark.
- Các quy định về quyền riêng tư khi hiển thị video của công nhân cho các bên ngoài công ty cần rà soát pháp lý.

## Tài liệu liên quan

- [01. Yêu cầu và giả định](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
