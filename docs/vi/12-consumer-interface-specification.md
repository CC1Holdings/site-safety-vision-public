# 12. Đặc tả giao diện cho consumer

## Mục đích

Tài liệu này đặc tả phía consumer của đường metadata: một hệ thống consumer kết nối vào Metadata bus, xác thực, subscribe bản tin phát hiện và sự kiện vi phạm, giải mã chúng, phát hiện bản tin phát hiện bị thiếu và đọc bù chúng từ Metadata store như thế nào. Tài liệu được viết để có thể xây dựng thư viện client (SDK) từ đó bằng TypeScript, cho trình duyệt và cho Node.js, và bằng Go. Consumer đầu tiên mà tài liệu phục vụ là hệ thống web bên ngoài "công trường số", gồm frontend React và backend Node.js TypeScript; cả hai đều nhận metadata feed.

Các hợp đồng ở mức trường vẫn nằm ở [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md), là tài liệu có thẩm quyền. Tài liệu này ánh xạ chúng sang các file Protocol Buffers trong [`proto/sitesafety/v1/`](../../proto/sitesafety/v1/) và bổ sung những gì tài liệu 04 để lại cho đặc tả giao diện: kết nối MQTT 5, mô hình token trên endpoint phía consumer, các bản tin request và response cho bản tin phát hiện đã lưu, và các quy tắc mà SDK phải tuân theo. Ở chỗ tài liệu này quyết định một điều mà các tài liệu khác chưa quyết định, văn bản ghi **PROPOSED** và mục đó được liệt kê trong phần điểm còn mở. Các giá trị chưa tài liệu nào đặt được ghi là "cần đặt".

## 1. Phạm vi

### 1.1 Những gì consumer làm được

Consumer của giao diện này là consumer nhóm A (tự vẽ overlay) hoặc consumer nhóm C nhận sự kiện vi phạm qua subscription ([06](06-integration-interfaces.md), mục 2 và 8). Viewer client là một consumer nhóm A. Qua giao diện này, consumer có thể:

- subscribe bản tin phát hiện live của các camera trong phạm vi của mình ([04](04-detection-metadata-and-overlay.md), mục 2 và 3);
- subscribe sự kiện vi phạm của các camera trong phạm vi của mình, do Event service publish ([04](04-detection-metadata-and-overlay.md), mục 2 và 4);
- đọc bản tin phát hiện đã lưu của một camera trong phạm vi của mình theo một khoảng, để vẽ overlay khi playback, tìm kiếm và lấp khoảng trống `frame_seq`, bằng hỏi-đáp MQTT 5 trên cùng kết nối ([04](04-detection-metadata-and-overlay.md), mục 11; [06](06-integration-interfaces.md), mục 5).

### 1.2 Những gì consumer không làm được

- Publish bất cứ thứ gì ngoài request đọc bản tin phát hiện đã lưu trên topic request (mục 6). Bản tin phát hiện và sự kiện chỉ do Edge AI unit, Central inference và Event service publish ([04](04-detection-metadata-and-overlay.md), mục 2).
- Đọc health của edge, bản ghi log của edge, lệnh, sự kiện do edge tạo ra hoặc backfill ([06](06-integration-interfaces.md), mục 1 và 7).
- Kích hoạt, tắt tiếng hoặc báo nhận một cảnh báo tại công trường. Việc báo nhận từ ứng dụng chỉ dành cho Viewer client, qua thao tác HTTP "Acknowledge alert for an event" ([06](06-integration-interfaces.md), mục 1 và 5).
- Kết nối vào endpoint phía edge của Metadata bus ([06](06-integration-interfaces.md), mục 7).
- Nhận video. Session video đi qua Stream access service và Stream relay ([06](06-integration-interfaces.md), mục 4) và nằm ngoài tài liệu này.

### 1.3 Các topic consumer thấy được

| Topic | Consumer thấy được | Lý do |
|-------|------------------|--------|
| `site/{site_id}/cam/{camera_id}/detections` | Có, subscribe | Bản tin phát hiện live ([04](04-detection-metadata-and-overlay.md), mục 2) |
| `site/{site_id}/cam/{camera_id}/events` | Có, subscribe | Sự kiện vi phạm từ Event service ([04](04-detection-metadata-and-overlay.md), mục 2) |
| `site/{site_id}/cam/{camera_id}/detections/query` | Có, chỉ publish request (tên **PROPOSED**) | Request đọc bản tin phát hiện đã lưu (mục 10.2) |
| `client/{client_id}/detections/response` | Có, subscribe, chỉ với client id của chính mình (tên **PROPOSED**) | Response cho bản tin phát hiện đã lưu (mục 10.2) |
| `site/{site_id}/cam/{camera_id}/detections/backfill` | Không | Chỉ Metadata store ([04](04-detection-metadata-and-overlay.md), mục 2; [06](06-integration-interfaces.md), mục 1) |
| `site/{site_id}/cam/{camera_id}/events/edge` | Không | Chỉ Event service ([04](04-detection-metadata-and-overlay.md), mục 2) |
| `site/{site_id}/edge/{edge_id}/health` | Không | Chỉ các dịch vụ trung tâm ([06](06-integration-interfaces.md), mục 7) |
| `site/{site_id}/edge/{edge_id}/log` | Không | Chỉ Event service ([04](04-detection-metadata-and-overlay.md), mục 2) |
| `site/{site_id}/edge/{edge_id}/commands` | Không | Event service publish, Edge AI unit subscribe |

Bản tin health, lệnh và log của edge có file `.proto` trong cùng package để toàn bộ Metadata bus dùng một bộ schema ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 8). SDK cho consumer không cần cung cấp chúng.

### 1.4 Ngoài phạm vi

Các giao diện sau vẫn dùng HTTP và được mô tả ở [06](06-integration-interfaces.md), mục 5; tài liệu này chỉ tham chiếu đến chúng:

- request, làm mới và giải phóng session truy cập stream, và cấp token (mục 5.2 mô tả request token ở mức logic);
- List cameras, session playback, Fetch event và tải bằng chứng, Acknowledge alert for an event;
- polling sự kiện và webhook ([06](06-integration-interfaces.md), mục 8).

## 2. Các bên

| Bên | Tên vai trò (tài liệu 01) | Kết nối tới | Thông tin xác thực |
|-------|--------------------|-------------|------------|
| Consumer backend (với "công trường số": backend Node.js) | External consumer | Endpoint phía consumer, MQTT 5 qua TLS (hoặc qua WebSocket với TLS) | Token có thời hạn ngắn, lấy bằng thông tin xác thực client phía server của chính nó (mục 5.1) |
| Consumer browser (với "công trường số": frontend React) | External consumer | Endpoint phía consumer, MQTT 5 qua WebSocket với TLS | Token có thời hạn ngắn cho một người dùng, do consumer backend lấy rồi chuyển cho trình duyệt (mục 5.1) |
| Viewer client | Viewer client | Endpoint phía consumer, MQTT 5 qua WebSocket với TLS | Token có thời hạn ngắn từ Stream access service ([04](04-detection-metadata-and-overlay.md), mục 7.3) |
| Metadata bus | Metadata bus | Endpoint phía consumer và endpoint phía edge | Chứng chỉ server |
| Metadata store | Metadata store | Bus, nội bộ | Danh tính dịch vụ nội bộ |
| Stream access service | Stream access service | Cấp token qua HTTP | Khóa ký token trong kho secret |
| Event service | Event service | Publish trên `events` | Danh tính dịch vụ nội bộ |

## 3. Endpoint

Metadata bus có một endpoint phía edge trong vùng tiếp nhận của trung tâm dữ liệu và một endpoint phía consumer trong vùng biên phía consumer. Consumer chỉ dùng endpoint phía consumer ([06](06-integration-interfaces.md), mục 7). Endpoint đó là chính broker hay một dịch vụ fan-out mỏng đứng trước broker vẫn còn mở ([04](04-detection-metadata-and-overlay.md), mục 7.3); cách nó ứng xử với client là như nhau trong cả hai trường hợp.

| Endpoint | Transport | Bên sử dụng | Tên host | Cổng | Đường dẫn |
|----------|-----------|---------|-----------|------|------|
| Phía consumer, TCP | MQTT 5 qua TCP với TLS | Consumer backend (Node.js, Go) | cần đặt | cần đặt | không áp dụng |
| Phía consumer, WebSocket | MQTT 5 qua WebSocket với TLS | Trình duyệt; cũng cho phép backend không mở được TCP thuần | cần đặt | cần đặt | cần đặt |
| Phía edge | MQTT 5 qua TCP với TLS, xác thực hai chiều | Chỉ Edge AI unit và Central inference | không công bố cho consumer | không công bố cho consumer | không áp dụng |

Quy tắc:

- HTTP chỉ xuất hiện trong bước bắt tay mở WebSocket ([04](04-detection-metadata-and-overlay.md), mục 6). Sub-protocol WebSocket là `mqtt` và các gói MQTT đi trong frame nhị phân, như chuẩn MQTT 5 yêu cầu cho transport WebSocket.
- Không có listener không mã hóa nào được cung cấp cho consumer.
- Địa chỉ endpoint được giao cho consumer khi onboarding và kèm theo mỗi token (mục 5.2, **PROPOSED**); SDK nhận chúng như cấu hình và không bao giờ viết cứng.

```mermaid
flowchart LR
    subgraph CONS["Hệ thống consumer"]
        BE["Consumer backend"]
        BR["Consumer browser"]
    end
    SAS["Stream access service"]
    subgraph EDGEZONE["Vùng biên phía consumer"]
        TCP["Metadata bus, endpoint phía consumer, MQTT 5 qua TLS"]
        WSS["Metadata bus, endpoint phía consumer, MQTT 5 qua WebSocket với TLS"]
    end
    subgraph CORE["Lõi trung tâm dữ liệu"]
        BUS["Metadata bus"]
        MST["Metadata store"]
        EVT["Event service"]
    end
    INGEST["Metadata bus, endpoint phía edge"]
    BE -->|"HTTPS, thông tin xác thực client"| SAS
    SAS -->|"token"| BE
    BE -->|"token cho một người dùng"| BR
    BE -->|"token"| TCP
    BR -->|"token"| WSS
    TCP --> BUS
    WSS --> BUS
    INGEST --> BUS
    BUS --> MST
    EVT --> BUS
```

## 4. Kết nối

### 4.1 TLS

- TLS là bắt buộc trên cả hai endpoint phía consumer. Client kiểm tra chuỗi chứng chỉ của server và tên host.
- Phiên bản TLS tối thiểu và bộ cipher được để cho đặc tả bảo mật. **PROPOSED:** TLS 1.2 là mức tối thiểu và ưu tiên TLS 1.3, giá trị cuối cùng nằm trong đặc tả bảo mật.
- Ở phiên bản 1, endpoint phía consumer không yêu cầu chứng chỉ client; token là thông tin xác thực (mục 5). Mutual TLS cho consumer backend là một điểm còn mở.

### 4.2 CONNECT của MQTT 5

| Trường hoặc property của CONNECT | Quy tắc | Trạng thái |
|---------------------------|------|--------|
| Protocol version | 5 | - |
| Client Identifier | `{cid_prefix}-{instance}`. `cid_prefix` là một claim của token (mục 5.3), do Stream access service gán; nó là duy nhất cho cặp (tài khoản consumer `azp`, subject `sub`), giống nhau trong mọi token cấp cho cặp đó, và chỉ chứa chữ thường, chữ số và `_` (không bao giờ có `-`), nên dấu `-` đầu tiên trong Client Identifier luôn kết thúc phần tiền tố. `instance` do client chọn từ chữ thường, chữ số, `-` và `_`, và dùng để phân biệt các kết nối của nó (ví dụ một kết nối cho mỗi tab trình duyệt hoặc mỗi tiến trình backend). Bus so sánh phần Client Identifier đứng trước dấu `-` đầu tiên với `cid_prefix` của token theo đúng từng ký tự và từ chối mọi giá trị khác (CONNACK 0x85). Độ dài tối đa cần đặt. | **PROPOSED** |
| User Name | Subject của token (`sub`, mục 5.3). Bus từ chối kết nối nếu giá trị này khác với token (CONNACK 0x86). | **PROPOSED** |
| Password | Token, đúng như Stream access service đã cấp. | **PROPOSED**: token trong trường Password, không dùng enhanced authentication của MQTT 5 (mục 4.3) |
| Authentication Method, Authentication Data | Không dùng ở phiên bản 1. | **PROPOSED** |
| Clean Start | Trình duyệt: 1. Backend: 0 khi dùng persistent session, nếu không thì 1. | **PROPOSED** |
| Session Expiry Interval | Trình duyệt: 0 (session kết thúc cùng kết nối). Backend: cần đặt, không vượt mức tối đa của nền tảng (cần đặt). | **PROPOSED** |
| Keep Alive | Cần đặt. Client dùng Server Keep Alive trong CONNACK khi có. | cần đặt |
| Receive Maximum | Cần đặt. Giới hạn số bản tin QoS 1 đang trên đường tới client (sự kiện và response cho bản tin phát hiện đã lưu). | cần đặt |
| Maximum Packet Size | Không thấp hơn kích thước bản tin tối đa của nền tảng (cần đặt). Bus bỏ một bản tin lớn hơn Maximum Packet Size của client mà không báo cho client, nên một giá trị thấp hơn gây mất dữ liệu không báo trước. | **PROPOSED** |
| Topic Alias Maximum | Giá trị bất kỳ; bus được phép dùng topic alias và SDK phải phân giải chúng. | **PROPOSED** |
| Request Problem Information | 1, để reason string và user property đi kèm lỗi (mục 12). | **PROPOSED** |
| Will message | Không có. Consumer không publish Will message; một CONNECT có bật Will Flag bị từ chối (mục 5.4, quy tắc 5). | **PROPOSED** |

### 4.3 Vì sao token đi trong trường Password (PROPOSED)

| Phương án | Ưu điểm | Nhược điểm |
|--------|-----|---------|
| Token trong Password (được chọn) | Được mọi thư viện client MQTT 5 trên trình duyệt, Node.js và Go cũng như các broker phổ biến hỗ trợ; dễ triển khai. | Muốn đổi token phải mở kết nối mới; không có xác thực lại ngay trên kết nối. |
| Enhanced authentication của MQTT 5 (gói AUTH) mang token | Cho phép xác thực lại trên kết nối đang chạy, nên có thể làm mới token hoặc mở rộng sang thêm camera mà không cần kết nối lại. | Mức hỗ trợ không đồng đều giữa các thư viện client trên trình duyệt và các broker; nhiều trạng thái hơn cần kiểm thử. |

Mô hình đã chọn vốn đã kết thúc session khi token hết hạn và để client kết nối lại bằng token mới (mục 5.5), nên phiên bản 1 không cần xác thực lại trên kết nối. Xác thực lại được liệt kê là một điểm còn mở.

### 4.4 Sau CONNACK (PROPOSED)

- Khi CONNACK có reason code 0x00, client subscribe các topic nó cần (mục 6), kể cả khi Session Present là 1. Một SUBSCRIBE lặp lại cho cùng filter sẽ thay subscription hiện có, nên việc này an toàn, và nó bù cho những subscription mà bus đã gỡ vì không còn nằm trong phạm vi của token (mục 5.4).
- Với mọi reason code khác của CONNACK, client làm theo mục 12.

## 5. Xác thực và phân quyền

### 5.1 Thông tin xác thực theo loại client

| Client | Cách lấy token | Thông tin xác thực nắm giữ |
|--------|---------------------|---------------------|
| Consumer backend | Gọi Stream access service qua HTTPS bằng thông tin xác thực client của chính nó (secret hoặc chứng chỉ client, cấp khi onboarding, [06](06-integration-interfaces.md), mục 12) và nhận về một token có subject là hệ thống consumer. | Thông tin xác thực client, chỉ ở phía server, được xoay vòng định kỳ. |
| Consumer browser | Consumer backend yêu cầu một token cho một người dùng của mình và cho các camera người dùng đó cần, bằng thông tin xác thực client của chính nó, rồi chỉ chuyển token cho trình duyệt. Thông tin xác thực client không bao giờ được gửi tới trình duyệt. | Chỉ token. |
| Viewer client | Lấy token từ Stream access service sau khi người dùng đăng nhập qua nhà cung cấp danh tính của công ty ([04](04-detection-metadata-and-overlay.md), mục 7.3). | Chỉ token. |

**Xử lý token trong trình duyệt (PROPOSED).** Token chỉ đi trong trường Password của CONNECT. Token không bao giờ được đặt trong URL WebSocket, chuỗi query của URL, giá trị sub-protocol WebSocket, cookie hay header HTTP của bước bắt tay mở kết nối. Trình duyệt chỉ giữ token trong bộ nhớ: không trong `localStorage`, `sessionStorage`, IndexedDB hay cookie. Consumer backend chỉ chuyển token cho trình duyệt qua HTTPS, cho một session người dùng đã xác thực, trong response có `Cache-Control: no-store`, và không bao giờ trong URL. Endpoint WebSocket phía consumer không ghi log payload của CONNECT. Endpoint giữ header `Origin` của bước bắt tay và kiểm tra nó tại CONNECT, khi token cho biết tài khoản consumer: nếu bước bắt tay mang một `Origin` không có trong danh sách đã đăng ký cho `azp` của token khi onboarding, kết nối bị từ chối bằng CONNACK 0x87 với `error` = `not_authorized`. Bước bắt tay không có header `Origin` (một backend, không phải trình duyệt) được chấp nhận. Việc kiểm tra này hạn chế lạm dụng từ các trang web khác; nó không thay thế token.

Việc consumer backend dùng token trên endpoint metadata, thay vì dùng trực tiếp thông tin xác thực client theo thiết kế bảo mật, trong đó External consumer tới endpoint metadata feed bằng metadata token và tới API truy cập bằng thông tin xác thực client.

### 5.2 Request token (logic, qua HTTP)

Request token là thao tác HTTP "Request metadata token" của Stream access service ([06](06-integration-interfaces.md), mục 5) và được đặc tả cùng các thao tác request và response khác trong đặc tả API. Đầu vào, đầu ra và lỗi dưới đây là **PROPOSED** ở mức logic:

| Chiều | Mục | Ghi chú |
|-------|------|-------|
| Đầu vào | Thông tin xác thực của bên gọi | Thông tin xác thực client của consumer (backend) hoặc session của người dùng đã đăng nhập (Viewer client). |
| Đầu vào | Subject | Với token cho trình duyệt: mã người dùng trong hệ thống consumer. Với token cho backend: không có (subject là hệ thống consumer). |
| Đầu vào | Camera | Danh sách `camera_id` (kèm `site_id`) mà token sẽ bao phủ. Phải nằm trong phạm vi đã onboarding của consumer ([06](06-integration-interfaces.md), mục 12). |
| Đầu vào | Loại topic | `detections`, `events`, hoặc cả hai. |
| Đầu vào | Thời hạn yêu cầu | Tùy chọn, không vượt mức tối đa của nền tảng (cần đặt). |
| Đầu ra | Token | Đã ký, client không đọc được nội dung (mục 5.3). |
| Đầu ra | Thời điểm hết hạn và thời hạn hiệu lực | Thời điểm hết hạn tuyệt đối, UTC epoch mili giây, và thời hạn hiệu lực của token tính bằng giây kể từ lúc cấp (**PROPOSED**). Client lên lịch làm mới dựa trên thời hạn hiệu lực (mục 5.5). |
| Đầu ra | Subject | Giá trị của `sub`, gửi làm User Name của CONNECT (mục 4.2). |
| Đầu ra | `cid_prefix` | Tiền tố client phải dùng trong Client Identifier (mục 4.2). |
| Đầu ra | Địa chỉ endpoint | Endpoint TCP và WebSocket phía consumer (mục 3). |
| Lỗi | not_authorized, quota_exceeded | Như ở [06](06-integration-interfaces.md), mục 6. Camera nằm ngoài phạm vi của consumer bị từ chối, không bị lặng lẽ bỏ qua (**PROPOSED**). |

Nền tảng kiểm tra các camera theo phạm vi của consumer. Nền tảng không kiểm tra được người dùng riêng của consumer: consumer backend chịu trách nhiệm chỉ yêu cầu những camera mà người dùng của nó được xem. Người dùng của External consumer có bắt buộc phải là người dùng của nhà cung cấp danh tính của công ty hay không là một điểm còn mở.

### 5.3 Các claim của token

Token được ký để bus kiểm tra được mà không phải gọi dịch vụ cho mỗi kết nối. **PROPOSED:** một JSON Web Token đã ký (dạng JWS compact); thuật toán ký và cách quản lý khóa được đặt trong đặc tả bảo mật. Dù dùng thuật toán nào, các quy tắc sau đều áp dụng (**PROPOSED**): chữ ký là bất đối xứng, chỉ Stream access service giữ khóa riêng và endpoint phía consumer chỉ giữ khóa công khai; endpoint chỉ chấp nhận thuật toán và key id có trong cấu hình của chính nó và không bao giờ chọn chúng theo header của token; token thiếu `iss`, `aud`, `sub`, `azp`, `cams`, `topics`, `scope`, `cid_prefix`, `exp` hoặc `jti` bị từ chối; `aud` của metadata token khác audience của token cho video stream, endpoint metadata từ chối mọi `aud` khác, và Stream relay cùng Recorder từ chối metadata token; cùng một dung sai đồng hồ (cần đặt) áp dụng cho `iat` và `exp`. Tên các claim dưới đây là **PROPOSED**; nội dung (người dùng, camera, phạm vi chỉ đọc, thời điểm hết hạn) đã được quyết định.

| Claim | Ý nghĩa | Bus kiểm tra |
|-------|---------|--------------------|
| `iss` | Bên cấp: Stream access service | Phải khớp với bên cấp đã cấu hình |
| `aud` | Audience: endpoint metadata phía consumer | Phải khớp với endpoint |
| `sub` | Subject: mã người dùng (token của trình duyệt và Viewer client) hoặc mã hệ thống consumer (token của backend) | Phải bằng User Name của CONNECT. Giới hạn theo người dùng, deny list và bản ghi audit lấy khóa theo cặp (`azp`, `sub`), không bao giờ chỉ theo `sub` |
| `azp` | Tài khoản consumer được cấp token (ví dụ "công trường số"); với Viewer client là ứng dụng của chính nền tảng | Được tính vào giới hạn theo consumer |
| `cams` | Danh sách camera được bao phủ, mỗi camera gồm `site_id` và `camera_id` | Mọi topic subscription và topic request phải chỉ tới một camera trong danh sách này |
| `topics` | Các loại topic được phép: `detections`, `events` | Subscription bị giới hạn trong các loại này |
| `scope` | `read`: subscribe, và chỉ publish request đọc bản tin phát hiện đã lưu | Không cho phép publish nào khác |
| `cid_prefix` | Tiền tố của Client Identifier được phép; duy nhất và ổn định theo (`azp`, `sub`), không chứa `-` (mục 4.2) | Phần Client Identifier đứng trước dấu `-` đầu tiên phải bằng giá trị này |
| `iat` | Thời điểm cấp, số giây tính từ epoch | Không ở tương lai quá dung sai đồng hồ (cần đặt) |
| `exp` | Thời điểm hết hạn, số giây tính từ epoch | Kết nối bị từ chối sau thời điểm này (cộng dung sai đồng hồ); session kết thúc tại thời điểm này |
| `jti` | Mã token | Ghi vào audit log; dùng cho thu hồi |

Token không mang dữ liệu cá nhân nào ngoài mã người dùng và không mang quyền camera nào mà consumer chưa có. Thời hạn token cần đặt ([06](06-integration-interfaces.md), điểm còn mở).

### 5.4 Những gì bus thực thi

1. Tại CONNECT: chữ ký hợp lệ, `iss`, `aud`, có đủ mọi claim bắt buộc (mục 5.3), chưa hết hạn, User Name bằng `sub`, phần Client Identifier đứng trước dấu `-` đầu tiên bằng `cid_prefix`, và các giới hạn kết nối theo người dùng và theo consumer (mục 14). Khi không đạt, kết nối bị từ chối với reason code của CONNACK ở mục 12.1.
2. Bus ghi (`azp`, `sub`) là chủ sở hữu của mọi session. Một CONNECT có Client Identifier trùng với một kết nối đang có hoặc một session đã lưu thuộc về một (`azp`, `sub`) khác bị từ chối bằng CONNACK 0x85; nó không bao giờ chiếm kết nối đó và không bao giờ tiếp tục session đó (**PROPOSED**).
3. Tại SUBSCRIBE: mỗi topic filter phải thuộc một trong các dạng ở mục 6.2, thuộc một loại topic có trong `topics`, cho các camera có trong `cams`. Filter ngoài phạm vi bị từ chối riêng từng filter bằng SUBACK 0x87; các filter còn lại được chấp nhận. Wildcard được mở rộng theo các camera của token và không bao giờ vượt ra ngoài chúng. Topic backfill không bao giờ được cấp ([04](04-detection-metadata-and-overlay.md), mục 7.3). Giới hạn subscription theo người dùng áp dụng cho số camera sau khi mở rộng (mục 14).
4. Tại PUBLISH: chỉ cho phép trên `site/{site_id}/cam/{camera_id}/detections/query` cho một camera trong `cams`, khi `topics` có `detections`, với QoS 1, RETAIN 0, payload không vượt kích thước request tối đa (cần đặt), Response Topic bằng `client/{own client_id}/detections/response`, có Correlation Data, và có Message Expiry Interval không vượt mức tối đa của nền tảng (cần đặt) (**PROPOSED**). Message Expiry Interval bằng 0 được tính là không có (**PROPOSED**). Mọi trường hợp khác bị từ chối (PUBACK 0x87 với QoS 1; QoS 0 bị bỏ; QoS 2 bị từ chối bằng PUBREC 0x87) và không bao giờ được chuyển tiếp.
5. Một CONNECT có bật Will Flag bị từ chối bằng CONNACK 0x87 (**PROPOSED**).
6. Trên topic response: chỉ client có `cid_prefix` của token bằng phần `client_id` đứng trước dấu `-` đầu tiên, và có Client Identifier của chính nó bằng `client_id`, mới được subscribe topic đó; không consumer nào được publish lên các topic `client/...` (**PROPOSED**).
7. Tại `exp`: bus kết thúc kết nối bằng DISCONNECT 0xA0 (Maximum connect time) kèm user property `error` = `token_expired` (**PROPOSED**, mục 12.2).
8. Với persistent session (backend), khi kết nối lại, bus trước hết kiểm tra chủ sở hữu session (quy tắc 2), sau đó gỡ các subscription đã lưu mà token mới không bao phủ và bỏ các bản tin trong hàng đợi có topic mà token mới không bao phủ, trước khi gửi bất cứ thứ gì. Khi một session không có kết nối đang sống, bus chỉ xếp hàng bản tin cho nó đến `exp` của token cuối cùng đã dùng trên session đó cộng một khoảng ân hạn (cần đặt); sau đó session bị hủy và CONNECT kế tiếp nhận Session Present 0 (**PROPOSED**).
9. Hàng đợi tới mỗi client có giới hạn; một client chậm mất các bản tin phát hiện cũ hơn của chính nó và không client nào khác bị ảnh hưởng ([04](04-detection-metadata-and-overlay.md), mục 7.3). Bus không bao giờ lặng lẽ bỏ một bản tin QoS 1. Khi số bản tin QoS 1 dành cho một client vượt giới hạn hàng đợi, bus kết thúc kết nối bằng DISCONNECT 0x97 kèm `error` = `quota_exceeded` và hủy session; client kết nối lại với Clean Start 1 và lấy bù sự kiện như sau mọi lần kết nối lại (mục 12.4) (**PROPOSED**).

### 5.5 Hết hạn và kết nối lại

Bus kết thúc session khi token hết hạn; client yêu cầu token mới và kết nối lại. Để tránh khoảng trống lúc hết hạn, client làm mới token trước khi hết hạn (**PROPOSED**: tại một thời điểm trong thời hạn token, cần đặt) và kết nối lại với cùng Client Identifier; kết nối mới thay thế kết nối cũ. Client đo thời điểm đó trên đồng hồ đơn điệu (monotonic clock) của chính nó kể từ lúc nhận token, bằng tỷ lệ đã cấu hình của thời hạn hiệu lực ở mục 5.2; client không so giờ thực của mình với thời điểm hết hạn tuyệt đối. Khi không có thời hạn hiệu lực, client suy ra nó từ thời điểm hết hạn và giờ cục bộ, không lên lịch làm mới nếu kết quả không dương, vẫn dùng token, và dựa vào DISCONNECT 0xA0 (**PROPOSED**). Các bản tin phát hiện bị lỡ trong lúc chuyển là một khoảng trống `frame_seq` (mục 10). Trình duyệt dùng Clean Start 1 cũng lỡ các sự kiện được publish trong lúc chuyển, và một subscription mới không nhận các sự kiện đang mở, vì sự kiện không được giữ dưới dạng retained. Vì vậy SDK cho trình duyệt không gọi nền tảng qua HTTP; sau mỗi lần subscribe (lại), nó hỏi ứng dụng các sự kiện kể từ trạng thái cuối cùng nó biết, và ứng dụng lấy chúng từ backend của chính mình, backend này gọi thao tác liệt kê sự kiện bằng thông tin xác thực client ([06](06-integration-interfaces.md), mục 8) (**PROPOSED**). Mục 5 của tài liệu 06 chưa có dòng nào cho thao tác liệt kê sự kiện đó (điểm còn mở). Backend dùng persistent session nhận các sự kiện QoS 1 đã xếp hàng cho nó, trong các giới hạn của mục 5.4, quy tắc 8.

```mermaid
sequenceDiagram
    participant BR as Consumer browser
    participant BE as Consumer backend
    participant SAS as Stream access service
    participant BUS as Metadata bus, endpoint phía consumer
    participant AUD as Audit log
    BR->>BE: Mở trang có camera
    BE->>SAS: Yêu cầu token (thông tin xác thực client, mã người dùng, camera, loại topic)
    SAS->>SAS: Kiểm tra camera theo phạm vi và giới hạn của consumer
    SAS->>AUD: Đã cấp token (consumer, người dùng, camera, mã token, thời điểm hết hạn)
    SAS-->>BE: Token, subject, thời điểm hết hạn, cid_prefix, endpoint
    BE-->>BR: Token, subject, thời điểm hết hạn, cid_prefix, endpoint
    BR->>BUS: WebSocket với TLS, CONNECT (client id, user name, token)
    BUS->>BUS: Kiểm tra chữ ký, hết hạn, client id, giới hạn kết nối
    BUS-->>BR: CONNACK 0x00
    BR->>BUS: SUBSCRIBE bản tin phát hiện và sự kiện của các camera
    BUS-->>BR: SUBACK với QoS được cấp cho từng filter
    BUS-->>BR: Bản tin phát hiện QoS 0 và sự kiện QoS 1
    Note over BR: Làm mới trước khi hết hạn
    BR->>BE: Yêu cầu token mới
    BE->>SAS: Yêu cầu token (cùng đầu vào)
    SAS->>AUD: Đã cấp token
    SAS-->>BE: Token mới
    BE-->>BR: Token mới
    BR->>BUS: Kết nối mới, CONNECT với cùng client id và token mới
    BUS-->>BR: CONNACK 0x00, kết nối cũ bị thay thế
    BR->>BUS: SUBSCRIBE lại
    alt token không được làm mới kịp
        BUS-->>BR: DISCONNECT 0xA0 với error token_expired
        BR->>BE: Yêu cầu token mới
        BE-->>BR: Token mới hoặc not_authorized
    end
```

### 5.6 Thu hồi

- Trong vận hành bình thường, token không bị thu hồi riêng từng cái; việc thu hồi sớm dựa vào thời hạn ngắn và việc kiểm tra quyền ở lần yêu cầu token kế tiếp. Việc gỡ một quyền được cấp hoặc một camera khỏi phạm vi của consumer có hiệu lực khi các token hiện tại hết hạn.
- Khi một consumer bị offboard hoặc thông tin xác thực của nó bị nghi lộ, thông tin xác thực client của nó bị thu hồi ([06](06-integration-interfaces.md), mục 12). **PROPOSED:** bus cũng giữ một deny list gồm mã token, cặp (tài khoản consumer, subject) và tài khoản consumer để có hiệu lực ngay, và kết thúc các kết nối khớp bằng DISCONNECT 0x98 (Administrative action) kèm `error` = `not_authorized`.

### 5.7 Giới hạn

Áp dụng giới hạn theo người dùng cho số kết nối và subscription, với giá trị cần đặt, ngoài các giới hạn theo consumer ở [06](06-integration-interfaces.md), mục 11. Giới hạn theo người dùng được đếm theo (tài khoản consumer, subject). Vì External consumer tự chọn giá trị subject của mình, các giới hạn theo consumer về kết nối, subscription và query (mục 14) mới là giới hạn ràng buộc thực sự với External consumer và được thực thi độc lập với giới hạn theo người dùng. Mọi giới hạn được liệt kê ở mục 14.

### 5.8 Audit

- Việc cấp token được ghi vào audit log: tài khoản consumer, subject, camera, loại topic, mã token, thời điểm hết hạn, thời gian.
- Các kết nối, subscription và publish bị từ chối, và các request token bị từ chối, được ghi là "Phân quyền thất bại" kèm danh tính, tài nguyên được yêu cầu và lý do.
- Việc một kết nối bị thay thế từ một địa chỉ nguồn khác với kết nối mà nó thay thế được ghi vào audit log kèm cả hai địa chỉ, Client Identifier và các mã token (**PROPOSED**).
- Có audit mọi metadata subscription như một session xem live hay không, và có audit các request đọc bản tin phát hiện đã lưu như một session playback (danh tính, camera, khoảng yêu cầu, thời gian) hay không, là một điểm còn mở.

## 6. Topic

### 6.1 Bảng topic cho consumer

Các định danh `site_id`, `camera_id` và `client_id` dùng chữ thường, chữ số, `-` và `_` ([04](04-detection-metadata-and-overlay.md), mục 2).

| Topic | Chiều với consumer | QoS | Retained | Bản tin trong payload | Ai được dùng |
|-------|----------------------------|-----|----------|-----------------|----------------|
| `site/{site_id}/cam/{camera_id}/detections` | Subscribe | 0 ([04](04-detection-metadata-and-overlay.md), mục 7.2) | Không ([04](04-detection-metadata-and-overlay.md), mục 7.2: chỉ health và topic `timemap` của camera là retained) | `sitesafety.v1.Detection` | Token có camera trong `cams` và `detections` trong `topics` |
| `site/{site_id}/cam/{camera_id}/events` | Subscribe | 1 ([04](04-detection-metadata-and-overlay.md), mục 7.2) | Không | `sitesafety.v1.ViolationEvent` | Token có camera trong `cams` và `events` trong `topics` |
| `site/{site_id}/cam/{camera_id}/detections/query` (**PROPOSED**) | Publish | 1 (**PROPOSED**) | Không | `sitesafety.v1.StoredDetectionsRequest` | Token có camera trong `cams` và `detections` trong `topics` |
| `client/{client_id}/detections/response` (**PROPOSED**) | Subscribe | 1 (**PROPOSED**) | Không | `sitesafety.v1.StoredDetectionsResponse` | Client có Client Identifier là `client_id` |

Client subscribe bản tin phát hiện với QoS tối đa 0, và subscribe sự kiện cùng response với QoS tối đa 1. Bus gửi bản tin phát hiện ở QoS 0 bất kể QoS được yêu cầu ([04](04-detection-metadata-and-overlay.md), mục 7.2). QoS được cấp trong SUBACK không bao giờ vượt các mức tối đa này: 0x00 cho filter bản tin phát hiện được yêu cầu ở QoS 1 hoặc 2, 0x01 cho filter sự kiện hoặc topic response được yêu cầu ở QoS 2 (**PROPOSED**). Topic quyết định loại bản tin trong payload; client không cần property nào để giải mã (mục 7.2).

### 6.2 Các topic filter được phép (PROPOSED)

| Dạng filter | Được phép | Kết quả |
|-------------|---------|--------|
| Topic chính xác từ mục 6.1 | Có | Đúng camera và loại topic đó. Đây là dạng mặc định cho SDK. |
| `site/{site_id}/cam/+/detections`, `site/{site_id}/cam/+/events` | Có | Mở rộng thành các camera của công trường đó có trong token. |
| `site/+/cam/+/detections`, `site/+/cam/+/events` | Có | Mở rộng thành mọi camera có trong token. |
| Mọi filter chứa `#` | Không | SUBACK 0x87 |
| `+` ở bất kỳ cấp nào khác ngoài `site_id` hoặc `camera_id` | Không | SUBACK 0x87 |
| Mọi filter khác dưới `site/` có cấp cuối không phải `detections` hay `events`, hoặc có nhiều hơn năm cấp | Không | SUBACK 0x87; điều này giữ `detections/backfill`, `events/edge` và `detections/query` ngoài tầm với |
| Shared subscription (`$share/...`) | Không, ở phiên bản 1 | SUBACK 0x9E |
| `client/{own client_id}/detections/response` | Có, chỉ dạng chính xác | Response của chính mình |

Một wildcard filter khi mở rộng không ra camera nào của token bị từ chối bằng SUBACK 0x87 (**PROPOSED**). Một filter có `+` ở cấp `site_id` và `camera_id` chính xác (`site/+/cam/{camera_id}/detections` hoặc `site/+/cam/{camera_id}/events`) không thuộc các dạng được phép và bị từ chối bằng SUBACK 0x87 (**PROPOSED**, câu hỏi còn mở).

Nếu endpoint phía consumer không mở rộng được wildcard theo token, cả hai dạng wildcard đều bị từ chối bằng SUBACK 0x87 và chỉ cho phép topic chính xác; SDK phải hoạt động được chỉ với topic chính xác và dùng chúng làm mặc định (**PROPOSED**). Client không giữ cùng lúc một subscription topic chính xác và một subscription wildcard cùng bao phủ một camera và một loại topic, vì bus có thể chuyển một bản sao cho mỗi subscription khớp (**PROPOSED**).

Việc mở rộng được tính theo token tại thời điểm SUBSCRIBE đến. Một camera được thêm vào phạm vi của consumer sau đó cần token mới, và do đó cần kết nối mới, trước khi được gửi tới. Theo [04](04-detection-metadata-and-overlay.md), mục 7.3, trình duyệt subscribe theo từng camera khi một ô video hiện ra và unsubscribe khi ô đó đóng hoặc bị ẩn.

### 6.3 Tùy chọn subscription

| Tùy chọn | Giá trị | Trạng thái |
|--------|-------|--------|
| Maximum QoS | 0 cho bản tin phát hiện, 1 cho sự kiện và response | Mục 6.1 |
| No Local | 0 (không có tác dụng; consumer không publish trên các topic này) | **PROPOSED** |
| Retain As Published | 0 | **PROPOSED** |
| Retain Handling | 2 (không nhận bản tin retained; các topic này không có bản tin retained nào) | **PROPOSED** |
| Subscription Identifier | Tùy chọn; client có thể dùng để định tuyến bản tin | **PROPOSED** |

## 7. Mã hóa payload

### 7.1 Các file Protocol Buffers

Mọi payload trên đường metadata đều là Protocol Buffers (proto3); không bản tin nào trên đường metadata dùng JSON ([04](04-detection-metadata-and-overlay.md), mục 6). Các ví dụ JSON trong tài liệu 04 là cách trình bày dễ đọc, không phải định dạng truyền. Các file nằm trong [`proto/sitesafety/v1/`](../../proto/sitesafety/v1/), package `sitesafety.v1`:

| File | Bản tin | Consumer thấy được |
|------|----------|------------------|
| [`detection.proto`](../../proto/sitesafety/v1/detection.proto) | `Detection`, `DetectedObject` | Có |
| [`event.proto`](../../proto/sitesafety/v1/event.proto) | `ViolationEvent`, `Alert`, `AlertAck` | Có |
| [`query.proto`](../../proto/sitesafety/v1/query.proto) | `StoredDetectionsRequest`, `TsCaptureRange`, `FrameSeqRange`, `QueryStatus`, `StoredDetectionsResponse` | Có |
| [`health.proto`](../../proto/sitesafety/v1/health.proto) | `Health`, `CameraHealth`, `AlertDeviceHealth`, `UplinkOutage` | Không |
| [`command.proto`](../../proto/sitesafety/v1/command.proto) | `Command` | Không |
| [`edge_log.proto`](../../proto/sitesafety/v1/edge_log.proto) | `EdgeLogRecord` | Không |

Một lần publish MQTT mang một bản tin ([04](04-detection-metadata-and-overlay.md), mục 3). Tài liệu 04 đặt các file `.proto` trong repository phần mềm edge ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 8); cách giữ bản trong repository này và bản ở đó giống hệt nhau là một điểm còn mở.

### 7.2 Các property của MQTT 5

| Property | Cách dùng trên các bản tin consumer thấy được | Trạng thái |
|----------|----------------------------------|--------|
| Payload Format Indicator | 0 hoặc không có (nhị phân). Không bao giờ là 1, vì payload không phải văn bản UTF-8. | **PROPOSED** |
| Content Type | Có thể không có. Khi có trên response hoặc request, giá trị là `application/x-protobuf`. Topic, không phải property này, quyết định loại bản tin, và SDK không bao giờ bắt buộc phải có nó. Bỏ property này khỏi bản tin phát hiện giúp tiết kiệm byte trên topic có tần suất cao nhất. Consumer SDK gửi request mà không có property này. | **PROPOSED** |
| User Property cho phiên bản schema | Không dùng. Mọi bản tin mang `v` trong payload và consumer đọc nó trước tiên ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 1), nên không cần property nào. | Theo tài liệu 04 |
| Message Expiry Interval | Bên publish không đặt property này trên bản tin phát hiện và sự kiện, bus cũng không thêm property này vào các bản tin phát hiện và sự kiện được gửi đi; client bỏ qua property này nếu nhận được trên bản tin phát hiện hoặc sự kiện. Tài liệu 04 chỉ yêu cầu nó trên lệnh ([04](04-detection-metadata-and-overlay.md), mục 4.2 và 7.2). Trên request và response cho bản tin phát hiện đã lưu: đặt bằng timeout của request (cần đặt), để một request đến muộn không được phục vụ và một câu trả lời muộn không được gửi tới. | **PROPOSED** cho request và response, và cho việc bus không thêm property này vào bản tin phát hiện và sự kiện (câu hỏi cho chủ dự án) |
| Response Topic, Correlation Data | Bắt buộc trên request đọc bản tin phát hiện đã lưu; Correlation Data được chép vào mọi bản tin response ([04](04-detection-metadata-and-overlay.md), mục 11). | Mục 10.2 |
| Topic Alias | Bus có thể dùng khi gửi tới client (mục 4.2). | **PROPOSED** |

### 7.3 Phiên bản và tương thích

Các quy tắc này nhắc lại [04](04-detection-metadata-and-overlay.md), mục 6, và [06](06-integration-interfaces.md), mục 10.

- Mọi bản tin mang `v`; consumer đọc nó trước tiên. Phiên bản 1 chưa được phát hành; bộ trường của nó được chốt ở lần phát hành đầu tiên ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 1 và 2).
- Thay đổi bổ sung giữ nguyên phiên bản: một trường tùy chọn mới với số trường mới, hoặc một giá trị mới trong bộ từ vựng mở (`cls`, `flags`, `rule`, `alert.action`, `alarms`, `kind`). Số trường không bao giờ được dùng lại ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 2).
- Thay đổi phá vỡ tương thích làm tăng phiên bản và được publish song song cho đến khi mọi consumer đã chuyển sang ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 3 và 7; [06](06-integration-interfaces.md), mục 10). Cách consumer chọn phiên bản (topic riêng hoặc lựa chọn lúc subscribe) vẫn còn mở ([06](06-integration-interfaces.md), mục 10).
- Consumer bỏ qua các trường không biết và không bao giờ từ chối một bản tin vì có chứa trường như vậy. Bộ giải mã Protocol Buffers mặc định làm như vậy; SDK không được tắt hành vi này ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 4). Bản tin là lỗi giải mã, bị bỏ qua và được đếm, khi không thể duyệt các trường cấp cao nhất theo wire format Protocol Buffers (tag sai hoặc giá trị bị cắt cụt), khi số trường đã biết xuất hiện với wire type khác ở bất kỳ độ sâu nào (scalar lặp dạng packed có thể ở dạng packed hoặc unpacked), khi giá trị `uint32` được mã hóa thành varint lớn hơn 2^32 − 1, hoặc khi `string` không phải UTF-8 hợp lệ (**PROPOSED**).
- Mã không biết được xử lý chung: một `flags` hoặc `rule` không biết là một vi phạm được gắn nhãn bằng mã gốc, một `cls` không biết là một bbox trung tính ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 5).
- Bản tin có phiên bản chính không biết bị bỏ qua và được đếm trong một metric ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 6). Bản tin có `v` bằng 0 hoặc không có được coi là phiên bản không biết (**PROPOSED**). `v` là một số nguyên duy nhất; mọi giá trị của `v` đều là một phiên bản chính, và consumer hỗ trợ một tập giá trị được liệt kê rõ, ở phiên bản 1 là {1} (**PROPOSED**). `v` là giá trị của trường 1 cuối cùng có wire type varint, còn trường 1 với wire type khác là lỗi giải mã; phiên bản được xác định trước khi giải mã phần còn lại của bản tin, vì vậy bản tin có phiên bản không biết sẽ bị bỏ qua theo cách đó ngay cả khi các trường khác không thể giải mã (**PROPOSED**).
- Một giá trị `QueryStatus` không biết là một lỗi chung ([06](06-integration-interfaces.md), mục 10).

### 7.4 Ánh xạ kiểu (PROPOSED)

Tài liệu 04 đưa ra các kiểu logic. Ánh xạ sang kiểu Protocol Buffers như sau:

| Kiểu trong tài liệu 04 | Kiểu proto3 | Áp dụng cho |
|-------------|-------------|------------|
| số nguyên, UTC epoch mili giây | `int64` | `ts_capture`, `ts_start`, `ts_end`, `ts_alert`, `ts_stop`, `ts`, `last_frame_ts`, `last_test_ts`, `last_outage.ts_start`, `last_outage.ts_end` |
| số nguyên, bộ đếm hoặc định danh | `uint64` | `frame_seq`, `track_id`, `track_ids`, `rev`, `dropped_frames` |
| số nguyên, byte | `uint64` | `disk_free_bytes`, `buffer_backlog_bytes`, `bytes_buffered`, `bytes_dropped` |
| số nguyên, pixel hoặc phiên bản schema | `uint32` | `w`, `h`, `v` |
| số | `float` (32 bit) | `conf`, `inference_fps`, `temperature_c`, `cpu_pct`, `gpu_pct`, `mem_pct`, `buffer_backlog_s`, `buffer_oldest_age_s`, `clock_offset_ms` |
| mảng 4 số (`bbox`) | `repeated uint32`, giá trị từ 0 đến 65535 | `bbox` (mục 7.5) |
| boolean | `bool` | `raised`, `throttled`, `clock_synced` |
| chuỗi, kể cả danh sách giá trị cố định | `string` | Mọi trường chuỗi. Các danh sách cố định (`verification`, `severity`, `stream_state`, `uplink_state`, `state`, `stop_reason`, `suppressed_by`, `result`, `trigger`, `cmd`) vẫn là chuỗi, như kiểu đã ghi trong tài liệu 04, để một giá trị mới không làm đổi schema; SDK cung cấp các giá trị đã biết dưới dạng hằng số. |
| mảng | `repeated` | Mọi mảng |
| object | message | `objects[]`, `alert`, `alert.ack`, `cameras[]`, `alert_devices[]`, `last_outage` |
| "hoặc null", hoặc không bắt buộc | scalar `optional`, hoặc trường message (có presence) | Mục 8, cột "Hiện diện" |

Các trường bắt buộc dùng implicit presence: bên publish luôn đặt chúng, và giá trị 0 trên đường truyền (ví dụ `buffer_backlog_s` = 0) được giải mã đúng là giá trị đó. Trường mà tài liệu 04 cho phép null hoặc vắng mặt là `optional` hoặc là message, để "không đặt" phân biệt được với 0. Một trường repeated rỗng và một trường vắng mặt được giải mã như nhau; với `objects`, cả hai đều có nghĩa "không phát hiện gì" ([04](04-detection-metadata-and-overlay.md), mục 3).

SDK TypeScript cung cấp giá trị `int64` và `uint64` dưới dạng số JavaScript có kiểm tra phạm vi: giá trị lớn hơn 2^53 − 1 được đếm là lỗi giải mã và bản tin bị bỏ qua. Với các trường 64 bit có dấu, quy tắc này cũng áp dụng cho giá trị nhỏ hơn −(2^53 − 1) (**PROPOSED**). Trên thực tế, timestamp tính bằng epoch mili giây và các bộ đếm ở trên luôn nhỏ hơn nhiều so với giới hạn đó. SDK Go dùng `int64` và `uint64`.

Các trường của bản tin lệnh (`v`, `cmd`, `event_id`, `by`, `ts`) không có bảng trường trong tài liệu 04 ([04](04-detection-metadata-and-overlay.md), mục 4.2); kiểu của chúng theo các trường cùng tên của sự kiện vi phạm.

### 7.5 Mã hóa bbox (PROPOSED)

Tài liệu 04 đề xuất số nguyên 16 bit đã chuẩn hóa khi truyền, 0 đến 65535 ứng với 0..1, bản cuối nằm trong đặc tả giao diện ([04](04-detection-metadata-and-overlay.md), mục 3 và 6). Đặc tả này giữ nguyên đề xuất đó, vẫn là **PROPOSED**:

- `bbox` chứa đúng bốn giá trị theo thứ tự `x`, `y`, `w`, `h`, mỗi giá trị là một `uint32` không lớn hơn 65535 (Protocol Buffers không có kiểu 16 bit).
- Mã hóa: `round(value × 65535)`. Giải mã: `value / 65535`. Giá trị sau giải mã là giá trị của tài liệu 04: chuẩn hóa 0..1 theo toàn bộ frame nguồn, gốc ở góc trên bên trái, `x, y` là góc trên bên trái.
- Bên publish kẹp mỗi giá trị vào 0..1 trước khi mã hóa. Bên giải mã kẹp `x + w` và `y + h` về tối đa 1, trên các số nguyên: nếu x + w > 65535 thì w = 65535 − x, tương tự với y và h, trước khi chia cho 65535.
- Cách mang bốn giá trị 16 bit (packed `repeated uint32` như ở đây, tốn 1 đến 3 byte mỗi giá trị; một `fixed64`; hoặc 8 `bytes`) được quyết định cùng phép đo kích thước của prototype; điểm còn mở.
- Bản tin có `bbox` không đủ bốn giá trị, hoặc có giá trị lớn hơn 65535, là một object bị lỗi định dạng; SDK bỏ qua object đó, đếm nó, và giữ các object khác của bản tin (**PROPOSED**).
- Việc vẽ theo [04](04-detection-metadata-and-overlay.md), mục 9.

## 8. Tham chiếu bản tin

Số trường là số trong các file `.proto`. "Hiện diện" cho biết giá trị vắng mặt được biểu diễn thế nào: "luôn có" với trường bắt buộc, `optional` hoặc message với các trường mà tài liệu 04 cho phép null hoặc vắng mặt.

### 8.1 Bản tin phát hiện (`sitesafety.v1.Detection`, [04](04-detection-metadata-and-overlay.md), mục 3)

| Số | Trường proto | Kiểu proto | Trường trong tài liệu 04 | Đơn vị | Bắt buộc trong tài liệu 04 | Hiện diện |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `v` | `uint32` | `v` | phiên bản schema, `1` | có | luôn có |
| 2 | `site_id` | `string` | `site_id` | định danh | có | luôn có |
| 3 | `camera_id` | `string` | `camera_id` | định danh | có | luôn có |
| 4 | `ts_capture` | `int64` | `ts_capture` | UTC epoch ms | có | luôn có |
| 5 | `frame_seq` | `uint64` | `frame_seq` | số đếm | có | luôn có |
| 6 | `w` | `uint32` | `w` | pixel | có | luôn có |
| 7 | `h` | `uint32` | `h` | pixel | có | luôn có |
| 8 | `objects` | `repeated DetectedObject` | `objects` | không áp dụng | có | danh sách rỗng nghĩa là không phát hiện gì |

### 8.2 Đối tượng được phát hiện (`sitesafety.v1.DetectedObject`, [04](04-detection-metadata-and-overlay.md), mục 3)

| Số | Trường proto | Kiểu proto | Trường trong tài liệu 04 | Đơn vị | Bắt buộc trong tài liệu 04 | Hiện diện |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `track_id` | `uint64` | `objects[].track_id` | định danh | có | luôn có |
| 2 | `cls` | `string` | `objects[].cls` | từ vựng mở | có | luôn có |
| 3 | `conf` | `float` | `objects[].conf` | 0..1 | có | luôn có |
| 4 | `bbox` | `repeated uint32` | `objects[].bbox` | 0..65535 ứng với 0..1 (mục 7.5) | có | đúng 4 giá trị |
| 5 | `flags` | `repeated string` | `objects[].flags` | từ vựng mở | có | rỗng khi tuân thủ |

### 8.3 Sự kiện vi phạm (`sitesafety.v1.ViolationEvent`, [04](04-detection-metadata-and-overlay.md), mục 4)

| Số | Trường proto | Kiểu proto | Trường trong tài liệu 04 | Đơn vị | Bắt buộc trong tài liệu 04 | Hiện diện |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `v` | `uint32` | `v` | phiên bản schema, `1` | có | luôn có |
| 2 | `event_id` | `string` | `event_id` | định danh | có | luôn có, không bao giờ rỗng; giá trị rỗng là lỗi giải mã, bị bỏ qua và được đếm (**PROPOSED**) |
| 3 | `rev` | `uint64` | `rev` | số đếm | có | luôn có |
| 4 | `site_id` | `string` | `site_id` | định danh | có | luôn có |
| 5 | `camera_id` | `string` | `camera_id` | định danh | có | luôn có |
| 6 | `rule` | `string` | `rule` | từ vựng mở | có | luôn có |
| 7 | `severity` | `string` | `severity` | `low`, `medium`, `high` (đề xuất, cần xác nhận) | có | luôn có |
| 8 | `ts_start` | `int64` | `ts_start` | UTC epoch ms | có | luôn có |
| 9 | `ts_end` | `optional int64` | `ts_end` | UTC epoch ms | có, có thể null | không có khi còn đang diễn ra |
| 10 | `track_ids` | `repeated uint64` | `track_ids` | các định danh | có | danh sách |
| 11 | `zone_id` | `optional string` | `zone_id` | định danh | không | không có với quy tắc không gắn vùng |
| 12 | `model_version` | `string` | `model_version` | chuỗi phiên bản | có | luôn có |
| 13 | `snapshot_ref` | `optional string` | `snapshot_ref` | tham chiếu | có, có thể null | không có cho đến khi đã lưu |
| 14 | `clip_ref` | `optional string` | `clip_ref` | tham chiếu | có, có thể null | không có cho đến khi đã lưu |
| 15 | `verification` | `string` | `verification` | `pending`, `confirmed`, `rejected`, `not_required` | có | luôn có |
| 16 | `alert` | `Alert` | `alert` | không áp dụng | không | không có khi chính sách chọn hành động `none` |

### 8.4 Cảnh báo (`sitesafety.v1.Alert`, [04](04-detection-metadata-and-overlay.md), mục 4)

| Số | Trường proto | Kiểu proto | Trường trong tài liệu 04 | Đơn vị | Bắt buộc trong tài liệu 04 | Hiện diện |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `raised` | `bool` | `alert.raised` | boolean | có, trong `alert` | luôn có |
| 2 | `ts_alert` | `optional int64` | `alert.ts_alert` | UTC epoch ms | có, trong `alert`, có thể null | không có khi `raised` là false |
| 3 | `action` | `string` | `alert.action` | `light`, `siren`, `voice` hoặc một mã kết hợp | có, trong `alert` | luôn có |
| 4 | `devices` | `repeated string` | `alert.devices` | mã thiết bị | có, trong `alert` | rỗng khi `raised` là false |
| 5 | `ack` | `AlertAck` | `alert.ack` | không áp dụng | có, trong `alert`, có thể null | không có cho đến khi được báo nhận |
| 6 | `ts_stop` | `optional int64` | `alert.ts_stop` | UTC epoch ms | không | không có khi còn đang kích hoạt |
| 7 | `stop_reason` | `optional string` | `alert.stop_reason` | `ack`, `timeout`, `restart` | không | có cùng với `ts_stop` |
| 8 | `suppressed_by` | `optional string` | `alert.suppressed_by` | `cooldown`, `schedule`, `already_active`, `no_device` | không | có khi `raised` là false |

### 8.5 Báo nhận cảnh báo (`sitesafety.v1.AlertAck`, [04](04-detection-metadata-and-overlay.md), mục 4)

| Số | Trường proto | Kiểu proto | Trường trong tài liệu 04 | Đơn vị | Bắt buộc trong tài liệu 04 | Hiện diện |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `ts` | `int64` | `alert.ack.ts` | UTC epoch ms | có, trong `ack` | luôn có |
| 2 | `by` | `string` | `alert.ack.by` | `site-button:{button_id}` hoặc một mã người dùng | có, trong `ack` | luôn có |

### 8.6 Request đọc bản tin phát hiện đã lưu (`sitesafety.v1.StoredDetectionsRequest`, PROPOSED)

Đầu vào lấy từ [04](04-detection-metadata-and-overlay.md), mục 11 và [06](06-integration-interfaces.md), mục 5; bố cục bản tin là **PROPOSED**.

| Số | Trường proto | Kiểu proto | Nguồn | Đơn vị | Hiện diện |
|-----|-------------|------------|--------|------|----------|
| 1 | `v` | `uint32` | phiên bản schema | `1` | luôn có |
| 2 | `site_id` | `string` | cấp topic (tài liệu 04, mục 2) | định danh | luôn có, bằng giá trị trong topic |
| 3 | `camera_id` | `string` | `camera_id` (tài liệu 04, mục 11; tài liệu 06, mục 5) | định danh | luôn có, bằng giá trị trong topic |
| 4 | `ts_capture_range` | `TsCaptureRange` (in `oneof range`) | khoảng ts_capture (tài liệu 04, mục 11) | UTC epoch ms | đúng một trong 4 và 5; lặp lại không đổi ở request tiếp trang |
| 5 | `frame_seq_range` | `FrameSeqRange` (in `oneof range`) | khoảng frame_seq (tài liệu 04, mục 11) | số đếm, kèm một cửa sổ ts_capture | đúng một trong 4 và 5; lặp lại không đổi ở request tiếp trang |
| 6 | `page_limit` | `uint32` | phân trang (tài liệu 04, mục 11; tài liệu 06, mục 5) | số bản tin mỗi trang | luôn có, lớn hơn 0; mức tối đa cần đặt |
| 7 | `cls` | `repeated string` | bộ lọc tùy chọn (tài liệu 06, mục 5) | từ vựng mở | rỗng nghĩa là không lọc |
| 8 | `flags` | `repeated string` | bộ lọc tùy chọn (tài liệu 06, mục 5) | từ vựng mở | rỗng nghĩa là không lọc |
| 9 | `track_id` | `repeated uint64` | bộ lọc tùy chọn (tài liệu 06, mục 5) | các định danh | rỗng nghĩa là không lọc |
| 10 | `continuation` | `bytes` | dấu tiếp trang (continuation marker) (**PROPOSED**; tài liệu 04, mục 11 yêu cầu phân trang) | không đọc được nội dung | rỗng ở request đầu tiên |

**Bộ lọc (PROPOSED).** Một bản tin phát hiện khớp một bộ lọc khi ít nhất một object của nó khớp bộ lọc đó. Khi có nhiều hơn một trong `cls`, `flags`, `track_id` được đặt, bản tin chỉ được trả về nếu cùng một object khớp mọi bộ lọc đã đặt. Bản tin được trả về là bản tin đã lưu nguyên vẹn, với mọi object của nó. Bản tin không có object nào không bao giờ được trả về khi có bất kỳ bộ lọc nào được đặt, nên kết quả đã lọc không được dùng để đọc bù khoảng trống hay để kết luận rằng không phát hiện gì. Nhiều giá trị trong cùng một bộ lọc kết hợp theo kiểu bất kỳ: object khớp `cls` khi lớp của nó là một trong các giá trị đã liệt kê, khớp `track_id` khi id của nó là một trong các giá trị đã liệt kê, và khớp `flags` khi ít nhất một flag của nó có trong danh sách. `page_limit` đếm số bản tin được trả về.

**Tiếp trang (PROPOSED).** Một request có dấu tiếp trang lặp lại nguyên vẹn `site_id`, `camera_id`, khoảng, `cls`, `flags` và `track_id` của request đầu tiên. Store bảo vệ dấu tiếp trang khỏi bị sửa và gắn nó với các trường đó; một dấu tiếp trang bị sửa, đã hết hạn (thời hạn cần đặt) hoặc được gửi kèm các trường khác hay trên topic của một camera khác được trả lời bằng `QUERY_STATUS_INVALID_REQUEST`. Dấu tiếp trang không gắn với kết nối và vẫn hợp lệ qua một lần kết nối lại và một lần làm mới token. Cho đến khi hết hạn, một dấu tiếp trang có thể được gửi bao nhiêu lần cũng được và luôn cho một trang bắt đầu tại cùng vị trí. Dấu này cố định vị trí sau bản tin cuối cùng của trang mà nó kết thúc, không cố định tập kết quả: các bản tin được lưu trong khoảng sau request đầu tiên (store ghi theo lô, backfill) chỉ xuất hiện ở trang sau nếu chúng được sắp sau vị trí đó, vì vậy người đọc cần các bản tin đó phải đọc lại khoảng (câu hỏi cho chủ dự án).

`TsCaptureRange`: `from_ts_capture` (1, `int64`, bao gồm) và `to_ts_capture` (2, `int64`, không bao gồm), UTC epoch ms. `FrameSeqRange`: `from_frame_seq` (1, `uint64`, bao gồm), `to_frame_seq` (2, `uint64`, không bao gồm) và `window` (3, `TsCaptureRange`, bắt buộc). Cần có cửa sổ này vì `frame_seq` bị đặt lại khi pipeline tại edge khởi động lại ([04](04-detection-metadata-and-overlay.md), mục 3), nên chỉ một giá trị `frame_seq` không xác định được một bản tin duy nhất. Các cận và cửa sổ là **PROPOSED**. Request có cận dưới không nhỏ hơn cận trên (trong khoảng hoặc cửa sổ), request theo khoảng `frame_seq` không có `window`, hoặc `page_limit` bằng 0 hay lớn hơn mức tối đa sẽ được trả lời bằng `QUERY_STATUS_INVALID_REQUEST` (**PROPOSED**).

### 8.7 Response cho bản tin phát hiện đã lưu (`sitesafety.v1.StoredDetectionsResponse`, PROPOSED)

| Số | Trường proto | Kiểu proto | Nguồn | Đơn vị | Hiện diện |
|-----|-------------|------------|--------|------|----------|
| 1 | `v` | `uint32` | phiên bản schema | `1` | luôn có |
| 2 | `status` | `QueryStatus` | mã trạng thái (bố cục **PROPOSED**; tên lấy từ tài liệu 06, mục 6) | enum | luôn có |
| 3 | `detections` | `repeated Detection` | bản tin phát hiện (tài liệu 04, mục 3 và 11) | không áp dụng | rỗng trừ khi `status` là OK |
| 4 | `chunk_seq` | `uint32` | chia chunk (**PROPOSED**) | đếm từ 0 | luôn có |
| 5 | `final_chunk` | `bool` | cờ chunk cuối (**PROPOSED**) | boolean | true ở chunk cuối của một trang |
| 6 | `continuation` | `bytes` | dấu tiếp trang | không đọc được nội dung | chỉ ở chunk cuối, chỉ khi còn trang tiếp |
| 7 | `error_reason` | `string` | lý do lỗi | văn bản để ghi log | chỉ khi `status` không phải OK |

Các giá trị `QueryStatus`:

| Giá trị | Số | Ý nghĩa | Nguồn |
|-------|-----|---------|--------|
| `QUERY_STATUS_UNSPECIFIED` | 0 | Không được đặt; coi là lỗi chung | Giá trị mặc định của proto3 |
| `QUERY_STATUS_OK` | 1 | Đã phục vụ | **PROPOSED** |
| `QUERY_STATUS_NOT_AUTHORIZED` | 2 | Camera không thuộc phạm vi | [06](06-integration-interfaces.md), mục 6, not_authorized |
| `QUERY_STATUS_RANGE_NOT_AVAILABLE` | 3 | Khoảng nằm ngoài R_meta | [06](06-integration-interfaces.md), mục 6, range_not_available |
| `QUERY_STATUS_QUOTA_EXCEEDED` | 4 | Vượt tốc độ query | [06](06-integration-interfaces.md), mục 6 và 11, quota_exceeded |
| `QUERY_STATUS_METADATA_UNAVAILABLE` | 5 | Metadata store không phục vụ được | [06](06-integration-interfaces.md), mục 6, metadata_unavailable |
| `QUERY_STATUS_INVALID_REQUEST` | 6 | Request sai định dạng hoặc dấu tiếp trang không biết | **PROPOSED** |

### 8.8 Các bản tin consumer không thấy được

Các bản tin này được định nghĩa cho đầy đủ ([04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 8). SDK cho consumer không cần sinh mã hay cung cấp chúng.

`sitesafety.v1.Health` ([04](04-detection-metadata-and-overlay.md), mục 5):

| Số | Trường proto | Kiểu proto | Trường trong tài liệu 04 | Đơn vị | Bắt buộc trong tài liệu 04 | Hiện diện |
|-----|-------------|------------|--------------|------|--------------------|----------|
| 1 | `v` | `uint32` | `v` | phiên bản schema | có | luôn có |
| 2 | `edge_id` | `string` | `edge_id` | định danh | có | luôn có |
| 3 | `site_id` | `string` | `site_id` | định danh | có | luôn có |
| 4 | `ts` | `int64` | `ts` | UTC epoch ms | có | luôn có |
| 5 | `cameras` | `repeated CameraHealth` | `cameras` | không áp dụng | có | danh sách |
| 6 | `alert_devices` | `repeated AlertDeviceHealth` | `alert_devices` | không áp dụng | có | rỗng nếu không có |
| 7 | `temperature_c` | `float` | `temperature_c` | độ C | có | luôn có |
| 8 | `cpu_pct` | `optional float` | `cpu_pct` | phần trăm | không | tùy chọn |
| 9 | `gpu_pct` | `optional float` | `gpu_pct` | phần trăm | không | tùy chọn |
| 10 | `mem_pct` | `optional float` | `mem_pct` | phần trăm | không | tùy chọn |
| 11 | `disk_free_bytes` | `optional uint64` | `disk_free_bytes` | byte | không | tùy chọn |
| 12 | `throttled` | `optional bool` | `throttled` | boolean | không | tùy chọn |
| 13 | `buffer_backlog_s` | `float` | `buffer_backlog_s` | giây | có | luôn có |
| 14 | `buffer_backlog_bytes` | `optional uint64` | `buffer_backlog_bytes` | byte | không | tùy chọn |
| 15 | `buffer_oldest_age_s` | `optional float` | `buffer_oldest_age_s` | giây | không | tùy chọn |
| 16 | `uplink_state` | `string` | `uplink_state` | `connected`, `degraded`, `down`, `recovering` | có | luôn có |
| 17 | `last_outage` | `UplinkOutage` | `last_outage` | không áp dụng | có, có thể null | không có nếu chưa từng mất kết nối |
| 18 | `clock_synced` | `bool` | `clock_synced` | boolean | có | luôn có |
| 19 | `clock_offset_ms` | `optional float` | `clock_offset_ms` | mili giây | không | tùy chọn |
| 20 | `sw_version` | `string` | `sw_version` | chuỗi phiên bản | có | luôn có |
| 21 | `model_version` | `string` | `model_version` | chuỗi phiên bản | có | luôn có |
| 22 | `alert_policy_version` | `string` | `alert_policy_version` | chuỗi phiên bản | có | luôn có |
| 23 | `alarms` | `repeated string` | `alarms` | từ vựng mở | không | rỗng khi không có |

`CameraHealth`: `camera_id` (1, `string`, bắt buộc), `stream_state` (2, `string`, `ok`, `degraded`, `down`, bắt buộc), `inference_fps` (3, `float`, frame mỗi giây, bắt buộc), `last_frame_ts` (4, `optional int64`, UTC epoch ms, bắt buộc, null trước frame đầu tiên), `dropped_frames` (5, `optional uint64`, frame, tùy chọn). `AlertDeviceHealth`: `id` (1, `string`, bắt buộc), `state` (2, `string`, `ok`, `unreachable`, `fault`, bắt buộc), `last_test_ts` (3, `optional int64`, UTC epoch ms, bắt buộc, null nếu chưa từng kiểm tra). `UplinkOutage`: `ts_start` (1, `int64`), `ts_end` (2, `int64`), `bytes_buffered` (3, `uint64`), `bytes_dropped` (4, `uint64`), tất cả đều bắt buộc trong `last_outage`.

`sitesafety.v1.Command` ([04](04-detection-metadata-and-overlay.md), mục 4.2): `v` (1, `uint32`), `cmd` (2, `string`, `alert_ack`), `event_id` (3, `string`), `by` (4, `string`, mã người dùng), `ts` (5, `int64`, UTC epoch ms); tất cả đều bắt buộc.

`sitesafety.v1.EdgeLogRecord` ([04](04-detection-metadata-and-overlay.md), mục 5.1): `v` (1, `uint32`, bắt buộc), `edge_id` (2, `string`, bắt buộc), `ts` (3, `int64`, UTC epoch ms, bắt buộc), `kind` (4, `string`, từ vựng mở, `alert_test`, bắt buộc), `device_id` (5, `optional string`, bắt buộc với `alert_test`), `result` (6, `optional string`, `pass` hoặc `fail`, bắt buộc với `alert_test`), `trigger` (7, `optional string`, `schedule` hoặc `on_site`, bắt buộc với `alert_test`).

## 9. Xử lý bản tin phát hiện và sự kiện

### 9.1 Bản tin phát hiện

- Bản tin phát hiện là best effort ở QoS 0 cho mọi consumer, kể cả consumer phía backend, và có thể bị bỏ khi quá tải; client không dựa vào việc MQTT gửi lại ([04](04-detection-metadata-and-overlay.md), mục 7.2).
- Mỗi frame được suy luận có một bản tin, với tần suất F_inf cho mỗi camera, có thể thấp hơn tốc độ frame của video ([06](06-integration-interfaces.md), mục 7).
- Trong lúc mất kết nối uplink, metadata feed live có khoảng trống. Bản tin phát hiện được đệm tại edge chỉ đi vào Metadata store, qua topic backfill, và được đọc bằng request đọc bản tin phát hiện đã lưu, không qua metadata feed live ([06](06-integration-interfaces.md), mục 7).
- Bản tin không có object nào nghĩa là "không phát hiện gì": client xóa các bbox của camera đó ([04](04-detection-metadata-and-overlay.md), mục 3).

### 9.2 Sự kiện

- Sự kiện đến ít nhất một lần và có thể đến nhiều lần hoặc sai thứ tự. Client lưu trạng thái mới nhất theo `event_id` và giữ lần publish có `rev` cao nhất; lần publish có `rev` bằng hoặc thấp hơn bị bỏ qua ([06](06-integration-interfaces.md), mục 8; [04](04-detection-metadata-and-overlay.md), mục 7.2).
- Mỗi lần publish mang toàn bộ sự kiện, không phải phần thay đổi ([04](04-detection-metadata-and-overlay.md), mục 4).
- Sự kiện tạo ra trong lúc mất kết nối có thể đến muộn; sắp xếp chúng theo `ts_start`, không theo thời điểm đến ([06](06-integration-interfaces.md), mục 7).
- Một cảnh báo có thể được phát cho một sự kiện mà sau đó bị `rejected`; client không được coi cảnh báo đó là một vi phạm đã được xác nhận ([06](06-integration-interfaces.md), mục 7).
- Các bộ lọc sự kiện lúc gửi request của tài liệu 06 (danh sách quy tắc, mức độ nghiêm trọng tối thiểu, trạng thái xác minh, có phát cảnh báo hay không; [06](06-integration-interfaces.md), mục 5) không biểu diễn được bằng topic filter của MQTT; trên đường này camera được chọn theo topic và SDK áp dụng các bộ lọc đó cho ứng dụng (**PROPOSED**). Điều này không áp dụng cho các bộ lọc sự kiện thuộc phạm vi đã onboarding của consumer: Stream access service không đưa `events` vào `topics` cho consumer có phạm vi đã onboarding giới hạn sự kiện theo quy tắc, mức độ nghiêm trọng, trạng thái xác minh hoặc cảnh báo, cho đến khi endpoint phía consumer lọc được sự kiện ở phía server; consumer như vậy nhận sự kiện qua webhook hoặc polling ([06](06-integration-interfaces.md), mục 8) (**PROPOSED**, điểm còn mở: bộ lọc sự kiện khi onboarding có phải là một hạn chế truy cập hay không là câu hỏi cho chủ dự án). Với các bộ lọc phía client, một giá trị `severity` không biết vẫn qua bộ lọc mức độ nghiêm trọng tối thiểu và một giá trị `verification` không biết vẫn qua bộ lọc xác minh; khi một bản sửa đổi của một sự kiện đã được chuyển theo một bộ lọc, các bản sửa đổi sau của sự kiện đó vẫn được chuyển dù không còn khớp, kèm đánh dấu là không khớp (**PROPOSED**).

## 10. Tính đầy đủ

Consumer cần đủ mọi bản tin phát hiện thì phát hiện khoảng trống trong `frame_seq` theo từng camera và đọc khoảng còn thiếu từ Metadata store bằng hỏi-đáp MQTT 5 trên cùng kết nối ([04](04-detection-metadata-and-overlay.md), mục 7.2 và 11). Overlay live không cần việc này: bbox cũ hơn staleness timeout đằng nào cũng không được vẽ ([04](04-detection-metadata-and-overlay.md), mục 8.1).

### 10.1 Phát hiện khoảng trống

Với mỗi camera, client giữ `frame_seq` nhận được gần nhất (`last_seq`) và `ts_capture` gần nhất (`last_ts`). Với mỗi bản tin mới có `seq` và `ts`:

| Điều kiện | Ý nghĩa | Hành động |
|-----------|---------|--------|
| Chưa có bản tin trước đó cho camera này (bản tin đầu tiên sau khi subscribe hoặc kết nối lại, không giữ trạng thái) | Bắt đầu | Ghi nhận `seq`, `ts`. Chưa biết có khoảng trống nào. |
| `seq = last_seq + 1` (`ts` bất kỳ) | Đúng thứ tự | Ghi nhận `seq`, `ts`. Nếu `ts ≤ last_ts`, đếm thêm một lần đồng hồ của camera lùi lại. |
| `seq > last_seq + 1` và `ts > last_ts` | Khoảng trống gồm `seq − last_seq − 1` bản tin | Ghi nhận một khoảng trống với cận `ts_capture` (`last_ts`, `ts`) không bao gồm hai đầu; ghi nhận `seq`, `ts`. |
| `seq ≤ last_seq` và `ts > last_ts` | Pipeline tại edge khởi động lại: `frame_seq` bị đặt lại ([04](04-detection-metadata-and-overlay.md), mục 3) | Không phải khoảng trống ([04](04-detection-metadata-and-overlay.md), mục 12). Ghi nhận `seq`, `ts`. Không đếm được các bản tin bị mất giữa lúc khởi động lại và bản tin này, vì giá trị đầu tiên sau khi đặt lại chưa được quy định (điểm còn mở); khi bật đọc bù, client đọc khoảng `ts_capture` (`last_ts`, `ts`) từ store như mô tả ở mục "Khi nào ngừng chờ"; việc đặt lại không được báo là khoảng trống và không cộng gì vào bộ đếm khoảng trống hay bộ đếm bản tin bị mất; nó được báo cho ứng dụng là một lần đặt lại và được đếm trong bộ đếm riêng (**PROPOSED**). |
| `seq ≠ last_seq + 1` và `ts ≤ last_ts` | Bản tin trùng hoặc đến muộn | Bỏ qua khi theo dõi khoảng trống; không vẽ trong live view. Nếu dòng này khớp với một số bản tin liên tiếp (cần đặt), client bỏ trạng thái của camera và coi bản tin kế tiếp là bản tin đầu tiên (**PROPOSED**). |

Các dòng được xét từ trên xuống và dòng đầu tiên khớp sẽ được áp dụng (**PROPOSED**).

Quy tắc (**PROPOSED** ở những chỗ tài liệu 04 không nói tới):

- MQTT gửi các bản tin của một topic từ một bên publish theo đúng thứ tự, nên khoảng trống được xác định ngay khi một bản tin sau đến; client không chờ các bản tin bị thiếu trên metadata feed live.
- Khi backend giữ trạng thái theo từng camera qua một lần kết nối lại, bản tin đầu tiên sau khi kết nối lại được so với trạng thái đã giữ, nên các bản tin bị lỡ trong lúc mất kết nối hiện ra thành một khoảng trống.
- Khoảng trống được lấp bằng một request theo khoảng `ts_capture` với cận `last_ts + 1` (bao gồm) và `ts` (không bao gồm). Cách này dùng được cả khi `frame_seq` bị đặt lại. Request theo khoảng `frame_seq` được phép nhưng phải mang cửa sổ `ts_capture` (mục 8.6). Request đọc bù không bao giờ mang bộ lọc `cls`, `flags` hay `track_id`.
- Khi nào ngừng chờ: store có thể chưa có các bản tin còn đang trên đường đến (store writer ghi theo lô, [04](04-detection-metadata-and-overlay.md), mục 11) hoặc các bản tin đến sau qua backfill sau khi mất kết nối uplink ([04](04-detection-metadata-and-overlay.md), mục 7.2). Client gửi request đầu tiên cho khoảng trống sau một độ trễ (cần đặt). Một khoảng trống đếm được (dòng 3) là đủ khi store đã trả về `seq − last_seq − 1` bản tin có `frame_seq` nằm hẳn giữa `last_seq` và `seq` trong khoảng `ts_capture` đã yêu cầu. Một lần đặt lại (dòng 4) không có số đếm biết trước: khi bật đọc bù, client yêu cầu khoảng đó một lần sau độ trễ và một lần nữa khi đạt tuổi tối đa của khoảng trống, chuyển những gì store trả về và không đếm gì là bị mất. Tuổi của khoảng trống được tính từ lúc client phát hiện ra nó. Nếu câu trả lời đã đủ (trạng thái OK, dấu tiếp trang rỗng) mà một khoảng trống đếm được vẫn còn thiếu, client lặp lại theo một lịch (cần đặt) cho đến tuổi tối đa của khoảng trống (cần đặt). Sau đó các bản tin còn thiếu được đếm là bị mất: chúng đã bị bỏ ở hàng đợi gửi tại edge, được publish trong lúc store writer ngừng hoạt động, hoặc bị bỏ khỏi buffer tại edge ([04](04-detection-metadata-and-overlay.md), mục 7.2 và 12). Các bản tin trả về qua các lần lặp lại liên tiếp cho cùng một khoảng trống được cộng dồn, mỗi (`frame_seq`, `ts_capture`) chỉ đếm một lần. Một request thất bại vì lý do khác với not_authorized, range_not_available hoặc request không hợp lệ không đóng khoảng trống; client thử lại theo lịch lặp lại cho đến tuổi tối đa của khoảng trống. Request đọc bù dùng một giới hạn trang đã cấu hình và chia một khoảng dài hơn độ dài khoảng tối đa (mục 14) thành các request liên tiếp (**PROPOSED**). Khi khoảng đọc của một khoảng trống hoặc lần đặt lại rỗng (`ts = last_ts + 1`), không đọc gì: khoảng trống đếm được được đóng khi đạt tuổi tối đa và các bản tin của nó được đếm là bị mất, còn lần đặt lại bị bỏ (**PROPOSED**). Khoảng trống hoặc lần đặt lại có khoảng đọc dài hơn độ dài khoảng tối đa nhân với số khoảng tối đa đã cấu hình cho mỗi khoảng trống (cần đặt) sẽ không bao giờ được đọc và không tạo request: khoảng trống đếm được được đóng ngay và các bản tin được đếm là không khôi phục được, không phải bị mất; lần đặt lại bị bỏ (**PROPOSED**).
- Khoảng trống được đếm theo từng camera trong một metric của client ([04](04-detection-metadata-and-overlay.md), mục 12).

### 10.2 Request và response cho bản tin phát hiện đã lưu

Mọi tên topic, cách đặt topic response, cách chia chunk và các timeout trong mục này là **PROPOSED**; tài liệu 04 để chúng cho đặc tả này ([04](04-detection-metadata-and-overlay.md), mục 11).

**Topic.**

- Request: `site/{site_id}/cam/{camera_id}/detections/query`. Việc ghi camera trong topic cho phép bus kiểm tra phạm vi camera lúc publish theo cùng quy tắc như với subscription. Metadata store subscribe mọi topic request.
- Response: `client/{client_id}/detections/response`, trong đó `client_id` là Client Identifier của chính client gửi request. Chỉ client đó được subscribe topic này (mục 5.4).

**Request.**

1. Client subscribe topic response của mình một lần cho mỗi kết nối, trước request đầu tiên.
2. Client publish một `StoredDetectionsRequest` với QoS 1 lên topic request của camera, với các property MQTT 5 sau: Response Topic = topic response của nó; Correlation Data = một giá trị ngẫu nhiên mới dài 16 byte, duy nhất trên kết nối; Message Expiry Interval = timeout của request (cần đặt).
3. Reason code của PUBACK cho biết bus có chấp nhận request hay không: 0x00 là chấp nhận (điều này không chứng minh Metadata store đang kết nối; timeout chunk đầu tiên bao trường hợp đó); 0x10 (No matching subscribers) nghĩa là Metadata store không kết nối, xử lý như metadata_unavailable; 0x87 là không được phép; 0x97 là vượt hạn mức; 0x80, 0x83, 0x90, 0x91, 0x99 và mọi mã khác: lỗi chung, không thử lại nguyên trạng. PUBACK có thể có hoặc không có Reason String; client chỉ hành động theo reason code. Client gửi Request Problem Information 0 có thể nhận 0x00 thay cho 0x10 từ một số broker, vì một số cách triển khai broker bỏ reason code dưới 0x80 khỏi PUBACK không có property (MQTT 5 chỉ cho phép bỏ mã này với 0x00); đây là một lý do để dùng Request Problem Information 1 (mục 4.2).

**Response.**

1. Bus chuyển một request đã chấp nhận tới Metadata store kèm các user property sau, do chính bus đặt sau khi gỡ mọi property cùng tên do client gửi: `azp`, `sub` và `client_id` lấy từ token và kết nối đã được kiểm tra (**PROPOSED**). Metadata store chỉ lấy danh tính của bên yêu cầu từ các property này. Store kiểm tra rằng `site_id` và `camera_id` trong bản tin bằng các cấp của topic, kiểm tra khoảng (trong R_meta), giới hạn trang và dấu tiếp trang, và đếm tốc độ query theo `azp` và theo (`azp`, `sub`). Phạm vi camera do bus thực thi lúc publish (mục 5.4, quy tắc 4), cho cùng phạm vi như với subscription live ([04](04-detection-metadata-and-overlay.md), mục 11); store trả lời `QUERY_STATUS_NOT_AUTHORIZED` khi thiếu danh tính được chuyển tới. Store chỉ publish response khi Response Topic đúng bằng `client/{client_id}/detections/response` với `client_id` được chuyển tới; danh tính bus của chính store chỉ được publish trên `client/+/detections/response` và chỉ được subscribe `site/+/cam/+/detections`, `site/+/cam/+/detections/backfill` và `site/+/cam/+/detections/query`.
2. Store trả lời bằng một hoặc nhiều bản tin `StoredDetectionsResponse`, QoS 1, trên Response Topic, mỗi bản tin mang Correlation Data của request. Kết quả theo thứ tự `ts_capture` ([06](06-integration-interfaces.md), mục 5), theo trang gồm tối đa `page_limit` bản tin. Client bỏ trang nếu số bản tin phát hiện trong đó (đã giải mã và bỏ qua cùng nhau) vượt `page_limit` của request, hoặc nếu một chunk đến có `chunk_seq` lớn hơn `page_limit`, và coi đó là lỗi chung không được thử lại nguyên trạng (**PROPOSED**).
3. Một trang có thể được chia thành nhiều bản tin response (chunk) để không bản tin MQTT nào vượt kích thước bản tin tối đa của nền tảng (cần đặt). Các chunk mang `chunk_seq` 0, 1, 2 và tiếp tục như vậy; chunk cuối của trang có `final_chunk` = true. Mỗi request được trả lời bằng đúng một trang.
4. Nếu còn kết quả sau trang đó, chunk cuối mang `continuation`. Client yêu cầu trang kế tiếp bằng một request mới mang dấu tiếp trang đó và một Correlation Data mới. `continuation` rỗng ở chunk cuối nghĩa là đã hết khoảng.
5. Khi hoàn toàn không phục vụ được một request, câu trả lời là một bản tin duy nhất có `status` không phải OK, `final_chunk` = true, không có bản tin phát hiện nào, và có `error_reason`. Store cũng có thể kết thúc một trang sớm, sau các chunk OK, bằng một chunk có `status` không phải OK và `final_chunk` = true. Một chunk có `status` không phải OK kết thúc trang dù `final_chunk` có được đặt hay không; store luôn đặt `final_chunk` trên chunk đó.

**Timeout và lặp lại.** Client chờ chunk đầu tiên tối đa một timeout chunk đầu tiên, tính từ lúc PUBLISH request (**PROPOSED**), và chờ giữa các chunk tối đa một timeout giữa các chunk (cả hai cần đặt). Khi hết timeout, client bỏ phần trang đã nhận và lặp lại request cho trang đó với Correlation Data mới sau một độ trễ lấy từ backoff ở mục 12.4; sau một số lần timeout liên tiếp (cần đặt), client báo metadata_unavailable cho ứng dụng và ngừng lặp lại request đó. Một chunk có `chunk_seq` đã nhận với cùng Correlation Data là bản trùng và bị bỏ qua. Một chunk có `chunk_seq` cao hơn chunk kế tiếp đang chờ nghĩa là có chunk bị mất: client bỏ trang và lặp lại như khi hết timeout. Khi chunk cuối đã được nhận, Correlation Data được quên đi, và các bản tin mang nó về sau bị bỏ qua, cũng như các bản tin có Correlation Data không biết. Khi store kết thúc một trang sớm bằng một chunk không phải OK, client bỏ toàn bộ trang và xử lý theo trạng thái đó. Khi mất kết nối, mọi request đang chờ đều bị bỏ và được gửi lại sau khi kết nối lại với Correlation Data mới. Việc làm mới bằng cách thay thế kết nối (mục 5.5) được coi là mất kết nối đối với các request đang chờ. Số lần timeout liên tiếp được đếm theo từng trang, và trở về 0 khi một trang hoàn tất. Một bản tin phát hiện trong response mà client không giải mã được bị bỏ qua và được đếm; phần còn lại của chunk vẫn được dùng (**PROPOSED**).

**Lỗi.**

| Trạng thái hoặc tín hiệu | Hành động của client |
|------------------|---------------|
| `QUERY_STATUS_OK` | Dùng kết quả. |
| `QUERY_STATUS_NOT_AUTHORIZED` hoặc PUBACK 0x87 | Không thử lại với cùng token ([06](06-integration-interfaces.md), mục 6). |
| `QUERY_STATUS_RANGE_NOT_AVAILABLE` | Thu hẹp khoảng ([06](06-integration-interfaces.md), mục 6). |
| `QUERY_STATUS_QUOTA_EXCEEDED`, PUBACK 0x97 | Không thử lại ngay; backoff (mục 12.4). Thử lại tối đa số lần liên tiếp đã cấu hình (cùng số lần như với timeout); sau một câu trả lời quota, client không gửi request đọc bản tin phát hiện đã lưu nào cho đến khi qua một độ trễ backoff (**PROPOSED**). |
| `QUERY_STATUS_METADATA_UNAVAILABLE` hoặc PUBACK 0x10 | Thử lại có backoff (mục 12.4), tối đa số lần liên tiếp đã cấu hình, cùng số lần như với timeout (**PROPOSED**); khi playback thì hiển thị video không có bbox ([06](06-integration-interfaces.md), mục 6; [04](04-detection-metadata-and-overlay.md), mục 12). |
| `QUERY_STATUS_INVALID_REQUEST` | Không thử lại cùng request; báo đây là lỗi phía client. Nếu request có dấu tiếp trang, bắt đầu lại khoảng từ `ts_capture` của bản tin cuối cùng đã nhận cộng 1. Việc bắt đầu lại chỉ làm một lần cho mỗi trang đã hoàn tất; với khoảng `frame_seq`, chỉ cận dưới của cửa sổ `ts_capture` dịch chuyển; khi chưa nhận bản tin nào thì dùng cận dưới ban đầu (**PROPOSED**). Khi việc bắt đầu lại tạo ra khoảng hoặc cửa sổ `ts_capture` rỗng, khoảng đã hết và việc đọc kết thúc không lỗi (**PROPOSED**). |
| Trạng thái không biết | Lỗi chung ([06](06-integration-interfaces.md), mục 10). |

**Giới hạn.** Tốc độ query theo consumer, `page_limit` tối đa, độ dài khoảng tối đa, số request đồng thời tối đa trên mỗi kết nối: cần đặt ([06](06-integration-interfaces.md), mục 11).

```mermaid
sequenceDiagram
    participant C as Consumer client
    participant BUS as Metadata bus
    participant MST as Metadata store
    C->>BUS: SUBSCRIBE client/client_id/detections/response
    BUS-->>C: SUBACK với QoS 1 được cấp
    Note over C: Phát hiện khoảng trống trên camera, ts_capture từ last_ts cộng 1 đến ts
    C->>BUS: PUBLISH QoS 1 lên topic query của camera kèm Response Topic và Correlation Data
    BUS->>BUS: Kiểm tra camera có trong token và Response Topic là của chính client
    BUS-->>C: PUBACK 0x00
    BUS->>MST: Request
    MST->>MST: Kiểm tra khoảng nằm trong R_meta, đọc theo thứ tự ts_capture
    MST->>BUS: Response chunk_seq 0 với cùng Correlation Data
    BUS-->>C: Response chunk_seq 0
    MST->>BUS: Response chunk_seq 1, final_chunk true, có continuation
    BUS-->>C: Response chunk_seq 1
    C->>BUS: PUBLISH request kế tiếp với continuation và Correlation Data mới
    BUS->>MST: Request
    MST->>BUS: Response chunk_seq 0, final_chunk true, continuation rỗng
    BUS-->>C: Response, đã đủ khoảng
```

## 11. Time base và khớp overlay

Mục này trỏ tới [04](04-detection-metadata-and-overlay.md), mục 8, nơi sở hữu các quy tắc đồng bộ; mục này không nhắc lại các quy tắc đó.

- `ts_capture` là thời điểm ghi hình của frame tính bằng UTC epoch mili giây và là khóa nối giữa metadata và video ([04](04-detection-metadata-and-overlay.md), mục 3 và 7.1).
- Thời điểm ghi hình của mỗi frame đang hiển thị (`t_frame`) không nằm trong metadata feed. Nó đi trong video dưới dạng bản tin SEI trên mọi access unit ([04](04-detection-metadata-and-overlay.md), mục 8.2; [06](06-integration-interfaces.md), mục 7). Tài liệu này không chốt bố cục SEI và UUID; chúng giữ như đề xuất ở [04](04-detection-metadata-and-overlay.md), mục 8.2 (điểm còn mở).
- Để ánh xạ một bbox vào một frame, với mỗi camera client cần: một buffer bản tin phát hiện sắp theo `ts_capture` (cửa sổ cần đặt), `t_frame` của mỗi frame đang hiển thị lấy từ SEI hoặc, khi không đọc được, từ các phương án dự phòng ở [04](04-detection-metadata-and-overlay.md), mục 8.2, và kích thước frame nguồn (`w`, `h`) để kiểm tra tỷ lệ khung hình ([04](04-detection-metadata-and-overlay.md), mục 9).
- Việc chọn, nội suy, ngoại suy và ẩn bbox theo [04](04-detection-metadata-and-overlay.md), mục 8.1. Bbox bị ẩn khi `t_frame − ts_capture` vượt staleness timeout (cần đặt); cách này bao quát bản tin đến muộn và frame không được suy luận ([04](04-detection-metadata-and-overlay.md), mục 8.1).
- Playback dùng cùng các quy tắc, với bản tin phát hiện được đọc bằng request đọc bản tin phát hiện đã lưu (mục 10.2; [04](04-detection-metadata-and-overlay.md), mục 10).
- Việc vẽ (ánh xạ tọa độ, letterbox, trạng thái bbox và cảnh báo) theo [04](04-detection-metadata-and-overlay.md), mục 9.

## 12. Xử lý lỗi và kết nối lại

Các tên lỗi máy đọc được ở [06](06-integration-interfaces.md), mục 6 được mang, ở những chỗ một reason code MQTT đứng riêng còn mơ hồ, trong một user property `error` trên CONNACK và DISCONNECT (**PROPOSED**). Client cũng ghi log Reason String.

### 12.1 Các reason code của CONNACK

| Mã | Tên | Khi nào | Hành động của client |
|------|------|------|---------------|
| 0x00 | Success | Đã kết nối | Subscribe (mục 4.4) |
| 0x85 | Client Identifier not valid | Phần client id đứng trước dấu `-` đầu tiên khác `cid_prefix`, id dùng ký tự khác, hoặc id trùng với một kết nối hay session thuộc về một (`azp`, `sub`) khác (mục 5.4, quy tắc 2) | Sửa cấu hình; không thử lại nguyên trạng |
| 0x86 | Bad User Name or Password | Token sai định dạng, chữ ký sai, `iss` hoặc `aud` sai, thiếu một claim bắt buộc, hoặc User Name không bằng `sub` | Yêu cầu token mới một lần; nếu lại bị từ chối, dừng và báo lỗi |
| 0x87 | Not authorized | `error` = `token_expired`: token đã hết hạn. `error` = `not_authorized`: consumer hoặc token đã bị thu hồi, có Will message, hoặc `Origin` của WebSocket chưa được đăng ký cho tài khoản consumer | `token_expired`: yêu cầu token mới và kết nối lại. `not_authorized`, hoặc không có property `error`: không kết nối lại với cùng token; yêu cầu token mới một lần; nếu request đó hoặc CONNECT kế tiếp bị từ chối, dừng và báo lỗi ([06](06-integration-interfaces.md), mục 6) |
| 0x88 | Server unavailable | Endpoint không nhận được kết nối | Thử lại có backoff |
| 0x89 | Server busy | Endpoint quá tải | Thử lại có backoff |
| 0x97 | Quota exceeded | Đã chạm giới hạn kết nối theo người dùng hoặc theo consumer | Đóng các kết nối không dùng; không thử lại ngay ([06](06-integration-interfaces.md), mục 6) |
| 0x9C, 0x9D | Use another server, Server moved | Endpoint chuyển hướng | Kết nối tới Server Reference được cung cấp, nếu có; nếu không thì thử lại có backoff. Server Reference là một danh sách các mục `host[:port]` hoặc các URL `mqtts://` hoặc `wss://`, phân tách bằng dấu cách; client dùng mục đầu tiên mà nó chấp nhận, giữ nguyên giao thức truyền tải và đường dẫn WebSocket khi mục đó có dạng `host[:port]`, kiểm tra TLS cho host mới, và đi theo tối đa một lần chuyển hướng cho mỗi lần thử kết nối (**PROPOSED**). Danh sách được tách theo từng dấu cách ASCII đơn và bỏ qua mục rỗng; mọi khoảng trắng khác thuộc về một mục. Mục có `://` phải là URL endpoint hợp lệ trên nền tảng của client; mục khác là `host[:port]` với cổng từ 1 đến 65535, và dùng cổng hiện tại nếu không nêu cổng (**PROPOSED**) |
| 0x9F | Connection rate exceeded | Quá nhiều lần thử kết nối | Thử lại có backoff |
| Khác | Mọi mã khác | Không lường trước | Thử lại có backoff; báo lỗi |

### 12.2 DISCONNECT từ bus

| Mã | Tên | Khi nào | Hành động của client |
|------|------|------|---------------|
| 0xA0 | Maximum connect time | Token hết hạn (`error` = `token_expired`) | Yêu cầu token mới và kết nối lại ngay (mục 5.5) |
| 0x98 | Administrative action | Token hoặc consumer bị thu hồi (`error` = `not_authorized`) | Không kết nối lại với cùng token; yêu cầu token mới một lần; nếu bị từ chối, dừng |
| 0x87 | Not authorized | Quyền thay đổi trong lúc session đang chạy | Như 0x98 |
| 0x8E | Session taken over | Một kết nối khác dùng cùng Client Identifier | Chỉ là điều bình thường trong lúc làm mới token sau khi client đã gửi CONNECT của kết nối mới (mục 5.5); trước CONNECT đó, và ngoài lúc làm mới, đây là việc client khác chiếm kết nối (**PROPOSED**). Khi đó hai client đang dùng chung một id: không tự động kết nối lại; báo lỗi. Ứng dụng có thể kết nối lại với giá trị `instance` mới và token mới |
| 0x89, 0x8B | Server busy, Server shutting down | Quá tải hoặc bảo trì | Kết nối lại có backoff |
| 0x9C, 0x9D | Use another server, Server moved | Chuyển hướng | Kết nối tới Server Reference được cung cấp, nếu có, như ở mục 12.1: thực hiện ngay nếu kết nối bị kết thúc đã duy trì trong thời gian đặt lại backoff, nếu không thì sau một độ trễ backoff (**PROPOSED**) |
| 0x97 | Quota exceeded | Chạm giới hạn trong lúc session đang chạy, hoặc số bản tin QoS 1 dành cho client vượt giới hạn hàng đợi (mục 5.4, quy tắc 9) | Backoff; giảm số subscription. Nếu session đã bị hủy, kết nối lại với Clean Start 1 và lấy bù sự kiện như sau mọi lần kết nối lại (mục 12.4) |
| 0x8D | Keep Alive timeout | Lỡ keep-alive | Kết nối lại có backoff |
| 0x95, 0x96 | Packet too large, Message rate too high | Client gửi gói quá lớn hoặc quá nhiều gói | Sửa client; backoff |
| Mất kết nối không có DISCONNECT | Mạng | Sự cố mạng | Kết nối lại có backoff |
| Khác | Mọi mã khác | Không lường trước | Kết nối lại có backoff; báo lỗi (**PROPOSED**) |

### 12.3 SUBACK và PUBACK

- SUBACK cho từng filter: 0x00 hoặc 0x01 là được cấp, không bao giờ vượt QoS tối đa ở mục 6.1, và client coi mọi mã dưới 0x80 là được cấp (**PROPOSED**); 0x87 là không được phép (camera hoặc loại topic không có trong token, hoặc dạng filter không được phép); 0x8F là topic filter không hợp lệ; 0x97 là đã chạm giới hạn subscription; 0x9E là không hỗ trợ shared subscription. Filter bị từ chối không được thử lại với cùng token.
- PUBACK cho request đọc bản tin phát hiện đã lưu: mục 10.2.

### 12.4 Kết nối lại và backoff (PROPOSED)

- Độ trễ kết nối lại dùng exponential backoff với full jitter: độ trễ trước lần thử kết nối lại thứ n, trong đó n = 0 cho lần thử đầu tiên sau khi mất kết nối, là một giá trị ngẫu nhiên phân bố đều từ 0 đến min(cap, base × 2^n), và có thể bằng 0. Sau câu trả lời quota (CONNACK hoặc DISCONNECT 0x97, PUBACK 0x97, `QUERY_STATUS_QUOTA_EXCEEDED`), độ trễ không thấp hơn base: max(base, giá trị đã rút) (**PROPOSED**). Base và cap cần đặt.
- Backoff được đặt lại sau khi một kết nối giữ ổn định trong một khoảng thời gian cần đặt.
- Token hết hạn không phải là lỗi: khi nhận 0xA0 hoặc CONNACK 0x87 với `token_expired`, client yêu cầu token mới và kết nối lại không qua backoff, tối đa một lần cho mỗi token; lần thất bại thứ hai quay về dùng backoff. Việc kết nối lại không qua backoff chỉ làm một lần cho mỗi lần hết hạn; nếu CONNECT với token mới không thành công, lần thử tiếp theo theo backoff (**PROPOSED**). Chỉ có thể kết nối lại không qua backoff lần nữa sau khi một kết nối đã duy trì trong thời gian đặt lại backoff, không phải sau mỗi CONNACK 0x00; nếu bus kết thúc session bằng 0xA0 trước đó thì áp dụng độ trễ backoff (**PROPOSED**).
- `not_authorized` không được thử lại với cùng token; `quota_exceeded` chỉ được thử lại có backoff, không bao giờ thử lại ngay ([06](06-integration-interfaces.md), mục 6). "Lại bị từ chối" ở mục 12.1 và 12.2 nghĩa là: request token bị từ chối, hoặc bus từ chối hay kết thúc kết nối dùng token mới trước khi kết nối đó giữ được trong khoảng thời gian đặt lại backoff. Client không bao giờ gửi CONNECT với token đã bị từ chối trong suốt vòng đời của client (**PROPOSED**). Server Reference nhận được trong DISCONNECT chỉ được đi theo không trì hoãn khi kết nối bị kết thúc đã duy trì trong thời gian đặt lại backoff; nếu không, client kết nối tới server được tham chiếu sau một độ trễ backoff (**PROPOSED**).
- Sau mỗi lần kết nối lại, client subscribe lại (mục 4.4), tiếp tục theo dõi khoảng trống (mục 10.1) và gửi lại các request đọc bản tin phát hiện đã lưu đang chờ (mục 10.2). Sự kiện: khi CONNACK có Session Present 0 (mọi kết nối của trình duyệt; backend dùng Clean Start 1; backend có persistent session đã bị hủy theo mục 5.4, quy tắc 8 hoặc 9), có thể đã lỡ sự kiện, và SDK báo điều này cho ứng dụng kèm thời điểm của sự kiện cuối cùng nó đã nhận. Ứng dụng trên trình duyệt khi đó lấy các sự kiện kể từ thời điểm đó từ backend của chính mình (mục 5.5); ứng dụng backend đọc chúng qua thao tác liệt kê sự kiện bằng thông tin xác thực client của mình ([06](06-integration-interfaces.md), mục 8). Với Session Present 1, các sự kiện đã xếp hàng sẽ đến và không cần lấy bù (**PROPOSED**).
- Trong lúc kết nối metadata bị ngắt, video vẫn tiếp tục phát mà không có bbox, và bbox cũ hơn staleness timeout không bao giờ được vẽ ([04](04-detection-metadata-and-overlay.md), mục 12; [06](06-integration-interfaces.md), mục 6).

## 13. Mã sinh tự động và đóng gói SDK

- Go: `go_package` = `example.com/site-safety-sdk/go/sitesafetyv1;sitesafetyv1` (**PROPOSED**; `example.com` thay cho host thật của module), đặt trong mọi file `.proto`.
- TypeScript: một package cho cả trình duyệt và Node.js, sinh từ cùng các file; bộ sinh mã còn phải chọn. Lớp MQTT chỉ khác nhau ở transport (WebSocket trên trình duyệt, TCP hoặc WebSocket trên Node.js).
- Repository của SDK, cách đánh phiên bản và quy trình phát hành là các điểm còn mở.
- SDK dành cho consumer cần `detection.proto`, `event.proto` và `query.proto`.

## 14. Giới hạn và hạn mức

Giá trị được đặt theo từng consumer khi onboarding; giá trị mặc định cần đặt sau khi kiểm thử tải ([06](06-integration-interfaces.md), mục 11).

| Giới hạn | Áp dụng cho | Giá trị | Nguồn |
|-------|-----------|-------|--------|
| Metadata subscription (số camera subscribe cùng lúc, đếm sau khi mở rộng wildcard) | Mỗi External consumer | cần đặt | [06](06-integration-interfaces.md), mục 11 |
| Kết nối đồng thời | Mỗi người dùng (tài khoản consumer + subject của token) | cần đặt | Đã quyết định |
| Subscription | Mỗi người dùng (tài khoản consumer + subject của token) | cần đặt | Đã quyết định |
| Kết nối đồng thời | Mỗi External consumer | cần đặt | **PROPOSED** |
| Số camera mỗi token | Mỗi token | cần đặt | **PROPOSED** |
| Tốc độ query (số request đọc bản tin phát hiện đã lưu trên một đơn vị thời gian) | Mỗi External consumer | cần đặt | [06](06-integration-interfaces.md), mục 11 |
| Tốc độ query | Mỗi người dùng (tài khoản consumer + subject của token) | cần đặt | **PROPOSED** |
| Kích thước request tối đa, Message Expiry Interval tối đa trên request | Mỗi request | cần đặt | **PROPOSED** |
| Khoảng ân hạn của persistent session sau khi token hết hạn | Persistent session của backend | cần đặt | **PROPOSED** |
| Request đọc bản tin phát hiện đã lưu đồng thời | Mỗi kết nối | cần đặt | **PROPOSED** |
| `page_limit` tối đa, độ dài khoảng tối đa | Mỗi request | cần đặt | **PROPOSED** |
| Kích thước bản tin tối đa (chunk response và mọi bản tin gửi tới consumer) | Nền tảng | cần đặt | **PROPOSED** |
| Thời hạn token | Mỗi token | cần đặt | [06](06-integration-interfaces.md), điểm còn mở |
| Session expiry tối đa | Persistent session của backend | cần đặt | **PROPOSED** |
| Hàng đợi tới một client | Mỗi kết nối | cần đặt; có giới hạn | [04](04-detection-metadata-and-overlay.md), mục 7.3 |

Khi chạm một giới hạn, nền tảng trả lời bằng quota_exceeded (CONNACK, SUBACK hoặc PUBACK 0x97, hoặc `QUERY_STATUS_QUOTA_EXCEEDED`); nền tảng không lặng lẽ xếp hàng ([06](06-integration-interfaces.md), mục 11).

## 15. Danh mục kiểm tra tuân thủ cho SDK

Mỗi phát biểu đều kiểm thử được với một endpoint kiểm thử hoặc một bộ bản tin đã ghi lại, trừ CI-06, CI-40, CI-41 và CI-42, vốn được kiểm tra bằng cách xem xét SDK và log của nó.

| ID | Phát biểu |
|----|-----------|
| CI-01 | SDK chỉ kết nối bằng MQTT protocol version 5, qua TLS (TCP) hoặc WebSocket với TLS; SDK không có tùy chọn kết nối không mã hóa. |
| CI-02 | Qua WebSocket, SDK yêu cầu sub-protocol `mqtt` và gửi gói MQTT trong frame nhị phân. |
| CI-03 | SDK kiểm tra chứng chỉ và tên host của server, và từ chối các phiên bản TLS thấp hơn mức tối thiểu đặt trong đặc tả bảo mật (kiểm thử được khi mức tối thiểu đã được đặt). |
| CI-04 | SDK tạo Client Identifier dạng `{cid_prefix}-{instance}` từ `cid_prefix` trong response cấp token và một `instance` gồm chữ thường, chữ số, `-` và `_`; SDK không bao giờ giải mã token. |
| CI-05 | SDK gửi token trong trường Password của CONNECT và subject lấy từ response cấp token trong trường User Name; SDK không bao giờ giải mã token. |
| CI-06 | SDK cho trình duyệt không bao giờ nhận hay lưu thông tin xác thực client; thông tin xác thực duy nhất của nó là token do ứng dụng cung cấp. |
| CI-07 | SDK cho trình duyệt kết nối với Clean Start 1 và Session Expiry Interval 0. |
| CI-08 | Sau mỗi CONNACK 0x00, SDK gửi SUBSCRIBE cho mọi topic ứng dụng đã yêu cầu, trừ filter đã bị từ chối với token đang dùng (mục 12.3), bất kể Session Present có là 1 hay không. |
| CI-09 | SDK subscribe topic bản tin phát hiện với QoS tối đa 0, và topic sự kiện và topic response với QoS tối đa 1. |
| CI-10 | SDK chỉ tạo topic filter thuộc các dạng được phép ở mục 6.2, và không bao giờ subscribe các topic `detections/backfill`, `events/edge`, health, log hay commands. |
| CI-11 | SDK chỉ publish bản tin `StoredDetectionsRequest`, chỉ trên `site/{site_id}/cam/{camera_id}/detections/query`, với QoS 1. |
| CI-12 | SDK chọn loại bản tin theo topic và giải mã `Detection` từ `detections`, `ViolationEvent` từ `events` và `StoredDetectionsResponse` từ topic response, không bắt buộc phải có Content Type hay Payload Format Indicator. |
| CI-13 | SDK đọc `v` trước tiên, và bỏ qua, có đếm, bản tin có phiên bản chính không biết. |
| CI-14 | SDK giải mã bản tin chứa trường không biết mà không báo lỗi và giữ các trường đã biết. |
| CI-15 | SDK chuyển nguyên vẹn một giá trị `cls`, `flags`, `rule`, `action` hoặc `severity` không biết tới ứng dụng. |
| CI-16 | SDK giải mã mỗi giá trị `bbox` thành `value / 65535`, cung cấp `[x, y, w, h]` trong 0..1, và bỏ qua, có đếm, object có `bbox` không đủ bốn giá trị hoặc có giá trị lớn hơn 65535. |
| CI-17 | SDK biểu diễn `ts_end`, `zone_id`, `snapshot_ref`, `clip_ref`, `alert`, `alert.ts_alert`, `alert.ack`, `alert.ts_stop`, `alert.stop_reason` và `alert.suppressed_by` là vắng mặt (null hoặc undefined trong TypeScript, con trỏ nil trong Go) khi không được đặt, phân biệt với 0 hoặc rỗng. |
| CI-18 | SDK TypeScript cung cấp số nguyên 64 bit dưới dạng number và coi giá trị lớn hơn 2^53 − 1, hoặc nhỏ hơn −(2^53 − 1), là lỗi giải mã (bỏ qua và đếm), không bao giờ là một số đã bị làm tròn. |
| CI-19 | Với sự kiện, SDK giữ một trạng thái cho mỗi `event_id` và chỉ chuyển một lần publish tới ứng dụng nếu `rev` của nó cao hơn giá trị đã lưu. |
| CI-20 | SDK theo dõi `last_seq` và `last_ts` theo từng camera, xét các dòng của bảng ở mục 10.1 từ trên xuống, và báo khoảng trống đúng khi `frame_seq > last_seq + 1` và `ts_capture > last_ts`. |
| CI-21 | SDK chấp nhận `frame_seq = last_seq + 1` bất kể `ts_capture` (đếm một lần đồng hồ lùi khi `ts_capture ≤ last_ts`), không báo khoảng trống khi `frame_seq ≤ last_seq` và `ts_capture > last_ts` (pipeline khởi động lại), bỏ qua khi theo dõi khoảng trống bản tin có `frame_seq ≠ last_seq + 1` và `ts_capture ≤ last_ts`, và bỏ trạng thái của camera sau số bản tin như vậy liên tiếp đã cấu hình. |
| CI-22 | Khi bật đọc bù, SDK yêu cầu khoảng `ts_capture` từ `last_ts + 1` (bao gồm) đến `ts_capture` mới (không bao gồm) không kèm bộ lọc, sau độ trễ đã cấu hình; SDK coi một khoảng trống đếm được là đủ theo mục 10.1, và dừng ở tuổi tối đa của khoảng trống đã cấu hình tính từ lúc phát hiện, đếm phần còn thiếu là bị mất. Sau một lần đặt lại (`frame_seq ≤ last_seq` và `ts_capture > last_ts`), SDK yêu cầu khoảng đó một lần sau độ trễ và một lần khi đạt tuổi tối đa của khoảng trống, và không đếm gì là bị mất. SDK không bao giờ đọc khoảng rỗng, và đóng mà không tạo request đối với khoảng trống đếm được có khoảng dài hơn độ dài khoảng tối đa nhân với số khoảng tối đa cho mỗi khoảng trống (mục 10.1). |
| CI-23 | Mọi request đọc bản tin phát hiện đã lưu đều mang Response Topic bằng `client/{own client_id}/detections/response` và Correlation Data gồm 16 byte ngẫu nhiên chưa dùng trên kết nối, RETAIN 0, và Message Expiry Interval bằng timeout của request đã cấu hình. |
| CI-24 | SDK subscribe topic response của mình trước khi publish request đầu tiên trên một kết nối. |
| CI-25 | SDK chỉ ghép trang từ các chunk mang Correlation Data của request, yêu cầu `chunk_seq` liên tục từ 0 đến chunk có `final_chunk` = true, và bỏ trang bị thiếu chunk, cũng như trang có số bản tin phát hiện vượt `page_limit` hoặc chunk có `chunk_seq` lớn hơn `page_limit` (mục 10.2). |
| CI-26 | SDK yêu cầu trang kế tiếp với `continuation` của chunk cuối, cùng `site_id`, `camera_id`, khoảng và bộ lọc, và một Correlation Data mới, và dừng khi `continuation` rỗng. |
| CI-27 | SDK áp dụng timeout chunk đầu tiên và timeout giữa các chunk, lặp lại trang bị hết timeout sau một độ trễ backoff, dừng sau số lần timeout liên tiếp đã cấu hình và báo metadata_unavailable, và bỏ qua các bản tin response có Correlation Data không biết hoặc đã hoàn tất. |
| CI-28 | SDK ánh xạ PUBACK 0x10 thành metadata_unavailable, 0x87 thành not_authorized, 0x97 thành quota_exceeded, và mọi mã PUBACK khác 0 thành lỗi chung không được thử lại nguyên trạng. |
| CI-29 | SDK ánh xạ mỗi `QueryStatus` sang hành động ở mục 10.2 và coi giá trị không biết là lỗi chung. |
| CI-30 | Khi nhận DISCONNECT 0xA0, hoặc CONNACK 0x87 với user property `error` = `token_expired`, SDK xin ứng dụng token mới và kết nối lại không qua backoff, một lần cho mỗi token; chỉ có thể kết nối lại không qua backoff lần nữa sau khi một kết nối đã duy trì trong thời gian đặt lại backoff (mục 12.4). |
| CI-31 | SDK xin ứng dụng token mới trước khi hết hạn, tại thời điểm đã cấu hình trong thời hạn token, và kết nối lại với cùng Client Identifier. |
| CI-32 | Khi gặp `not_authorized` (CONNACK 0x87 không có `token_expired`, DISCONNECT 0x98 hoặc 0x87, SUBACK 0x87), SDK không thử lại với cùng token. |
| CI-33 | Khi gặp `quota_exceeded` (CONNACK, DISCONNECT, SUBACK hoặc PUBACK 0x97, hoặc `QUERY_STATUS_QUOTA_EXCEEDED`), SDK không thử lại ngay mà backoff: độ trễ trước CONNECT hoặc request kế tiếp không bao giờ thấp hơn base backoff (mục 12.4). |
| CI-34 | Mọi lần kết nối lại khác dùng exponential backoff với full jitter như ở mục 12.4 (phân bố đều giữa 0 và min(cap, base × 2^n), n bắt đầu từ 0, do đó độ trễ có thể bằng 0), đặt lại sau một kết nối ổn định. |
| CI-35 | Khi nhận CONNACK hoặc DISCONNECT 0x9C hoặc 0x9D có Server Reference, SDK kết nối tới server được chỉ định; sau DISCONNECT, SDK chỉ thực hiện ngay khi kết nối đã duy trì trong thời gian đặt lại backoff, nếu không thì sau một độ trễ backoff (mục 12.4). |
| CI-36 | SDK đặt Maximum Packet Size không thấp hơn kích thước bản tin tối đa của nền tảng, hoặc không đặt. |
| CI-37 | SDK phân giải topic alias do bus gửi, khi SDK đã gửi Topic Alias Maximum lớn hơn 0. |
| CI-38 | SDK không publish Will message. |
| CI-39 | SDK cung cấp các bộ đếm theo từng camera cho số bản tin đã nhận, khoảng trống, bản tin bị mất sau tuổi tối đa của khoảng trống, bản tin bị bỏ qua do phiên bản không biết và lỗi giải mã. |
| CI-40 | SDK không bao giờ ghi log token hay thông tin xác thực client, kể cả trong đầu ra debug của thư viện MQTT mà nó dùng. |
| CI-41 | SDK cho trình duyệt chỉ gửi token trong Password của CONNECT, không bao giờ trong URL, chuỗi query hay sub-protocol. |
| CI-42 | SDK cho trình duyệt chỉ giữ token trong bộ nhớ và không ghi nó vào bất kỳ kho lưu trữ nào của trình duyệt. |
| CI-43 | SDK bỏ qua một chunk response có `chunk_seq` mà nó đã có cho cùng Correlation Data, và bỏ trang khi nhận một chunk cuối không phải OK sau các chunk OK. |
| CI-44 | Trong lúc làm mới token do chính nó khởi động, sau khi đã gửi CONNECT của kết nối mới, SDK coi DISCONNECT 0x8E trên kết nối cũ là bình thường và không báo gì; DISCONNECT 0x8E trước CONNECT đó là việc client khác chiếm kết nối (mục 12.2). |
| CI-45 | Sau khi kết nối lại, SDK gửi lại, với Correlation Data mới, mọi request đang chờ. |
| CI-46 | SDK vẫn hoạt động khi mọi wildcard filter bị từ chối, chỉ dùng topic chính xác. |
| CI-47 | SDK bỏ qua, có đếm, bản tin có `v` bằng 0 hoặc không có. |
| CI-48 | Sau một CONNACK có Session Present 0 tiếp sau một kết nối trước đó, và trên trình duyệt sau mỗi lần subscribe (lại) một topic sự kiện, SDK báo cho ứng dụng rằng có thể đã lỡ sự kiện, kèm thời điểm của sự kiện cuối cùng nó đã nhận. |
| CI-49 | SDK bỏ qua và đếm là lỗi giải mã bản tin có các trường không thể duyệt theo wire format, có trường đã biết với wire type khác hoặc trường 1 không phải varint, varint `uint32` lớn hơn 2^32 − 1 hoặc `string` không phải UTF-8 hợp lệ (mục 7.3), và sự kiện vi phạm có `event_id` rỗng (mục 8.3). |

## Điểm còn mở

- Các quyết định **PROPOSED** trong tài liệu này, chờ xác nhận:
  - kết nối: token trong trường Password của CONNECT và User Name bằng subject của token (mục 4.2, 4.3); quy tắc Client Identifier, với `cid_prefix` được gán theo (tài khoản consumer, subject), ổn định qua các token, không chứa `-`, so sánh bằng đúng từng ký tự, và session gắn với (tài khoản consumer, subject) (mục 4.2; mục 5.4, quy tắc 2); Clean Start và Session Expiry theo loại client (mục 4.2); từ chối CONNECT có Will message (mục 5.4, quy tắc 5); subscribe lại sau mỗi CONNACK (mục 4.4);
  - token: đầu vào và đầu ra của request token, kể cả đầu ra subject và thời hạn hiệu lực (mục 5.2); việc làm mới được đo trên đồng hồ đơn điệu của client, và token vẫn được dùng ngay cả khi thời điểm hết hạn đã qua theo đồng hồ của client (mục 5.5); địa chỉ endpoint được giao kèm token (mục 3); từ chối camera ngoài phạm vi khi cấp token (mục 5.2); token là JSON Web Token đã ký, tên các claim và các quy tắc kiểm tra (chữ ký bất đối xứng, thuật toán chỉ lấy từ cấu hình, các claim bắt buộc, audience tách biệt với token video, dung sai đồng hồ cho `iat` và `exp`) (mục 5.3); giới hạn, deny list và audit lấy khóa theo (tài khoản consumer, subject) (mục 5.3, 5.7); cách xử lý token trong trình duyệt và việc kiểm tra `Origin` (mục 5.1);
  - thực thi tại bus: quy tắc publish cho request (QoS 1, RETAIN 0, kích thước, Response Topic, Correlation Data, Message Expiry, giá trị 0 được tính là không có), quy tắc subscribe topic response, việc cắt bớt persistent session và giới hạn hàng đợi của chúng sau khi token hết hạn, không lặng lẽ làm mất bản tin QoS 1, lấy bù sự kiện sau khi mất session (mục 5.4, 12.4); làm mới trước khi hết hạn bằng cách thay thế kết nối (mục 5.5); deny list để thu hồi tức thì (mục 5.6); audit việc thay thế kết nối từ địa chỉ khác (mục 5.8);
  - topic: tên topic request và topic response (mục 6.1, 10.2); các dạng topic filter được phép, phương án dự phòng chỉ dùng topic chính xác, không để subscription topic chính xác và subscription wildcard chồng lên nhau, việc từ chối filter `site/+/cam/{camera_id}/…`, và việc từ chối shared subscription (mục 6.2); tùy chọn subscription (mục 6.3); QoS được cấp không bao giờ vượt mức tối đa của topic (mục 6.1, 12.3);
  - mã hóa: cách dùng property của MQTT 5, gồm không có Content Type trên request và bus không thêm Message Expiry Interval vào bản tin phát hiện và sự kiện (mục 7.2); `v` = 0 được coi là không biết và mọi giá trị `v` đều là phiên bản chính, cách đọc `v`, cùng lỗi giải mã với bản tin không thể duyệt, wire type sai, `uint32` tràn, UTF-8 không hợp lệ (mục 7.3) và `event_id` rỗng (mục 8.3); ánh xạ kiểu, dùng chuỗi cho danh sách giá trị cố định và cận âm cho số 64 bit (mục 7.4); bbox dưới dạng số nguyên 16 bit đã chuẩn hóa, kế thừa từ tài liệu 04, có kẹp giá trị trên các số nguyên (mục 7.5);
  - bản tin phát hiện đã lưu: bố cục request và response, cận của khoảng, cửa sổ cho `frame_seq`, ngữ nghĩa bộ lọc, dấu tiếp trang và việc gắn nó với các trường, các giá trị trạng thái OK và INVALID_REQUEST, chia chunk với `chunk_seq` và `final_chunk`, chunk cuối không phải OK kết thúc sớm, QoS 1 cho request và response, Correlation Data 16 byte, việc bus chuyển danh tính tới store và quyền trên bus của chính store, lặp lại và chunk trùng, chunk không phải OK kết thúc trang, đếm timeout theo từng trang, việc thay thế kết nối được coi là mất kết nối, giới hạn số lần thử lại và khoảng dừng sau câu trả lời quota, bắt đầu lại một lần cho mỗi trang đã hoàn tất và bắt đầu lại tạo khoảng rỗng, bỏ qua bản tin phát hiện không giải mã được trong response, any-of trong một bộ lọc, `QUERY_STATUS_INVALID_REQUEST` cho cận rỗng, thiếu window hoặc `page_limit` ngoài giới hạn, dấu tiếp trang cố định vị trí thay vì tập kết quả, bỏ trang vượt `page_limit`, timeout chunk đầu tiên tính từ PUBLISH, chỉ hành động theo reason code của PUBACK (mục 8.6, 8.7, 10.2);
  - bộ lọc sự kiện lúc gửi request áp dụng phía client trên đường MQTT, giá trị không biết vẫn qua các bộ lọc đó, các bản sửa đổi sau không còn khớp vẫn được chuyển, và không cấp loại topic `events` cho consumer có phạm vi đã onboarding lọc sự kiện (mục 9.2);
  - các quy tắc khoảng trống ở chỗ tài liệu 04 không nói tới, cùng thứ tự xét và cách kiểm tra đã đủ, việc báo lần đặt lại, cộng dồn câu trả lời của các lần lặp lại, các lỗi giữ khoảng trống còn mở, giới hạn trang và việc chia khoảng khi đọc bù, khoảng đọc rỗng không bao giờ được đọc, cùng giới hạn span đọc mỗi khoảng trống (mục 10.1);
  - user property `error`, ánh xạ reason code và backoff, nghĩa của "lại bị từ chối", một lần kết nối lại không qua backoff cho mỗi lần hết hạn và chỉ được kích hoạt lại bởi kết nối ổn định, mức sàn backoff sau câu trả lời quota, token bị từ chối không bao giờ được gửi lại trong suốt vòng đời client, định dạng và cách tách Server Reference, chuyển hướng một lần cho mỗi lần thử, Server Reference trong DISCONNECT chỉ được đi theo ngay từ kết nối ổn định, DISCONNECT 0x8E chỉ bình thường sau khi đã gửi CONNECT làm mới, mã SUBACK dưới 0x80 được coi là cấp quyền, và dòng cho các mã DISCONNECT khác (mục 12); đường dẫn `go_package` (mục 13); giới hạn kết nối theo consumer, tốc độ query theo người dùng, số camera mỗi token và các giới hạn cho request (mục 14).
- Các giá trị cần đặt: tên host, cổng và đường dẫn WebSocket; phiên bản TLS tối thiểu và bộ cipher (đặc tả bảo mật); thời hạn token và thời điểm làm mới; dung sai đồng hồ cho `iat` và `exp`; Keep Alive; Receive Maximum; session expiry tối đa và khoảng ân hạn của persistent session sau khi token hết hạn; độ dài tối đa của Client Identifier; kích thước bản tin tối đa; kích thước request tối đa và Message Expiry Interval tối đa trên request; `page_limit` tối đa và độ dài khoảng tối đa; thời hạn của dấu tiếp trang; timeout của request, timeout chunk đầu tiên, timeout giữa các chunk và số lần timeout liên tiếp trước khi bỏ cuộc; độ trễ trước request đầu tiên cho khoảng trống, lịch lặp lại, tuổi tối đa của khoảng trống và số khoảng tối đa cho mỗi khoảng trống; số bản tin đến muộn liên tiếp trước khi bỏ trạng thái khoảng trống; base, cap và khoảng thời gian đặt lại của backoff; mọi giới hạn ở mục 14.
- Các câu hỏi còn mở:
  - Giá trị của `frame_seq` sau khi pipeline khởi động lại (tài liệu 04, mục 3 và tài liệu 11, EDGE-DT-05 chỉ nói rằng nó được đặt lại). Nếu giá trị này được cố định, có thể đếm được các bản tin bị mất ngay sau khi khởi động lại.
  - Nguồn của các file `.proto`: tài liệu 04, mục 6, quy tắc 8 đặt chúng trong repository phần mềm edge; repository này giữ một bản sao. Một bản phải được sinh ra từ bản kia hoặc được so sánh từng byte.
  - Phiên bản TLS tối thiểu trên endpoint phía consumer (mục 4.1).
  - Cửa sổ `ts_capture` bắt buộc trên request theo khoảng `frame_seq` (mục 8.6); tài liệu 06, mục 5 và tài liệu 04, mục 11 sẽ được chỉnh cho khớp khi điều này được xác nhận.
  - Bộ lọc sự kiện đặt khi onboarding ([06](06-integration-interfaces.md), mục 12) là một hạn chế truy cập mà nền tảng phải thực thi trên đường MQTT, hay chỉ là một ưu tiên về cách nhận (mục 9.2).
  - Một JSON Web Token đi trong Password của CONNECT có chấp nhận được theo nguyên tắc "không dùng JSON trên đường metadata" hay không (mục 5.3).
  - Việc làm mới có được mở kết nối mới dưới một `instance` thứ hai trước khi đóng kết nối cũ hay không, cách này không làm mất sự kiện và không cần lấy bù qua consumer backend (mục 5.5).
  - Lấy bù sự kiện (mục 5.5 và 12.4, CI-48): thao tác liệt kê sự kiện nhận gì làm giá trị "kể từ" (thời điểm publish theo đồng hồ của nền tảng, `ts_start`, hay một cursor), và do đó SDK báo gì cho mỗi camera.
  - Quan hệ giữa timeout của request (Message Expiry Interval) và timeout chunk đầu tiên (mục 7.2 và 10.2): timeout chunk đầu tiên có bắt buộc không được ngắn hơn hay không, để một request mà store vẫn có thể phục vụ không bao giờ bị lặp lại.
  - Đích của Server Reference (mục 12.1 và 12.2): bus có được chỉ client tới một host không được giao khi onboarding hoặc kèm token hay không.
  - Bản tin phát hiện đến muộn và bản tin trùng (mục 10.1, dòng 5): một consumer dạng backend cần mọi bản tin phát hiện có phải nhận chúng, có đánh dấu đến muộn, hay được phép bỏ chúng.
  - DISCONNECT 0x97 (mục 5.4, quy tắc 9, mục 12.2): bus có báo cho client biết nó đã hủy session hay không (ví dụ bằng một user property), hay backend phải kết nối lại với Clean Start 1 sau mọi lần nhận 0x97.
  - Bản sửa đổi muộn của sự kiện đã đóng: bao lâu sau `ts_end` một sự kiện vẫn có thể nhận một bản sửa đổi mới (`snapshot_ref`, `clip_ref`, xác minh); điều này giới hạn thời gian client phải giữ trạng thái sự kiện (mục 9.2).
  - Token cho một subject hoặc `cid_prefix` khác trên cùng một client (mục 5.5): client có phải từ chối nó và được tạo lại hay không, thay vì đổi danh tính ngay tại chỗ.
  - Dấu tiếp trang (mục 8.6): nó chỉ cố định vị trí sau bản tin cuối cùng được trả về (các bản tin được lưu trong lúc đó trước vị trí này sẽ không được trả về) hay cố định tập kết quả của request đầu tiên.
  - Các filter `site/+/cam/{camera_id}/…` (mục 6.2): wildcard ở cấp site với camera chính xác có phải là dạng được phép hay bị từ chối bằng SUBACK 0x87.
  - Message Expiry Interval trên các bản tin phát hiện và sự kiện được gửi đi (mục 7.2): liệu có thể cấu hình sản phẩm broker đã chọn để không thêm property này hay không; dù thế nào client cũng bỏ qua nó.
- Mục 5 của tài liệu 06 chưa có dòng cho thao tác liệt kê sự kiện (polling) mà mục 8 của tài liệu đó nhắc tới; việc lấy bù trên trình duyệt ở mục 5.5 phụ thuộc vào thao tác này.
- Người dùng của External consumer có bắt buộc phải tồn tại trong nhà cung cấp danh tính của công ty hay không, và nền tảng audit và giới hạn việc dùng theo từng người dùng thế nào khi không kiểm chứng được những người dùng đó (mục 5.2).
- Enhanced authentication và xác thực lại của MQTT 5, để làm mới token hoặc mở rộng token sang thêm camera mà không cần kết nối lại (mục 4.3).
- Mutual TLS với chứng chỉ client cho consumer backend trên endpoint metadata (mục 4.1).
- Có audit mọi metadata subscription như một session xem live hay không, và có audit các request đọc bản tin phát hiện đã lưu như một session playback hay không (mục 5.8).
- Cách mang bốn giá trị bbox 16 bit: packed `repeated uint32` (như đã đặc tả), một `fixed64`, hoặc 8 `bytes`; quyết định cùng phép đo kích thước của prototype (mục 7.5).
- Cơ chế chọn phiên bản bản tin trong thời gian publish song song ([06](06-integration-interfaces.md), mục 10; [04](04-detection-metadata-and-overlay.md), mục 6, quy tắc 7).
- Bố cục SEI và UUID: tài liệu 04, mục 8.2 để chúng cho đặc tả giao diện; phiên bản này của tài liệu chưa chốt chúng.
- Endpoint phía consumer là broker hay một dịch vụ fan-out ([04](04-detection-metadata-and-overlay.md), mục 7.3); việc thực thi ở mục 5.4 (mở rộng wildcard, kiểm tra publish, chuyển danh tính, quyền sở hữu session, giới hạn theo người dùng) cần broker hỗ trợ hoặc cần một dịch vụ fan-out.
- Lọc sự kiện ở phía server theo quy tắc, mức độ nghiêm trọng, trạng thái xác minh và cảnh báo trên endpoint phía consumer (mục 9.2).
- Shared subscription cho consumer backend chạy nhiều instance.
- Repository của SDK, bộ sinh mã cho TypeScript, cách đánh phiên bản và quy trình phát hành (mục 13).

## Tài liệu liên quan

- [00. Tổng quan giải pháp](00-solution-overview.md)
- [01. Yêu cầu và giả định](01-requirements-and-assumptions.md)
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md)
- [06. Giao diện tích hợp](06-integration-interfaces.md)
- [11. Giải pháp Edge AI](11-edge-ai-solution.md)
- [Các file hợp đồng bản tin (`proto/sitesafety/v1/`)](../../proto/sitesafety/v1/)
