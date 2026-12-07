# 16. Tổng quan kiến trúc

## Mục đích

Tài liệu này vẽ lại toàn bộ kiến trúc của hệ thống an toàn lao động ở mức vai trò. Nội dung gồm bài toán, các khối xây dựng của từng hệ thống, cách các hệ thống kết nối với nhau, các luồng chính, cách giải pháp lớn lên từ phase 1 sang phase 2 và cách hệ thống tiếp tục chạy khi có sự cố. Tài liệu dùng các thuật ngữ của [00. Tổng quan giải pháp](00-solution-overview.md). Sản phẩm cụ thể, giao diện, port và cấu hình nằm ở các đặc tả được liên kết ở cuối tài liệu.

Chỗ nào tài liệu này khác tài liệu 00, tài liệu này theo thiết kế mới hơn.

## 1. Bài toán

Công ty theo dõi các công trường bằng camera và muốn có hai việc từ chúng:

- **Cảnh báo ngay cho người tại công trường** khi một quy tắc an toàn bị vi phạm, ví dụ công nhân không đội mũ bảo hộ hoặc có người trong vùng cấm. Cảnh báo là còi, đèn hoặc thông báo bằng giọng nói tại công trường.
- **Cho cán bộ an toàn, chỉ huy công trường và các hệ thống khác xem các công trường**: video live và video đã ghi, kèm các bbox phát hiện vẽ lên video, và một bản ghi về mọi vi phạm cùng bằng chứng.

Khối lượng công việc ở trung tâm phải tăng theo số camera, không tăng theo số người xem. Vì vậy việc phát hiện chạy một lần cho mỗi camera ngay tại công trường, video được sao chép tới người xem mà không làm lại, và các bbox đi dưới dạng các bản tin nhỏ để mỗi màn hình tự vẽ.

Thiết kế được định cỡ theo hai phase: phase 1 gồm vài công trường và vài chục camera, phase 2 gồm vài trăm camera kết nối cùng lúc. Mọi camera đều được ghi hình liên tục.

## 2. Các hệ thống

Giải pháp gồm sáu hệ thống.

| Hệ thống | Đặt ở đâu | Dùng để làm gì |
|----------|-----------|----------------|
| Site (công trường) | Công trường xây dựng | Camera, một đầu ghi video tại công trường (tùy chọn), mạng camera cô lập, các thiết bị cảnh báo và đường internet của công trường. |
| Edge AI unit | Công trường xây dựng | Phát hiện vi phạm, cảnh báo người tại công trường, gửi video, kết quả phát hiện, sự kiện, bằng chứng và health về trung tâm, và giữ chúng lại khi đường truyền bị mất. |
| Hệ thống quản lý video (VMS) | Trung tâm dữ liệu | Hệ thống video hiện có: nhận video từ camera, ghi lại, phân phối video live và video đã ghi cho người xem và kiểm soát ai được xem. |
| Nền tảng sự kiện và metadata | Trung tâm dữ liệu | Truyền và lưu các kết quả phát hiện, sở hữu các sự kiện vi phạm và bằng chứng của chúng, quản lý các Edge AI unit, cấp quyền truy cập vào luồng phát hiện, và chạy xác minh cùng các luồng burned-in trên GPU server. |
| Consumer | Trình duyệt của người dùng, hệ thống của các công ty khác | Web app cho operator, SDK cho consumer và các hệ thống bên ngoài dùng video, kết quả phát hiện hoặc sự kiện. |
| Vận hành | Trung tâm dữ liệu | Server, các điểm vào mạng, chứng chỉ, secret, giám sát, sao lưu và môi trường kiểm thử cục bộ. |

## 3. Các khối xây dựng

```mermaid
flowchart LR
    subgraph SITE["Công trường"]
        CAM["Camera"]
        NVR["Đầu ghi video<br/>tại công trường<br/>(tùy chọn)"]
        EDGE["Edge AI unit"]
        ALR["Thiết bị cảnh báo<br/>tại công trường"]
        CAM --> EDGE
        CAM -.-> NVR
        EDGE --> ALR
    end

    subgraph VMS["Hệ thống quản lý video"]
        IN["Media server:<br/>tiếp nhận và ghi hình"]
        RST["Kho bản ghi"]
        LIVE["Tầng phân phối live"]
        VCTL["Truy cập video và<br/>điều khiển camera"]
        IN --> RST
        IN --> LIVE
        VCTL -.-> IN
    end

    subgraph PLAT["Nền tảng sự kiện và metadata"]
        BUS["Message broker"]
        MST["Kho metadata"]
        EVT["Event service và<br/>kho bằng chứng"]
        DMS["Quản lý thiết bị"]
        FEED["Consumer feed và<br/>quyền truy cập feed"]
        subgraph GPU["GPU server"]
            VER["Xác minh"]
            OVR["Luồng burned-in"]
        end
        BUS --> MST
        BUS --> EVT
        BUS --> FEED
        EVT --> VER
    end

    subgraph CONS["Consumer"]
        WEB["Web app cho operator"]
        SDK["SDK cho consumer và<br/>hệ thống bên ngoài"]
    end

    EDGE -->|"video sạch"| IN
    NVR -.->|"video sạch, tuyến a"| IN
    EDGE -->|"kết quả phát hiện, sự kiện, health"| BUS
    EDGE -->|"bằng chứng"| EVT
    DMS -.->|"cấu hình, model, chính sách cảnh báo"| EDGE
    LIVE -->|"video live"| WEB
    RST -->|"playback"| WEB
    FEED -->|"bbox và sự kiện"| WEB
    FEED -->|"bbox và sự kiện"| SDK
    EVT -->|"sự kiện"| SDK
    OVR -.->|"video burned-in"| LIVE
    FEED -.->|"quyền xem"| VCTL
```

Rendered: [diagrams/16-building-blocks.svg](diagrams/16-building-blocks.svg)

Đường liền mang dữ liệu. Đường đứt là lưu lượng điều khiển hoặc đường đi tùy chọn. Mọi kết nối từ một công trường đều do công trường mở ra phía ngoài.

| Khối xây dựng | Hệ thống | Trách nhiệm |
|---------------|----------|-------------|
| Camera | Site | Tạo ra video thuần của một khu vực làm việc. |
| Đầu ghi video tại công trường | Site | Tùy chọn. Ghi lại các camera của công trường ngay tại chỗ và, ở tuyến camera (a) của phase 1, đăng ký lên hệ thống quản lý video và gửi video của các camera cho hệ thống đó. |
| Mạng camera của công trường | Site | Một mạng riêng chỉ chứa camera, thiết bị cảnh báo và Edge AI unit, không có đường ra internet. |
| Thiết bị cảnh báo tại công trường | Site | Còi, đèn hoặc loa, chỉ do Edge AI unit điều khiển. |
| Đường uplink của công trường | Site | Đường internet của công trường. Chỉ theo chiều đi ra. |
| Edge AI unit | Edge | Bốn phần phối hợp với nhau: phần video (đọc camera, đóng dấu thời điểm ghi hình cho từng frame, gửi video về trung tâm, giữ một buffer ngắn và cắt các clip bằng chứng), phần phát hiện (giải mã, phát hiện và tracking), phần an toàn (áp dụng các quy tắc và điều khiển các thiết bị cảnh báo, ưu tiên cao hơn mọi việc khác) và phần điều phối (làm việc với trung tâm, giữ sự kiện và bằng chứng cho đến khi gửi xong, áp dụng cấu hình, báo cáo health). |
| Media server | VMS | Nhận video của từng camera, ghi liên tục và phân phối live cho người xem ở định dạng web thông thường. |
| Kho bản ghi | VMS | Giữ các bản ghi sạch trong thời gian lưu trữ. |
| Tầng phân phối live | VMS | Video live độ trễ thấp tới trình duyệt, được thêm vào khi bật chế độ này. Sao chép video, không bao giờ encode lại. |
| Truy cập video và điều khiển camera | VMS | Đăng nhập, quyền theo từng công trường và camera, token video có thời hạn ngắn, danh sách camera, sổ đăng ký các edge unit và đầu ghi tại công trường, và quyết định media server nào nhận camera nào. |
| Message broker | Platform | Truyền kết quả phát hiện, sự kiện, health và lệnh giữa các Edge AI unit và các dịch vụ của platform. |
| Kho metadata | Platform | Giữ các kết quả phát hiện theo camera và thời gian để playback và tìm kiếm. |
| Event service và kho bằng chứng | Platform | Sở hữu các sự kiện vi phạm, ảnh chụp và clip của chúng, các xác nhận, thông báo cho các hệ thống khác và lịch sử sự kiện. |
| Quản lý thiết bị | Platform | Đăng ký các Edge AI unit, cấp chứng chỉ cho chúng, và phân phối cấu hình, model và chính sách cảnh báo có chữ ký, theo kiểu triển khai từng đợt và có rollback. |
| Consumer feed và quyền truy cập feed | Platform | Cung cấp cho người xem và các hệ thống bên ngoài các kết quả phát hiện và sự kiện live của những camera họ được phép xem, và cấp token có thời hạn ngắn cho feed đó. |
| Xác minh | Platform, GPU server | Kiểm tra lại các vi phạm bị gắn cờ bằng một model thứ hai. Chạy theo từng sự kiện, không theo người xem. |
| Luồng burned-in | Platform, GPU server | Vẽ các bbox vào video cho những consumer không tự vẽ được, mỗi camera một lần, theo yêu cầu, tối đa đến một giới hạn cố định. |
| Operations bridge | Platform | Chuyển health của edge thành các số liệu giám sát và cảnh báo. |
| Web app cho operator | Consumer | Lưới live, một camera, playback, sự kiện và bằng chứng, xác nhận sự kiện. Tự vẽ các bbox. |
| SDK cho consumer | Consumer | Thư viện để hệ thống của các công ty khác và web app dùng nhằm nhận kết quả phát hiện và sự kiện, và giữ các bbox khớp với video. |
| Application backend | Consumer | Nối web app với hệ thống quản lý video và platform dưới cùng một lần đăng nhập. |
| Giám sát, chứng chỉ, secret, sao lưu | Vận hành | Các dịch vụ dùng chung mà mọi hệ thống đều dựa vào. |

Phần phân tích ở trung tâm dữ liệu (phát hiện tập trung, xác minh và luồng burned-in) đọc video live của từng camera từ các media server trong một phiên video có thời hạn ngắn do hệ thống quản lý video cấp.

## 4. Kết nối camera ở phase 1

Ở phase 1, một camera đến trung tâm qua một trong hai tuyến:

- **Tuyến (a), qua đầu ghi video tại công trường, chỉ dành cho camera không có phân tích AI.** Các camera ghi vào một đầu ghi video đặt tại công trường, và đầu ghi đó đăng ký lên hệ thống quản lý video qua internet. Trung tâm yêu cầu video của một camera khi cần, và đầu ghi gửi về. Không phải cài thêm gì tại công trường; các camera này được ghi hình và xem được, nhưng không có phát hiện, không có cảnh báo tại công trường và không có dấu thời điểm ghi hình, nên không có bbox nào được giữ khớp với video của chúng.
- **Tuyến (b), qua Edge AI unit, cho mọi camera có phân tích AI.** Edge AI unit đọc camera trên mạng của công trường, trực tiếp từ camera hoặc từ đầu ghi video tại công trường, chạy phát hiện và cảnh báo, đóng dấu thời điểm ghi hình vào video rồi gửi về trung tâm. Chỉ Edge AI unit ghi dấu này, và chính dấu này giữ các bbox khớp với video trên mọi cách xem: live độ trễ thấp, live web thông thường và playback. Đây là tuyến mang đầy đủ chức năng an toàn.

Phương thức đăng ký lên cloud do chính hãng camera cung cấp không được hỗ trợ ở phase 1. Một gateway cho phương thức đó có thể là hạng mục sau này và hiện chưa được lên kế hoạch.

```mermaid
flowchart LR
    subgraph SITE["Công trường"]
        CAM["Camera"]
        NVR["Đầu ghi video<br/>tại công trường"]
        EDGE["Edge AI unit"]
        ALR["Thiết bị cảnh báo<br/>tại công trường"]
    end
    subgraph DC["Trung tâm dữ liệu"]
        VMS["Hệ thống quản lý video"]
        PLAT["Nền tảng sự kiện và metadata"]
    end
    CAM -->|"ghi tại công trường"| NVR
    NVR -->|"tuyến a: camera không có AI,<br/>đăng ký lên trên, video khi được yêu cầu"| VMS
    CAM -->|"tuyến b: camera có AI,<br/>đọc tại công trường"| EDGE
    NVR -.->|"tuyến b: hoặc đọc<br/>từ đầu ghi"| EDGE
    EDGE -->|"video kèm thời điểm ghi hình"| VMS
    EDGE -->|"kết quả phát hiện, sự kiện, bằng chứng"| PLAT
    EDGE --> ALR
```

Rendered: [diagrams/16-phase1-camera-routes.svg](diagrams/16-phase1-camera-routes.svg)

Một camera chỉ dùng một tuyến. Nếu một công trường vừa giữ đầu ghi vừa có thêm Edge AI unit, thì Edge AI unit mang video của mọi camera có phân tích AI, đọc từ camera hoặc từ đầu ghi, còn đầu ghi chỉ gửi về trung tâm các camera không có phân tích AI. Edge AI unit đọc từ nguồn nào được quyết định cho từng công trường.

## 5. Các luồng chính

### 5.1 Cảnh báo tại công trường

Edge AI unit phát hiện một quy tắc bị vi phạm, chờ đủ thời gian duy trì tối thiểu của quy tắc, điều khiển ngay các thiết bị cảnh báo, và chỉ sau đó mới ghi sự kiện. Không có gì ở trung tâm tham gia vào quyết định này. Sự kiện, ảnh chụp và clip đến trung tâm khi đường truyền hoạt động; cho đến lúc đó unit giữ chúng lại.

### 5.2 Xem live kèm bbox

```mermaid
sequenceDiagram
    participant W as Web app cho operator
    participant B as Application backend
    participant V as Hệ thống quản lý video
    participant F as Consumer feed
    W->>B: Mở camera
    B->>V: Kiểm tra quyền, mở phiên video
    V-->>B: Token video có thời hạn ngắn
    B-->>W: Token video và token feed
    W->>V: Video live kèm token
    W->>F: Đăng ký nhận kết quả phát hiện của camera
    F-->>W: Bbox kèm thời điểm ghi hình
    Note over W: Vẽ bbox lên frame có cùng thời điểm ghi hình
```

Rendered: [diagrams/16-flow-live.svg](diagrams/16-flow-live.svg)

### 5.3 Playback kèm bbox

Web app phát bản ghi sạch từ hệ thống quản lý video và, qua consumer feed, hỏi kho metadata các kết quả phát hiện của cùng camera trong cùng khoảng thời gian. Web app vẽ chúng bằng cùng logic như khi xem live.

### 5.4 Sự kiện vi phạm và bằng chứng

```mermaid
sequenceDiagram
    participant E as Edge AI unit
    participant M as Message broker
    participant S as Event service
    participant G as Xác minh
    participant C as Consumer
    E->>M: Sự kiện vi phạm kèm bản ghi cảnh báo
    M->>S: Sự kiện
    E->>S: Ảnh chụp và clip
    S->>G: Kiểm tra sự kiện mức nghiêm trọng cao
    G-->>S: Xác nhận hoặc bác bỏ
    S->>C: Event feed, danh sách sự kiện, thông báo cho các hệ thống khác
```

Rendered: [diagrams/16-flow-event.svg](diagrams/16-flow-event.svg)

### 5.5 Quản lý Edge AI unit

Một Edge AI unit mới tự tạo khóa của mình, được operator phê duyệt và nhận chứng chỉ trước khi xuất xưởng. Tại công trường, unit hỏi bộ phận quản lý thiết bị về cấu hình, model và chính sách cảnh báo của mình, kiểm tra chữ ký của từng thứ, chuyển sang phiên bản mới và quay về phiên bản trước nếu bước tự kiểm tra của nó thất bại.

## 6. Cách hệ thống lớn lên từ phase 1 sang phase 2

| Phần | Phase 1 | Phase 2 |
|------|---------------------|----------------------|
| Edge AI unit | Giả định mỗi công trường một unit; cấu hình mỗi unit chưa chọn | Một hoặc nhiều unit mỗi công trường, tùy số camera trên mỗi unit |
| Media server | Một nhóm nhỏ có dự phòng | Thêm server theo số camera |
| Kho bản ghi | Ổ đĩa trên từng media server | Một kho bản ghi tập trung; một buffer ngắn vẫn nằm trên các media server |
| Tầng phân phối live | Một nhóm nhỏ server cố định | Chuyển vào một pool server co giãn theo số người xem |
| Dịch vụ platform | Một cụm triển khai nhỏ, cố định | Chuyển vào cùng pool đó và chạy thành nhiều bản sao |
| Message broker | Một cluster ngay từ đầu | Vẫn cluster đó, cấu hình lớn hơn |
| Database | Primary và standby | Như phase 1, cấu hình lớn hơn |
| GPU server | 1, hoặc không có ở phương án tối thiểu | 1 |
| Đường internet của trung tâm | Định cỡ theo số camera của phase 1 | Nâng cấp theo số camera của phase 2 |

Những gì tăng theo số camera: edge unit, uplink của công trường, media server, kho bản ghi, lưu lượng broker và kho metadata. Những gì tăng theo số người xem: chỉ tầng phân phối live và đường truyền chiều ra. Công việc của GPU tăng theo số sự kiện và theo số luồng burned-in bị giới hạn, không tăng theo số người xem.

Hai điểm quan trọng cho phase 2: các công trường lớn nhất cần uplink lớn hơn mức đang giả định cho mỗi công trường, và các dịch vụ platform phải chạy được thành nhiều bản sao.

## 7. Cách hệ thống tiếp tục chạy khi có sự cố

| Sự cố | Ảnh hưởng | Cái gì vẫn chạy |
|-------|-----------|-----------------|
| Uplink của công trường mất | Không có video live và bbox từ công trường đó | Phát hiện và cảnh báo tại công trường. Edge unit giữ sự kiện, bằng chứng, kết quả phát hiện và video, rồi gửi chúng, sự kiện trước, khi đường truyền trở lại. |
| Edge AI unit hỏng | Không có phát hiện và **không có cảnh báo tại công trường** cho các camera của nó; các camera tuyến (a) vẫn giữ video | Một watchdog khởi động lại unit; trung tâm báo động khi health của unit ngừng; một unit dự phòng thay thế nó. |
| Đầu ghi video tại công trường hỏng | Các camera tuyến (a) mất video ở trung tâm | Các camera tuyến (b), cảnh báo. |
| Một media server hỏng | Các camera của nó chuyển sang media server còn lại | Việc ghi hình tiếp tục ở server kia; người xem kết nối lại. |
| Application server của hệ thống quản lý video hỏng | Một server standby tiếp quản; edge unit và đầu ghi kết nối lại | Việc ghi hình trên các media server. |
| Một thành viên message broker hỏng | Các thành viên còn lại tiếp tục | Mọi thứ. |
| Một database primary hỏng | Standby tiếp quản | Các edge unit giữ dữ liệu của mình cho đến khi platform hoạt động lại. |
| GPU server hỏng | Các sự kiện không được xác minh; luồng burned-in dừng | Live, playback, sự kiện và cảnh báo tại công trường. |

Bốn đường đi được giữ tách biệt nhau: đường cảnh báo (chỉ nằm tại công trường), đường bằng chứng (edge, event service, kho bằng chứng), đường xem (media server, phân phối live, web app) và công việc của GPU. Một lỗi ở đường xem hoặc ở GPU server không làm mất bằng chứng, và không có gì ở trung tâm có thể chặn một cảnh báo tại công trường.

## Chi tiết kỹ thuật

- [00. Tổng quan giải pháp](00-solution-overview.md), [01. Yêu cầu và giả định](01-requirements-and-assumptions.md)
- [02. Edge AI unit](02-edge-ai-unit.md), [11. Giải pháp Edge AI](11-edge-ai-solution.md), [18. Modular models, labels và rules](18-modular-models-labels-rules.md)
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md)
- [05. Luồng burned-in và GPU server](05-burned-in-streams-and-gpu-server.md)
- [06. Giao diện tích hợp](06-integration-interfaces.md), [12. Đặc tả giao diện cho consumer](12-consumer-interface-specification.md), [13. Thiết kế SDK](13-sdk-design.md)
- [15. Hợp đồng giữa edge và platform](15-edge-platform-contracts.md), [19. Ingest từ NVR qua GB28181 và đồng bộ thời gian khi không có SEI của edge](19-nvr-ingest-and-time-sync.md)
