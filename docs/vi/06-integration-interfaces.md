# 06. Giao diện tích hợp

## Mục đích

Tài liệu này mô tả các giao diện mà nền tảng cung cấp cho Viewer client (ứng dụng xem trên trình duyệt) và cho External consumer (hệ thống bên ngoài nhận video hoặc metadata): consumer lấy video live và video đã ghi bằng cách nào, lấy metadata phát hiện và sự kiện vi phạm bằng cách nào, mỗi loại consumer tốn của nền tảng bao nhiêu, và bên tích hợp phải xử lý những gì. Tài liệu cũng ghi lại quyết định về giao diện cho External consumer. Các thao tác liệt kê ở đây là một thiết kế logic đề xuất. Chúng không phải một API đang tồn tại; tên gọi, transport và payload sẽ được chốt trong đặc tả API.

## 1. Phạm vi

Trong phạm vi:

- Ba nhóm consumer và giao diện mà mỗi nhóm sử dụng.
- Luồng truy cập stream cho video sạch (không vẽ bbox) và luồng burned-in (bbox vẽ sẵn vào hình).
- Bề mặt API logic (thao tác, đầu vào, đầu ra, lỗi).
- Metadata feed và việc chuyển sự kiện cho các hệ thống khác, gồm bản ghi cảnh báo đi kèm sự kiện vi phạm.
- Phiên bản, giới hạn và hạn mức, và quy trình onboarding một External consumer mới.

Không cung cấp trong phiên bản đầu:

- Kích hoạt, tắt tiếng hoặc báo nhận (acknowledge) một Site alert device (thiết bị cảnh báo tại công trường: còi, đèn chớp, loa) từ External consumer. Cảnh báo tại công trường do Edge AI unit (thiết bị AI tại công trường) quyết định và phát ra tại chỗ (P7); External consumer chỉ đọc bản ghi cảnh báo trên sự kiện vi phạm. Việc báo nhận từ ứng dụng chỉ có ở Viewer client.
- Playback burned-in cho bản ghi (mục 2).
- Bản tin health của edge cho External consumer (mục 7).
- Subscribe topic backfill: các bản tin phát hiện được chuyển sau khi mất kết nối uplink chỉ đi vào Metadata store (kho lưu metadata) và truy cập được qua "Query stored detections".

Ngoài phạm vi, đã được nêu ở tài liệu khác:

- Định nghĩa ở mức trường của bản tin phát hiện và sự kiện vi phạm: [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md).
- Cách Stream relay (tầng phân phối luồng video) đóng gói video và phục vụ những giao thức nào: đặc tả tiếp nhận và phân phối video (không thuộc phần công bố này).
- Cách tạo và giới hạn luồng burned-in: [05. Luồng burned-in và GPU server](05-burned-in-streams-and-gpu-server.md).
- Xác thực, thiết kế token, xử lý thông tin xác thực và quy tắc quyền riêng tư: đặc tả bảo mật và quyền riêng tư (không thuộc phần công bố này).

## 2. Các nhóm consumer

Mọi consumer, nội bộ hay bên ngoài, đều thuộc một trong ba nhóm. Nhóm quyết định consumer dùng giao diện nào và tốn của nền tảng bao nhiêu. Viewer client là consumer nhóm A.

| Nhóm | Ai | Cần gì | Giao diện sử dụng | Chi phí cho nền tảng |
|------|----|--------|-------------------|----------------------|
| A. Vẽ được overlay | Viewer client; các hệ thống bên ngoài có player hoặc pipeline video riêng (ví dụ một trung tâm giám sát khác) | Video sạch cùng metadata feed; tự vẽ bbox. Đọc thời điểm ghi hình của từng frame đang hiển thị từ SEI trong video ([04](04-detection-metadata-and-overlay.md) mục 8.2) | Stream access service (dịch vụ cấp quyền truy cập luồng) (session), Stream relay (WebRTC, HLS hoặc RTSP), metadata feed (MQTT 5 qua WebSocket hoặc qua TLS, Protocol Buffers), playback từ Recorder (hệ thống VMS ghi hình tại trung tâm), truy vấn Metadata store | Chỉ CPU và mạng: thêm một bản sao trên Stream relay và thêm một metadata subscription. Không dùng GPU. |
| B. Không vẽ được overlay | Các hệ thống chỉ hiển thị hoặc ghi được luồng video thường (ví dụ tường video hoặc NVR của bên thứ ba) | Luồng burned-in, bbox nằm trong điểm ảnh | Stream access service (session với mode "burned-in"), Stream relay (RTSP hoặc HLS) | Công việc GPU một lần cho mỗi camera trên Overlay renderer (dịch vụ vẽ bbox vào hình trên GPU server), dùng chung cho mọi consumer nhóm B của camera đó, giới hạn ở K camera trên toàn nền tảng. Các bản sao relay chỉ tốn CPU và mạng như nhóm A. |
| C. Chỉ sự kiện và bằng chứng | Các hệ thống quản lý an toàn, nhân sự, báo cáo sự cố hoặc ticket | Sự kiện vi phạm, snapshot và clip; không có video live | Chuyển sự kiện (webhook hoặc subscription), lấy sự kiện, tải bằng chứng | Không tốn GPU cho mỗi consumer. Việc chuyển sự kiện và tải bằng chứng là công việc CPU, lưu trữ và mạng. |

Các quy tắc suy ra từ các nguyên tắc:

- Nhóm A là mặc định cho mọi consumer mới (P3). Consumer chỉ được xếp vào nhóm B nếu chứng minh được là không vẽ được overlay.
- Consumer nhóm B không bao giờ gây công việc GPU theo từng người xem. Mười consumer nhóm B cùng xem một camera dùng chung một luồng burned-in (P4).
- Video đã ghi phục vụ cho mọi nhóm đều là video sạch (P5). Phiên bản đầu không có playback burned-in cho bản ghi; consumer nhóm B cần video đã ghi có bbox là một điểm còn mở.

## 3. Quyết định: giao diện cho External consumer

| Phương án | Mô tả | Ưu điểm | Nhược điểm |
|-----------|-------|---------|------------|
| 1. Chỉ video sạch cùng metadata feed | External consumer phải tự vẽ overlay | Không tốn GPU cho mỗi consumer; video đạt chuẩn bằng chứng; một giao diện cho tất cả | Loại trừ các hệ thống không vẽ được overlay |
| 2. Chỉ luồng burned-in | External consumer nhận bbox nằm trong điểm ảnh | Đơn giản nhất cho bên tích hợp | Tốn GPU cho mỗi camera mà bên ngoài xem; không tắt được bbox; consumer không dùng được metadata cho logic riêng |
| 3. Mặc định video sạch cùng metadata, burned-in là phương án dự phòng | Mặc định nhóm A, nhóm B khi có yêu cầu, trong giới hạn K | Giữ chi phí GPU trong giới hạn mà vẫn phục vụ được các consumer đơn giản | Phải vận hành và hỗ trợ hai chế độ |

Khuyến nghị: phương án 3. Video sạch cùng metadata feed là mặc định cho External consumer; luồng burned-in là phương án dự phòng được cấp theo từng consumer, theo từng tập camera, trong phần chia của K thỏa thuận khi onboarding (mục 11).

## 4. Luồng truy cập stream

Mọi session video đều bắt đầu từ Stream access service. Không consumer nào được cấp địa chỉ luồng vĩnh viễn.

1. Consumer xác thực (người dùng đăng nhập, hệ thống dùng client credentials).
2. Consumer yêu cầu một session live cho một camera, nêu rõ mode ("clean" hoặc "burned-in") và giao thức (WebRTC, HLS hoặc RTSP).
3. Stream access service kiểm tra bên gọi có được xem camera không, mode có được phép với bên gọi không, và bên gọi có nằm trong hạn mức session không.
4. Với mode clean, dịch vụ trả về một địa chỉ phát có thời hạn ngắn trên Stream relay. Các bản tin phát hiện của camera được đọc trên kết nối metadata của consumer; kết nối này được mở bằng một metadata token ("Request metadata token", mục 5), và camera phải có trong token đó.
5. Với mode burned-in, dịch vụ kiểm tra xem luồng burned-in của camera đã chạy chưa. Nếu rồi, dịch vụ thêm bên gọi làm subscriber. Nếu chưa, dịch vụ kiểm tra giới hạn K và phần chia burned-in của bên gọi; nếu cả hai cho phép, dịch vụ yêu cầu Overlay renderer khởi động luồng. Sau đó dịch vụ trả về một địa chỉ phát có thời hạn ngắn cho luồng burned-in. Không trả địa chỉ metadata, vì bbox nằm trong điểm ảnh.
6. Consumer giữ session sống (bằng cách làm mới trước khi hết hạn) và giải phóng khi xong; việc giải phóng kết thúc session và token của nó. Số lượng subscriber của một luồng burned-in lấy từ các báo cáo session của Stream relay ([05](05-burned-in-streams-and-gpu-server.md), mục 4.1): khi relay báo rằng session người xem cuối cùng của một luồng burned-in đã kết thúc, Stream access service yêu cầu Overlay renderer dừng luồng sau một khoảng grace (giá trị cần xác nhận; xem [05](05-burned-in-streams-and-gpu-server.md)).

```mermaid
sequenceDiagram
    participant C as Consumer
    participant SAS as Stream access service
    participant OVR as Overlay renderer
    participant REL as Stream relay
    participant BUS as Metadata bus (kênh truyền metadata)
    C->>SAS: Xác thực
    SAS-->>C: Thông tin xác thực truy cập
    C->>SAS: Yêu cầu session live (camera, mode, giao thức)
    SAS->>SAS: Kiểm tra quyền camera, quyền mode, hạn mức session
    alt mode là clean
        SAS-->>C: Địa chỉ phát và video token
        C->>REL: Mở video sạch bằng token
        REL-->>C: Video sạch, cùng một bản sao với các người xem khác
        C->>BUS: Subscribe bản tin phát hiện của camera trên kết nối metadata, được mở bằng metadata token
        BUS-->>C: Bản tin phát hiện theo khóa ts_capture
    else mode là burned-in
        alt luồng burned-in của camera đã chạy
            SAS->>SAS: Thêm subscriber
        else chưa chạy và dưới giới hạn K và trong phần chia của consumer
            SAS->>OVR: Khởi động luồng burned-in cho camera
            OVR->>REL: Publish luồng burned-in
            SAS->>SAS: Thêm subscriber
        else đã chạm giới hạn K hoặc phần chia của consumer
            SAS-->>C: Lỗi burned_in_cap_reached
        end
        SAS-->>C: Địa chỉ phát và token cho luồng burned-in
        C->>REL: Mở video burned-in bằng token
        REL-->>C: Video burned-in
    end
    C->>SAS: Giải phóng session
    REL->>SAS: Báo session kết thúc
    SAS->>SAS: Xóa subscriber
    opt subscriber cuối cùng của luồng burned-in
        SAS->>OVR: Dừng sau khoảng grace
    end
```

## 5. Bề mặt API logic (ĐỀ XUẤT)

Các thao tác dưới đây là thiết kế đề xuất, sẽ được chốt trong đặc tả API. Chúng mô tả những gì nền tảng phải cung cấp, không phải một API đang tồn tại hiện nay. Giao thức truyền của các thao tác request và response (ví dụ HTTPS) được quyết định trong đặc tả API. Metadata phát hiện là ngoại lệ: các subscription nhận bản tin phát hiện và sự kiện vi phạm dùng MQTT 5 với payload Protocol Buffers, và bản tin phát hiện đã lưu được đọc bằng request và response của MQTT 5 trên cùng kết nối, không bao giờ qua HTTP ([04](04-detection-metadata-and-overlay.md), mục 6 và 11). Mọi thao tác đều yêu cầu bên gọi đã xác thực và được lọc theo quyền của bên gọi đó.

| Thao tác | Đầu vào | Đầu ra | Ghi chú |
|----------|---------|--------|---------|
| List cameras | Bộ lọc tùy chọn: site_id, trạng thái online | Với mỗi camera bên gọi được xem: site_id, camera_id, tên hiển thị, trạng thái online (live, offline, hoặc live nhưng không có bản tin phát hiện), các mode được phép cho bên gọi này, các giao thức khả dụng | Camera mà bên gọi không được xem thì hoàn toàn không xuất hiện trong danh sách. Viewer client lấy trạng thái camera từ thao tác này, không lấy từ health của edge. |
| Request live session | camera_id, mode ("clean" hoặc "burned-in"), giao thức | session_id, địa chỉ phát, thời điểm hết hạn video token; không có địa chỉ metadata: các bản tin phát hiện được đọc trên kết nối metadata mở bằng metadata token ("Request metadata token") | Xem mục 4. Được tính vào hạn mức session. |
| Refresh session | session_id | Video token mới và thời điểm hết hạn | Quyền được kiểm tra lại; quyền bị thu hồi sẽ kết thúc session. |
| Request playback session | camera_id, khoảng thời gian (bắt đầu, kết thúc) | session_id, địa chỉ phát cho bản ghi sạch, thời điểm hết hạn token, request topic cho metadata phát hiện tương ứng (request và response của MQTT 5), danh sách các khoảng trống trong bản ghi | Bản ghi luôn là video sạch (P5). Khoảng thời gian phải nằm trong R_video. |
| Request metadata token | Với consumer backend: thông tin xác thực client của nó, chủ thể (một người dùng của nó, hoặc không có khi backend đọc cho chính nó), các camera, các loại topic (detections, events); với Viewer client: người dùng đã đăng nhập và các camera | Token, thời điểm hết hạn, các địa chỉ của endpoint metadata phía consumer, và các giá trị client cần để kết nối ([12](12-consumer-interface-specification.md), mục 5.2) | Request HTTP tới Stream access service, nằm ngoài đường đi metadata. Token ghi rõ người dùng, các camera, phạm vi chỉ đọc và thời điểm hết hạn; các camera ngoài phạm vi của bên gọi bị từ chối. Thông tin xác thực client không bao giờ đến trình duyệt. Việc cấp token được ghi audit log. Chi tiết ở [12](12-consumer-interface-specification.md), mục 5. |
| Subscribe to detections | camera_id; metadata token của kết nối phải liệt kê camera đó | Luồng bản tin phát hiện như định nghĩa ở [04](04-detection-metadata-and-overlay.md) | Chỉ các camera có trong token. |
| Subscribe to violation events | Bộ lọc: danh sách site_id, danh sách camera_id, danh sách quy tắc, mức độ nghiêm trọng tối thiểu, trạng thái xác minh (pending, confirmed, rejected, not_required), có phát cảnh báo hay không | Luồng sự kiện vi phạm như định nghĩa ở [04](04-detection-metadata-and-overlay.md), mỗi lần publish mang "rev" của sự kiện và, khi chính sách cảnh báo đã chọn một hành động, mang đối tượng "alert"; một lần publish mới theo sau mỗi thay đổi (kết quả xác minh, ts_end, báo nhận cảnh báo) | Chuyển bằng webhook hoặc pull subscription, xem mục 8. Với subscription qua MQTT, metadata token của kết nối phải liệt kê camera và loại topic `events`. |
| Fetch event | event_id | Sự kiện vi phạm ở "rev" cao nhất, gồm đối tượng "alert" nếu có, cùng các địa chỉ tải có thời hạn ngắn cho snapshot_ref và clip_ref, và mã băm của bằng chứng | Việc tải bằng chứng được ghi audit log. |
| Acknowledge alert for an event | event_id, ghi chú tùy chọn | Sự kiện vi phạm với "alert.ack" đã được đặt (ts và người dùng báo nhận) và "rev" được tăng | Chỉ dành cho Viewer client, cho giám sát công trường có quyền với công trường của camera. Không dành cho External consumer. Event service (dịch vụ quản lý sự kiện vi phạm) gửi báo nhận đến Edge AI unit của công trường, Edge AI unit dừng hành động cảnh báo và publish lại sự kiện với "alert.ack"; đường đi được định nghĩa ở [04, mục 4.2](04-detection-metadata-and-overlay.md). Báo nhận chỉ được tính là đã chuyển khi sự kiện được publish lại với "alert.ack" về đến trong một thời gian chờ (giá trị sẽ được đặt); lệnh hết hạn sau một thời gian định sẵn, và Edge AI unit bỏ qua lệnh nếu cảnh báo không còn hoạt động. Nếu Site uplink (đường truyền Internet của công trường) hoặc Edge AI unit bị đứt (biết được qua bản tin last-will của nó hoặc health đã cũ), hoặc đã quá thời gian chờ, thao tác trả về site_unreachable (hoặc trạng thái "not delivered", dạng cuối cùng nằm trong đặc tả API), và cảnh báo dừng theo timeout của nó hoặc bằng nút tại công trường. Lặp lại thao tác trên một cảnh báo đã được báo nhận sẽ trả về báo nhận hiện có. Được ghi audit log. |
| Query stored detections | camera_id, khoảng ts_capture hoặc khoảng frame_seq, bộ lọc tùy chọn (cls, flags, track_id) | Các bản tin phát hiện trong khoảng, theo thứ tự ts_capture, có phân trang, dạng Protocol Buffers | Khoảng phải nằm trong R_meta. Metadata store phục vụ qua request và response của MQTT 5 trên kết nối metadata của bên gọi (request topic, Response Topic và Correlation Data), không qua HTTP ([04](04-detection-metadata-and-overlay.md), mục 11). Dùng cho overlay khi playback, cho tìm kiếm và để lấp các khoảng trống frame_seq. |
| Release session | session_id | Xác nhận | Kết thúc session và token của nó, và giải phóng tài nguyên relay. Với mode burned-in, số lượng subscriber đi theo báo cáo session của Stream relay ([05](05-burned-in-streams-and-gpu-server.md), mục 4.1), không theo lệnh gọi này. Session không được giải phóng sẽ hết hạn cùng token của nó. |

Các trường đầu ra chung trong mọi phản hồi: một mã định danh yêu cầu để hỗ trợ, và phiên bản giao diện đã phục vụ yêu cầu.

## 6. Các trường hợp lỗi bên tích hợp phải xử lý

| Lỗi | Khi nào xảy ra | Consumer nên làm gì |
|-----|----------------|---------------------|
| not_authorized | Bên gọi không có quyền với camera, mode hoặc thao tác, hoặc quyền bị thu hồi trong lúc session đang chạy | Không thử lại. Hiển thị thông báo rõ ràng; xin cấp quyền thông qua người phụ trách tài khoản consumer. |
| camera_offline | Camera hoặc Edge AI unit của nó không gửi video, hoặc Site uplink bị đứt | Hiển thị camera ở trạng thái offline. Thử lại yêu cầu session với backoff. Việc playback các bản ghi trước đó vẫn có thể hoạt động. |
| burned_in_cap_reached | Khởi động một luồng burned-in mới sẽ vượt K, hoặc vượt phần chia của consumer trong K | Không thử lại liên tục trong vòng lặp ngắn. Hoặc chuyển về mode clean với overlay tự vẽ, hoặc thử lại sau với backoff. Thông báo cho biết đã chạm giới hạn nào. |
| token_expired | Video token đã hết hạn hoặc session không được làm mới; hoặc metadata token đã hết hạn (endpoint metadata kết thúc kết nối khi token hết hạn) | Video: làm mới session hoặc yêu cầu session mới; player phải xử lý được việc relay đóng kết nối. Metadata: yêu cầu metadata token mới ("Request metadata token") và kết nối lại kết nối metadata ([12](12-consumer-interface-specification.md), các mục 5.5 và 12). |
| metadata_unavailable | Có video nhưng không có metadata phát hiện (suy luận ở edge đã dừng, sự cố Metadata bus, hoặc không có metadata đã lưu cho khoảng thời gian đó) | Tiếp tục phát video không có bbox và hiển thị rằng overlay không khả dụng. Không bao giờ hiển thị bbox đã cũ; áp dụng thời gian hết hạn dữ liệu (staleness timeout) từ [04](04-detection-metadata-and-overlay.md). |
| quota_exceeded | Bên gọi đã đạt một giới hạn ở mục 11: số session đồng thời, số kết nối hoặc subscription metadata, hoặc tốc độ truy vấn | Giải phóng các session, kết nối hoặc subscription không dùng; không thử lại ngay. |
| site_unreachable (đề xuất) | Báo nhận cảnh báo không chuyển được đến Edge AI unit vì Site uplink bị đứt hoặc Edge AI unit ngừng hoạt động | Báo cho giám sát công trường biết cảnh báo tại công trường vẫn đang hoạt động và sẽ dừng theo timeout của nó hoặc bằng nút tại công trường; không thử lại liên tục trong vòng lặp ngắn. Lần thử báo nhận được ghi log. |
| range_not_available | Khoảng thời gian playback hoặc truy vấn nằm ngoài R_video hoặc R_meta, hoặc rơi vào một khoảng trống của bản ghi | Thu hẹp khoảng thời gian; dùng danh sách khoảng trống từ session playback. |

Phản hồi lỗi mang một mã ổn định đọc được bằng máy (các tên ở trên, tên cuối cùng nằm trong đặc tả API), một thông báo cho người đọc, và mã định danh yêu cầu.

## 7. Metadata feed cho External consumer

External consumer nhận cùng các hợp đồng dữ liệu như Viewer client. Không có định dạng riêng cho bên ngoài.

- Phát hiện live: một bản tin phát hiện cho mỗi frame được suy luận của mỗi camera đã subscribe, như định nghĩa ở [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md). Các trường không được định nghĩa lại ở đây.
- Thời điểm ghi hình của frame: các bản tin phát hiện mang bbox khóa theo `ts_capture`; thời điểm ghi hình của từng frame video không nằm trong feed mà nằm trong video, dưới dạng bản tin SEI ở mọi access unit. Consumer tự vẽ overlay lấy thời điểm ghi hình của từng frame từ SEI đó và ghép với `ts_capture`. Bố cục SEI (ở [04](04-detection-metadata-and-overlay.md), mục 8.2) là một phần của giao diện tích hợp và được đánh phiên bản như các hợp đồng bản tin (mục 10). SEI chỉ mang một timestamp.
- Sự kiện vi phạm: hợp đồng sự kiện vi phạm từ [04](04-detection-metadata-and-overlay.md), được gửi khi sự kiện được tạo và gửi lại mỗi khi nó thay đổi: ts_end được đặt, xác minh chuyển từ "pending" sang "confirmed" hoặc "rejected", hoặc một cảnh báo được báo nhận. Các quy tắc không gửi đi xác minh mang "not_required". Mỗi lần publish mang "rev" do Event service đặt (chỉ Event service publish sự kiện đến consumer), tăng thêm một ở mỗi lần publish của cùng event_id.
- Bản ghi cảnh báo tại công trường: sự kiện mang đối tượng "alert" mỗi khi chính sách cảnh báo đã chọn một hành động; "alert.raised" cho biết có thiết bị nào thực sự được kích hoạt hay không (các trường khác: ts_alert, action, devices, ack, và ts_stop, stop_reason hoặc suppressed_by khi áp dụng). Cảnh báo được phát trước khi xác minh, nên consumer có thể thấy một cảnh báo trên sự kiện mà sau đó bị "rejected"; consumer không được coi cảnh báo là một vi phạm đã được xác nhận.
- Health của edge: không cung cấp cho External consumer trong phiên bản đầu. Trạng thái online của camera có sẵn qua "List cameras", cũng là nơi Viewer client lấy trạng thái này.

Giao thức truyền phía consumer là MQTT 5 với payload Protocol Buffers: qua WebSocket với TLS từ trung tâm (cùng đường mà Viewer client dùng) cho trình duyệt và các client đơn giản, và qua TLS cho các hệ thống chạy MQTT client. Bản tin phát hiện đã lưu được đọc bằng request và response của MQTT 5 trên cùng kết nối ("Query stored detections"). External consumer không bao giờ kết nối trực tiếp vào các topic mà Edge AI unit publish lên; họ kết nối vào một endpoint phía consumer có áp dụng quyền của họ.

Consumer phải chấp nhận được:

- các bản tin phát hiện ở tốc độ F_inf, có thể thấp hơn tốc độ frame của video;
- các khoảng trống trong luồng phát hiện live khi mất kết nối uplink; các phát hiện được đệm ở edge được chuyển sau khi phục hồi chỉ đến Metadata store (topic backfill) và truy cập được qua "Query stored detections", không đi qua feed live;
- các sự kiện vi phạm được tạo trong lúc mất kết nối đến muộn sau khi phục hồi (sắp xếp theo ts_start, không theo thời điểm đến);
- các trường không biết trong một bản tin cùng phiên bản schema (bỏ qua chúng).

## 8. Chuyển sự kiện cho các hệ thống khác

Consumer nhóm C, và consumer nhóm A muốn nhận sự kiện, chọn một trong hai chế độ chuyển khi onboarding.

| Chế độ | Cách hoạt động | Phù hợp với |
|--------|----------------|-------------|
| Push qua webhook | Event service gửi từng sự kiện khớp đến một endpoint HTTPS do consumer đăng ký | Các hệ thống có thể mở một endpoint HTTPS mà trung tâm dữ liệu truy cập được |
| Pull qua subscription | Consumer giữ một subscription (MQTT 5 qua TLS hoặc qua WebSocket, payload Protocol Buffers) hoặc poll danh sách sự kiện từ một cursor | Các hệ thống sau NAT hoặc tường lửa, không nhận được lời gọi đi vào |

Quy tắc chuyển:

- Chuyển at-least-once. Một sự kiện, hoặc một bản cập nhật của sự kiện, có thể đến nhiều hơn một lần. Consumer không được giả định exactly-once.
- Idempotent theo event_id và rev. Consumer lưu trạng thái mới nhất cho mỗi event_id và giữ lần publish có "rev" cao nhất. Một bản tin có "rev" bằng hoặc thấp hơn bản đã lưu là bản trùng hoặc là trạng thái cũ đến muộn và bị bỏ qua.
- Thử lại webhook. Một lần chuyển chỉ được tính là thành công khi consumer trả về trạng thái thành công trong một timeout. Nếu không, Event service thử lại với khoảng cách tăng dần cho đến một cửa sổ thử lại tối đa. Timeout, các khoảng cách và cửa sổ cần xác nhận. Sau cửa sổ đó, sự kiện vẫn có sẵn cho pull và cho "Fetch event", và sự cố hiển thị cho bộ phận vận hành.
- Tính xác thực của webhook. Mỗi yêu cầu webhook được ký để consumer xác minh được nó đến từ nền tảng (phương pháp nằm trong đặc tả bảo mật).
- Thứ tự. Thứ tự chuyển không được đảm bảo giữa các sự kiện hay trong cùng một sự kiện. Trong một sự kiện, "rev" quyết định trạng thái nào là hiện hành.
- Cursor của pull. Consumer pull tiếp tục từ cursor cuối cùng sau khi mất kết nối; sự kiện được giữ cho pull ít nhất bằng thời gian lưu giữ sự kiện vi phạm.
- Bằng chứng được tham chiếu, không nhúng. Sự kiện mang snapshot_ref và clip_ref; consumer lấy các tệp qua "Fetch event" bằng các địa chỉ tải có thời hạn ngắn.
- Webhook và polling nằm ngoài đường metadata bus và giữ nguyên như mô tả ở đây: webhook là một request HTTPS từ Event service, còn polling danh sách sự kiện là một thao tác request và response (mục 5). Cách mã hóa payload của chúng được quyết định trong đặc tả API.

## 9. Hướng dẫn tích hợp cho consumer nhóm A

Các bước cho một hệ thống tự vẽ overlay lên video sạch:

1. Lấy client credentials và danh sách camera được phép thông qua onboarding (mục 12).
2. Gọi "List cameras" và chọn camera.
3. Gọi "Request live session" với mode "clean" và một giao thức mà player của consumer hỗ trợ. WebRTC cho độ trễ thấp nhất; HLS và RTSP có sẵn khi WebRTC không thực tế.
4. Mở địa chỉ phát bằng player. Mở kết nối metadata bằng một metadata token liệt kê camera đó ("Request metadata token", mục 5; [12](12-consumer-interface-specification.md), mục 5) và subscribe các bản tin phát hiện của camera.
5. Đệm các bản tin phát hiện đến theo từng camera, sắp theo ts_capture. Giữ một cửa sổ ngắn; kích thước cửa sổ cần đo ở prototype.
6. Với mỗi frame đang hiển thị, đọc thời điểm ghi hình của nó từ bản tin SEI trong video (bố cục ở [04](04-detection-metadata-and-overlay.md) mục 8.2) và vẽ bbox từ bản tin có ts_capture khớp với frame đó theo quy tắc ghép được định nghĩa ở [04](04-detection-metadata-and-overlay.md). Cách đọc SEI phụ thuộc vào giao thức và player, và cần kiểm chứng ở prototype; ở nơi không đọc được, dùng các phương án dự phòng trong tài liệu 04. Hãy theo [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md), tài liệu quy định các quy tắc đồng bộ.
7. Chuyển các giá trị bbox (chuẩn hóa 0..1, gốc ở góc trên bên trái; cách mã hóa khi truyền ở [04](04-detection-metadata-and-overlay.md) mục 6) sang kích thước video đang hiển thị, có tính đến letterboxing.
8. Nội suy giữa các bản tin, ngoại suy khi bản tin kế tiếp đến trễ, và ẩn bbox sau staleness timeout, như định nghĩa ở [04](04-detection-metadata-and-overlay.md) mục 8.1.
9. Làm mới session trước khi video token hết hạn; khi gặp token_expired cho video, làm mới session hoặc yêu cầu session mới và mở lại video. Trước khi metadata token hết hạn, yêu cầu metadata token mới và kết nối lại kết nối metadata; khi endpoint metadata kết thúc kết nối lúc token hết hạn, làm tương tự ([12](12-consumer-interface-specification.md), mục 5.5).
10. Giải phóng session khi khung xem đóng.

Với video đã ghi, thay bước 3 bằng "Request playback session" và bước 5 bằng "Query stored detections" cho cùng khoảng thời gian; các truy vấn chạy trên kết nối metadata của bước 4, được mở bằng một metadata token liệt kê camera đó. Sau đó áp dụng các bước 6 đến 8 trên dòng thời gian của bản ghi.

## 10. Phiên bản và tương thích

- Các hợp đồng bản tin mang một schema version (trường "v") và được mã hóa bằng Protocol Buffers ([04](04-detection-metadata-and-overlay.md) mục 6). Trong cùng một phiên bản, nền tảng có thể thêm các trường tùy chọn, mỗi trường nhận một số hiệu trường (field number) mới; số hiệu trường không bao giờ được dùng lại, và consumer phải bỏ qua các trường không biết. Xóa hoặc đổi tên một trường, hoặc đổi ý nghĩa hay đơn vị của nó, đòi hỏi một phiên bản mới.
- Khi một phiên bản bản tin mới được đưa ra, phiên bản cũ tiếp tục được publish song song trong một thời gian chuyển tiếp trước khi ngừng hỗ trợ (deprecation period), thỏa thuận với các consumer (độ dài cần xác nhận), trên một topic riêng hoặc với việc chọn phiên bản khi subscribe (cơ chế nằm trong đặc tả API).
- Các thao tác yêu cầu và phản hồi được đánh phiên bản như một tổng thể (ví dụ một phiên bản trong đường dẫn hoặc trong header, quyết định trong đặc tả API). Các thay đổi chỉ bổ sung không làm đổi phiên bản.
- Mã lỗi ổn định trong cùng một phiên bản. Có thể thêm mã mới; consumer phải coi một mã không biết là lỗi chung.
- Việc hỗ trợ giao thức (WebRTC, HLS, RTSP) là một phần của hợp đồng: bỏ một giao thức là thay đổi phá vỡ tương thích và phải thông báo trước.
- Mỗi External consumer có một đầu mối kỹ thuật được nêu tên, người nhận các thông báo ngừng hỗ trợ.

## 11. Giới hạn và hạn mức theo từng consumer

Các giới hạn bảo vệ relay dùng chung, GPU server và Event service khỏi bất kỳ consumer đơn lẻ nào. Giá trị được đặt theo từng consumer khi onboarding; giá trị mặc định cần xác nhận sau khi kiểm thử tải.

| Giới hạn | Áp dụng cho | Mục đích |
|----------|-------------|----------|
| Session live đồng thời | Mỗi người dùng và mỗi External consumer | Giới hạn egress của relay cho mỗi consumer. |
| Session playback đồng thời | Mỗi người dùng và mỗi External consumer | Giới hạn tải đọc của Recorder. |
| Phần chia burned-in | Mỗi consumer được phép dùng mode burned-in: một số camera không lớn hơn K; tổng mọi phần chia đã dành riêng nhiều nhất bằng K | Ngăn một consumer chiếm toàn bộ giới hạn. Năng lực chưa dành riêng dưới K có thể được dùng theo nguyên tắc ai đến trước dùng trước (chính sách cần xác nhận). |
| Mode được phép | Mỗi consumer: chỉ clean, hoặc cả clean và burned-in | Giữ consumer nhóm A không dùng GPU. |
| Metadata subscription | Mỗi người dùng và mỗi External consumer: số camera subscribe cùng lúc | Giới hạn mức phân phối metadata. |
| Kết nối metadata | Mỗi người dùng và mỗi External consumer | Giới hạn số kết nối trên endpoint metadata phía consumer ([12](12-consumer-interface-specification.md), mục 14). |
| Tốc độ truy vấn | Số truy vấn phát hiện đã lưu và số lần lấy sự kiện trên mỗi đơn vị thời gian | Bảo vệ Metadata store và kho lưu bằng chứng. |
| Webhook đồng thời | Số lần chuyển song song đang diễn ra đến một endpoint | Bảo vệ consumer và Event service khỏi ảnh hưởng lẫn nhau. |

Khi chạm một giới hạn, nền tảng trả về quota_exceeded hoặc burned_in_cap_reached; nền tảng không bao giờ xếp hàng đợi ngầm các session video.

## 12. Onboarding một External consumer mới

1. Yêu cầu: chủ sở hữu nghiệp vụ nêu tên hệ thống consumer, mục đích, đầu mối kỹ thuật, và các công trường cùng camera cần dùng. Mục đích được ghi lại vì nó giới hạn những gì consumer được nhận.
2. Nhóm: quyết định nhóm A, B hoặc C. Nhóm B đòi hỏi nêu lý do vì sao consumer không vẽ được overlay, và một phần chia burned-in.
3. Kiểm tra quyền riêng tư: nếu consumer thuộc một bên ngoài công ty, áp dụng quyết định về che mờ để bảo vệ quyền riêng tư trước khi cấp bất kỳ video nào.
4. Thông tin xác thực: cấp client credentials có phạm vi giới hạn cho consumer. Thông tin xác thực được giao qua kênh bí mật đã thỏa thuận, không bao giờ gửi dạng rõ qua email hay chat.
5. Phạm vi: cấu hình các camera được phép (theo công trường hoặc theo camera), các mode được phép, các giao thức được phép, bộ lọc sự kiện, các origin trình duyệt được phép trên endpoint metadata, và các giới hạn ở mục 11.
6. Chuyển sự kiện: với sự kiện, đăng ký endpoint webhook (và xác minh nó) hoặc thiết lập pull subscription.
7. Kiểm thử: consumer chạy thử trên một camera thử nghiệm hoặc một công trường thử nghiệm trước. Nghiệm thu bao gồm làm mới token, mọi trường hợp lỗi ở mục 6, xử lý sự kiện trùng và sai thứ tự theo "rev", và các sự kiện có cảnh báo đã được phát nhưng xác minh sau đó là "rejected".
8. Đưa vào hoạt động và rà soát: consumer được thêm vào các báo cáo audit log. Phạm vi của consumer được rà soát định kỳ (chu kỳ cần xác nhận) và thông tin xác thực được xoay vòng định kỳ.

Offboarding là quy trình ngược lại: thu hồi thông tin xác thực, kết thúc các session đang mở, gỡ webhook, và giữ lại các bản ghi audit.

## Điểm còn mở

- Đặc tả API: transport, cách đặt tên, payload và cơ chế phiên bản của mọi thao tác ở mục 5.
- Thời hạn token và chu kỳ làm mới session (dùng chung với đặc tả bảo mật).
- Khoảng grace trước khi một luồng burned-in không còn subscriber được dừng (dùng chung với [05](05-burned-in-streams-and-gpu-server.md)).
- Giá trị mặc định cho mọi giới hạn ở mục 11, và chính sách cho năng lực chưa dành riêng dưới K.
- Timeout của webhook, các khoảng thời gian thử lại và cửa sổ thử lại tối đa.
- Thời gian chuyển tiếp trước khi ngừng hỗ trợ các phiên bản bản tin và giao diện cũ.
- Consumer nhóm B có cần playback burned-in cho bản ghi hay không; không cung cấp trong phiên bản đầu.
- Việc đọc thời điểm ghi hình trong SEI ở player của consumer, theo từng giao thức: cần kiểm chứng ở prototype ([04](04-detection-metadata-and-overlay.md)).
- Bố cục SEI công bố cho consumer: bố cục cuối cùng, quy tắc UUID và phiên bản, và cách thông báo thay đổi.
- Cách mã hóa payload của webhook, polling sự kiện và "Fetch event", vốn nằm ngoài đường metadata bus.
- Có nên mở health của edge cho bất kỳ External consumer nào hay không.

## Tài liệu liên quan

- [00. Tổng quan giải pháp](00-solution-overview.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md)
- [05. Luồng burned-in và GPU server](05-burned-in-streams-and-gpu-server.md)
- [12. Đặc tả giao diện cho consumer](12-consumer-interface-specification.md)
