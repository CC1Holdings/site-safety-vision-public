# Site Safety Vision: kiến trúc giải pháp

> **Lưu ý.** Kho này là một phần được công bố của một bộ kiến trúc nội bộ. Kho chứa các tài liệu thiết kế và hợp đồng bản tin có thể chia sẻ. Các tài liệu về vận hành bảo mật, năng lực và định cỡ, cấu hình trung tâm dữ liệu, ngân sách, kế hoạch và các quyết định nội bộ không nằm trong kho này, và các tham chiếu tới chúng đã được gỡ bỏ. Tên host, đường dẫn repository và scope của package được thay bằng giá trị giữ chỗ như `example.com` ở những nơi cần một giá trị, còn quy mô triển khai và hãng thiết bị được nêu ở mức khái quát. Ở những chỗ văn bản nhắc đến đặc tả bảo mật, đặc tả API, đặc tả giao diện hoặc báo cáo đo, đó là các tài liệu riêng không nằm trong phần công bố này.

## Dự án là gì

Site Safety Vision là kiến trúc giải pháp cho hệ thống giám sát an toàn lao động bằng AI tại các công trường xây dựng. Kiến trúc mô tả cách phát hiện vi phạm các quy tắc an toàn (ví dụ không đội mũ bảo hộ, không đeo dây an toàn, hoặc đi vào vùng cấm) ngay tại công trường, cách cảnh báo người tại công trường theo thời gian thực, và cách video live và video đã ghi của các công trường, kèm bbox phát hiện, đến được web frontend và các hệ thống khác. Kho chứa tài liệu và các tệp hợp đồng bản tin (`proto/`), không chứa mã triển khai.

## Giải pháp trong một đoạn

Mỗi công trường có các camera IP, thường nối qua một đầu ghi hình của công trường (NVR), và một Edge AI unit (thiết bị AI tại công trường). Đầu ghi hình của công trường gửi video của mọi camera về hệ thống quản lý video (VMS) ở trung tâm dữ liệu, nơi ghi lại và phát video live cũng như playback. Edge AI unit không chuyển tiếp video: nó lấy các sub-stream của camera trên mạng công trường để phát hiện, chạy phát hiện một lần cho mỗi camera, và giữ ring buffer luồng chính tại công trường để cắt clip bằng chứng. Khi một quy tắc bị vi phạm, chính Edge AI unit kích hoạt ngay còi báo động, đèn chớp hoặc loa tại công trường, theo chính sách cảnh báo được cấu hình tập trung và lưu trên Edge AI unit, nên cảnh báo không phụ thuộc vào kết nối internet của công trường hay trung tâm dữ liệu. Edge AI unit gửi phát hiện, sự kiện vi phạm, health, ánh xạ thời gian và bằng chứng tới nền tảng sự kiện và metadata qua message broker (MQTT 5) và HTTPS. Ánh xạ thời gian giúp mỗi người xem khớp phát hiện với từng frame video. Viewer client tự vẽ bbox lên video và chuyển sang ước lượng độ trễ phía client, hiển thị ở trạng thái suy giảm, khi không có ánh xạ nào đáng tin. GPU server là tùy chọn và chỉ dùng cho công việc phụ thuộc vào số camera hoặc số sự kiện, không bao giờ phụ thuộc vào số người xem: xác minh giai đoạn hai các vi phạm bị gắn cờ, và một số luồng burned-in có giới hạn (bbox vẽ vào điểm ảnh) cho các consumer không thể tự vẽ overlay. Vì vậy chi phí tăng theo số camera, không tăng theo số người xem.

## Hướng dẫn đọc

| Câu hỏi | Đọc | Nội dung |
|---------|-----|----------|
| Toàn bộ hệ thống là gì và các phần nối với nhau thế nào? | [00](00-solution-overview.md), sau đó [16](16-architecture-overview.md) | 00: bài toán, nguyên tắc, các khối xây dựng và các luồng chính. 16: sáu hệ thống, các khối xây dựng, các luồng chính, từ phase 1 sang phase 2, xử lý sự cố. |
| Yêu cầu và giả định là gì? | [01](01-requirements-and-assumptions.md) | Người dùng, yêu cầu chức năng và chất lượng, phạm vi, giả định, ký hiệu định cỡ, thuật ngữ. |
| Video đi từ camera đến người xem như thế nào, và bbox khớp với video ra sao? | [19](19-nvr-ingest-and-time-sync.md) | NVR của công trường gửi toàn bộ video về VMS bằng GB28181; vendor profile; ánh xạ thời gian bằng anchor keyframe thay cho timestamp do edge chèn. |
| Edge AI unit làm gì và phát hiện được tạo ra thế nào? | [02](02-edge-ai-unit.md), [11](11-edge-ai-solution.md) | 02: pipeline tại công trường, cảnh báo tại công trường, thời điểm ghi hình, bằng chứng, store-and-forward. 11: các module, trình tự và bài kiểm tra nghiệm thu phục vụ việc build. |
| Phát hiện đến màn hình và khớp với video thế nào? | [04](04-detection-metadata-and-overlay.md) | Topic, hợp đồng bản tin, đồng bộ và vẽ overlay. |
| Hợp đồng nào ràng buộc edge và platform? | [15](15-edge-platform-contracts.md) | Last-will, upload bằng chứng, các mục quản lý thiết bị có chữ ký, profile chứng chỉ thiết bị, conformance vector. |
| Model, label và rule được cấu hình thế nào? | [18](18-modular-models-labels-rules.md) | Nhiều model trên mỗi unit, catalogue label, rule module, cấu hình công trường, cảnh báo và ngưỡng. |
| Khi nào dùng GPU server? | [05](05-burned-in-streams-and-gpu-server.md) | Xác minh giai đoạn hai và luồng burned-in. |
| Các hệ thống khác và SDK kết nối thế nào? | [06](06-integration-interfaces.md), [12](12-consumer-interface-specification.md), [13](13-sdk-design.md) | 06: hồ sơ consumer, truy cập stream, chuyển giao sự kiện. 12: endpoint, MQTT 5, topic, tham chiếu bản tin cho người xây dựng SDK. 13: thiết kế các SDK cho consumer. |

Thứ tự đọc khuyến nghị: 16, rồi 19, rồi 02, rồi 04.

Ở những chỗ tài liệu 02, 11 và 16 mô tả Edge AI unit chuyển tiếp video camera kèm SEI thời điểm ghi hình, tài liệu 19 là thiết kế mới hơn và được áp dụng: ở công trường có NVR, NVR gửi video và phần relay của edge được tắt.

## Tài liệu

Số tài liệu theo bộ tài liệu nội bộ; những số còn thiếu thuộc về các tài liệu không nằm trong phần công bố này.

| Số | Tiêu đề | Nội dung |
|----|---------|----------|
| 00 | [00. Tổng quan giải pháp](00-solution-overview.md) | Bài toán, nguyên tắc, các khối xây dựng, các luồng chính (kể cả cảnh báo thời gian thực tại công trường), khả năng mở rộng và xử lý sự cố ở mức giải pháp. |
| 01 | [01. Yêu cầu và giả định](01-requirements-and-assumptions.md) | Người dùng, yêu cầu chức năng và chất lượng, phạm vi, giả định, tham số định cỡ, ràng buộc, thuật ngữ. |
| 02 | [02. Edge AI unit](02-edge-ai-unit.md) | Pipeline tại công trường, cảnh báo và thiết bị cảnh báo tại công trường, thời điểm ghi hình, cân nhắc phần cứng, sự kiện và bằng chứng, store-and-forward, health, quản lý từ xa, các chế độ lỗi. |
| 04 | [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md) | Bố cục topic, hợp đồng bản tin phát hiện, sự kiện và health, quản lý phiên bản schema, đường đi và kho metadata, đồng bộ và vẽ overlay, overlay khi playback. |
| 05 | [05. Luồng burned-in và GPU server](05-burned-in-streams-and-gpu-server.md) | Các việc của GPU server, pipeline của overlay renderer, vòng đời theo yêu cầu và giới hạn, mô hình chi phí, kế hoạch benchmark, dịch vụ xác minh, chia sẻ tài nguyên. |
| 06 | [06. Giao diện tích hợp](06-integration-interfaces.md) | Hồ sơ consumer, luồng truy cập stream, bề mặt giao diện logic, các trường hợp lỗi, metadata feed, chuyển giao sự kiện, hạn mức, onboarding consumer bên ngoài. |
| 11 | [11. Giải pháp Edge AI](11-edge-ai-solution.md) | Thiết kế Edge AI unit phục vụ việc build: phạm vi, giao diện, module, trình tự xử lý từng frame, đầu ra, máy trạng thái, cảnh báo tại công trường, cấu hình, giới hạn tài nguyên, hành vi khi lỗi, bài kiểm tra nghiệm thu. |
| 12 | [12. Đặc tả giao diện cho consumer](12-consumer-interface-specification.md) | Phía consumer của đường metadata cho người xây dựng SDK: endpoint, kết nối MQTT 5, mô hình token, topic, mã hóa Protocol Buffers, tham chiếu bản tin, phát hiện khoảng trống và yêu cầu đọc phát hiện đã lưu, lỗi và kết nối lại, giới hạn, danh mục kiểm tra tuân thủ. |
| 13 | [13. Thiết kế SDK](13-sdk-design.md) | Thiết kế các SDK cho consumer bằng TypeScript (trình duyệt và Node.js) và Go, và của bộ giả lập: API công khai, thành phần bên trong, máy trạng thái, mô hình lỗi, quy tắc bảo mật, chiến lược kiểm thử, các quyết định thiết kế. Bản thân mã SDK không nằm trong kho này. |
| 15 | [15. Hợp đồng giữa edge và platform](15-edge-platform-contracts.md) | Các hợp đồng giữa Edge AI unit và các dịch vụ trung tâm: last-will trên topic health, upload bằng chứng, pull quản lý thiết bị với envelope có chữ ký và chống replay, profile chứng chỉ thiết bị, conformance test vector. |
| 16 | [16. Tổng quan kiến trúc](16-architecture-overview.md) | Toàn bộ kiến trúc ở mức vai trò: bài toán, sáu hệ thống, các khối xây dựng và kết nối giữa chúng, kết nối camera ở phase 1, các luồng chính, từ phase 1 sang phase 2, và cách hệ thống tiếp tục chạy khi có sự cố. |
| 18 | [18. Modular models, labels và rules](18-modular-models-labels-rules.md) | Nhiều model trên mỗi Edge AI unit với việc gộp phát hiện trùng ở edge, catalogue cấp hệ thống cho label, rule kind và label attribute, rule module với parameter schema và capability manifest cho mỗi bản phần mềm edge, cấu hình công trường theo từng phần với trình soạn thảo zone trên web và phê duyệt hai người, ngưỡng cảnh báo, phản hồi cảnh báo sai và tùy chọn cảnh báo sau khi xác minh. |
| 19 | [19. Ingest từ NVR qua GB28181 và đồng bộ thời gian khi không có SEI của edge](19-nvr-ingest-and-time-sync.md) | NVR của công trường gửi mọi camera về VMS qua GB28181; cách giữ bbox khớp với frame bằng ánh xạ thời gian theo từng stream với anchor là fingerprint của keyframe; vendor profile, bước kiểm tra commissioning và các phép đo cần làm trên NVR thật. |
| - | [Các tệp hợp đồng bản tin](../../proto/sitesafety/v1/) | Các tệp Protocol Buffers (proto3), package `sitesafety.v1`, cho các bản tin phát hiện, sự kiện, health, lệnh, log của edge và truy vấn phát hiện đã lưu của tài liệu 04 và tài liệu 12. |

## Ngôn ngữ

Bản tiếng Anh nằm trong `docs/en/` với cùng tên tệp. Bắt đầu từ [README.md](../../README.md).

## Giấy phép

Các tài liệu và sơ đồ trong kho này được cấp phép theo [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Toàn văn điều khoản nằm trong [LICENSE](../../LICENSE). Chủ sở hữu bản quyền: CC1 Holdings. Các tệp proto trong `proto/` được phát hành theo cùng giấy phép.
