# 18. Modular models, labels và rules

## Mục đích

Tài liệu này thiết kế các thay đổi giúp một Edge AI unit làm được nhiều hơn một việc cố định, và giúp đội vận hành cấu hình việc nó làm mà không phải sửa mã: nhiều detection model trên mỗi unit, do dịch vụ quản lý thiết bị (device management) quản lý, với các phát hiện trùng được gộp ngay trên unit; một catalogue ở cấp hệ thống cho label, rule kind và label attribute, để mọi class của mọi model và mọi rule đều có một tên, một màu và một icon bằng tiếng Việt và tiếng Anh; các rule vi phạm được xây thành module, mỗi module có parameter schema riêng, do từng bản phần mềm edge khai báo; cấu hình công trường được sửa theo từng phần (camera, zone, rule, model) với trình soạn thảo zone và phê duyệt bởi hai người; cùng các ngưỡng cảnh báo, phản hồi cảnh báo sai và tùy chọn cảnh báo sau khi xác minh. Tài liệu nêu điểm xuất phát, các mục tiêu và điều không nằm trong mục tiêu, các thay đổi về cấu hình và hợp đồng, các thay đổi ở platform, tác động lên SDK và việc chuyển các unit phase 1.

Tài liệu được viết cho các kỹ sư xây dựng các phần edge, SDK, platform và web. Tài liệu dùng các thuật ngữ của [00. Tổng quan giải pháp](00-solution-overview.md) và [02. Edge AI unit](02-edge-ai-unit.md). Mọi giá trị mà không tài liệu nào chốt đều được đánh dấu **PROPOSED**; từ khóa như trong [15. Hợp đồng giữa edge và platform](15-edge-platform-contracts.md): "phải" là yêu cầu, "có thể" là được phép và không bắt buộc.

## 1. Mục đích và các yêu cầu

**Yêu cầu.** Hiện nay một Edge AI unit chỉ chạy được một model, và các rule kind được cố định trong mã. Mục tiêu là một thiết kế dạng module: nhiều model trên mỗi unit, do device management quản lý; label cấu hình được ở cấp hệ thống; rule là các module.

Đề cương đã thống nhất, được tài liệu này chi tiết hóa:

1. Nhiều model trên mỗi unit: một danh sách model, mỗi model có class list, kích thước đầu vào, engine, F_inf và các camera được gán riêng; một batch scheduler cho mỗi model; tùy chọn model thứ hai chạy trên bộ tăng tốc deep learning (DLA).
2. Thay đổi hợp đồng theo hướng bổ sung: một model identifier trên các detection, một danh sách model trong health; client cũ vẫn chạy bình thường.
3. Một label catalogue trên platform: các canonical label có tên tiếng Việt và tiếng Anh, màu và icon; ánh xạ class của từng model sang canonical label; web app và SDK lấy thông tin từ catalogue.
4. Một rule engine dạng module trên unit: mỗi rule kind là một module có parameter schema riêng (thiết bị bảo hộ, người trong zone, khoảng cách người đến máy, đám đông, thời gian ở lại, và các loại khác về sau); Rust được biên dịch sẵn, không nạp mã lúc chạy trên đường cảnh báo; device management kiểm tra và ký các cấu hình rule theo schema của module.

Đánh đổi: mỗi model thêm tốn thêm thời gian GPU, nên năng lực phải được benchmark theo từng tổ hợp model.

**Các quyết định.** Năm quyết định mở rộng đề cương; mỗi quyết định được đặt vào mục mà nó làm thay đổi:

| STT | Quyết định | Mục |
|-----|------------|-----|
| A | **Gộp phát hiện trùng ở edge.** Khi hai model trên cùng một camera phát hiện cùng một đối tượng, unit gộp chúng trước khi tracking (cùng camera, cùng frame, cùng canonical label, độ chồng box vượt một ngưỡng cấu hình được); confidence sau khi gộp là giá trị lớn nhất; `model_id` là model có confidence cao hơn; một trường tùy chọn liệt kê các model đóng góp. Tracking và rule chạy trên các đối tượng đã gộp, nên một người không bao giờ kích hoạt một rule hai lần, và consumer cùng SDK cũ chỉ thấy một box. | 4.2, 4.3, 5.2 |
| B | **Cấu hình công trường và trình soạn thảo zone.** Device management ghép cấu hình của từng unit từ các phần có cấu trúc (camera, zone, rule, model), với thao tác tạo, đọc, cập nhật và xóa cho từng zone và từng rule, kiểm tra phía server theo configuration schema của phần mềm edge trên từng unit, phê duyệt như với alert policy, có phiên bản, so sánh khác biệt và audit; web app có trình soạn thảo zone. | 2, 10 |
| C | **Catalogue của label và rule kind, và khai báo năng lực.** Catalogue bao gồm cả rule kind lẫn label; web, SDK, overlay burned-in và bộ lọc sự kiện lấy tên từ catalogue; mỗi bản phần mềm edge khai báo các rule module và label mà nó hỗ trợ; mỗi verifier trên GPU server khai báo các rule mà nó xử lý; rule nào không có verifier nào xử lý thì không bao giờ bị để ở trạng thái pending; một tính năng mới được triển khai theo một thứ tự cố định, đảo ngược được. | 2, 6, 15 |
| D | **Label attribute.** Mỗi label trong catalogue có thể khai báo các attribute (ví dụ mũ bảo hộ của một người: có, không, chưa rõ); đối tượng được phát hiện mang các attribute này; chúng đến từ một classifier giai đoạn hai hoặc được suy ra từ các box thiết bị đã liên kết; rule, web và SDK sử dụng chúng. | 7, 5.2, 8.4 |
| E | **Cảnh báo và ngưỡng.** Ngưỡng theo từng label và từng attribute bên trong mỗi rule, kèm hiệu chỉnh theo từng model (tùy chọn); thay đổi ngưỡng và thời gian duy trì được phê duyệt như alert policy; tùy chọn cảnh báo sau khi xác minh theo từng rule; operator đánh dấu cảnh báo sai, với các tỷ lệ dẫn tới đề xuất (không bao giờ tự động) thay đổi ngưỡng; một màn hình web cho alert policy và ngưỡng có xem trước. | 2, 11 |

## 2. Điểm xuất phát

Trong thiết kế đầu tiên, mỗi unit chạy đúng một detection model, và cấu hình của nó có một phạm vi model. Rule có hai loại được cố định trong mã: rule thiết bị bảo hộ (yêu cầu thiết bị, zone tùy chọn) và rule có mặt trong zone (có zone, không có thiết bị), cả hai áp dụng cho đối tượng có class `person`, với một ngưỡng confidence cho mỗi rule. Một đối tượng được phát hiện trên đường truyền mang `track_id`, `cls`, `conf`, `bbox` và `flags`, không có định danh model và không có attribute. Device management ký ba kind (`alert_policy`, `config`, `manifest`). Zone chỉ tồn tại bên trong cấu hình của từng unit, dưới dạng đa giác theo từng camera, và cấu hình được gửi lên dưới dạng một tài liệu duy nhất. Tên label và rule được cố định trong từng client, và overlay burned-in vẽ mã thô. Danh sách rule được gửi đi xác minh trên GPU server được giữ tách khỏi cờ xác minh theo từng rule trên unit. Các mục dưới đây thay thế từng giới hạn này.

## 3. Mục tiêu và điều không nằm trong mục tiêu

**Mục tiêu**

| STT | Mục tiêu |
|-----|----------|
| G1 | Một unit chạy một hoặc nhiều model; mỗi model có class list, kích thước đầu vào, engine theo lớp phần cứng, F_inf và việc gán camera riêng. |
| G2 | Một lần decode cho mỗi camera nuôi mọi model được gán cho camera đó; camera vẫn chỉ được pull một lần (EDGE-IN-01). |
| G3 | Class của mọi model ánh xạ sang các canonical label giữ trong một catalogue duy nhất trên platform; web app, SDK, overlay renderer và cấu hình rule dùng canonical label. |
| G4 | Mỗi rule kind là một module được biên dịch sẵn với parameter schema có phiên bản; một rule gọi tên module và các tham số của nó. |
| G5 | Device management kiểm tra mọi rule set theo schema của module trong phần mềm edge trên từng unit đích, và tổ hợp model theo lớp phần cứng của unit, trước khi ký; rule set cần được phê duyệt như alert policy. |
| G6 | Model, catalogue và rule set được triển khai và rollback độc lập, với staged rollout hiện có. |
| G7 | Năng lực được đo theo từng lớp phần cứng và từng tổ hợp model. |
| G8 | Một đối tượng vật lý được hai model nhìn thấy là một đối tượng trên đường truyền và trong các rule (quyết định A). |
| G9 | Zone, rule và ngưỡng được sửa theo từng phần, kiểm tra phía server theo phần mềm trên từng unit, phê duyệt bởi người thứ hai, có phiên bản và có audit; zone được vẽ trong web app (quyết định B). |
| G10 | Mọi label, rule kind và attribute hiển thị cho người dùng đều có tên trong catalogue; mọi rule mà một unit chạy đều được phần mềm của nó hỗ trợ; mọi rule được đánh dấu xác minh đều có verifier (quyết định C). |
| G11 | Đối tượng có thể mang các attribute khai báo trong catalogue, và rule có thể dùng chúng (quyết định D). |
| G12 | Không thay đổi nào làm yếu cảnh báo (ngưỡng, thời gian duy trì, zone, rule, lịch) có hiệu lực mà không có người thứ hai nhìn thấy nó được làm nổi bật; cảnh báo sai được đo từ các dấu của operator cũng như từ việc xác minh (quyết định E). |

**Điều không nằm trong mục tiêu**

| STT | Điều không nằm trong mục tiêu |
|-----|-------------------------------|
| N1 | Không nạp mã lúc chạy trên unit: không script, không WebAssembly, không shared library do cấu hình gọi tên. Một rule kind mới là một bản phần mềm edge mới. |
| N2 | Không thay đổi hợp đồng gây phá vỡ: phiên bản schema vẫn là 1; mọi trường mới đều optional; SDK, web và client bên ngoài cũ vẫn chạy bình thường. |
| N3 | Các công trường phase 1 tiếp tục chạy với một model và các rule hiện tại, không đổi cấu hình vào ngày cài phần mềm mới. |
| N4 | Huấn luyện, chọn hoặc cải thiện model vẫn nằm ngoài phạm vi. Thiết kế này chỉ chở các model mà nhóm model bàn giao. |
| N5 | Không thay đổi thứ tự đường cảnh báo, thiết bị cảnh báo tại công trường hay bằng chứng, ngoại trừ tùy chọn theo từng rule `alarm_after_verification` (mục 11.4), mặc định tắt và cần một quyết định riêng. |
| N6 | Không có khoảng cách theo mét (đời thực) ở phiên bản 1: khoảng cách người đến máy được đo trong ảnh (mục 8.4). |
| N7 | Không tự động đổi ngưỡng: platform đề xuất, một người phê duyệt (mục 11.5). |

## 4. Nhiều model trên mỗi unit

### 4.1 Configuration schema

Model scope trở thành một danh sách. Mỗi mục mô tả cách unit chạy một model; bản thân model (tệp, class list, kích thước đầu vào, output format) đến từ một model package có chữ ký (mục 9). Hình dạng **PROPOSED**, JSON như các định dạng tệp edge khác:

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

| Trường | Ý nghĩa | Kiểm tra (trên unit và trong device management) |
|--------|---------|--------------------------------------------------|
| `model_id` | Định danh ổn định của dòng model, độc lập với phiên bản (quy tắc định danh ở doc 04 mục 2; **PROPOSED** tối đa 16 ký tự, vì nó đi kèm trên mọi đối tượng được phát hiện). | Duy nhất trong danh sách; một model package có chữ ký với id và `package_version` này đã được cài. |
| `package_version` | Phiên bản của model package cần chạy. | Khớp với một package đã cài và đã xác minh. |
| `kind` | `detector` (cả frame, ra box) hoặc `classifier` (model giai đoạn hai trên các crop của đối tượng, ra attribute; mục 7.2). **PROPOSED**; vắng mặt nghĩa là `detector`. | Khớp với kind trong package. Mục classifier còn có `input_labels` và `classify_every_ms` (mục 7.2). |
| `primary` | Model có phiên bản được báo trong trường `Health.model_version` hiện có (mục 5.2). | Có đúng một mục detector là primary. |
| `accelerator` | `gpu`, `dla0` hoặc `dla1`. | Package chứa một engine được build cho lớp phần cứng và bộ tăng tốc này; lớp phần cứng có bộ tăng tốc đó. Các module Orin Nano không có bộ tăng tốc deep learning; số lượng trên các module khác được đối chiếu với datasheet của module. |
| `precision` | `fp16` hoặc `int8`, như đã build trong engine. | Phải khớp với bản ghi build của engine trong package. |
| `max_batch`, `batch_wait_ms` | Thiết lập của batch scheduler, như trong khối `tensorrt` của Orin, nay theo từng model. | Giới hạn như trong phần việc Orin (`TENSORRT_MAX_BATCH_RANGE`); `batch_wait_ms` nhỏ hơn `1000 / f_inf`. |
| `f_inf` | Tùy chọn. Tốc độ inference của model này trên mỗi camera của nó, frame mỗi giây (chỉ với detector). Vắng mặt nghĩa là model chạy ở tốc độ riêng `cameras[].f_inf` của từng camera. | Xem quy tắc tốc độ bên dưới. |
| `f_inf_floor` | Tùy chọn. Tốc độ thấp nhất mà model này có thể bị giảm xuống; vắng mặt nghĩa là `unit.f_inf_floor`. | `0 < f_inf_floor <=` tốc độ của model trên mỗi camera của nó. |
| `shedding_priority`, `sheddable` | Thứ tự và quyền giảm tải các model (mục 4.4); giá trị thấp hơn bị giảm tải trước, như với camera. Việc giảm tải camera (bước 5 của mục 4.4) vẫn dùng `cameras[].shedding_priority`. | Model mà các label hoặc attribute của nó được một rule có hành động cảnh báo sử dụng chỉ được là `sheddable` nếu người phê duyệt chấp nhận (hiển thị trong màn hình phê duyệt). |
| `camera_ids` | Các camera mà model này chạy trên đó. | Mọi camera đều tồn tại trên unit. |
| `merge.iou_min` | Độ chồng box mà trên đó hai detection cùng label từ các model khác nhau là một đối tượng (mục 4.3). **PROPOSED** 0,5, xác nhận bằng cảnh quay thí điểm. | `0 < iou_min <= 1`. |
| `merge.per_label` | Ghi đè tùy chọn `iou_min` theo từng canonical label (đối tượng nhỏ như mũ bảo hộ chồng nhau ít hơn). | Mỗi khóa là một label trong catalogue; cùng khoảng giá trị. |

**Quy tắc tốc độ (PROPOSED).** Luồng inference của một camera được decode ở tốc độ riêng `cameras[].f_inf` của camera (như hiện nay), dưới đây gọi là `F_cam`; camera gửi sub-stream của mình ở `F_cam` (mục 2.1 của doc 02). Mọi detector trên camera đó chạy ở `F_cam / k` với `k` nguyên, trên mỗi frame decode thứ k, và ít nhất một detector chạy ở `F_cam` (k = 1), nên không frame nào bị decode vô ích. Vì vậy `5` và `2.5` dùng chung được một camera có `f_inf` là 5; `5` và `2` thì không. Cách này giữ các frame của mọi model thẳng hàng với các frame đã decode, điều mà việc gộp (mục 4.2 và 4.3) và các rule nhiều model (mục 8.3) cần.

**Việc gán theo từng camera, không theo từng zone.** Inference chạy trên cả frame, nên chạy một model "cho một zone" không tiết kiệm thời gian GPU; zone chỉ thu hẹp phạm vi của rule, không thu hẹp phạm vi của model.

**Quan hệ với các thiết lập theo camera hiện nay (PROPOSED).** `cameras[].f_inf` được giữ và chính là `F_cam`, một giới hạn trên cho mọi model trên camera: `f_inf` của một model phải chia được nó như trên, trên mỗi camera của model. Một model không có `f_inf` chạy ở tốc độ riêng của từng camera, nên các camera giữ được các tốc độ khác nhau. `cameras[].shedding_priority` được giữ và quyết định thứ tự của bước 5 trong mục 4.4; `shedding_priority` của model quyết định thứ tự của bước 3 và 4. `unit.f_inf_floor` được giữ làm mức sàn mặc định của model và vẫn giữ phép kiểm tra với `f_inf` của mọi camera. Mục 14 nêu cách ánh xạ một cấu hình phase 1.

**Những gì rời khỏi unit scope.** Khối `unit.tensorrt` của Orin trở thành các thiết lập theo từng model ở trên cộng với nội dung của package (đường dẫn engine, output format, class list). `tensorrt.labels` và `model.class_list` bị trùng nhau nay là một class list duy nhất, nằm trong model package. Đường dẫn shim vẫn là thiết lập của unit, vì nó thuộc về phần mềm edge, không thuộc về một model.

### 4.2 Pipeline

```mermaid
flowchart LR
  CAM["Sub-stream camera ở F_cam"] --> DEC["Bộ decode phần cứng (một cho mỗi camera)"]
  DEC --> FAN["Chia frame (frame đếm tham chiếu)"]
  FAN -->|"mọi frame"| SCA["Scale về đầu vào model A"]
  FAN -->|"mỗi frame thứ k"| SCB["Scale về đầu vào model B"]
  SCA --> BSA["Batch scheduler A"] --> RA["Runner A trên GPU"]
  SCB --> BSB["Batch scheduler B"] --> RB["Runner B trên GPU hoặc DLA"]
  RA --> JOIN["Join theo camera cho frame n"]
  RB --> JOIN
  JOIN --> MER["Gộp trùng (cùng label, IoU)"]
  MER --> TRK["Tracker của camera này"]
  TRK --> ATT["Attribute: classifier trên crop, suy ra từ thiết bị"]
  ATT --> RULES["Rule engine (module)"]
  ATT --> MSG["Bản tin phát hiện, một cho mỗi frame"]
  RULES --> ALERT["Alert controller"]
```

1. **Một lần decode.** Decoder seam của phần việc Orin decode luồng inference của mỗi camera một lần. Frame đã decode được đếm tham chiếu; nó được trả về pool khi mọi model được lên lịch trên nó đã lấy bản scale của mình (và, khi có classifier chạy, các crop của nó).
2. **Scale theo từng model.** Mỗi model có kích thước đầu vào khác nhau có một lần scale phần cứng riêng của frame (letterbox như phần scale frame hiện có). Các model có cùng kích thước đầu vào dùng chung một frame đã scale.
3. **Một batch scheduler và một runner cho mỗi model.** `BatchScheduler` và `BatchRunner` của Orin được dùng nguyên trạng, một instance cho mỗi model, mỗi instance có `max_batch`, `batch_wait_ms`, thread và mức dùng CUDA context riêng. Tính công bằng round-robin và slot độ sâu 1 cho mỗi camera áp dụng theo từng model.
4. **Join theo frame của camera.** Với frame đã decode n của một camera, join chờ cho đến khi mọi detector được lên lịch trên frame n trả kết quả, hoặc đến khi quá `merge_wait_ms` (thiết lập unit **PROPOSED**, cần đo). Mỗi detection được gắn canonical label của nó từ class map của model. Kết quả đến sau join bị bỏ cho frame n và được đếm (frame kế tiếp của model đó mang box mới); nó không bao giờ làm đảo thứ tự frame. Join làm tăng độ trễ cảnh báo: một rule của model primary trên một camera cũng chạy một model chậm hơn (ví dụ một model int8 trên deep learning accelerator) phải chờ tối đa `merge_wait_ms` trên các frame mà cả hai được lên lịch. Vì vậy `merge_wait_ms` là một giai đoạn của T_alert (doc 02 mục 5.5): nó phải nhỏ hơn phần của mục tiêu T_alert dành cho nó khi mục tiêu đó được đặt, và nhỏ hơn một khoảng frame `1000 / F_cam`; benchmark nhiều model báo cáo ảnh hưởng của nó lên độ trễ cảnh báo theo từng camera.
5. **Gộp trùng (quyết định A).** Các detection cùng canonical label từ các model khác nhau trên frame n được gộp khi box của chúng chồng nhau trên `merge.iou_min` (mục 4.3). Kết quả là một danh sách detection cho frame n, mỗi detection kèm các model đóng góp.
6. **Một tracker cho mỗi camera, sau khi gộp.** Tracker hiện có chạy một lần cho mỗi camera trên danh sách đã gộp, liên kết trong cùng canonical label thay vì cùng class. Một track mà label của nó chỉ do các model không chạy trên frame n tạo ra thì được giữ (box cuối, không dịch chuyển) và bộ đếm bị lỡ không tăng; nó chỉ tăng trên các frame mà một model tạo ra label đó có chạy. Track identifier đến từ một tracker duy nhất cho mỗi camera, nên `track_id` là duy nhất theo từng camera trên mọi model, như doc 04 mục 3 yêu cầu, và một đối tượng vật lý có một track.
7. **Attribute.** Attribute được gắn vào các tracked object (mục 7.2): từ một classifier chạy trên crop của các track được chọn, hoặc suy ra từ các box thiết bị đã liên kết.
8. **Rule và bản tin.** Rule engine đánh giá các đối tượng đã tracking và đã gộp (mục 8). Một bản tin phát hiện được publish cho mỗi frame đã decode, với các đối tượng đã gộp; `frame_seq` và `ts_capture` là của frame đã decode, nên các quy tắc theo từng camera của doc 04 (một bản tin cho mỗi frame đã inference, danh sách rỗng xóa box, phát hiện khoảng trống bằng `frame_seq`) vẫn đúng nguyên trạng. Một track được giữ trên frame n (bước 6) có mặt trong bản tin của frame n với box và confidence cuối của nó, nên box của một model chạy ở `F_cam / k` không nhấp nháy giữa các frame của nó; `model_id` cho bên đọc biết model nào, và tốc độ của model đó có trong health (`CameraHealth.models`). Một rule chạy trên mọi frame của model nhanh nhất mà nó đọc; với model chậm hơn, rule dùng kết quả mới nhất của model đó, được dùng lại cho tới lần chạy kế tiếp của model và cũ nhất là một khoảng frame của chính model đó (mục 8.3). Vì vậy một box được giữ chỉ được đánh giá như kết quả mới nhất đó và không bao giờ lâu hơn một khoảng của model của nó: khi lần chạy kế tiếp của model không còn thấy đối tượng, bộ đếm missed của track tăng như ở bước 6. Vector `detection-held-track` (mục 5.5) kiểm tra điều này.

**Đặt model lên GPU và DLA.** Một model chạy trên GPU hoặc trên một bộ tăng tốc deep learning, theo `accelerator` của nó; engine được build cho đích đó. Các layer mà bộ tăng tốc không chạy được sẽ rơi về GPU bên trong engine, tốn thời gian GPU; benchmark (mục 4.6) đo điều này. Hai model trên GPU chia sẻ nó theo thời gian; các batch scheduler không phối hợp với nhau, nên một batch lớn của model này làm trễ model kia. Nếu phép đo cho thấy độ trễ này làm hỏng mục tiêu độ trễ cảnh báo, sẽ thêm một GPU arbiter sắp xếp các batch theo mức ưu tiên của model.

### 4.3 Gộp các phát hiện trùng

Hai model cùng phát hiện người (ví dụ một model thiết bị bảo hộ và một model máy móc cũng có class `person`) nếu không gộp sẽ tạo ra hai box và hai track cho một công nhân, và một rule thiết bị sẽ kích hoạt hai lần. Unit gộp chúng trước khi tracking (quyết định A):

| Mục | Quy tắc |
|-----|---------|
| Ứng viên | Hai detection là ứng viên khi chúng ở cùng camera, từ cùng frame đã decode (cùng `ts_capture`), từ các model khác nhau, cùng canonical label, và IoU của chúng (hàm `iou` của tracker) ít nhất bằng `merge.iou_min` (hoặc giá trị `merge.per_label` của label). Các detection của cùng một model không bao giờ được gộp với nhau (non-maximum suppression của chính model đã làm việc đó). |
| Gom nhóm | Tham lam, IoU tốt nhất trước, tất định: hòa thì xếp theo thứ tự model trong `models`, rồi theo chỉ số detection. Một nhóm có tối đa một detection cho mỗi model. **PROPOSED**; cùng cách tiếp cận với việc liên kết của tracker. |
| Đối tượng đã gộp | `conf` là confidence lớn nhất trong nhóm; `model_id`, `cls` và `bbox` là của detection có confidence cao nhất (hòa: theo thứ tự model), nên `cls` và `model_id` luôn nhất quán với nhau; `label` là label chung. |
| Các model đóng góp | `merged_model_ids` (mục 5.2) liệt kê mọi model của nhóm, theo thứ tự model, chỉ khi nhóm có hai thành viên trở lên; ngược lại nó vắng mặt, để giữ S_det nhỏ. Nó dùng cho audit và tinh chỉnh; không người đọc nào cần nó để vẽ. |
| Attribute | Nếu các detection trong một nhóm mang attribute, đối tượng đã gộp giữ, theo từng khóa, giá trị có confidence cao hơn (không có confidence tính là 0; hòa: theo thứ tự model), kèm `source` của nó (mục 7.6). |
| Label không có ánh xạ | Một detection có class không được ánh xạ sang label nào thì không bao giờ được gộp. |
| Chi phí | Bị chặn bởi số đối tượng mỗi frame trên mỗi label (`O(n^2)` cặp với n dưới giới hạn track của mỗi camera, **PROPOSED** 256); không cấp phát bộ nhớ trên đường xử lý mỗi frame (vùng nhớ được định cỡ lúc khởi động), được kiểm tra bằng cách tiếp cận bài kiểm tra không-cấp-phát hiện có. |
| Tác động lên rule | Rule thấy một đối tượng cho mỗi đối tượng vật lý, nên một người cho một track và một sự kiện cho mỗi rule. Hiệu chỉnh ngưỡng của một đối tượng đã gộp (mục 11.2) là của `model_id` của nó. |
| Tác động lên consumer | Một box cho mỗi đối tượng; SDK cũ và web app trước thay đổi thấy một đối tượng bình thường (trường 1 đến 5) và bỏ qua các trường chúng không biết. |

**Kiểm thử.** Unit test trên các frame tổng hợp: hai model, cùng label, IoU trên và dưới ngưỡng và đúng tại biên; ghi đè theo từng label; ba model có độ chồng nối chuỗi (việc gom nhóm tất định và mỗi nhóm có tối đa một detection cho mỗi model); các label khác nhau không bao giờ được gộp; một model không chạy trên frame đó; confidence NaN; danh sách rỗng; kết hợp attribute theo từng khóa. Một property test rằng kết quả gộp không phụ thuộc vào thứ tự các detection trong một model. Một test của tracker rằng một đối tượng đã gộp giữ một `track_id` trong khi hai model luân phiên frame. Test không-cấp-phát. Một kịch bản simulator với stub detector tạo ra cùng một người từ hai model, kiểm tra một sự kiện cho mỗi rule và một box cho mỗi frame trong các detection đã publish.

### 4.4 Giảm tải khi có nhiều model

Thứ tự của EDGE-RS-01 (backfill, sub-stream, giảm F_inf, các camera có mức ưu tiên thấp nhất) được giữ; bước F_inf được tách theo từng model và thêm một bước:

1. Backfill.
2. Chuyển tiếp sub-stream (các sub-stream inference vẫn được pull và decode).
3. Giảm F_inf, từng model một theo `shedding_priority` tăng dần (giá trị thấp hơn trước), mỗi model xuống tới `f_inf_floor` của nó, giữ quy tắc tốc độ ở mục 4.1 (tốc độ đã giảm là một phân số nguyên của tốc độ decode của camera); `classify_every_ms` của classifier được kéo dài ở cùng bước này.
4. **Mới:** dừng các model được đánh dấu `sheddable`, theo `shedding_priority` tăng dần. Các rule cần label hoặc attribute của model đã dừng thì ngừng đánh giá và đóng các sự kiện đang mở của chúng với lý do `model_shed` (**PROPOSED**); alarm `MODEL_SHED` (mã **PROPOSED**, từ vựng mở) được phát ra.
5. Inference trên các camera có mức ưu tiên thấp nhất (video vẫn được chuyển tiếp), theo `cameras[].shedding_priority` tăng dần, như hiện nay.

Đường cảnh báo của các rule có model vẫn đang chạy không bao giờ bị giảm tải. Việc nới lại chạy theo thứ tự ngược.

### 4.5 Health theo từng model

Health báo, theo từng model, id, phiên bản package, accelerator, trạng thái và tốc độ đạt được trên mỗi camera (hợp đồng ở mục 5.2). Các trạng thái: `ok`, `degraded` (tốc độ đạt được thấp hơn `f_inf` trên một camera nào đó), `shed`, `failed` (engine không nạp được hoặc runner đã dừng). Một model không nạp được không làm các model khác dừng; các rule cần nó không chạy, và alarm `MODEL_LOAD_FAILED` (**PROPOSED**) được phát ra. Ops bridge xuất các metric theo từng model và một alert rule cho `failed` và `shed`.

### 4.6 Phương pháp tính năng lực

Tải của decoder không tăng theo số model, vì mỗi camera chỉ được decode một lần. Tải GPU và bộ tăng tốc thì tăng. Ước tính đầu tiên cho mỗi unit, chỉ để lập kế hoạch:

- Thời gian GPU mỗi giây: `sum over GPU detectors m of (cameras_m x F_m x t_m(b))`, trong đó `t_m(b)` là thời gian đo được trên mỗi frame của model m ở batch size b, cộng với mỗi classifier `crops per second x t_c(b)`, cộng với phần GPU của các lần bộ tăng tốc rơi về GPU; nó phải nhỏ hơn thời gian GPU sẵn có với phần dự phòng của doc 02 mục 6.1.
- Mỗi bộ tăng tốc: cùng tổng đó cho các model đặt trên nó.
- Scale: một lần scale phần cứng cho mỗi frame trên mỗi kích thước đầu vào khác nhau, cộng một lần scale crop cho mỗi đối tượng được phân loại.
- Việc gộp trùng (mục 4.3) tốn thời gian CPU mỗi frame, bị chặn bởi số đối tượng; nó được đo cùng với phần còn lại.

C_edge không lấy từ ước tính này. Nó được đo như trong doc 02 mục 6.1, với **tổ hợp model** là một đầu vào cố định của benchmark: danh sách model (detector và classifier), phiên bản, kích thước đầu vào, độ chính xác, accelerator, F_inf hoặc `classify_every_ms`, và mỗi model chạy trên camera nào. C_edge trở thành một giá trị theo từng lớp phần cứng và từng tổ hợp model. Device management từ chối gán cho một unit nhiều camera hơn C_edge đã đo được cho lớp phần cứng và tổ hợp model của nó (EDGE-RS-05, mở rộng), và việc đổi tổ hợp model trên một unit là thay đổi cần có C_edge đã đo trước (EDGE-RS-03, mở rộng).

Benchmark được mở rộng ở nơi nó đang có: script benchmark và bài kiểm tra nghiệm thu cho máy phát triển, và công cụ benchmark trên module (tài liệu 11 mục 17 điểm 5). Cả hai nhận một tệp tổ hợp model và báo cáo một dòng cho mỗi model ngoài dòng cho mỗi unit: tốc độ đạt được trên mỗi camera, mức lấp đầy batch, thời gian mỗi batch, tỷ lệ rơi về GPU của accelerator, số crop mỗi giây cho classifier, thời gian gộp mỗi frame, số lần join chạm `merge_wait_ms`, và ảnh hưởng của join lên độ trễ cảnh báo theo từng camera, so với cùng các camera chỉ chạy model primary.

## 5. Thay đổi hợp đồng

Mọi thay đổi đều theo hướng bổ sung, trong phiên bản schema 1, với số trường lớn hơn số cao nhất đang dùng trong mỗi bản tin (mục 2). Chúng được viết vào doc 04 và doc 12 trước, rồi mới vào các tệp `.proto`.

### 5.1 `model_id` nằm ở đâu: trên `DetectedObject`

**Quyết định: `model_id` là một trường của `DetectedObject`, không phải của `Detection`.** Phương án thay thế, một bản tin `Detection` cho mỗi model trên mỗi frame, phá vỡ bốn quy tắc hiện có:

1. "Danh sách đối tượng rỗng xóa các box" (doc 04 mục 3): một client cũ nhận bản tin rỗng của model B sẽ xóa các box của model A.
2. Phát hiện khoảng trống bằng `frame_seq` theo từng camera (doc 12 mục 10): hai bản tin cho mỗi frame cần một dãy số cho mỗi model, mà các SDK cũ không có.
3. Khóa của bảng detections `(camera_id, ts_capture)`: hai bản tin có cùng thời điểm ghi hình sẽ ghi đè nhau khi upsert.
4. Các rule nhiều model gắn cờ các đối tượng của nhiều model trong một frame; các cờ của chúng thuộc về một bản tin.

Với `model_id` trên từng đối tượng, vẫn giữ một bản tin cho mỗi frame camera, và chi phí là vài byte cho mỗi đối tượng; thay đổi của S_det được đo cùng phần còn lại (doc 04 mục 11). Việc gộp trùng (mục 4.3) cũng cần một bản tin cho mỗi frame: một đối tượng đã gộp là một mục.

### 5.2 Các trường mới

Số trường được chọn lớn hơn số cao nhất trong `main` của SDK (mục 2) và lớn hơn các số mà tài liệu này gán trước đó trong cùng bản tin; không có câu lệnh `reserved` nào, và các tên bản tin mới (`ModelHealth`, `CameraModelHealth`, `EventModel`, `Attribute`, `OperatorReview`) chưa được dùng trong package (`sitesafety.v1` khai báo `Alert`, `AlertAck`, `AlertDeviceHealth`, `CameraHealth`, `Command`, `DetectedObject`, `Detection`, `EdgeLogRecord`, `FrameSeqRange`, `Health`, `StoredDetectionsRequest`, `StoredDetectionsResponse`, `TsCaptureRange`, `UplinkOutage`, `ViolationEvent`, và enum `QueryStatus`). Các tên trong package IPC nội bộ nằm ở mục 5.6.

| Bản tin | Trường | Số | Kiểu | Ý nghĩa |
|---------|--------|----|------|---------|
| `DetectedObject` | `model_id` | 6 | `optional string` | Model đã tạo ra đối tượng; với đối tượng đã gộp là model có confidence cao nhất (mục 4.3). Vắng mặt nghĩa là model duy nhất của unit (bản tin từ phần mềm trước thay đổi này). |
| `DetectedObject` | `label` | 7 | `optional string` | Canonical label id của đối tượng (mục 6), được giải quyết trên unit từ `(model_id, cls)` bằng phiên bản catalogue mà unit đang chạy. Vắng mặt khi class không có ánh xạ. `cls` vẫn còn và giữ nguyên ý nghĩa. |
| `DetectedObject` | `attributes` | 8 | `repeated Attribute` | Các attribute của đối tượng (mục 7). Rỗng khi label không khai báo attribute nào hoặc không biết attribute nào. |
| `DetectedObject` | `merged_model_ids` | 9 | `repeated string` | Mọi model có detection được gộp vào đối tượng này, theo thứ tự model; rỗng trừ khi có từ hai model đóng góp (mục 4.3). Chỉ dùng cho audit. |
| `Attribute` (mới) | `key` 1, `value` 2 | 1-2 | strings | Khóa và giá trị attribute lấy từ attribute schema của label (mục 7.1), ví dụ `helmet` = `no`. |
| `Attribute` | `confidence` | 3 | `optional float` | 0..1; vắng mặt với các giá trị suy ra không có confidence. |
| `Attribute` | `source` | 4 | `string` | `classifier:{model_id}`, `detector:{model_id}` hoặc `derived:equipment` (mục 7.2). Từ vựng mở. |
| `Health` | `models` | 24 | `repeated ModelHealth` | Một mục cho mỗi model đã cấu hình. |
| `Health` | `label_catalogue_version` | 25 | `optional string` | Phiên bản catalogue đang hoạt động trên unit. |
| `Health` | `rule_set_version` | 26 | `optional string` | Phiên bản rule set đang hoạt động trên unit (mục 9). |
| `ModelHealth` (mới) | `model_id` 1, `package_version` 2, `accelerator` 3, `state` 4 | 1-4 | strings | Như ở mục 4.5. |
| `ModelHealth` | `batch_ms_p95` | 5 | `optional float` | Phân vị thứ 95 của thời gian mỗi batch trong kỳ gần nhất, mili giây. |
| `CameraHealth` | `models` | 6 | `repeated CameraModelHealth` | Theo từng model trên camera này. |
| `CameraModelHealth` (mới) | `model_id` 1, `inference_fps` 2 | 1-2 | string, float | Tốc độ đạt được của model đó trên camera đó. `CameraHealth.inference_fps` vẫn là tốc độ của các bản tin phát hiện (các frame đã decode). |
| `ViolationEvent` | `models` | 17 | `repeated EventModel` | Mọi model có đối tượng được rule đọc, kèm phiên bản package của nó. |
| `EventModel` (mới) | `model_id` 1, `model_version` 2 | 1-2 | strings | |
| `ViolationEvent` | `rule_module` | 18 | `optional string` | Module và phiên bản module đã tạo ra sự kiện, ví dụ `equipment@1` (mục 8). |
| `ViolationEvent` | `subject_attributes` | 19 | `repeated Attribute` | Các attribute của subject track lúc sự kiện mở, để lọc sự kiện theo attribute (mục 7.5). |
| `ViolationEvent` | `review` | 20 | `optional OperatorReview` | Dấu của operator trên sự kiện (mục 11.5). Chỉ do event service đặt; unit không bao giờ đặt. |
| `OperatorReview` (mới) | `verdict` 1, `by` 2, `ts` 3 | 1-3 | string, string, int64 | `verdict` là `false_alarm` hoặc `true_alarm` (từ vựng mở); `by` là user id, như `AlertAck.by`; `ts` là epoch mili giây UTC. |
| `OperatorReview` | `reason` | 4 | `optional string` | Mã lý do lấy từ catalogue (ví dụ `wrong_object`, `outside_zone`; danh sách **PROPOSED**). |
| `Alert` | `released_by` | 9 | `optional string` | Với rule có `alarm_after_verification` (mục 11.4): `verification` khi một kết quả `confirmed` đã nhả cảnh báo, `verification_timeout` khi timeout đã nhả. Vắng mặt với mọi rule khác. |
| `Alert` | `held_for_verification` | 10 | `optional bool` | True khi unit giữ cảnh báo để chờ kết quả xác minh (mục 11.4); do unit đặt trong bản revision nó publish khi sự kiện mở. Event service chỉ gửi `verification_result` cho các sự kiện như vậy. Vắng mặt với mọi rule khác. |
| `Command` | `verification` | 6 | `optional string` | Với `cmd` = `verification_result` (giá trị lệnh mới): `confirmed` hoặc `rejected` cho `event_id` (mục 11.4). `by` là service identity `svc-verification`. |
| `StoredDetectionsRequest` | `model_id` | 11 | `repeated string` | Bộ lọc: một bản tin chỉ được trả về nếu có một đối tượng của một trong các model này. |
| `StoredDetectionsRequest` | `label` | 12 | `repeated string` | Lọc theo canonical label, cùng quy tắc. |
| `StoredDetectionsRequest` | `attribute` | 13 | `repeated string` | Lọc theo attribute, mỗi mục là `key=value`; một đối tượng khớp khi nó có mọi cặp được liệt kê. |

Các trường hiện có giữ nguyên ý nghĩa: `Health.model_version` (21) mang phiên bản package của model primary; `ViolationEvent.model_version` (12) mang phiên bản của model đã tạo ra các subject track của sự kiện (ví dụ model người). `Alert.suppressed_by` (8) có thêm giá trị `verification_rejected` (mục 11.4). Các mã alarm mới (`MODEL_SHED`, `MODEL_LOAD_FAILED`, `RULE_SET_REFUSED`, `LABEL_CATALOGUE_REFUSED`, `CONFIG_REFUSED_CAPABILITY`, tất cả **PROPOSED**) và các mã rule mới (ví dụ `MACHINE_PROXIMITY`, `CROWDING`, `DWELL_TIME`, `NO_HELMET_ATTRIBUTE`) là bổ sung vào các từ vựng mở (doc 04 mục 6 quy tắc 2).

### 5.3 Client cũ hoạt động ra sao

| Client | Hành vi |
|--------|---------|
| SDK và web trước thay đổi | Bỏ qua các trường 6 đến 9 của `DetectedObject` và các trường 17 đến 20 của `ViolationEvent` và 9 đến 10 của `Alert` (quy tắc 4). Đối tượng của model mới đến với các class chúng không biết và được vẽ thành box trung tính (quy tắc 5); đối tượng bị gắn cờ được vẽ như vi phạm với mã thô. Các detection trùng từ hai model đến dưới dạng một đối tượng, vì unit đã gộp chúng. Phát hiện khoảng trống, nội suy và xóa box hoạt động như trước, vì vẫn có một bản tin cho mỗi frame camera. |
| Consumer bên ngoài | Như trên; họ thấy nhiều đối tượng hơn trong mỗi bản tin, điều họ vốn phải chấp nhận (từ vựng mở). Consumer giữ danh sách cảnh báo sai riêng thì vẫn giữ; `review` là phần thêm. |
| Dịch vụ store và query trước thay đổi | Lưu bản tin nguyên trạng (payload được giữ dưới dạng byte); không index các trường mới. Một request có các trường lọc 11 đến 13 gửi tới store-query cũ được trả lời mà không có các bộ lọc đó, nên SDK áp dụng lại chúng ở phía client khi nó đã đặt chúng. |
| Ops bridge trước thay đổi | Bỏ qua `models`; việc giám sát theo từng model được thêm ở một bước sau. |
| Edge unit trước thay đổi | Không gửi trường mới nào; bên đọc coi `model_id` vắng mặt là model duy nhất của unit và tra label từ ánh xạ catalogue của model của unit đó (mục 6.4). Chúng bỏ qua lệnh `verification_result`: bộ xử lý lệnh chỉ xử lý `alert_ack`, và platform chỉ gửi `verification_result` cho các sự kiện có `alert.held_for_verification` là true (mục 11.4), mà các unit cũ không bao giờ đặt (chúng không chạy được `alarm_after_verification`, mục 8.6 kiểm tra 1). |

### 5.4 Thay đổi ở web

- **Web:** lấy catalogue (mục 6.3), cache theo phiên bản, hiển thị tên label (tiếng Việt hoặc tiếng Anh theo ngôn ngữ của người dùng), tên rule kind và icon trong label của box, chú giải, danh sách sự kiện, chi tiết sự kiện và bộ lọc, và thay các tên rule mã cứng ở  bằng tên trong catalogue, giữ cách rơi về mã thô cho các mã mà catalogue không có. Màu viền của box vẫn là màu trạng thái vi phạm của doc 04 mục 9 (trung tính, cảnh báo, báo động, nét đứt); màu của label chỉ dùng cho label chip và chú giải, để trạng thái và label không bao giờ bị lẫn và màu không bao giờ là tín hiệu duy nhất. Attribute được hiển thị trên label của box và trong chi tiết sự kiện bằng tên trong catalogue (mục 7.5). Các màn hình mới: trình soạn thảo zone (mục 10.5), alert policy và ngưỡng (mục 11.6), đánh dấu cảnh báo sai (mục 11.5).
- **SDK:** mục 15.

### 5.5 Conformance vector

Được thêm vào bộ conformance vector dùng chung và được cả hai SDK, edge và platform dùng (như tài liệu 15 mục 7):

| Vector | Kiểm tra |
|--------|----------|
| `detection-model-id-two-models` | Một bản tin có đối tượng của hai model; `model_id` và `label` decode được; track id là duy nhất. |
| `detection-model-id-absent` | Bản tin không có các trường 6 đến 9 decode được; bên đọc coi các đối tượng là của model duy nhất của unit. |
| `detection-merged-object` | Một đối tượng có `merged_model_ids` của hai model, `model_id` là model có confidence cao hơn, `conf` là giá trị lớn nhất. |
| `detection-held-track` | Hai bản tin liên tiếp của một camera mà model B chỉ chạy trên bản tin đầu: bản tin thứ hai mang đối tượng của model B với cùng `track_id`, `bbox` và `conf` (mục 4.2 bước 8); bên đọc tiếp tục vẽ nó và track id vẫn duy nhất. |
| `detection-attributes` | Các đối tượng có attribute từ từng nguồn, có và không có confidence; một khóa lạ và một giá trị lạ decode được và hiển thị thô. |
| `detection-label-unknown` | `label` không có trong catalogue: vẽ trung tính với `cls` thô. |
| `detection-new-fields-old-decoder` | Các byte có trường 6 đến 9 được decode bằng decoder phiên bản 0.3.0: cùng giá trị cho các trường 1 đến 5. |
| `health-models` | `models`, `label_catalogue_version`, `rule_set_version`, `CameraHealth.models`. |
| `event-models-rule-module` | `models` với hai mục và `rule_module`. |
| `event-attributes-review` | `subject_attributes` và `review`; cùng các byte sự kiện được decode bằng decoder 0.3.0 vẫn giữ các trường 1 đến 16. |
| `event-alert-released-by` | `Alert.released_by` `verification` và `verification_timeout`; `suppressed_by` `verification_rejected`; `held_for_verification` true, và vắng mặt trên sự kiện của rule khác. |
| `command-verification-result` | `cmd` `verification_result` với trường 6; một `alert_ack` không có trường 6 không thay đổi. |
| `stored-request-model-label-attribute-filters` | Các trường 11 đến 13, và kết quả lọc phía client trên một trang đã bỏ qua chúng. |
| `label-catalogue-v1` (JSON) | Tài liệu catalogue (label, rule kind, attribute schema, mã lý do) và câu trả lời của resolver cho một tập đầu vào cố định, giống hệt nhau trong TypeScript và Go. |

### 5.6 Hợp đồng IPC nội bộ của edge

Bên trong unit, các giá trị mới không đi thẳng vào các bản tin công khai: chúng đi qua hợp đồng IPC nội bộ (mục 2), từ edge-infer, nơi chạy các model, việc gộp, tracker và attribute, sang edge-guard (`TrackedObject`), rồi từ edge-guard sang edge-agent, nơi tạo các bản tin phát hiện, sự kiện và health (`FlaggedObject`, `EventChange`, `InferenceStatus`). Kết quả xác minh đi theo chiều ngược lại, từ edge-agent tới alert controller trong edge-guard. Hợp đồng này không bao giờ rời khỏi unit, nhưng các thay đổi của nó theo cùng quy tắc bổ sung như hợp đồng công khai. Số trường **PROPOSED**, lớn hơn số cao nhất đang dùng trên `main` của edge:

| Bản tin | Trường | Số | Kiểu | Ý nghĩa |
|---------|--------|----|------|---------|
| `TrackedObject` | `model_id` | 8 | `string` | Như `DetectedObject.model_id` (mục 5.2); với đối tượng đã gộp, là model có confidence cao nhất. Chỉ rỗng khi đến từ phần mềm trước thay đổi này. |
| `TrackedObject` | `label` | 9 | `optional string` | Canonical label id, được phân giải trong edge-infer từ class map của model. edge-guard ánh xạ nó sang chỉ số label của mình bằng một bảng dựng lúc kích hoạt rule set (một lần tra cho mỗi đối tượng). |
| `TrackedObject` | `attributes` | 10 | `repeated Attribute` | Attribute từ detector head, classifier và `derived:equipment` (mục 7.2). |
| `TrackedObject` | `merged_model_ids` | 11 | `repeated string` | Như mục 4.3. |
| `TrackedObject` | `held` | 12 | `bool` | True khi không model nào của label của đối tượng chạy trên frame này và tracker giữ box cuối của nó (mục 4.2 bước 6 và 8); edge-guard không đánh giá rule trên nó. |
| `Attribute` (mới, package `sitesafety.edgeipc.v1`) | `key` 1, `value` 2, `confidence` 3, `source` 4 | 1-4 | `string`, `string`, `optional float`, `string` | Cùng ý nghĩa với `sitesafety.v1.Attribute`. |
| `FlaggedObject` | `model_id` 9, `label` 10, `attributes` 11, `merged_model_ids` 12 | 9-12 | như trong `TrackedObject` | Chép từ tracked object; edge-agent ghi chúng vào các trường 6 đến 9 của `DetectedObject`. |
| `EventChange` | `models` | 17 | `repeated EventModel` (mới: `model_id` 1, `model_version` 2) | Sang `ViolationEvent.models`. |
| `EventChange` | `rule_module` | 18 | `string` | Sang `ViolationEvent.rule_module`. |
| `EventChange` | `subject_attributes` | 19 | `repeated Attribute` | Sang `ViolationEvent.subject_attributes`. |
| `AlertRecord` | `released_by` 9, `held_for_verification` 10 | 9-10 | `optional string`, `bool` | Sang các trường 9 và 10 của `Alert` (mục 11.4). |
| `InferenceStatus` | `models` | 2 | `repeated ModelStatus` (mới: `model_id` 1, `package_version` 2, `accelerator` 3, `state` 4, `batch_ms_p95` 5) | Sang `Health.models`. |
| `CameraInference` | `models` | 4 | `repeated ModelInference` (mới: `model_id` 1, `inference_fps` 2) | Sang `CameraHealth.models`. |
| `FromAgent` (oneof) | `verification_result` | 8 | `VerificationResult` (mới: `seq` 1, `event_id` 2, `verification` 3, `cmd_ts_ms` 4, `received_ms` 5) | Tới edge-guard; reliable, được xác nhận bằng `ToAgent.ack` như `AlertAck` (mục 11.4). |
| `ReloadKind` | `RELOAD_KIND_LABEL_CATALOGUE` | 5 | giá trị enum | Một catalogue mới đã được kích hoạt; `RELOAD_KIND_RULES` và `RELOAD_KIND_MODEL` đã có. |

`EventChange` dùng 1 đến 16 (không phải 1 đến 13), nên các trường mới của nó bắt đầu từ 17. Các tên bản tin mới (`Attribute`, `EventModel`, `ModelStatus`, `ModelInference`, `VerificationResult`) chưa được dùng trong `sitesafety.edgeipc.v1`. Quy tắc của tệp rằng không bản tin `FromAgent` nào kích hoạt hoặc thử một thiết bị cảnh báo tại công trường (EDGE-AL-15) có thêm một ngoại lệ được nêu rõ: `verification_result` = `confirmed` chỉ kết thúc sớm một lần giữ mà rule và policy của chính unit đã quyết định, và timeout cũng sẽ nhả nó; nó không bao giờ khiến unit phát một báo động mà unit chưa quyết định và không bao giờ thử thiết bị. Chú thích trong tệp và `docs/IPC.md` được cập nhật theo.

## 6. Catalogue của label và rule kind

### 6.1 Mô hình dữ liệu

Các bảng **PROPOSED**. Một phiên bản catalogue bao gồm label, rule kind, attribute schema và lý do review, nên client chỉ cần một phiên bản để đặt tên cho mọi thứ:

| Bảng | Cột | Ghi chú |
|------|-----|---------|
| `label_catalogue_versions` | `version` (text, khóa chính), `created_at`, `author`, `approver`, `approved_at`, `state` (`draft`, `approved`, `superseded`), `reason` | Cùng quy tắc phê duyệt như các phiên bản policy: người phê duyệt không phải tác giả. Một phiên bản đã phê duyệt là hiện hành. |
| `labels` | `catalogue_version`, `label_id`, `name_vi`, `name_en`, `category` (`person`, `ppe`, `vehicle`, `machine`, `hazard`, `other`), `colour` (tên design token), `icon` (tên trong bộ icon của web), `state` (`active`, `deprecated`) | Khóa chính `(catalogue_version, label_id)`. Một label id không bao giờ được dùng lại với ý nghĩa khác; label bị deprecate, không bị xóa. |
| `label_attributes` | `catalogue_version`, `label_id`, `key`, `type` (`enum` hoặc `text`), `allowed_values` (với `enum`), `name_vi`, `name_en`, tên của giá trị bằng cả hai ngôn ngữ, `personal_data` (boolean) | Mục 7.1. Một khóa không bao giờ được dùng lại với ý nghĩa khác. |
| `rule_kinds` | `catalogue_version`, `code` (ví dụ `NO_HELMET`), `name_vi`, `name_en`, `colour`, `icon`, `default_severity`, `module` (module thường triển khai nó, mang tính thông tin), `state` | Thay thế bảng `rule_codes` của bản nháp đầu. Tên hiển thị, màu và icon của các mã vi phạm, để web, SDK, overlay burned-in và bộ lọc sự kiện hiển thị tên thay vì mã thô. `default_severity` điền sẵn cho một rule mới; `severity` của chính rule quyết định. |
| `review_reasons` | `catalogue_version`, `code`, `name_vi`, `name_en` | Các lý do operator có thể đưa ra khi đánh dấu cảnh báo sai (mục 11.5). |
| `model_class_maps` | `model_id`, `package_version`, `cls`, `label_id` hoặc null (class bị bỏ qua), `catalogue_version` | Được ghi khi một model package được đăng ký (mục 9); mọi class trong class list của package đều có một dòng. |

Label id theo quy tắc định danh (chữ thường, chữ số, `-`, `_`), ví dụ `person`, `helmet`, `vest`, `excavator`, `crane`, `fire`, `smoke`. Mã rule kind giữ dạng hiện có (chữ hoa, `_`), vì các sự kiện đã mang chúng.

### 6.2 Ánh xạ class của model

Mỗi model package khai báo class list của mình. Khi package được đăng ký, operator ánh xạ từng class sang một canonical label hoặc đánh dấu bỏ qua; device management từ chối đăng ký khi còn class chưa được ánh xạ. Nhiều class có thể ánh xạ sang một label (ví dụ `hardhat` và `helmet` từ hai model đều ánh xạ sang `helmet`). Ánh xạ là một phần của payload model package có chữ ký, nên unit giải quyết label mà không cần hỏi platform. Catalogue phiên bản 1 được nạp sẵn các class của model phase 1, ánh xạ sang các label cùng tên, và các rule kind mà web biết hiện nay (`NO_HELMET`, `NO_HARNESS`, `RESTRICTED_ZONE`) với tên tiếng Việt và tiếng Anh hiện tại.

### 6.3 API

Do device management sở hữu, vốn đã giữ phiên bản, phê duyệt và việc ký. Các route **PROPOSED**:

| Route | Ai | Trả về |
|-------|----|--------|
| `GET /v1/label-catalogue` | Mọi người dùng đã đăng nhập và backend của consumer, trên listener public API của event service | Phiên bản đã phê duyệt hiện hành: label, attribute schema, rule kind, lý do review, model class map của các package đã đăng ký. Kèm `ETag` bằng phiên bản. |
| `GET /v1/label-catalogue/{version}` | Như trên | Phiên bản đó; bất biến, cache được không hết hạn. |
| Các route của operator (tạo draft, sửa, phê duyệt, từ chối) | Operator có quyền catalogue | Trên listener của operator, có audit. |

Catalogue không chứa dữ liệu cá nhân (nó chứa tên của sự vật và rule, không chứa quan sát); mọi bên đã xác thực đều đọc được, kể cả consumer bên ngoài. Cùng phiên bản đã phê duyệt đó được ký thành một package kind `label_catalogue` cho các unit (mục 9).

**Listener (PROPOSED).** Device management không thêm route nào cho người dùng hay consumer: các listener của nó vẫn là listener mutual TLS cho thiết bị, listener của operator và listener nội bộ mutual TLS. Hai route đọc được event service phục vụ trên listener public API của nó, nơi đã xác thực người dùng và consumer bên ngoài và lọc mọi thao tác theo quyền của bên gọi (doc 06 mục 5). Event service lấy từng phiên bản đã phê duyệt từ device management qua một route nội bộ mới `GET /v1/internal/label-catalogue/{version}` trên P-15 và phục vụ nguyên các byte đó. Các route của operator vẫn ở P-14.

### 6.4 Client dùng nó thế nào

- Web và các ứng dụng dùng SDK lấy phiên bản hiện hành lúc khởi động, giữ trong bộ nhớ, và lấy một phiên bản chưa thấy khi một trường health hoặc detection gọi tên nó, hoặc mỗi giờ (**PROPOSED**). Một label không có trong catalogue đã cache được hiển thị với `cls` thô dưới dạng box trung tính, và một mã rule không có trong đó được hiển thị bằng mã thô, như hiện nay.
- Thứ tự giải quyết cho một đối tượng: trường `label` nếu có; không thì `model_class_maps` cho `(model_id hoặc model duy nhất của unit, cls)`; không thì `cls` thô. Cho một rule: `rule_kinds` theo mã; không thì mã thô.
- **Bộ lọc sự kiện.** Danh sách sự kiện lọc theo rule kind, label và attribute đưa ra các mục trong catalogue, kèm tên; giá trị lọc được gửi đi là mã, label id hoặc `key=value`.
- **Overlay burned-in.** Overlay renderer đọc phiên bản catalogue từ các detection mà nó dựng và vẽ tên rule kind thay vì mã thô. Font của nó chỉ có ASCII (mục 2), nên hoặc nó được thêm font có glyph tiếng Việt hoặc nó vẽ tên tiếng Anh; lựa chọn này còn mở. Mã mà catalogue không có thì được vẽ thô, như hiện nay.
- Các detection và sự kiện đã lưu giữ `label`, mã và attribute như đã gửi lúc ghi hình, nên việc đổi ánh xạ hay đổi tên về sau không làm đổi lịch sử; chỉ tên hiển thị theo catalogue hiện hành.

### 6.5 Rule tham chiếu label thế nào

Tham số của rule gọi tên các canonical label id và khóa attribute, không bao giờ gọi tên class của model. Trên unit, khi kích hoạt rule set, mỗi label mà một rule dùng được giải quyết thành tập các cặp `(model_id, cls)` của các model đang chạy trên các camera của rule, dùng các class map trong các model package đã cài, và mỗi khóa attribute được giải quyết thành các nguồn tạo ra nó (mục 7.2). Một rule mà label hoặc attribute của nó không giải quyết được thành gì trên một trong các camera của nó thì bị từ chối, và toàn bộ rule set bị từ chối (mục 8.6). Một label giải quyết thành nhiều model chạy ở tốc độ khác nhau không bị từ chối vì lý do đó: các nguồn được xem là một label đối với rule, và rule dùng lại kết quả mới nhất của model chậm hơn như mục 8.3 quy định. Rule engine sau đó làm việc trên chỉ số nguyên của label và attribute, không so sánh chuỗi trên đường xử lý mỗi frame.

### 6.6 Khai báo năng lực của phần mềm edge

Mỗi bản phần mềm edge mang một **capability manifest**, được sinh lúc build từ mã và được publish như một artifact của software package trong manifest có chữ ký (SHA-256 của nó nằm trong payload có chữ ký, nên nó được ký cùng phần mềm). Nó thay cho "module catalogue" của bản nháp đầu và gồm:

| Mục | Nội dung | Nguồn trong build |
|-----|----------|-------------------|
| `modules` | Mọi `(module id, version, JSON Schema)` trong `MODULES` (mục 8.2) | `edge-guard` |
| `config_schema` | JSON Schema của `edge-config.json` mà bản này chấp nhận (đóng mục còn mở về xuất JSON Schema) | các kiểu của `edge-config` |
| `alert_policy_schema` | JSON Schema của `alert-policy.json` mà bản này chấp nhận | các kiểu của `edge-config` hoặc `edge-guard` |
| `labels` | Các label có hành vi dựng sẵn trong bản này (ví dụ subject label `person` cho các phép thử zone, các label thiết bị mà nguồn `derived:equipment` hiểu) | các hằng của `edge-guard` |
| `attribute_sources` | Các phép suy ra attribute dựng sẵn (ví dụ `derived:equipment` cho các khóa `helmet`, `vest`, `harness`) và có hỗ trợ giai đoạn classifier hay không | `edge-infer` |
| `model_limits` | Các output format được hỗ trợ (hiện là `yolox` trong phần việc Orin), các model kind, số model tối đa trên mỗi unit | `edge-infer` |
| `commands` | Các lệnh mà agent xử lý (`alert_ack`, và `verification_result` từ bản triển khai mục 11.4) | `edge-agent` |

Device management đọc capability manifest của bản đã cài trên từng unit (từ manifest assignment và `sw_version` mà unit báo) và, trong một đợt rollout phần mềm, cả của bản đích. Nó chỉ chấp nhận một cấu hình hoặc rule set cho một tập unit khi:

1. module và phiên bản của mọi rule có trong `modules`, và tham số của nó hợp lệ theo module schema;
2. cấu hình đã ghép hợp lệ theo `config_schema`, và alert policy hợp lệ theo `alert_policy_schema`;
3. mọi label, khóa attribute và mã rule kind mà các rule dùng đều có một mục catalogue đã phê duyệt (một mã không có tên sẽ đến tay người dùng dưới dạng mã thô);
4. mọi attribute mà một rule dùng đều có nguồn trên từng camera của rule (`attribute_sources` hoặc một classifier trong tổ hợp model);
5. một rule có `alarm_after_verification` nhắm tới các unit có `commands` gồm `verification_result` (mục 11.4).

Unit chạy lại các kiểm tra 1, 2 và 4 theo mã của chính nó trước khi kích hoạt (nó không cần catalogue để chạy: tên là dành cho con người); khi thất bại nó giữ phiên bản trước và phát `CONFIG_REFUSED_CAPABILITY` hoặc `RULE_SET_REFUSED`.

### 6.7 Verification registry

Mỗi verifier trên GPU server khai báo các rule kind mà nó xử lý, để không sự kiện nào phải chờ một verifier không tồn tại (mục 2):

- **Đăng ký.** Một verifier (model worker cùng phiên bản của nó) được đăng ký trong một **verification registry** do verification service giữ và được phản chiếu trong device management: `verifier_id`, `version`, `rules` (các mã rule kind), `state` (`active`, `draining`, `retired`). Nó thay danh sách `RULES` riêng biệt làm nguồn sự thật; danh sách đó trở thành nội dung của registry. Đăng ký hoặc cho nghỉ một verifier là một thao tác operator có audit.
- **Lúc cấu hình.** Device management chỉ đặt `verification_list` của một rule nếu một verifier đang active xử lý mã của rule; một rule set yêu cầu xác minh một mã không có verifier xử lý thì bị từ chối kèm lý do rõ ràng, và `alarm_after_verification` cũng cần một mã có verifier xử lý.
- **Lúc chạy.** Nếu registry thay đổi sau khi một rule set đã được ký (một verifier bị cho nghỉ), event service đánh dấu một sự kiện `pending` mới của mã không có verifier là `not_required`, kèm bản ghi audit và lý do `no_verifier` (**PROPOSED**), thay vì để nó pending. Hiện nay chỉ verification service đổi `pending`, và chỉ sang `confirmed` hoặc `rejected` (EDGE-EV-04, doc 04 mục 4); đây là phần mở rộng doc 04 mục 4, nó không bao giờ đặt `confirmed` hay `rejected`, và rule của unit vẫn không bao giờ bị nó thay đổi.
- **Hiển thị.** Các rule kind của catalogue cho biết verifier nào xử lý từng mã, để trình soạn rule (mục 10) có thể nói điều đó.

### 6.8 Thứ tự triển khai một tính năng mới

Một năng lực phát hiện hoặc rule mới đến một công trường theo thứ tự này; mỗi bước đảo ngược được độc lập, và không bước nào hiển thị cho người dùng hay unit trước bước mà nó phụ thuộc:

| Bước | Gì | Đảo ngược |
|------|----|-----------|
| 1 | **Catalogue:** label, attribute, rule kind, tên (phiên bản catalogue đã phê duyệt). Client hiển thị tên cho các mã chưa xuất hiện. | Thay bằng phiên bản trước; chưa gì dùng các mục mới. |
| 2 | **Verifier** (chỉ khi rule cần được xác minh): đăng ký trong verification registry, trước hết trên một shadow queue nếu muốn. | Cho verifier nghỉ; các sự kiện của mã đó rơi về `not_required` (mục 6.7). |
| 3 | **Phần mềm edge** khai báo module, attribute source hoặc lệnh mới (capability manifest), và một model package mới nếu cần, qua staged rollout. Các unit chạy nó với rule set cũ; không có gì thay đổi tại công trường. | Rollback phần mềm hoặc model; device management từ chối các rule set cần nó trên các unit không có nó. |
| 4 | **Cấu hình rule** qua device management (mục 10): rule mới, được người thứ hai phê duyệt, theo từng công trường. | Rollback về phiên bản rule set trước. |

## 7. Label attribute

### 7.1 Attribute schema trong catalogue

Mỗi label trong catalogue có thể khai báo một danh sách attribute tùy chọn (bảng `label_attributes`, mục 6.1): một khóa, một kiểu (`enum` với các giá trị cho phép, hoặc `text`), tên của khóa và của từng giá trị bằng tiếng Việt và tiếng Anh, và giá trị đó có phải dữ liệu cá nhân hay không. Các mục đầu tiên **PROPOSED**, cần xác nhận với chủ dự án:

| Label | Khóa | Kiểu và giá trị | Dữ liệu cá nhân |
|-------|------|-----------------|-----------------|
| `person` | `helmet` | enum `yes`, `no`, `unknown` | Không |
| `person` | `vest` | enum `yes`, `no`, `unknown` | Không |
| `person` | `harness` | enum `yes`, `no`, `unknown` | Không |
| `vehicle` | `type` | enum (truck, excavator, crane, forklift, car, motorbike, other) | Không |
| `vehicle` | `plate` | text | Có: biển số có thể xác định một người; áp dụng các quy tắc về dữ liệu cá nhân, và chủ dự án quyết định có thu thập nó hay không |
| `fire`, `smoke` | không có | | |

`unknown` là một giá trị thật (người quá nhỏ, bị cắt hoặc quay đi), không phải là sự vắng mặt: một rule cần `no` không bao giờ kích hoạt trên `unknown` (mục 7.4).

### 7.2 Attribute đến từ đâu

| Nguồn | Cách làm | Giá trị `source` |
|-------|----------|------------------|
| Suy ra từ các box thiết bị | Sau tracking, dùng quy tắc liên kết hiện nay (tâm của box thiết bị nằm trong box người): `helmet` = `yes` khi một đối tượng `helmet` đã liên kết đạt ngưỡng của nó (confidence = confidence của đối tượng đó); `no` khi không có đối tượng nào được liên kết và box người cao ít nhất `min_box_height` (thiết lập unit **PROPOSED**, tính bằng pixel của frame nguồn); `unknown` trong các trường hợp còn lại. Không tốn thời gian GPU. | `derived:equipment` |
| Classifier giai đoạn hai | Một model kind `classifier` (mục 4.1) chạy trên các crop của các tracked object thuộc `input_labels` của nó; mỗi track được phân loại khi nó bắt đầu và sau đó cứ mỗi `classify_every_ms` (**PROPOSED** 1000), và kết quả cuối được giữ trên track giữa các lần chạy, nên thời gian GPU tăng theo số track, không theo số frame. Package của nó khai báo nó xuất ra các khóa và giá trị nào, được ánh xạ sang attribute của catalogue như class sang label. | `classifier:{model_id}` |
| Đầu ra attribute của detector | Một detector mà package của nó khai báo các đầu ra attribute theo từng box. | `detector:{model_id}` |

Khi nhiều nguồn cho cùng một khóa của một đối tượng, giá trị có confidence cao hơn được giữ (không có confidence tính là 0; hòa: classifier, detector, derived, **PROPOSED**). Nguồn luôn được ghi lại, nên một sự kiện nêu rõ attribute của nó được lấy bằng cách nào.

### 7.3 Hợp đồng

`DetectedObject.attributes` (trường 8) và `ViolationEvent.subject_attributes` (trường 19), với bản tin mới `Attribute` (mục 5.2). Một attribute đi cùng mọi bản tin phát hiện của đối tượng, nên người xem vào muộn vẫn thấy nó; một giá trị chỉ đổi khi nguồn của nó đổi.

### 7.4 Rule dùng attribute

Attribute chỉ đi vào rule thông qua các rule module:

- Module mới `attribute_match` v1 (mục 8.4): một subject label, một zone tùy chọn, và một danh sách điều kiện `{key, values, min_confidence}`; nó đúng khi subject đạt ngưỡng của mình, nằm trong zone nếu có đặt zone, và mọi điều kiện đều khớp. Ví dụ: "người có `helmet` = `no` trong zone A". Giá trị `unknown` chỉ khớp nếu một điều kiện liệt kê nó.
- `equipment` v2 (mục 8.4) có thể dùng các attribute `derived:equipment` thay vì làm lại việc liên kết, để rule và attribute hiển thị cho người dùng nhất quán.
- Ngưỡng theo từng attribute (`min_confidence`) là một phần của rule và theo các quy tắc ngưỡng ở mục 11.2.

### 7.5 Hiển thị và bộ lọc

- **Web:** hiển thị attribute trên label của box (tên và giá trị lấy từ catalogue, theo ngôn ngữ của người dùng; khóa hoặc giá trị lạ hiển thị thô) và trong chi tiết sự kiện, và lọc sự kiện cùng tìm kiếm detection đã lưu theo attribute (`key=value`).
- **SDK:** attribute nằm trên các object và sự kiện có kiểu; bộ đọc catalogue gọi tên chúng (mục 15).
- **Event service:** lưu `subject_attributes` và lọc danh sách sự kiện theo attribute.
- **Dữ liệu cá nhân:** một attribute được đánh dấu là dữ liệu cá nhân (ví dụ `plate`) chỉ hiển thị cho các vai trò được phép xem, bị loại khỏi consumer bên ngoài trừ khi chủ dự án quyết định khác, và theo quy tắc lưu giữ dành cho dữ liệu cá nhân.

### 7.6 Attribute và việc gộp trùng

Việc gộp trùng (mục 4.3) kết hợp các attribute mà detector gắn trước khi tracking, giữ theo từng khóa giá trị có confidence cao hơn. Attribute của classifier và attribute suy ra được thêm sau tracking, trên đối tượng đã gộp, nên được tính một lần cho mỗi đối tượng vật lý.

## 8. Rule engine dạng module

### 8.1 Phân chia giữa module và vòng đời

Hiện nay một hàm quyết định cả hai rule kind, còn vòng đời (thời gian duy trì tối thiểu, hold-off, cooldown, mở và đóng sự kiện, các cờ) là phần dùng chung. Thiết kế giữ nguyên cách chia này và làm cho điều kiện có thể cắm vào lúc biên dịch:

- Một **module** quyết định, theo từng frame, điều kiện của rule đúng với những subject nào.
- **Vòng đời** dùng chung biến kết quả điều kiện thành các cờ, sự kiện và yêu cầu cảnh báo, với `min_persistence_ms`, `hold_off_ms`, `event_cooldown_ms`, thiết lập clip, cờ xác minh và `alarm_after_verification` (mục 11.4) của rule, không đổi với mọi module.

### 8.2 Module interface (Rust)

Interface **PROPOSED** trong `edge-guard`:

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

Quy tắc cho mọi module:

- `evaluate` không được cấp phát bộ nhớ, không được block và không được làm input và output; bài kiểm tra không-cấp-phát hiện có chạy trên mọi module.
- `compile` làm mọi việc xử lý chuỗi: nó giải quyết label id và khóa attribute thành chỉ số qua `CompileEnv`, giải quyết ngưỡng theo từng label và hiệu chỉnh theo từng model (mục 11.2), kiểm tra zone so với camera, định cỡ các bảng trạng thái (bị chặn bởi số track trên mỗi camera, **PROPOSED** 256).
- Một module không bao giờ đọc cấu hình nào khác ngoài các tham số của nó, và không bao giờ thấy class của model, chỉ thấy label và attribute.
- Thêm một module nghĩa là thêm một kiểu Rust, tệp schema của nó và các test, rồi liệt kê nó trong `MODULES`; nó đi cùng một bản phần mềm edge và xuất hiện trong capability manifest của bản đó (mục 6.6).

### 8.3 Cấu hình rule

Một rule giữ các trường chung và có thêm `module` và `params`; `required_equipment`, `person` mã cứng và ngưỡng đơn chuyển vào tham số:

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

Một rule được đọc label từ nhiều model, kể cả khi chúng chạy ở tốc độ khác nhau. Một label do nhiều model tạo ra và một đối tượng đã gộp (mục 4.3) được tính là một nguồn; một đối tượng đã gộp được tính là đối tượng của `model_id` của nó. Rule chạy ở tốc độ của model nhanh nhất mà nó đọc. Với mỗi model chậm hơn, rule dùng kết quả mới nhất của model đó, được dùng lại cho tới lần chạy kế tiếp của model và cũ nhất là một khoảng frame của model đó (`k / F_cam` với model chạy ở `F_cam / k`), nên rule so sánh một box mới với một box cũ nhất là một khoảng của model chậm hơn. Rule giữ tốc độ của model nhanh hơn và không bị từ chối vì chênh lệch tốc độ.

### 8.4 Các module đầu tiên

| Module | Mới | Tham số (JSON Schema, tất cả bắt buộc trừ khi ghi chú) | Điều kiện | Subject |
|--------|-----|----------------------------------------------------------|-----------|---------|
| `equipment` v1 | Không (rule thiết bị hiện nay) | `subject_label` (label id, mặc định trong schema là `person`), `required_labels` (1 đến 8 label id), `confidence_threshold` (0..1), `zone_id` (tùy chọn) | Một đối tượng subject đạt ngưỡng, nằm trong zone nếu có đặt zone (điểm giữa cạnh dưới), và với ít nhất một label bắt buộc thì không có đối tượng nào của label đó đạt ngưỡng mà tâm box nằm trong box của subject. | Track |
| `equipment` v2 | Có | Như v1, với `thresholds` theo từng label thay cho `confidence_threshold`, `calibration` theo từng model (tùy chọn, mục 11.2), và `use_attributes` (tùy chọn; dùng các attribute `derived:equipment`, mục 7.4) | Như v1, với ngưỡng của từng label. | Track |
| `zone_presence` v1 | Không (rule người trong zone hiện nay, rule "vùng nguy hiểm") | `subject_label`, `confidence_threshold`, `zone_id` | Một đối tượng subject đạt ngưỡng và điểm giữa cạnh dưới của nó nằm trong zone. | Track |
| `zone_presence` v2 | Có | Như v1 với `thresholds` và `calibration` | Như v1. | Track |
| `machine_proximity` v1 | Có | `subject_label` (person), `machine_labels` (1 đến 8 label id), `thresholds`, `calibration` (tùy chọn), `margin_ratio` (0 đến 2: box máy được nới rộng thêm tỷ lệ này của chiều rộng và chiều cao ở mỗi phía), `zone_id` (tùy chọn) | Điểm giữa cạnh dưới của subject nằm trong một box máy đã nới rộng. Chỉ trong mặt phẳng ảnh; không có khoảng cách theo mét (N6). | Track (người); sự kiện liệt kê các track của người và máy |
| `crowding` v1 | Có | `subject_label`, `thresholds`, `zone_id`, `max_count` (1 đến 200) | Có nhiều hơn `max_count` đối tượng subject có điểm giữa cạnh dưới nằm trong zone. | Zone; sự kiện liệt kê các track trong zone |
| `dwell_time` v1 | Có | `subject_label`, `thresholds`, `zone_id`, `dwell_ms` (1000 đến 3600000), `gap_tolerance_ms` (0 đến 10000) | Một subject track đã ở trong zone ít nhất `dwell_ms`, tính các lần vắng mặt ngắn hơn `gap_tolerance_ms` là có mặt. Bộ đếm giờ theo từng track và kết thúc cùng track. | Track |
| `attribute_match` v1 | Có | `subject_label`, `thresholds`, `calibration` (tùy chọn), `zone_id` (tùy chọn), `conditions` (1 đến 4 mục `{key, values, min_confidence}`) | Một đối tượng subject đạt ngưỡng của nó, nằm trong zone nếu có đặt, và mọi điều kiện đều khớp (mục 7.4). | Track |

`equipment` v1 và `zone_presence` v1 tái tạo chính xác hành vi hiện nay, kể cả các phép so sánh ngưỡng và quy tắc biên của phép thử đa giác. Các module v2 với một ngưỡng duy nhất cho mọi label hoạt động như v1. Mọi ngữ nghĩa của module mới đều **PROPOSED** và được liệt kê là các giá trị cần xác nhận với nhóm an toàn.

**Cách kiểm thử.** Với mỗi module: unit test với đồng hồ giả trên các frame tổng hợp (đúng, không đúng, biên của mọi tham số và của mọi ngưỡng theo từng label và hiệu chỉnh, confidence NaN, frame rỗng, mất track, attribute `unknown`); một property test rằng `evaluate` cho cùng kết quả bất kể thứ tự các đối tượng; test không-cấp-phát; một schema test rằng mọi ví dụ trong tệp schema deserialize được thành kiểu tham số Rust và mọi ví dụ không hợp lệ bị cả hai từ chối. Với `equipment` và `zone_presence`, các test quy tắc hiện có chạy nguyên trạng với dạng cấu hình cũ, làm regression. Các kịch bản test trong simulator cho từng module mới, với stub detector tạo ra các đối tượng và attribute của model thứ hai.

### 8.5 Quản lý phiên bản của module

- `version` của một module là phiên bản của parameter schema của nó. Một thay đổi xóa một tham số, đổi ý nghĩa của nó hoặc thu hẹp khoảng giá trị của nó là một phiên bản mới; phiên bản cũ vẫn được biên dịch sẵn cho đến khi không còn rule set đã phê duyệt nào dùng nó.
- Mỗi bản phần mềm edge liệt kê các module của nó trong capability manifest. Device management đọc nó từ bản phát hành, không từ unit.
- `ViolationEvent.rule_module` ghi `id@version`, để hồ sơ bằng chứng nêu rõ logic nào đã quyết định.

### 8.6 Kiểm tra và ký trong device management

Trước khi một phiên bản rule set có thể được phê duyệt cho một tập unit, device management kiểm tra, với từng unit đích:

1. `module@module_version` của mọi rule có trong capability manifest của phần mềm edge **đã cài** trên unit (từ manifest assignment và `sw_version` mà unit báo) và, khi một đợt rollout phần mềm đang diễn ra, cả của phần mềm **đích**; điều tương tự áp dụng cho mọi attribute source và lệnh mà rule cần (mục 6.6).
2. `params` hợp lệ theo JSON Schema của module đó (draft 2020-12, **PROPOSED**), với các trường chung được kiểm tra như hiện nay.
3. Mọi label và attribute trong `params` có trong catalogue đã phê duyệt và giải quyết được, qua các class map của model package gán cho unit và các attribute source, thành ít nhất một nguồn trên từng camera của rule; một rule đọc nhiều model ở tốc độ khác nhau được chấp nhận và theo quy tắc dùng lại ở mục 8.3 (không bị từ chối vì chênh lệch tốc độ). Mã của rule có một mục `rule_kinds`.
4. Zone tồn tại trên mọi camera của rule (mục 10).
5. `verification_list` và `alarm_after_verification` chỉ cho các mã mà một verifier đang active xử lý (mục 6.7).
6. Giới hạn kích thước: số rule trên mỗi unit (**PROPOSED** 128), số label trên mỗi rule, số điểm của zone như hiện nay.

Chỉ một rule set vượt qua kiểm tra cho mọi unit đích mới được phê duyệt; người phê duyệt không phải là tác giả, và các thay đổi làm yếu cảnh báo được làm nổi bật trong màn hình phê duyệt (mục 11.3), như với alert policy. Các byte đã phê duyệt được ký dưới kind `rule_set`. Unit chạy các kiểm tra 1 đến 4 và 6 theo danh sách module của chính nó và các package đã cài trước khi kích hoạt; khi có bất kỳ lỗi nào nó giữ rule set trước, phát `RULE_SET_REFUSED` và báo phiên bản bị từ chối trong health. Việc kiểm tra ở platform làm cho việc unit từ chối trở nên hiếm; việc kiểm tra ở unit là thứ giữ unit an toàn nếu platform sai.

## 9. Thay đổi ở device management

### 9.1 Các package kind

| Kind | Nội dung | Phạm vi | Phê duyệt | Mới |
|------|----------|---------|-----------|-----|
| `alert_policy` | Như hiện nay | Site | Hai người; danh sách làm nổi bật được mở rộng (mục 11.3) | Không |
| `config` | Unit, camera, zone, danh sách `models` (mục 4.1), thiết lập gộp; không có rule khi đã gán một `rule_set`. Được ghép từ các phần (mục 10). | Unit | **Hai người (mới)**, kèm làm nổi bật (mục 10.4) | Không (nội dung và phê duyệt thay đổi) |
| `manifest` | Các software artifact; capability manifest của mỗi bản phát hành là một artifact của software package (mục 6.6) | Unit | Như hiện nay | Không |
| `model` | Một cho mỗi `model_id`: kind (detector hoặc classifier), phiên bản package, class list (hoặc đầu ra attribute), kích thước đầu vào, output format, class map sang label kèm phiên bản catalogue, và một engine artifact cho mỗi lớp phần cứng và accelerator (SHA-256, kích thước, phiên bản TensorRT đã build, độ chính xác), cùng tham chiếu benchmark của mục 4.6 | Unit, theo từng model id | Nhóm model đăng ký model, operator rollout | Có |
| `label_catalogue` | Một phiên bản catalogue đã phê duyệt (label, attribute, rule kind, lý do review); cùng các byte cho mọi unit | Toàn bộ fleet | Hai người | Có |
| `rule_set` | Mọi rule của một unit, với module id, phiên bản, tham số và ngưỡng. Được ghép từ các phần (mục 10). | Unit (dựng từ các site template, **PROPOSED**) | Hai người, như alert policy | Có |

Các tệp model rời khỏi kind `manifest`: hiện nay một model là một artifact trong manifest. Với rollout theo từng model, mỗi model có kind và assignment riêng, nên một model thứ hai có thể được rollout mà không cần manifest mới. Các engine artifact được lấy qua route hiện có `GET /v1/device/artifacts/{sha256}`.

### 9.2 Assignment và rollout

Khóa assignment `(edge_id, kind)` trở thành `(edge_id, kind, item)`, trong đó `item` là model id với kind `model` và là chuỗi rỗng với mọi kind khác; các phép kiểm tra kind được thêm ba kind mới. Một rollout có một kind (trừ cặp `config` và `rule_set` của mục 9.5) và, với `model`, một model id, nên một model được rollout từng giai đoạn như mọi mục khác, và rollback về phiên bản package trước của cùng model id. Gỡ một model khỏi một unit là một thay đổi `config` (danh sách `models`) rồi rút assignment `model`.

### 9.3 Kiểm tra tương thích trước khi ký hoặc rollout

| Kiểm tra | Áp dụng cho |
|----------|-------------|
| Engine artifact tồn tại cho lớp phần cứng, accelerator và phiên bản TensorRT của phần mềm đã cài của unit (và của phần mềm đích trong một đợt rollout phần mềm). | `model`, `config`, `manifest` |
| Bản phần mềm hỗ trợ kind và output format của model và số model trong config. | `model`, `config`, `manifest` |
| Cấu hình đã ghép hợp lệ theo `config_schema` của phần mềm đã cài và, trong một đợt rollout phần mềm, của phần mềm đích (mục 6.6). Một đợt rollout phần mềm mà schema đích từ chối cấu hình hiện tại của một unit thì bị từ chối cho đến khi cấu hình được đổi. | `config`, `manifest` |
| Có C_edge đã đo cho lớp phần cứng và tổ hợp model của unit, và số camera của unit nằm trong đó. | `config`, `model` |
| Rule set hợp lệ (mục 8.6) với kết quả của thay đổi. Một thay đổi model làm mất một class hoặc attribute mà một rule dùng thì bị từ chối cho đến khi rule set được đổi. | mọi kind |
| Các tham chiếu zone và camera của alert policy tồn tại trong cấu hình đã ghép (mục 10.3). | `config`, `alert_policy` |
| Phiên bản catalogue mà các model class map tham chiếu đã được phê duyệt và gán (hoặc gán trong cùng đợt rollout, catalogue trước). | `model`, `label_catalogue` |

### 9.4 Audit

Mọi bản nháp, phê duyệt, từ chối, ký, giai đoạn rollout, rollback và việc unit từ chối của các kind mới và của `config` được ghi vào audit log qua audit writer hiện có, kèm tác giả, người phê duyệt, phiên bản trước và sau, các điểm làm nổi bật, và các unit, như với alert policy. Các thao tác sửa phần zone và rule (mục 10.2), đăng ký verifier (mục 6.7) và dấu review của operator (mục 11.5) được audit theo cách tương tự.

### 9.5 Kích hoạt thành một bộ

`config`, `rule_set`, `alert_policy`, `label_catalogue` và `model` là các kind riêng, được pull và xác minh độc lập, nhưng chúng tham chiếu lẫn nhau: rule và alert policy gọi tên zone và camera của cấu hình, và rule gọi tên label được phân giải qua các model package và catalogue. Hiện nay rule nằm trong cấu hình, nên chúng luôn thay đổi cùng nhau. Với các kind riêng, một unit kích hoạt cấu hình mới trước rule set mới (hoặc ngược lại) sẽ chạy một rule trên một zone không còn tồn tại, hoặc từ chối một rule mà zone của nó chưa đến. Ràng buộc **PROPOSED**:

- Payload của mọi `rule_set` mang `binds`: đúng phiên bản `config`, phiên bản `label_catalogue` và phiên bản model package theo từng `model_id` mà nó đã được kiểm tra cùng trong device management (mục 8.6 và 10.3).
- Các mục `config` và `rule_set` sinh ra từ một phiên bản cấu hình công trường đã phê duyệt được rollout cùng nhau: một rollout mang cả hai mục ở mọi giai đoạn, và hai assignment của chúng thay đổi trong một transaction. Một thay đổi chỉ ở cấu hình (ví dụ một stream URL) vẫn sinh ra một phiên bản `rule_set` mới với cùng các rule và một `binds` mới.
- Trên unit, edge-agent đưa từng mục đã pull vào vùng chờ khi chữ ký và hash của nó đã được xác minh, và chỉ kích hoạt một bộ mới khi mọi mục mà `binds` gọi tên đều đã ở vùng chờ và cả bộ cùng qua các kiểm tra của unit (mục 6.6 và 8.6, EDGE-AL-10). Khi đó nó chuyển mọi phiên bản đang hoạt động trong một bước nguyên tử và gửi `Reload`. Nếu không, toàn bộ bộ trước vẫn hoạt động, các mục trong vùng chờ được giữ, và việc kích hoạt được thử lại khi có mục khác đến; sau một timeout (**PROPOSED** 10 phút) unit phát `RULE_SET_REFUSED` và báo các mục còn thiếu trong health.
- `alert_policy` (phạm vi site) không bị ràng buộc: nó được kích hoạt riêng khi các tham chiếu zone và camera của nó có trong cấu hình đang hoạt động, như hiện nay (EDGE-AL-10). Một policy gọi tên một zone chưa hoạt động thì nằm trong vùng chờ và được thử lại khi bộ đang hoạt động thay đổi. Kiểm tra 3 của mục 10.3 từ chối một draft xóa một zone mà policy vẫn gọi tên, nên một thay đổi cấu hình không bao giờ xóa một tham chiếu của policy đang hoạt động.
- Một rollout `model` mà rule set cần thì đi trước (mục 6.8); rule set gọi tên phiên bản package mới chờ trong vùng chờ cho đến khi package có mặt.
- Các unit dùng dạng cũ (rule nằm trong `config`, mục 14) giữ cách kích hoạt từng mục như hiện nay.

## 10. Cấu hình công trường và trình soạn thảo zone

### 10.1 Cấu hình dưới dạng các phần

Hiện nay toàn bộ cấu hình là một tài liệu JSON do operator đăng lên và chỉ được kiểm tra các định danh (mục 2). Thay vào đó, device management giữ cấu hình công trường dưới dạng **các phần** và ghép các mục có chữ ký từ chúng (quyết định B):

| Phần | Nội dung | Khóa theo |
|------|----------|-----------|
| Unit | Thiết lập của unit (uplink, tracker, thiết lập gộp, tốc độ backfill) | `edge_id` |
| Camera | Thiết lập camera, URL luồng và tham chiếu credential, unit được gán | `camera_id` |
| Zone | `zone_id`, camera, đa giác (các điểm 0..1), **tên** (tiếng Việt và tiếng Anh), **type** (`danger`, `restricted`, `work`, `walkway`, `other`; danh sách **PROPOSED** giữ trong catalogue) | `(camera_id, zone_id)` |
| Rule | Các trường chung, module, tham số, ngưỡng (mục 8.3) | `(site_id, rule_id)`, trong đó `rule_id` là một part id ổn định (**PROPOSED**), vì một mã có thể xuất hiện trong nhiều rule |
| Gán model | Các mục của danh sách `models` (mục 4.1) | `(edge_id, model_id)` |

Device management ghép, theo từng unit, mục `config` (unit, camera, zone, model) và mục `rule_set` (rule), theo dạng mà phần mềm của unit chấp nhận (mục 10.3). Tên và type của zone nằm lại trên platform: edge chỉ cần `zone_id` và đa giác, và edge hiện nay từ chối trường lạ, nên tên và type chỉ được gửi tới một unit nếu `config_schema` của nó chấp nhận. Sự kiện vẫn mang `zone_id`; web lấy tên zone từ platform.

### 10.2 API

Các route **PROPOSED** trên listener của operator, tất cả có audit; mỗi thao tác ghi tạo hoặc sửa một phiên bản cấu hình công trường **draft**, không bao giờ sửa bản đang chạy:

| Route | Mục đích |
|-------|----------|
| `GET /v1/admin/sites/{site_id}/config` | Các phần đã phê duyệt hiện hành và draft đang mở, kèm phiên bản |
| `POST`, `GET`, `PUT`, `DELETE /v1/admin/sites/{site_id}/zones[/{camera_id}/{zone_id}]` | Tạo, đọc, cập nhật và xóa một zone trong draft |
| `POST`, `GET`, `PUT`, `DELETE /v1/admin/sites/{site_id}/rules[/{rule_id}]` | Tương tự cho một rule |
| `PUT /v1/admin/sites/{site_id}/cameras/{camera_id}`, `PUT .../units/{edge_id}/models` | Các phần camera và gán model |
| `POST /v1/admin/sites/{site_id}/config/validate` | Chạy các kiểm tra ở mục 10.3 trên draft và trả về mọi vấn đề theo từng unit |
| `GET /v1/admin/sites/{site_id}/config/diff?from=&to=` | Khác biệt giữa hai phiên bản, theo từng phần, kèm các điểm làm nổi bật ở mục 10.4 |
| `POST /v1/admin/sites/{site_id}/config/submit`, `.../approve`, `.../refuse` | Gửi draft để phê duyệt; phê duyệt (vai trò người phê duyệt, người phê duyệt không phải tác giả); từ chối kèm lý do |
| `GET /v1/admin/sites/{site_id}/config/versions` | Lịch sử phiên bản kèm tác giả, người phê duyệt, lý do |

`POST /v1/admin/configs` được giữ trong giai đoạn chuyển tiếp (mục 14) và sau đó chỉ giới hạn cho các unit mà phần mềm không nhận được cấu hình đã ghép. Từ bản phát hành platform đầu tiên của thiết kế này, route đó không còn tự kích hoạt một cấu hình: cấu hình được gửi qua đó trở thành một draft cần người thứ hai phê duyệt, với các điểm làm nổi bật của mục 10.4 và 11.3 được tính từ khác biệt với cấu hình hiện tại của unit ở dạng cũ (zone, rule, ngưỡng, thời gian duy trì). Nhờ vậy khoảng hở của mục 2 cũng được đóng trên các unit chạy phần mềm cũ.

### 10.3 Kiểm tra phía server, fail closed

Trước khi một draft có thể được gửi, và một lần nữa trước khi ký, device management kiểm tra cho từng unit đích:

1. `config` đã ghép theo `config_schema` của phần mềm edge đã cài trên unit (và phần mềm đích trong một đợt rollout phần mềm), và `rule_set` như ở mục 8.6. Một unit mà capability manifest bị thiếu hoặc không đọc được thì không qua kiểm tra: không gửi gì tới nó.
2. Hình học zone với cùng các quy tắc như unit (id duy nhất theo từng camera, số điểm tối thiểu, tọa độ 0..1), cộng một phép kiểm tra đa giác đơn (**PROPOSED**: không tự cắt nhau).
3. Tham chiếu: zone của mọi rule tồn tại trên mọi camera của rule; mọi zone và camera được nêu trong alert policy của công trường (nút bấm, ánh xạ thiết bị, lịch) đều tồn tại; một zone đang được rule hoặc policy dùng không thể bị xóa trong cùng một draft nếu không gỡ các chỗ dùng nó.
4. Các kiểm tra năng lực và model ở mục 9.3.

Bất kỳ lỗi nào cũng làm draft bị từ chối kèm liệt kê mọi vấn đề; không có gì hợp lệ một phần được ký. Unit chạy lại các kiểm tra của chính nó trước khi kích hoạt (`edge-config-check`) và giữ phiên bản trước khi thất bại.

### 10.4 Phê duyệt, phiên bản và audit

Một phiên bản cấu hình công trường được phê duyệt như một alert policy: một vai trò người phê duyệt, người phê duyệt không phải là tác giả, kèm lý do được ghi lại. Một lần phê duyệt bao gồm các mục `config` và `rule_set` mà nó tạo ra, và unit chỉ kích hoạt chúng cùng nhau (mục 9.5), nên một zone và rule dùng nó thay đổi cùng nhau. Màn hình phê duyệt làm nổi bật các thay đổi làm yếu cảnh báo:

| Điểm làm nổi bật (tên **PROPOSED**) | Thay đổi |
|--------------------------------------|----------|
| `zone_removed` | Một zone type `danger` hoặc `restricted`, hoặc bất kỳ zone nào được một rule có hành động cảnh báo dùng, bị xóa |
| `zone_shrunk` | Một phần của đa giác cũ của zone như vậy nằm ngoài đa giác mới (phần hiệu của đa giác được tính trên server, theo tọa độ chuẩn hóa) |
| `rule_removed`, `rule_disabled` | Một rule bị xóa, hoặc mất một camera, hoặc zone của nó đổi |
| `threshold_raised`, `persistence_lengthened`, ... | Thay đổi ngưỡng và thời gian ở mục 11.3 |
| `camera_removed` | Một camera có rule rời khỏi unit |
| `model_removed`, `model_sheddable` | Một model mà label của nó được một rule dùng bị xóa hoặc trở thành sheddable |

Mọi phiên bản được giữ cùng các phần, tác giả, người phê duyệt, lý do và điểm làm nổi bật; khác biệt giữa hai phiên bản bất kỳ đều xem được (mục 10.2); mọi thao tác sửa phần, gửi, phê duyệt và từ chối đều được audit (mục 9.4). Ai được phê duyệt là một điểm còn mở.

### 10.5 Trình soạn thảo zone trên web

Một màn hình web cho các operator có quyền cấu hình công trường:

- Hiển thị một frame hiện tại của camera (ảnh chụp từ luồng live hoặc ảnh chụp sự kiện gần nhất, qua cơ chế truy cập video hiện có; không có đường video mới) với các zone của draft được vẽ lên.
- Vẽ và sửa một đa giác bằng cách bấm các điểm; di chuyển và xóa điểm; tọa độ được lưu chuẩn hóa 0..1 theo toàn bộ frame nguồn, như unit mong đợi. Zone không được vượt ra ngoài frame.
- Đặt tên zone (tiếng Việt và tiếng Anh) và chọn type của nó từ danh sách trong catalogue; gắn rule (tạo một rule từ một rule kind, với một form sinh từ parameter schema của module trong capability manifest, và ngưỡng theo từng label).
- Hiển thị các vấn đề kiểm tra từ `POST .../config/validate` cạnh zone hoặc rule liên quan, và các điểm làm nổi bật ở mục 10.4 trước khi gửi.
- Dùng được bằng bàn phím; các type của zone được phân biệt bằng họa tiết và nhãn, không chỉ bằng màu (nguyên tắc của doc 04 mục 9).

### 10.6 Việc ở edge cho quyết định B

Edge xuất các JSON Schema của định dạng cấu hình và alert policy của mình theo từng phiên bản phần mềm vào capability manifest, trước hết là các tệp schema cho các định dạng trên `main` của edge, sau đó mở rộng với các định dạng của thiết kế này. Một parity test giữ chúng khớp với các kiểu Rust mà unit deserialize: mọi ví dụ mà schema chấp nhận đều được `edge-config` chấp nhận và mọi ví dụ bị từ chối đều bị cả hai từ chối.

## 11. Cảnh báo và ngưỡng

### 11.1 Điều gì giữ nguyên

Alert policy giữ nội dung và việc phê duyệt của nó (mục 2). Thứ tự đường cảnh báo ở doc 02 mục 5.1 giữ nguyên: unit quyết định và kích hoạt thiết bị tại chỗ, trước khi sự kiện được publish (EDGE-AL-01, EDGE-AL-02), với mọi rule không có `alarm_after_verification`.

### 11.2 Ngưỡng theo từng label, từng attribute và từng model

Ngưỡng chuyển vào tham số module của từng rule (mục 8.3):

- `thresholds`: một ngưỡng confidence cho mỗi canonical label mà rule dùng (subject và các label khác, ví dụ `person` 0,5, `helmet` 0,4). Hiện nay một ngưỡng áp dụng cho mọi đối tượng của một rule (mục 2).
- `min_confidence` cho mỗi điều kiện attribute (mục 7.4).
- `calibration` (tùy chọn): theo từng model id và label, một ngưỡng thay thế ngưỡng của label đó cho các đối tượng có `model_id` là model ấy, vì confidence của hai model không cùng thang đo.
- Thời gian duy trì và thời gian vẫn là các trường chung: `min_persistence_ms`, `hold_off_ms`, `event_cooldown_ms`.

Ngưỡng là một phần của rule set, nên được kiểm tra theo schema, phê duyệt bởi người thứ hai và ký (mục 8.6); một ngưỡng không còn đổi được mà không có phê duyệt. Unit giải quyết ngưỡng lúc biên dịch; chi phí mỗi frame là một lần tra chỉ số.

### 11.3 Các thay đổi làm yếu cảnh báo

Các màn hình phê duyệt của cấu hình công trường (mục 10.4) và của alert policy làm nổi bật, ngoài danh sách hiện nay:

| Điểm làm nổi bật (tên **PROPOSED**) | Thay đổi |
|--------------------------------------|----------|
| `threshold_raised` | Bất kỳ ngưỡng label, `min_confidence` của attribute hoặc giá trị calibration nào của một rule tăng lên |
| `persistence_lengthened` | `min_persistence_ms` hoặc `hold_off_ms` tăng |
| `cooldown_lengthened` | `event_cooldown_ms`, hoặc `cooldown_per_track_ms` hay `cooldown_per_zone_ms` của policy, tăng |
| `schedule_narrowed` | Một khung lịch của policy bị thu hẹp hoặc bị gỡ cho một rule, camera hoặc zone (hiện nay không được báo) |
| `automatic_stop_shortened` | `automatic_stop_ms` của policy giảm |
| `verification_gate_added` | Một rule có thêm `alarm_after_verification` (mục 11.4) |

Hạ một ngưỡng không được làm nổi bật là làm yếu, nhưng được hiển thị trong phần khác biệt, vì nó có thể làm tăng cảnh báo sai.

### 11.4 Cảnh báo sau khi xác minh (theo từng rule, mặc định tắt)

Một số rule có thể có tỷ lệ cảnh báo sai khiến công trường lờ đi tiếng còi. Với các rule đó, chủ dự án có thể cho phép một rule chỉ kêu sau khi GPU server xác nhận. Đây là một ngoại lệ có chủ đích với P7 và EDGE-AL-01 chỉ cho rule đó, và cần quyết định của chủ dự án.

| Mục | Thiết kế (**PROPOSED**) |
|-----|--------------------------|
| Tùy chọn | Các trường chung của rule `alarm_after_verification` (mặc định `false`) và `verification_timeout_ms` (mặc định 10000, khoảng 2000 đến 30000). Chỉ được phép với `verification_list` true, một mã mà verifier đang active xử lý (mục 6.7), và phần mềm xử lý `verification_result` (mục 6.6). |
| Trên unit | Khi sự kiện mở và policy chọn một hành động khác `none`, alert controller chưa kích hoạt thiết bị; nó publish sự kiện ở trạng thái `pending` và bắt đầu timeout. Nó đặt `alert.held_for_verification` là true trong bản revision đó (mục 5.2). |
| Đường kết quả | Verification service đăng kết quả lên event service (như hiện nay); với sự kiện có `alert.held_for_verification` là true, event service sau đó gửi `Command` với `cmd` = `verification_result`, `event_id`, `verification` = `confirmed` hoặc `rejected` trên topic lệnh của unit, cùng đường với `alert_ack`. Trên unit, edge-agent chuyển nó tới alert controller trong edge-guard dưới dạng `FromAgent.verification_result` (mục 5.6). |
| Confirmed | Unit kích hoạt; `alert.raised` true, `alert.released_by` = `verification`. |
| Rejected | Unit không kích hoạt; `alert.raised` false, `alert.suppressed_by` = `verification_rejected`. Sự kiện vẫn còn, kèm bằng chứng. |
| Timeout, uplink mất, GPU server mất, kết quả không rõ | Unit kích hoạt khi hết timeout; `alert.released_by` = `verification_timeout`. Báo động bị trễ, không bao giờ mất: chỉ một `rejected` tường minh mới chặn nó. Một kết quả đến sau timeout không dừng được báo động (operator có thể xác nhận nó). |
| Độ trễ thêm | Thời gian từ lúc sự kiện mở đến lúc báo động tăng thêm vòng đi về unit, broker, event service, hàng đợi xác minh, model worker, event service, broker, unit: ít nhất bằng thời gian xử lý một mục xác minh ở doc 05 mục 8 cộng hai chặng broker, bị chặn bởi `verification_timeout_ms`. Nó được đo trong thí điểm trước khi bất kỳ rule nào dùng tùy chọn này. |
| Đánh đổi an toàn | Mọi vi phạm thật của một rule như vậy đều báo động muộn, tối đa bằng timeout; một verifier từ chối sai (âm tính giả) làm im một vi phạm thật tại công trường. Chỉ khuyến nghị cho các rule mà mối nguy không tức thời (ví dụ thiết bị bảo hộ), không bao giờ cho vùng nguy hiểm, khoảng cách người đến máy, lửa hoặc khói. Bật tùy chọn này được làm nổi bật là `verification_gate_added`. |
| Hợp đồng | `Alert.released_by` (9) và `Alert.held_for_verification` (10), `Command.verification` (6), giá trị `suppressed_by` `verification_rejected` (mục 5.2); IPC `FromAgent.verification_result` và các trường 9 và 10 của `AlertRecord` (mục 5.6). |

### 11.5 Phản hồi về cảnh báo sai

- **Đánh dấu.** Trong chi tiết sự kiện và danh sách sự kiện, một giám sát viên hoặc người dùng HSE đánh dấu một sự kiện là `false_alarm` hoặc `true_alarm`, kèm lý do tùy chọn từ catalogue (`review_reasons`). Event service lưu dấu cùng người dùng và thời gian, audit nó, và publish một bản sửa đổi của sự kiện kèm `review` (trường 20), để SDK và consumer bên ngoài thấy. Một dấu về sau thay thế dấu trước; mọi dấu đều ở lại trong audit log.
- **Tỷ lệ.** Route thống kê cảnh báo sai có thêm các dấu của operator làm nguồn thứ hai cạnh kết quả xác minh, theo từng rule kind, camera, zone, subject label, attribute, rule module và model, trên một cửa sổ trượt; hai nguồn được báo riêng và báo gộp, vì xác minh chỉ bao phủ các rule được xác minh (doc 05 mục 8).
- **Đề xuất, không bao giờ tự động.** Một job tinh chỉnh tính, theo từng rule và camera, một thay đổi ngưỡng hoặc thời gian duy trì được đề xuất khi tỷ lệ cảnh báo sai vượt một mục tiêu (**PROPOSED**, cần đặt) và có đủ sự kiện được đánh dấu (**PROPOSED** tối thiểu 30). Nó ghi một **đề xuất** kèm bằng chứng (các tỷ lệ, sự kiện mẫu), hiển thị trong màn hình ngưỡng; một operator có thể biến nó thành một draft cấu hình công trường (tác giả = operator đó), sau đó cần người thứ hai phê duyệt với các điểm làm nổi bật thông thường. Platform không bao giờ tự đổi một ngưỡng (N7).

### 11.6 Màn hình web cho alert policy và ngưỡng

Một màn hình web cho operator và người phê duyệt:

- Hiển thị alert policy của công trường (hành động theo từng rule kind và severity với tên trong catalogue, ánh xạ thiết bị, lịch, cooldown, dừng tự động) và ngưỡng, thời gian duy trì và tùy chọn xác minh của mọi rule, đặt cạnh nhau.
- Việc sửa tạo các draft qua route policy hiện có và các route cấu hình công trường (mục 10.2); việc phê duyệt diễn ra trên cùng màn hình cho vai trò người phê duyệt.
- **Xem trước trước khi gửi:** phần khác biệt kèm các điểm làm nổi bật ở mục 10.4 và 11.3; các camera, zone và thiết bị bị ảnh hưởng; với mỗi rule bị đổi, số sự kiện và tỷ lệ cảnh báo sai của nó trong 30 ngày gần nhất; và, với một thay đổi ngưỡng, số sự kiện trong quá khứ có confidence của subject lúc sự kiện bắt đầu thấp hơn ngưỡng mới (tính từ các detection đã lưu theo `track_id` và `ts_start`; **PROPOSED**, giới hạn trong 30 ngày gần nhất và một số sự kiện tối đa).
- Hiển thị các đề xuất đang mở từ job tinh chỉnh (mục 11.5) kèm bằng chứng của chúng.

## 12. Tác động lên dữ liệu và lưu trữ

| Store | Thay đổi |
|-------|----------|
| Hypertable detections | Các cột do store writer điền từ payload: `model_ids text[]`, `labels text[]`, `attributes text[]` (`key=value`), mỗi cột có một index GIN như `flags`. Các byte payload không đổi. Các dòng hiện có có mảng rỗng; không backfill. Thời hạn lưu giữ và nén không đổi. |
| Truy vấn detection đã lưu | Bộ lọc theo `model_id`, `label` và `attribute` (các trường 11 đến 13); bộ lọc `cls` cũ vẫn còn. Các tìm kiếm như "mọi frame có một người gần một máy xúc trên camera X" trở thành bộ lọc label cộng bộ lọc flag. |
| Sự kiện | Các cột `models jsonb` (các cặp model id và phiên bản), `rule_module text`, `subject_attributes text[]`, các cột review (`review_verdict`, `review_by`, `review_ts`, `review_reason`); danh sách sự kiện lọc theo rule module, label của subject và attribute (**PROPOSED**). Thống kê cảnh báo sai theo từng rule (doc 05 mục 8) được tách theo từng nguồn (xác minh, operator), module, label, attribute và model. |
| Device management | Các bảng ở mục 6.1, `model_packages`, `rule_set_versions`, các phần và phiên bản cấu hình công trường (mục 10), bản phản chiếu verification registry (mục 6.7), các đề xuất tinh chỉnh (mục 11.5), thay đổi khóa assignment (mục 9.2). |
| Edge | Ổ đĩa cho các engine thêm (phiên bản đang chạy và phiên bản trước của mỗi model); bộ nhớ cho mỗi engine được nạp. Cả hai đi vào benchmark và ngân sách tài nguyên của doc 11 mục 11. |
| Kích thước | S_det tăng theo `model_id`, `label`, attribute và (hiếm) `merged_model_ids` trên mỗi đối tượng, cần đo cùng phần còn lại của S_det. |

## 13. Bảo mật

- **Chỉ package có chữ ký.** Model, catalogue, cấu hình và rule set là các envelope có chữ ký, được unit xác minh bằng trust store trước khi dùng, với quy tắc sequence của doc 15 mục 5.6. Các tệp engine được kiểm tra theo SHA-256 và kích thước trong payload `model` có chữ ký trước khi nạp. Capability manifest được bao bởi software manifest có chữ ký.
- **Không có mã từ cấu hình.** Một rule set là dữ liệu: module id lấy từ một danh sách biên dịch sẵn trong phần mềm, tham số được kiểm tra theo schema. Không có ngôn ngữ biểu thức, không có script và không có đường dẫn thư viện trong bất kỳ package nào. Thư viện shim TensorRT là một phần của software package, không phải của model package; các tệp engine phải được build không có plugin TensorRT tùy biến, và unit từ chối nạp một engine cần plugin không được build vào shim (**PROPOSED**; kiểm tra lúc build engine và lúc nạp).
- **Engine chỉ từ pipeline của công ty.** Engine được build bởi job build của công ty trên lớp phần cứng đích và được đăng ký kèm bản ghi build của nó; nhóm model bàn giao model nguồn, không phải engine.
- **Kiểm tra theo hướng fail closed.** Bất kỳ kiểm tra nào thất bại (chữ ký, hash, schema, năng lực, giải quyết label, module không biết, nạp engine) đều giữ mục đang chạy trước đó và phát một alarm; không bao giờ chạy một cấu hình hay rule set hợp lệ một phần, hay một model không có class map.
- **Chi phí bị chặn.** Các giới hạn của schema chặn số lượng và thời gian; trạng thái module theo từng camera được định cỡ lúc biên dịch; một rule set vượt giới hạn kích thước bị từ chối.
- **Quy tắc hai người.** Cấu hình công trường (zone, rule, ngưỡng), rule set và catalogue cần một người phê duyệt không phải tác giả, như alert policy; các thay đổi làm yếu cảnh báo được làm nổi bật. Rollout model theo staged rollout với các giai đoạn quan sát.
- **Lệnh xác minh.** `verification_result` chỉ đến topic lệnh riêng của unit, idempotent theo `event_id`, bị bỏ sau khi hết expiry, và chỉ có thể nhả hoặc giữ báo động của một rule có `alarm_after_verification`; một lệnh bị thiếu hoặc trông như giả mạo không bao giờ chặn báo động, vì chỉ một `rejected` hợp lệ mới chặn và timeout luôn kích hoạt.
- **Dữ liệu cá nhân trong attribute.** Các attribute được đánh dấu là dữ liệu cá nhân bị hạn chế theo vai trò (mục 7.5).

## 14. Chuyển đổi

**Các unit phase 1 tiếp tục chạy.** Phần mềm edge mới chấp nhận cả hai dạng:

- Đối tượng `model` cũ được đọc như một danh sách `models` có một mục với `model_id` là `default`, `primary` true, accelerator lấy từ `tensorrt.dla_core` của Orin (hoặc `gpu`), `max_batch` và `batch_wait_ms` lấy từ khối `tensorrt` của Orin, không có `f_inf` (nên mọi camera giữ `cameras[].f_inf` riêng của nó), không có `f_inf_floor` (nên áp dụng `unit.f_inf_floor`), `sheddable` false, và danh sách camera gồm mọi camera. `cameras[].f_inf`, `cameras[].shedding_priority` và `unit.f_inf_floor` giữ nguyên ý nghĩa và giá trị, nên một cấu hình phase 1 có tốc độ khác nhau theo camera vẫn chạy như trước (N3). Một cấu hình có cả `model` và `models` bị từ chối. Với một model thì không có gì để gộp; bước gộp cho các đối tượng đi qua và join không chờ model nào khác.
- Một rule cũ (không có trường `module`) được biên dịch thành `equipment` v1 khi `required_equipment` không rỗng, nếu không thì thành `zone_presence` v1 khi có `zone_id`, với `subject_label` là `person` và các label bằng tên class của model mặc định (catalogue phiên bản 1 ánh xạ chúng một-một). Hành vi của nó không đổi; các test hiện có chứng minh điều đó.
- Khi không có package `label_catalogue`, unit dùng ánh xạ đồng nhất của model mặc định và không gửi trường `label`.
- Device management chỉ ghi các dạng mới cho các unit mà capability manifest của chúng khai báo chúng (mục 6.6).
- **Cấu hình công trường.** Cấu hình hiện tại của mỗi unit được nhập một lần thành các phần (mục 10.1): zone lấy `zone_id` làm tên tạm và type `other` cho đến khi một operator đặt tên; phiên bản được nhập được ghi là đã phê duyệt bởi việc nhập kèm một bản ghi audit, và mọi thay đổi về sau đều đi qua draft và phê duyệt. `POST /v1/admin/configs` được giữ cho các unit chạy phần mềm cũ, với việc phê duyệt hai người của mục 10.2.
- **Xác minh.** Danh sách `RULES` hiện tại của verification service trở thành mục registry đầu tiên của verifier; các rule có `verification_list` true nhưng mã không có trong danh sách được báo cho operator trước khi registry được áp dụng.

## 15. Tác động lên SDK

SDK nhận các thay đổi dưới đây trong bản phát hành minor kế tiếp, tất cả theo hướng bổ sung; các ứng dụng build trên bản phát hành trước vẫn chạy không cần đổi (mục 5.3).

| Khu vực | Thay đổi |
|---------|----------------------|
| Kiểu sinh ra | Mọi trường và bản tin ở mục 5.2, trong Go và TypeScript, từ các tệp `.proto` đã cập nhật. |
| Giá trị có kiểu | `modelId`, `label`, `attributes`, `mergedModelIds` trên các detected object; `models`, `ruleModule`, `subjectAttributes`, `review` trên sự kiện; `releasedBy` trên alert; health theo từng model. Overlay buffer chuyển chúng đi cùng từng đối tượng. |
| Bộ đọc catalogue | Một bộ đọc thuần trên một tài liệu catalogue mà ứng dụng đã lấy và truyền vào (SDK vẫn không gửi HTTP request nào, [13](13-sdk-design.md) mục 1.2): tên (tiếng Việt và tiếng Anh), màu và icon cho một label, một cặp `(modelId, cls)`, một mã rule kind, một khóa và giá trị attribute, và một lý do review; với cách rơi về mã thô cho mọi thứ không có trong tài liệu. Cùng câu trả lời trong TypeScript và Go, được kiểm tra bằng vector `label-catalogue-v1`. |
| Bộ lọc | Các request detection đã lưu nhận `modelIds`, `labels` và `attributes` và lọc lại ở phía client khi server bỏ qua chúng; các helper sự kiện lọc theo rule kind, label và attribute. |
| Conformance | Các vector ở mục 5.5, chạy bởi cả hai SDK. |
| Không nằm trong SDK | Các lệnh (`verification_result`, `alert_ack`) nằm giữa platform và các unit; SDK chỉ decode kiểu sinh ra. Đánh dấu cảnh báo sai là một API của platform, không phải một lời gọi SDK. |
| Phát hành | Changelog, và hướng dẫn tích hợp và kiểm thử (tiếng Việt và tiếng Anh) được cập nhật với lệnh và đầu ra thật và đính kèm vào bản phát hành, như mọi bản phát hành SDK. |

## Các điểm còn mở

- Mọi giá trị đánh dấu PROPOSED ở trên, nhất là `merge_wait_ms`, `merge.iou_min`, quy tắc tốc độ, các giới hạn về rule, label và track, `min_box_height`, `classify_every_ms`, `verification_timeout_ms`, các tên điểm làm nổi bật, và ngữ nghĩa của các module mới.
- C_edge theo từng lớp phần cứng và tổ hợp model, cần benchmark của Orin trên module.
- Có cần một GPU arbiter giữa các model hay không (mục 4.2), dựa trên phép đo.
- Độ trễ đầu-cuối của việc xác minh (mục 11.4), cần đo trong thí điểm trước khi có thể bật tùy chọn này.
- Tỷ lệ cảnh báo sai mục tiêu và số sự kiện được đánh dấu tối thiểu cho các đề xuất tinh chỉnh (mục 11.5).
- Phiên bản cấu hình vẫn chưa nằm trong health (tài liệu 15, mục 8, điểm 4); thiết kế này chỉ thêm phiên bản rule set và catalogue. Khi cấu hình nay đã được phê duyệt, nên thêm trường này.

## Tài liệu liên quan

- [00. Tổng quan giải pháp](00-solution-overview.md), nguyên tắc P7
- [02. Edge AI unit](02-edge-ai-unit.md), mục 2.1, 5, 6.1, 10 và 11
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md), mục 3, 4, 5, 6, 9 và 11
- [05. Luồng burned-in và GPU server](05-burned-in-streams-and-gpu-server.md), mục 8
- [06. Giao diện tích hợp](06-integration-interfaces.md), mục 5
- [11. Giải pháp Edge AI](11-edge-ai-solution.md), mục 10, 11 và 17; EDGE-AL-01 đến EDGE-AL-11
- [12. Đặc tả giao diện cho consumer](12-consumer-interface-specification.md), mục 7, 8 và 15
- [13. Thiết kế SDK](13-sdk-design.md), mục 1.2, 3.5 và 7
- [15. Hợp đồng giữa edge và platform](15-edge-platform-contracts.md), mục 5 và 8
