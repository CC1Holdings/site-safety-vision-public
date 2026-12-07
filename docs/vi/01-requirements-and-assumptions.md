# 01. Yêu cầu và giả định

## Mục đích

Tài liệu này nêu những gì giải pháp phải làm, các chất lượng phải đạt, phạm vi và ngoài phạm vi, cùng những giả định chưa được xác nhận. Tài liệu cũng định nghĩa các tham số định cỡ dùng xuyên suốt bộ tài liệu và các tên vai trò dùng cho các khối xây dựng. Các yêu cầu được đánh số (FR-n, QR-n, A-n, C-n) để các tài liệu chi tiết, kiểm thử và quyết định có thể tham chiếu. Số thứ tự ổn định: mục mới được thêm vào cuối, không chèn vào giữa.

## 1. Các bên liên quan và người dùng

Các hàng và ví dụ đánh dấu "ví dụ, cần xác nhận" chỉ mang tính minh họa. Chủ dự án xác nhận các vai trò và hệ thống thực tế.

| Bên liên quan hoặc người dùng | Mối quan tâm | Cách dùng chính của giải pháp |
|-------------------------------|--------------|-------------------------------|
| Cán bộ an toàn công trường | Dừng nhanh công việc không an toàn | Nghe và thấy cảnh báo tại công trường, báo nhận cảnh báo, xem video live có bbox, nhận thông báo vi phạm, rà soát và đóng sự kiện. |
| Giám sát công trường | Kiểm soát công việc tại công trường | Nhận các cảnh báo tại công trường được chuyển cấp, báo nhận cảnh báo trong ứng dụng, xem video live của khu vực mình phụ trách. |
| Quản lý công trường | Hiệu quả an toàn của công trường | Xem video live của công trường mình, rà soát sự kiện và bằng chứng của công trường mình, xem tỷ lệ cảnh báo sai của công trường mình. |
| Nhóm HSE trung tâm (an toàn, sức khỏe và môi trường) (ví dụ, cần xác nhận) | An toàn trên tất cả công trường, báo cáo, điều tra | Tìm kiếm sự kiện trên nhiều công trường, xem lại bản ghi có overlay, xuất bằng chứng. |
| Ban lãnh đạo công ty | Rủi ro, chi phí | Đọc báo cáo; thỉnh thoảng có thể xem video live. |
| Nhóm CNTT và vận hành | Vận hành nền tảng | Giám sát Edge AI unit (thiết bị AI tại công trường), Site alert device (thiết bị cảnh báo tại công trường: còi, đèn chớp, loa), Site uplink (đường truyền Internet của công trường) và các dịch vụ tại trung tâm; lập lịch các lần kiểm tra cảnh báo định kỳ trong chính sách cảnh báo và rà soát kết quả; quản lý người dùng, camera (thiết bị ghi hình tại công trường) và năng lực hệ thống. |
| Nhóm AI và model | Chất lượng phát hiện và cảnh báo | Rà soát các sự kiện đã xác nhận và bị bác bỏ, tinh chỉnh quy tắc, chính sách cảnh báo và model trên edge và trên GPU server. |
| Chủ sở hữu các hệ thống khác (External consumer, hệ thống bên ngoài tiêu thụ video và metadata) | Tái sử dụng video và bản tin phát hiện | Nhận video và/hoặc metadata. Ví dụ, cần xác nhận: màn hình tổng hợp tại công trường, hệ thống quản lý dự án, hệ thống báo cáo của khách hàng. |
| Bộ phận pháp lý và bảo vệ dữ liệu | Tuân thủ quy định về bảo vệ dữ liệu cá nhân | Phê duyệt thời gian lưu giữ, quy tắc truy cập và việc chia sẻ với các bên ngoài công ty. |
| Công nhân tại công trường | An toàn của chính mình, quyền riêng tư, đối xử công bằng | Được cảnh báo bởi Site alert device; bị ghi hình, và dữ liệu cá nhân của họ phải được xử lý hợp pháp. Không phải người dùng của ứng dụng. |

## 2. Yêu cầu chức năng

### Video live và overlay

- **FR-1** Viewer client (ứng dụng xem trên trình duyệt) phải hiển thị video live của mọi camera mà người dùng được phép xem.
- **FR-2** Viewer client phải vẽ bbox, nhãn lớp đối tượng và cờ vi phạm lên video live, dựa trên các bản tin phát hiện do Edge AI unit tạo ra.
- **FR-3** Người dùng phải có thể bật và tắt overlay, và lọc overlay (ví dụ chỉ hiển thị các đối tượng có cờ vi phạm).
- **FR-4** Viewer client phải hiển thị nhiều camera cùng lúc (dạng grid). Số lượng tối đa trên mỗi màn hình cần xác nhận với người dùng. Mỗi ô được tính là một luồng xem trong V.
- **FR-5** Khi các bản tin phát hiện của một camera ngừng đến, Viewer client phải ẩn bbox sau một thời gian hết hạn dữ liệu (staleness timeout) và hiển thị rằng bản tin phát hiện không còn cập nhật.
- **FR-6** Viewer client phải hiển thị trạng thái của từng camera: live, offline, hoặc live nhưng không có bản tin phát hiện.

### Ghi hình và playback

- **FR-7** Recorder (hệ thống VMS ghi hình tại trung tâm) phải ghi hình liên tục mọi camera, không vẽ bbox trong video, trong suốt thời gian lưu giữ R_video, và cung cấp timeline của bản ghi theo giờ thực (wall-clock) để playback.
- **FR-8** Metadata phát hiện phải được lưu theo từng camera, đánh chỉ mục theo thời điểm ghi hình, trong suốt thời gian lưu giữ R_meta.
- **FR-9** Viewer client phải playback video đã ghi theo camera và khoảng thời gian, vẽ bbox đã lưu lên video, khớp theo thời điểm ghi hình, với cùng các điều khiển bật/tắt và lọc như khi xem live.
- **FR-10** Video, bản tin phát hiện và sự kiện được giữ lại tại edge trong thời gian mất kết nối uplink phải được gửi về trung tâm sau khi uplink khôi phục và được đặt đúng vào thời điểm ghi hình gốc. Các bản tin phát hiện được đệm chỉ được chuyển tới Metadata store (kho lưu metadata), qua một topic backfill riêng mà các client live không subscribe (tài liệu 04). Video live được nối lại trước backfill.

### Sự kiện vi phạm và bằng chứng

- **FR-11** Edge AI unit phải tạo sự kiện vi phạm theo các quy tắc đã cấu hình (ví dụ không đội mũ bảo hộ, không đeo dây an toàn, đi vào vùng cấm), mỗi sự kiện gồm quy tắc, mức độ nghiêm trọng, thời điểm bắt đầu và kết thúc, các đối tượng được theo dõi và, nếu có cảnh báo được kích hoạt, bản ghi cảnh báo.
- **FR-12** Edge AI unit phải upload lên Event service (dịch vụ quản lý sự kiện vi phạm) một snapshot và một clip bằng chứng sạch cho mỗi sự kiện; Event service gắn chúng vào sự kiện. Nếu việc upload clip thất bại vĩnh viễn, Event service có thể cắt khoảng thời gian đó từ Recorder.
- **FR-13** Event service phải thông báo cho những người phụ trách công trường về các sự kiện mới và chuyển cấp các cảnh báo tại công trường lên giám sát công trường. Kênh thông báo và quy tắc định tuyến cần xác nhận.
- **FR-14** Đối với các quy tắc mức độ nghiêm trọng cao, Verification service (dịch vụ xác minh trên GPU server) phải xác nhận hoặc bác bỏ từng sự kiện được gắn cờ, dùng clip và snapshot do edge upload, và chỉ dùng Recorder làm nguồn dự phòng để lấy thêm ngữ cảnh. Mỗi sự kiện phải hiển thị trạng thái xác minh: pending, confirmed, rejected, hoặc not_required đối với các quy tắc không gửi đi xác minh.
- **FR-15** Người dùng phải có thể tìm kiếm sự kiện theo công trường, camera, quy tắc, mức độ nghiêm trọng, trạng thái xác minh, trạng thái cảnh báo và thời gian, và mở bằng chứng của sự kiện kèm overlay.
- **FR-16** Người dùng phải có thể xuất bằng chứng của một sự kiện (clip, snapshot, bản ghi sự kiện) phục vụ điều tra.

### Giao diện cho các hệ thống khác

- **FR-17** External consumer phải có thể nhận video live sạch của các camera được phép.
- **FR-18** External consumer phải có thể nhận metadata phát hiện và sự kiện vi phạm của các camera được phép dưới dạng một feed, theo định dạng bản tin đã được tài liệu hóa.
- **FR-19** External consumer không thể vẽ overlay phải có thể nhận luồng burned-in (bbox vẽ sẵn vào hình) của một camera được phép, tuân theo giới hạn K.
- **FR-20** Yêu cầu một luồng burned-in vượt quá giới hạn K phải bị từ chối kèm thông báo rõ ràng nêu lý do.

### Truy cập và quản trị

- **FR-21** Mọi truy cập vào video, metadata và sự kiện phải yêu cầu xác thực và được phân quyền theo từng công trường và camera.
- **FR-22** Việc truy cập luồng phải dùng stream token có thời hạn ngắn do Stream access service (dịch vụ cấp quyền truy cập luồng) cấp.
- **FR-23** Hệ thống phải ghi log ai đã truy cập camera, bản ghi hoặc bằng chứng nào, và vào lúc nào. Stream relay (tầng phân phối luồng video) phải báo cho Stream access service thời điểm bắt đầu và kết thúc của mỗi session xem.
- **FR-24** Quản trị viên phải quản lý công trường, camera, Edge AI unit, Site alert device, quy tắc và quyền người dùng từ cấu hình tập trung. Device management service (dịch vụ quản lý thiết bị biên) phải đăng ký (enrol) các Edge AI unit và phân phối cấu hình, model, quy tắc và chính sách cảnh báo, với rollout theo từng đợt và rollback.
- **FR-25** Mỗi Edge AI unit phải báo cáo health về trung tâm: trạng thái thiết bị, trạng thái đồng bộ đồng hồ, trạng thái luồng và thời điểm frame cuối của từng camera, tốc độ suy luận, mức dùng buffer, trạng thái uplink, và trạng thái của từng Site alert device. Trung tâm phải cảnh báo khi một Edge AI unit hoặc một camera ngừng báo cáo.

### Cảnh báo thời gian thực tại công trường

- **FR-26** Edge AI unit phải tự quyết định và kích hoạt cảnh báo tại công trường ngay tại chỗ, bằng cách điều khiển các Site alert device được ánh xạ tới camera và vùng, không phụ thuộc vào Site uplink, trung tâm dữ liệu hay việc xác minh.
- **FR-27** Chính sách cảnh báo phải chọn, theo từng quy tắc và mức độ nghiêm trọng, một hành động cảnh báo: không cảnh báo, đèn, còi, hoặc thông điệp giọng nói.
- **FR-28** Chính sách cảnh báo phải ánh xạ camera và vùng tới các Site alert device.
- **FR-29** Chính sách cảnh báo phải hỗ trợ: cooldown theo từng track và từng vùng; lịch (ví dụ giờ làm việc); và tự động dừng sau một timeout. Cảnh báo được đánh giá khi đạt thời gian duy trì tối thiểu của quy tắc, tại thời điểm sự kiện vi phạm được mở; thời gian duy trì tối thiểu được đặt theo từng quy tắc và chính sách cảnh báo không định nghĩa lại nó.
- **FR-30** Chính sách cảnh báo phải được cấu hình tập trung, phân phối bởi Device management service, và được lưu và thực thi trên Edge AI unit, để áp dụng được cả khi mất kết nối uplink.
- **FR-31** Một cảnh báo đang hoạt động phải có thể được báo nhận (acknowledge) bằng nút bấm tại công trường hoặc bởi giám sát công trường trong ứng dụng. Việc báo nhận phải được ghi log kèm thời gian và người thực hiện, và được ghi vào sự kiện vi phạm.
- **FR-32** Sự kiện vi phạm phải ghi lại cảnh báo có được kích hoạt hay không, vào lúc nào, hành động nào và thiết bị nào, cùng việc báo nhận của nó (hợp đồng dữ liệu trong tài liệu 04).
- **FR-33** Cảnh báo phải được kích hoạt trước khi xác minh. Việc xác minh chỉ cập nhật bản ghi sự kiện sau đó. Các sự kiện bị bác bỏ phải được giữ lại để tinh chỉnh quy tắc.
- **FR-34** Mỗi Site alert device phải được kiểm tra định kỳ, và thời điểm của lần kiểm tra thành công gần nhất phải được báo trong bản tin health.
- **FR-35** Một Site alert device không liên lạc được hoặc bị lỗi phải được báo trong bản tin health và phải phát báo động bảo trì tại trung tâm.
- **FR-36** Chỉ Edge AI unit mới được kích hoạt Site alert device. External consumer không được kích hoạt cảnh báo tại công trường trong phiên bản đầu.

## 3. Yêu cầu chất lượng

Các giá trị mục tiêu đánh dấu "cần xác nhận" hoặc "cần đặt" phải được thống nhất với các bên liên quan trước khi nghiệm thu; tài liệu này không đặt các giá trị đó.

| ID | Chất lượng | Yêu cầu | Mục tiêu | Cách kiểm chứng |
|----|------------|---------|----------|-----------------|
| QR-1 | Độ trễ live | Độ trễ từ lúc camera thu hình đến lúc hiển thị trong Viewer client, trên đường live chính. | Dưới một giây trên đường độ trễ thấp là mục tiêu thiết kế; mục tiêu cuối cùng cần xác nhận sau khi đo Site uplink. | Đo đồng hồ camera hiển thị trong hình so với thời điểm hiển thị ở prototype. |
| QR-2 | Độ trễ live, đường dự phòng | Độ trễ trên đường dự phòng cho lượng người xem lớn. | Chấp nhận vài giây; giá trị cần xác nhận. | Cùng phương pháp như QR-1. |
| QR-3 | Độ chính xác đồng bộ overlay | Độ lệch thời gian giữa một frame đang hiển thị và các bbox vẽ lên frame đó. | Cần xác nhận; prototype phải đo trên các đối tượng chuyển động. | So sánh bbox được vẽ với vị trí đối tượng theo từng frame trong các chuỗi thử nghiệm đã ghi. |
| QR-4 | Độ mới của overlay | Bbox bị ẩn khi các bản tin phát hiện cũ hơn thời gian hết hạn dữ liệu (staleness timeout). | Giá trị timeout cần xác nhận; liên quan đến F_inf. | Dừng metadata của một camera và kiểm tra client ẩn bbox. |
| QR-5 | Chi phí GPU không phụ thuộc số người xem | Tải của GPU server không được phụ thuộc vào V. Xem live có overlay trong Viewer client không tốn xử lý GPU. Luồng burned-in không bao giờ vượt quá K camera bất kể số lượng consumer. | Tải GPU đo được với 1 luồng xem và với V luồng xem trên cùng các camera chênh nhau không quá mức nhiễu đo lường. | Kiểm thử tải: tăng V với số camera cố định, ghi lại mức sử dụng GPU và số session encode. |
| QR-6 | Mở rộng chi phí | Xử lý và lưu trữ tại trung tâm mở rộng theo N_cam; chỉ Stream relay và mạng đầu ra mở rộng theo V. | Như đã nêu. | Mô hình năng lực và kiểm thử tải. |
| QR-7 | Tính sẵn sàng, ghi hình | Ghi hình liên tục mọi camera có Site uplink đang hoạt động. | Tỷ lệ phần trăm mục tiêu cần xác nhận. | Báo cáo khoảng trống bản ghi theo từng camera. |
| QR-8 | Tính sẵn sàng, xem live | Xem live khả dụng khi camera, Edge AI unit và Site uplink đang hoạt động. | Tỷ lệ phần trăm mục tiêu cần xác nhận. | Kiểm tra người xem tổng hợp (synthetic) theo từng camera. |
| QR-9 | Khả năng chịu mất kết nối uplink | Không mất bản ghi, metadata hay sự kiện trong thời gian mất kết nối uplink ngắn hơn thời lượng buffer tại edge. | Thời lượng buffer cần xác nhận; phụ thuộc dung lượng lưu trữ tại edge, B và C_edge. | Ngắt uplink trong một bài kiểm thử và kiểm tra backfill. |
| QR-10 | Cô lập lỗi | Lỗi của GPU server không được làm dừng xem live, ghi hình, playback hay cảnh báo tại công trường. Lỗi của Stream relay không được làm dừng ghi hình. | Như đã nêu. | Kiểm thử lỗi theo từng thành phần. |
| QR-11 | Tính toàn vẹn của bằng chứng | Video đã ghi được lưu không có bbox và không bị đường xem re-encode. Có thể chứng minh các bản xuất bằng chứng không bị thay đổi kể từ lúc ghi hình. | Phương pháp sẽ được định nghĩa trong một đặc tả bảo mật không nằm trong phần công bố này. | Đối chiếu bản xuất với dữ liệu toàn vẹn đã lưu. |
| QR-12 | Time base | Edge đóng dấu thời gian cho ts_capture và cho video chuyển tiếp từ cùng một đồng hồ, được đồng bộ để các thời điểm ghi hình trên video, metadata và sự kiện khớp nhau. Thời điểm ghi hình của mọi frame cũng đi trong video dưới dạng SEI, và mọi chặng giữ nguyên nó. Stream relay và khâu đóng gói của nó giữ nguyên thông tin thời gian theo thời điểm ghi hình và không thay bằng đồng hồ riêng. Recorder cung cấp timeline của mình theo giờ thực để playback. | Độ lệch đồng hồ tối đa cần xác nhận. | Giám sát trạng thái đồng bộ đồng hồ báo trong health của edge; so sánh các timestamp đầu cuối ở prototype. |
| QR-13 | Quyền riêng tư | Video công nhân là dữ liệu cá nhân. Việc thu thập, lưu giữ, truy cập và chia sẻ tuân theo quy định về bảo vệ dữ liệu cá nhân của Việt Nam, theo xác nhận của rà soát pháp lý. | Cần rà soát pháp lý. | Pháp lý ký xác nhận trước khi go-live. |
| QR-14 | Bảo mật | Mọi lưu lượng từ công trường về trung tâm và từ trung tâm tới client đều được mã hóa. Công trường không nhận kết nối đi vào. Stream token có thời hạn ngắn và giới hạn theo camera và người dùng. Site alert device nằm trên mạng công trường được cô lập và chỉ nhận lệnh từ Edge AI unit. | Thời hạn token cần xác nhận. | Rà soát bảo mật và kiểm thử xâm nhập (penetration test). |
| QR-15 | Khả năng mở rộng số người xem | Thêm luồng xem chỉ đòi hỏi thêm năng lực cho Stream relay và mạng. | Như đã nêu. | Kiểm thử tải với V tăng dần. |
| QR-16 | Khả năng quan sát | Mọi thành phần báo cáo health và các số đo chính của nó. | Như đã nêu. | Các dashboard giám sát phải sẵn sàng trước khi go-live. |
| QR-17 | Độ trễ cảnh báo | T_alert, thời gian từ lúc vi phạm hiện ra trước camera đến lúc Site alert device hành động, bị giới hạn. Trên Edge AI unit, đường cảnh báo có ưu tiên cao hơn việc chuyển tiếp video và các lần upload. | Mục tiêu cần đặt; giá trị cần đo ở prototype giai đoạn 1 tại một công trường. | Dàn dựng một vi phạm trước camera với đồng hồ tham chiếu trong khung hình; ghi lại thời điểm thiết bị hành động; lặp lại dưới tải chuyển tiếp đầy đủ và tải backfill. |
| QR-18 | Cảnh báo khi không có uplink | Cảnh báo tại công trường hoạt động với cùng hành vi và cùng T_alert khi Site uplink, trung tâm dữ liệu hoặc GPU server ngừng hoạt động. | Như đã nêu. | Ngắt uplink trong một bài kiểm thử và lặp lại phép đo của QR-17. |
| QR-19 | Nhờn cảnh báo (alarm fatigue) | Tỷ lệ cảnh báo sai (phần các cảnh báo có sự kiện bị bác bỏ bởi xác minh hoặc bởi rà soát) và số cảnh báo mỗi vùng mỗi ngày được giám sát theo từng công trường và quy tắc. | Tỷ lệ chấp nhận được cần đặt cùng đội an toàn. | Báo cáo hằng tháng từ các bản ghi sự kiện; xu hướng theo từng quy tắc sau khi tinh chỉnh. |

## 4. Phạm vi

### Trong phạm vi

- Cảnh báo thời gian thực tại công trường do Edge AI unit thực hiện qua các Site alert device, với chính sách cảnh báo cấu hình tập trung, báo nhận, chuyển cấp qua Event service, và kiểm tra cảnh báo định kỳ.
- Đường video từ camera qua các Edge AI unit tới trung tâm: tiếp nhận, ghi hình, phân phối tới người xem.
- Metadata phát hiện và sự kiện vi phạm: hợp đồng dữ liệu, truyền tải, lưu trữ, phát lại trong khi playback.
- Vẽ overlay trong Viewer client, ở chế độ live và playback.
- Luồng burned-in cho các consumer không thể vẽ overlay, kèm vòng đời và giới hạn.
- Xác minh giai đoạn hai các vi phạm mức độ nghiêm trọng cao trên GPU server.
- Quản lý từ xa các Edge AI unit bằng Device management service.
- Giao diện cho web frontend và các External consumer.
- Kiểm soát truy cập, stream token, ghi audit log, các biện pháp bảo vệ quyền riêng tư.
- Mô hình năng lực, thiết kế tính sẵn sàng và các biện pháp vận hành.

### Ngoài phạm vi

- Huấn luyện và lựa chọn chính các model phát hiện (giải pháp sử dụng kết quả đầu ra của chúng).
- Lựa chọn và lắp đặt camera và đi cáp mạng tại công trường.
- Các hợp đồng Site uplink với nhà cung cấp internet.
- Các chức năng an toàn có chứng nhận. Giải pháp hỗ trợ việc giám sát an toàn tại công trường; giải pháp không thay thế việc giám sát của con người, biện pháp bảo vệ vật lý hay các khóa liên động an toàn có chứng nhận.
- Cảnh báo đeo trên người (một tùy chọn về sau, được thảo luận trong tài liệu 02).
- Việc External consumer kích hoạt cảnh báo tại công trường (không có trong phiên bản đầu).
- Các quy trình nghiệp vụ sau khi một sự kiện được tạo (thủ tục kỷ luật, hồ sơ đào tạo an toàn).
- Ứng dụng di động (Viewer client là web frontend; ứng dụng di động có thể tái sử dụng các giao diện này về sau).
- Thay thế VMS hiện có, trừ khi việc rà soát năng lực của nó cho thấy nó không thể đóng vai trò Recorder.
- Âm thanh từ camera. Âm thanh camera không cần cho việc giám sát an toàn và có thể bị loại khỏi đường video. (Thông điệp giọng nói do Site alert device phát nằm trong phạm vi.)

## 5. Giả định

| ID | Giả định | Trạng thái |
|----|----------|------------|
| A-1 | Edge AI unit tại mỗi công trường là thiết bị thuộc dòng Jetson. Chưa biết chính xác module (Jetson Nano gốc hay đời mới hơn như Jetson Orin Nano). Điều này quan trọng vì Nano gốc có bộ encode video bằng phần cứng nhưng bộ phần mềm đã hết vòng đời hỗ trợ, còn Orin Nano không có bộ encode video bằng phần cứng. | Cần xác nhận |
| A-2 | Tổng số camera N_cam và cách phân bố trên N_sites công trường (n_s mỗi công trường). Phase 1 gồm vài công trường với vài chục camera; phase 2 gồm vài trăm camera kết nối cùng lúc (tài liệu 16, mục 6). | Đã đặt cho phase 1 và phase 2 |
| A-3 | Số camera mà một Edge AI unit xử lý được, C_edge, ở tốc độ suy luận F_inf yêu cầu, trong khi vẫn chạy đường cảnh báo. | Cần đo |
| A-4 | Camera xuất H.264 và có thể được kéo qua RTSP trên mạng công trường. | Đã nêu trong đề bài; cần xác nhận thiết lập theo từng model |
| A-5 | Camera có thể được cấu hình để gửi luồng không có B-frame, điều cần thiết để chuyển H.264 sang WebRTC mà không re-encode. Camera không làm được sẽ được xử lý bằng re-encode trên CPU như một ngoại lệ được nêu rõ, không bao giờ thực hiện trên GPU server. | Cần xác nhận theo từng model camera |
| A-6 | Bitrate B và độ phân giải của từng camera. | Cần xác nhận |
| A-7 | Băng thông Site uplink U_site của mỗi công trường đủ để đẩy video của mọi camera tại công trường ở bitrate B, cộng với metadata và các lần upload bằng chứng. Nếu không đủ, cần một luồng bitrate thấp hơn cho mỗi camera hoặc chuyển tiếp ít camera hơn. | Cần xác nhận theo từng công trường |
| A-8 | Các công trường nằm sau NAT, và chỉ có thể tạo kết nối đi ra từ công trường. | Đã nêu trong đề bài |
| A-9 | VMS hiện có có thể nhận video từ Ingest gateway (cổng tiếp nhận video tại trung tâm), ghi hình liên tục, xuất clip, cung cấp timeline theo giờ thực, và cho phép playback bản ghi theo camera và thời gian. VMS là hệ thống của chính tổ chức. Nó chưa nhận video đến muộn (backfill). | Cần xác nhận |
| A-10 | Model GPU server, số lượng GPU, và giới hạn số session encode đồng thời của loại card được dùng. | Cần xác nhận |
| A-11 | Đồng hồ tại edge được đồng bộ bằng NTP, và Edge AI unit đóng dấu thời gian cho mỗi frame bằng thời điểm ghi hình theo UTC. | Đã nêu trong đề bài; độ chính xác đạt được cần đo |
| A-12 | Việc phát hiện chạy ở F_inf frame mỗi giây cho mỗi camera, có thể thấp hơn tốc độ frame của video. | Giá trị cần xác nhận |
| A-13 | Các model phát hiện đã triển khai tại edge tạo ra bbox, lớp, độ tin cậy và định danh track phù hợp với định dạng bản tin phát hiện. | Cần xác nhận |
| A-14 | Trung tâm dữ liệu có đủ băng thông mạng hướng tới người xem và các External consumer cho V luồng xem đồng thời ở bitrate B. | Cần xác nhận |
| A-15 | Edge AI unit có bộ lưu trữ cục bộ cho buffer video, metadata, sự kiện và bằng chứng, đủ cho một lần mất kết nối uplink điển hình. Chưa biết thời lượng các lần mất kết nối. | Cần xác nhận |
| A-16 | Công ty có một identity provider để người dùng đăng nhập vào web frontend. | Cần xác nhận |
| A-17 | Một số External consumer cần video có bbox nằm trong pixel vì họ không thể vẽ overlay. Chưa biết đó là những hệ thống nào; các hệ thống nêu trong mục 1 chỉ là ví dụ. | Cần xác nhận |
| A-18 | Video công nhân chỉ được hiển thị cho các bên ngoài công ty (ví dụ khách hàng hoặc nhà thầu) sau khi có rà soát pháp lý; có thể cần che mờ để bảo vệ quyền riêng tư. | Cần rà soát pháp lý |
| A-19 | Các Site alert device (thiết bị cảnh báo tại công trường: còi, đèn chớp, loa) đã có hoặc sẽ được lắp tại mỗi công trường, có thể được Edge AI unit điều khiển qua mạng công trường hoặc qua ngõ ra rơ-le, và phủ các vùng nơi vi phạm được phát hiện. Chưa biết mỗi công trường đã có hoặc dự kiến có những thiết bị nào. | Cần xác nhận theo từng công trường (cần thông tin đầu vào từ chủ dự án) |
| A-20 | Mỗi công trường có một mạng công trường được cô lập, trên đó có thể đặt camera, Edge AI unit và Site alert device. | Cần xác nhận theo từng công trường |

## 6. Tham số định cỡ

Các ký hiệu này được dùng trong mọi tài liệu. Tài liệu này không đặt giá trị nào; mỗi giá trị do bên được nêu dưới đây cung cấp. Các tài liệu khác có thể định nghĩa ký hiệu cục bộ nơi chúng dùng; các ký hiệu đó được định nghĩa tại chỗ và không lặp lại ở đây.

| Ký hiệu | Ý nghĩa | Ai cung cấp giá trị |
|---------|---------|---------------------|
| N_sites | Số công trường xây dựng được kết nối. | Chủ sở hữu nghiệp vụ (vận hành) |
| N_cam | Tổng số camera trên tất cả công trường. | Chủ sở hữu nghiệp vụ, kèm khảo sát công trường |
| n_s | Số camera tại công trường s. Tổng n_s trên mọi công trường bằng N_cam. | Chủ sở hữu nghiệp vụ, kèm khảo sát công trường |
| C_edge | Số camera một Edge AI unit xử lý được: số lượng lớn nhất mà tại đó mọi tiêu chí benchmark đều đạt (F_inf yêu cầu, đường cảnh báo đang chạy, các tiêu chí khác ở tài liệu 02, mục 6.1), trừ đi một biên an toàn (cần quyết định). | Nhóm AI và model, bằng benchmark trên module đã lắp |
| B | Bitrate của một luồng camera được chuyển tiếp về trung tâm. | Nhóm CNTT và vận hành, từ cấu hình camera |
| U_site | Băng thông uplink dùng được của một công trường (chiều đi lên). | Nhóm CNTT và vận hành, từ hợp đồng nhà cung cấp và phép đo |
| V | Số luồng xem đồng thời ở giờ cao điểm, từ người dùng và External consumer. Một grid gồm n ô được tính là n luồng. | Chủ sở hữu nghiệp vụ, từ số lượng người dùng và mô hình sử dụng |
| K | Giới hạn số camera burned-in đồng thời. | Nhóm kiến trúc, sau benchmark trên GPU server |
| F_inf | Số frame suy luận mỗi giây cho mỗi camera. | Nhóm AI và model |
| R_video | Thời gian lưu giữ video đã ghi. | Chủ sở hữu nghiệp vụ, kèm rà soát pháp lý |
| R_meta | Thời gian lưu giữ metadata phát hiện. Sự kiện vi phạm có thể được giữ lâu hơn. | Chủ sở hữu nghiệp vụ, kèm rà soát pháp lý |
| S_det | Kích thước lưu trữ trung bình của một bản tin phát hiện, sau khi nén (nếu có). | Đo trên các cảnh đông ở prototype |
| T_alert | Thời gian từ lúc vi phạm hiện ra trước camera đến lúc Site alert device hành động. | Mục tiêu do đội an toàn đặt; giá trị đo ở prototype giai đoạn 1 |

Các quan hệ bậc nhất dùng trong mô hình năng lực:

- Nhu cầu băng thông đi lên của công trường s xấp xỉ n_s x B, cộng với metadata và các lần upload bằng chứng, và phải nằm gọn trong U_site, còn dư địa.
- Số Edge AI unit cần tại công trường s xấp xỉ n_s / C_edge, làm tròn lên.
- Băng thông tiếp nhận và ghi hình xấp xỉ N_cam x B.
- Băng thông đầu ra từ Stream relay xấp xỉ V x B, không phụ thuộc GPU server.
- Dung lượng lưu trữ bản ghi xấp xỉ N_cam x B x R_video.
- Công việc GPU cho luồng burned-in bị giới hạn bởi K lần encode, không phụ thuộc V.
- Cảnh báo không thêm tải nào lên trung tâm; T_alert không phụ thuộc V hay năng lực tại trung tâm.

## 7. Ràng buộc

- **C-1** Chi phí GPU không được tăng theo số người xem (từ yêu cầu nghiệp vụ).
- **C-2** Các công trường nằm sau NAT; mọi kết nối được mở theo chiều đi ra từ công trường.
- **C-3** Camera xuất H.264; đường xem không được re-encode video cho người xem. Ngoại lệ duy nhất là re-encode trên CPU đối với camera có luồng chứa B-frame, được nêu rõ theo từng camera; việc này không bao giờ dùng GPU server.
- **C-4** Video đã ghi phải không có bbox vẽ lên để có thể dùng làm bằng chứng.
- **C-5** Tài sản hiện có (camera, Edge AI unit, VMS, GPU server, mọi thiết bị cảnh báo đã lắp) được tái sử dụng khi đáp ứng yêu cầu; việc thay thế cần nêu lý do.
- **C-6** Nếu các Edge AI unit là Jetson Nano gốc, bộ phần mềm của chúng đã hết vòng đời hỗ trợ; phát triển mới trên chúng mang rủi ro về hỗ trợ.
- **C-7** Quy định về bảo vệ dữ liệu cá nhân của Việt Nam áp dụng cho video công nhân. Cần rà soát pháp lý trước khi go-live và trước mọi việc chia sẻ ra ngoài công ty.
- **C-8** Một số dòng card GPU giới hạn số session encode đồng thời; cần kiểm tra giới hạn của loại card được chọn, và giới hạn này có thể giới hạn K.
- **C-9** Cảnh báo tại công trường không được phụ thuộc vào Site uplink, trung tâm dữ liệu hay việc xác minh (P7). Nếu một Edge AI unit ngừng hoạt động, các camera của nó không tạo cảnh báo; khoảng trống an toàn này phải được nêu rõ với giám sát công trường và được giảm thiểu (watchdog khởi động lại, báo động heartbeat tại trung tâm, Edge AI unit dự phòng).
- **C-10** Giải pháp hỗ trợ việc giám sát an toàn tại công trường. Giải pháp không thay thế việc giám sát, biện pháp bảo vệ vật lý hay các khóa liên động an toàn có chứng nhận.

## 8. Thuật ngữ

| Thuật ngữ | Ý nghĩa |
|-----------|---------|
| Camera | Camera IP tại công trường, tạo video của khu vực làm việc. |
| Edge AI unit | Thiết bị thuộc dòng Jetson tại công trường: kéo luồng camera cục bộ, chạy phát hiện, kích hoạt cảnh báo tại công trường, phát metadata phát hiện và sự kiện vi phạm, chuyển tiếp video về trung tâm, và đệm dữ liệu khi mất kết nối uplink. |
| Site alert device | Còi báo động, đèn chớp hoặc loa tại công trường, do Edge AI unit điều khiển qua LAN công trường hoặc ngõ ra rơ-le. |
| Site uplink | Kết nối internet của công trường. Các công trường nằm sau NAT, nên mọi kết nối được mở theo chiều đi ra từ công trường. |
| Ingest gateway | Điểm vào tập trung tại trung tâm, nhận video do các công trường đẩy lên và chuyển cho Recorder và Stream relay. |
| Recorder | Hệ thống VMS tại trung tâm, ghi hình liên tục mọi camera. |
| Stream relay | Tầng phân phối, đóng gói lại H.264 của camera cho người xem mà không re-encode và phân tán tới nhiều người xem. |
| Metadata bus | Truyền metadata phát hiện, sự kiện vi phạm và các bản tin health từ edge về trung tâm và tới các bên subscribe. |
| Metadata store | Lưu metadata phát hiện, đánh chỉ mục theo thời gian cho từng camera, phục vụ overlay khi playback và tìm kiếm. |
| Event service | Quản lý sự kiện vi phạm, snapshot và clip bằng chứng, thông báo, và chuyển cấp cảnh báo tại công trường lên giám sát công trường. |
| Device management service | Khối trung tâm để đăng ký các Edge AI unit và phân phối cấu hình, model, quy tắc và chính sách cảnh báo, với rollout theo từng đợt và rollback. |
| Verification service | Các model giai đoạn hai trên GPU server, xác nhận hoặc bác bỏ các vi phạm do edge gắn cờ. Chạy theo sự kiện, xử lý trên clip và snapshot do edge upload. |
| Overlay renderer | Dịch vụ trên GPU server tạo ra các luồng burned-in: decode, vẽ, encode một lần cho mỗi camera. |
| Stream access service | Xác thực và phân quyền cho luồng, stream token có thời hạn ngắn, đếm subscriber, và vòng đời bắt đầu/dừng cùng giới hạn của các luồng burned-in. |
| Viewer client | Trình phát web frontend có overlay canvas. |
| External consumer | Hệ thống khác nhận video và/hoặc metadata. |
| Chính sách cảnh báo (Alert policy) | Các thiết lập được cấu hình tập trung và thực thi tại edge, quyết định hành động cảnh báo nào theo sau mỗi quy tắc và mức độ nghiêm trọng, dùng thiết bị nào, cùng hành vi về cooldown, lịch, timeout và báo nhận. Chính sách tác động khi một quy tắc đạt thời gian duy trì tối thiểu và không định nghĩa lại nó. |
| Bản tin phát hiện (Detection message) | Một bản tin cho mỗi frame được suy luận, gồm bbox, lớp, độ tin cậy, định danh track và cờ vi phạm, khóa theo thời điểm ghi hình. Được định nghĩa trong tài liệu 04. |
| Sự kiện vi phạm (Violation event) | Bản ghi cho biết một quy tắc bị vi phạm trong một khoảng thời gian bởi các đối tượng được theo dõi, kèm bằng chứng, bản ghi cảnh báo và trạng thái xác minh. Được định nghĩa trong tài liệu 04. |
| Thời điểm ghi hình (Capture timestamp, ts_capture) | Thời điểm UTC, tính bằng epoch mili giây, tại đó một frame được ghi hình. Khóa dùng để khớp bbox với video. |
| SEI | Supplemental enhancement information: một đơn vị dữ liệu bên trong luồng H.264, không làm thay đổi hình ảnh. Ở đây nó mang thời điểm ghi hình của từng frame. |
| Luồng burned-in (Burned-in stream) | Luồng video có bbox được vẽ vào pixel. Chỉ được tạo cho các consumer không thể vẽ overlay. |
| Video sạch (Clean video) | Video gốc của camera, không có bbox được vẽ. |
| Overlay | Bbox và nhãn do Viewer client vẽ lên video sạch. |
| Luồng xem (Viewer stream) | Một luồng video được chuyển tới một ô của Viewer client hoặc một kết nối của External consumer. V đếm số luồng xem. |

## Điểm còn mở

- Model module của Edge AI unit (A-1) và C_edge kéo theo (A-3).
- Các Site alert device đã lắp hoặc dự kiến tại mỗi công trường, và cách điều khiển chúng (A-19); mạng công trường được cô lập (A-20).
- Mục tiêu T_alert (QR-17) và tỷ lệ cảnh báo sai chấp nhận được (QR-19).
- Số lượng và phân bố camera (A-2), bitrate và độ phân giải (A-6), thiết lập B-frame (A-5).
- Băng thông Site uplink của từng công trường (A-7) và thời lượng mất kết nối điển hình (A-15).
- Năng lực và giao diện của VMS hiện có, gồm việc có chấp nhận video backfill hay không (A-9).
- Model GPU server và giới hạn session encode (A-10), là các yếu tố giới hạn K.
- Giá trị mục tiêu cho QR-1, QR-2, QR-3, QR-4, QR-7, QR-8, QR-9, QR-12 và thời hạn token trong QR-14.
- Số camera tối đa trên mỗi màn hình grid (FR-4) và các kênh thông báo và chuyển cấp (FR-13).
- External consumer nào cần luồng burned-in (A-17), và các vai trò bên liên quan thực tế đang đánh dấu là ví dụ trong mục 1.
- Thời gian lưu giữ R_video và R_meta, và rà soát pháp lý về quyền riêng tư, lưu giữ và chia sẻ (A-18, C-7).

## Tài liệu liên quan

- [00. Tổng quan giải pháp](00-solution-overview.md)
- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md)
