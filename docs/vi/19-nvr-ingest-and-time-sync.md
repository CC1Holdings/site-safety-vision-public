# 19. Ingest từ NVR qua GB28181 và đồng bộ thời gian khi không có SEI của edge

## Mục đích

Tài liệu này thiết kế cách kết nối camera ở phase 1: video đến hệ thống quản lý video (VMS, xây trên ZLMediaKit) từ NVR tại công trường qua GB28181, và Edge AI unit không còn relay video. Tài liệu nêu điểm xuất phát, đường ingest, cách giữ bbox khớp với frame khi video không mang SEI thời điểm ghi hình từ edge, cách hỗ trợ NVR và camera của các hãng khác bằng dữ liệu thay vì code, các phép đo cần làm trên một NVR và camera thật, và các quyết định rút ra.

Tài liệu viết cho các kỹ sư xây dựng các phần edge, platform, SDK, web và VMS. Tài liệu dùng thuật ngữ của [00. Tổng quan giải pháp](00-solution-overview.md), [02. Edge AI unit](02-edge-ai-unit.md) và [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md). Mọi giá trị chưa có tài liệu nào chốt được đánh dấu **PROPOSED**. Từ khóa theo [15. Hợp đồng giữa edge và platform](15-edge-platform-contracts.md): "phải" là yêu cầu bắt buộc, "có thể" là được phép và không bắt buộc.

## 1. Mục đích và các quyết định

**Các quyết định.** Các quyết định này thay cho quy tắc trước đây là mọi camera có AI đều đi qua Edge AI unit.

1. Edge AI unit không relay video về VMS. Video đến VMS (ZLMediaKit) từ NVR tại công trường qua GB28181. NVR ở phase 1 thuộc một hãng, nhưng thiết kế phải hỗ trợ các hãng khác mà không cần viết code riêng cho từng hãng nếu có thể. Cách đăng ký cloud riêng của hãng vẫn không được hỗ trợ.
2. Edge AI unit vẫn pull video trong mạng công trường để chạy AI (sub-stream của camera ở F_inf, [02](02-edge-ai-unit.md) mục 2.1 và [11](11-edge-ai-solution.md)) và giữ ring buffer của main stream cho clip bằng chứng. Code relay của edge vẫn được giữ nguyên và được tắt.
3. Đồng bộ bbox với video khi không có SEI của edge. Phương án 1: ánh xạ timestamp riêng của stream (PTS hoặc RTP) sang thời điểm ghi hình của edge. Edge đo, cho từng camera, độ lệch (offset) và độ trôi (drift) giữa đồng hồ ghi hình của edge và timestamp của stream mà edge nhìn thấy, rồi publish ánh xạ đó; viewer dùng nó để đổi timestamp của từng frame đang hiển thị sang `ts_capture`. Phương án 2 (dự phòng, đã xây dựng): ước lượng độ trễ ở phía client, hiển thị là đồng bộ kém chính xác. Phương án 1 phải được đo trên một NVR thật trước khi được tin dùng.

**Điều tài liệu này bổ sung cho quyết định 3.** Mục 4.2 cho thấy từ mã nguồn ZLMediaKit rằng không viewer nào nhận được timestamp mà edge nhìn thấy: NVR tự ghi timestamp PS của nó, và ZLMediaKit đặt lại gốc thời gian (rebase) cho mọi output. Ánh xạ của edge vẫn dùng được, nhưng mỗi bên đọc trước hết phải gắn timestamp của chính mình với timestamp của edge. Thiết kế này làm việc đó bằng frame anchor: với mỗi keyframe, edge publish một fingerprint ngắn của ảnh đã mã hóa cùng `ts_capture` của nó, và bên đọc tìm fingerprint đó trong các frame mà nó nhận được (mục 4.4). Anchor không cần đồng hồ trong VMS và không cần sửa ZLMediaKit, và dùng được cho xem live, bản ghi, SDK và AI server. Nó chỉ đúng nếu NVR chuyển nguyên vẹn ảnh đã mã hóa của camera; đó là phép đo M-03 (mục 6). Phương pháp này đã được duyệt.

**Phạm vi.** Trong phạm vi: camera phase 1 ở công trường có NVR; đường GB28181 vào VMS; đồng bộ thời gian cho live, playback, SDK và AI server; vendor profile; công cụ kiểm tra khi commissioning. Ngoài phạm vi: các cách đăng ký riêng của hãng; playback bản ghi lưu trên NVR; PTZ, âm thanh, cảnh báo từ NVR; H.265.

## 2. Điểm xuất phát

- **VMS.** VMS có một SIP server GB28181 và một bộ điều khiển stream, mặc định tắt. Device id do trung tâm cấp; channel id là id riêng của thiết bị, đọc từ catalog của nó; một channel chỉ trở thành camera khi quản trị viên liên kết nó. Video live được khởi động theo từng channel bằng INVITE với SDP offer `PS/90000`, vốn không có trường chuẩn nào để chọn main hay sub-stream. Bản ghi là fMP4; playback camera GB chỉ từ bản ghi ở trung tâm. Đường GB chưa từng chạy với thiết bị thật.
- **Edge AI unit.** `ts_capture` được tính cho từng frame từ một anchor theo từng stream, `anchor_wallclock + (rtp_ts - anchor_rtp_ts) / clock_rate - camera_offset`, với vòng quay RTP 32 bit được mở rộng thành 64 bit. Clock service vốn đã giữ, theo từng cửa sổ kiểm tra anchor, frame có độ trễ nhỏ nhất và đặt lại anchor khi vượt ngưỡng; nó không báo tốc độ trôi. SEI thời điểm ghi hình chỉ được forwarder chèn vào, và edge không có ONVIF client.
- **Viewer và SDK.** Các player lấy thời điểm ghi hình của frame từ SEI; nếu không có thì dùng ước lượng độ trễ phía client, vốn chỉ học từ các frame có SEI, nên khi không có SEI thì không bbox nào được vẽ. Overlay buffer của SDK nhận `t_frame` từ ứng dụng và không phân tích SEI.
- **Những gì đã đo.** Việc SEI đi xuyên qua đã được đo với ZLMediaKit và SRS cho ingest RTMP, MPEG-TS qua RTP/TCP và RTSP, chưa đo với ingest GB28181 PS qua RTP và chưa đo trên trình duyệt. Chưa phần nào trong tài liệu này từng chạy với thiết bị GB28181.

## 3. Đường ingest: NVR qua GB28181 đến ZLMediaKit

```mermaid
flowchart LR
    subgraph SITE["Công trường"]
        CAM["Camera"]
        NVR["NVR tại công trường"]
        EDGE["Edge AI unit<br/>(relay tắt)"]
        ALR["Thiết bị cảnh báo tại công trường"]
    end
    subgraph DC["Trung tâm dữ liệu"]
        SIP["SIP server và stream controller của VMS"]
        ZLM["Media server ZLMediaKit<br/>(ghi hình, fMP4, RTSP cho AI server)"]
        PLAT["Platform sự kiện và metadata"]
    end
    CAM -->|"ghi hình tại công trường"| NVR
    NVR -->|"GB28181 SIP: đăng ký, keepalive, catalog"| SIP
    SIP -->|"INVITE theo từng channel"| NVR
    NVR -->|"PS qua RTP, mọi camera"| ZLM
    CAM -->|"RTSP sub-stream cho AI, main stream cho ring buffer"| EDGE
    NVR -.->|"hoặc RTSP từ channel của NVR"| EDGE
    EDGE -->|"phát hiện, sự kiện, bằng chứng, time mapping"| PLAT
    EDGE --> ALR
```

### 3.1 Đăng ký và channel id

- Quản trị viên thêm NVR vào VMS như một thiết bị GB (kind `nvr`). VMS cấp device id (domain + loại `118` + số thứ tự) và một password chỉ hiển thị một lần. Người lắp đặt nhập chúng vào trang GB28181 của NVR cùng với SIP server id, domain, địa chỉ và port, thời hạn đăng ký, keepalive 30 s và transport TCP.
- NVR đăng ký theo chiều ra qua NAT của công trường; các yêu cầu từ trung tâm quay lại trên cùng kết nối TCP. Signalling TCP là mặc định cho công trường dùng 4G.
- Sau khi đăng ký, VMS truy vấn catalog; mỗi channel mà NVR liệt kê được lưu với channel id 20 chữ số của nó. Channel id được đặt trên NVR: trên nhiều NVR, người lắp đặt sửa được từng channel. Thiết kế này yêu cầu một quy ước cố định cho mỗi công trường (trường `channel_id_scheme` của vendor profile, mục 5.1) để một NVR thay thế liệt kê cùng các id.
- Quản trị viên liên kết từng channel với một camera. Trong thiết kế này, mọi camera của một công trường có NVR đều được liên kết, có AI hay không. Camera trong VMS giữ nguyên tên stream hiện có, nên viewer, ghi hình và integration API không thay đổi.
- Một camera, một publisher: camera có AI không được edge forward thêm, vì VMS chỉ nhận một publisher cho mỗi stream. Việc forward của edge được tắt (mục 3.5).

### 3.2 Main stream và sub-stream

- GB28181 gửi một stream cho mỗi INVITE, và NVR gửi encoder stream nào là tùy hãng. NVR tại công trường thường ghi main stream của từng camera.
- **Ghi hình cần main stream** để có video đạt mức bằng chứng, như đường edge đã ghi. Quy tắc always-send "chỉ sub" của VMS phải được sửa cho camera GB ở công trường có AI: always-send main, ghi liên tục.
- **Việc chọn stream** là dữ liệu, không phải code: vendor profile ghi phần mở rộng SDP mà thiết bị hiểu, dưới dạng tên thuộc tính và các giá trị cho main và sub (mục 5.1). VMS thêm nó vào INVITE offer khi profile có định nghĩa. Ở đây không giả định đã biết phần mở rộng nào; mỗi phần mở rộng được lấy từ tài liệu của hãng và được xác nhận bằng M-02.
- **Xem dạng lưới** trước mắt vẫn dùng main stream. Sub-stream cho lưới qua GB28181 cần một INVITE thứ hai cho mỗi camera và một tên stream thứ hai; việc này không thuộc phase 1.

### 3.3 Ghi hình

- ZLMediaKit ghi stream GB always-send thành các file fragmented MP4 dài `mp4_max_second`, như mọi chế độ khác. File không mang timestamp gốc và không mang thời điểm ghi hình: mỗi file bắt đầu lại từ thời điểm 0 và thời điểm bắt đầu của file là đồng hồ server tính theo giây chẵn.
- NVR vẫn giữ bản ghi của nó tại công trường. Playback từ bộ lưu trữ của NVR vẫn ngoài phạm vi. Sau khi uplink mất kết nối, bản ghi ở trung tâm có khoảng trống; clip bằng chứng của các sự kiện trong khoảng đó vẫn về trung tâm qua store-and-forward của edge như hiện nay ([02](02-edge-ai-unit.md) mục 8). Việc backfill bản ghi trung tâm từ NVR không được thiết kế ở đây (điểm còn mở).
- Ghi main stream liên tục làm tăng số camera always-send và giới hạn bitrate của VMS.

### 3.4 Playback

Playback là phát bản ghi ở trung tâm qua VMS, như trước. Bbox khi playback dùng các anchor do platform lưu (mục 4.5); khi không có anchor thì dùng timeline kém chính xác (mục 4.6).

### 3.5 Edge AI unit ở công trường có NVR

- Pull, cho mỗi camera có AI, sub-stream ở F_inf để inference và main stream cho ring buffer trước sự kiện, từ chính camera hoặc từ channel RTSP của NVR, chọn theo từng công trường.
- Không forward gì: một công tắc theo từng camera `forward: off` giữ forwarder, bộ chèn SEI và media WebSocket ở trạng thái đã xây dựng và có test nhưng không khởi động. Kết nối điều khiển tới VMS không cần khi không camera nào forward; nó trở thành tùy chọn.
- Publish bản tin phát hiện, sự kiện, health và bằng chứng như trước, và thêm time mapping của mục 4.4 cho mỗi stream đã pull.
- Vẫn điều khiển thiết bị cảnh báo tại công trường mà không cần uplink (P7). Không có gì trong tài liệu này nằm trên đường cảnh báo.

### 3.6 AI server tại trung tâm dữ liệu không bị ảnh hưởng

AI server đọc RTSP từ media server đang giữ camera, với credential theo từng phiên. Camera GB được cùng media server giữ dưới cùng tên stream, nên đường đọc không đổi. Điều thay đổi là ảnh không mang SEI: overlay renderer, phần xác minh và central inference lấy `t_frame` từ time mapping (mục 4.5), như mọi bên đọc khác.

## 4. Thiết kế time mapping

### 4.1 Viewer cần gì

Viewer cần `t_frame`, thời điểm ghi hình tính bằng mili giây UTC của mỗi frame đang hiển thị, để chọn bản tin phát hiện có `ts_capture` lớn nhất mà không muộn hơn nó ([04](04-detection-metadata-and-overlay.md) mục 8.1). Trên đường edge, `t_frame` lấy từ SEI. Trên đường NVR, frame chỉ mang các timestamp mà từng chặng gán cho nó.

### 4.2 Chuỗi timestamp có thể đứt ở đâu

Bằng chứng được trích từ mã nguồn công khai của ZLMediaKit, viết dạng `zlm:path:line`.

| Chặng | Điều xảy ra với timestamp | Bằng chứng |
|-------|---------------------------|-----------|
| Encoder của camera | Gán timestamp cho từng frame theo đồng hồ riêng, 90 kHz trong RTP. Đồng hồ camera có theo NTP hay không là tùy model. | [02](02-edge-ai-unit.md) mục 4.1 |
| Camera đến NVR | Giao thức riêng của hãng hoặc RTSP; không được mô tả ở đây. Chưa biết NVR giữ nhịp frame của camera hay gán timestamp theo lúc nhận. | - |
| NVR đến ZLMediaKit, PS qua RTP | NVR ghi PTS và DTS trong header PES của stream PS của nó (90 kHz). ZLMediaKit chỉ dùng RTP timestamp để gom gói thành các khối PS; thời điểm của frame lấy từ header PES, chia 90 thành mili giây. | `zlm:src/Extension/CommonRtp.cpp:36-52`; `zlm:src/Rtp/Decoder.cpp:114-116`; `zlm:src/Rtp/GB28181Process.cpp:187-205` |
| Timeline của stream trong ZLMediaKit (`modify_stamp`) | `0` giữ timestamp gốc. `1` thay chúng bằng đồng hồ nhận của server. `2` (mặc định) đổi chúng thành tương đối tính từ 0, giữ từng khoảng chênh, nhưng thay một bước nhảy tới lớn hơn 300 ms bằng khoảng chênh trước đó và chặn bước lùi. | `zlm:src/Common/MediaSource.h:197-201`; `zlm:src/Common/MultiMediaSourceMuxer.cpp:868-877`; `zlm:src/Common/Stamp.cpp:45-80`, `:211-220` |
| ZLMediaKit fMP4 (live) và MP4 (ghi hình) | MP4 muxer gán lại timestamp cho mọi track từ 0 theo cùng quy tắc tương đối, bất kể `modify_stamp`. Với `fmp4_demand=1`, frame chỉ vào fMP4 muxer khi có viewer đang đọc, nên một phiên viewer sau tiếp tục timeline cũ và khoảng dừng bị nén còn một khoảng frame. | `zlm:src/Record/MP4Muxer.cpp:136-147`; `zlm:src/FMP4/FMP4MediaSourceMuxer.h:46-61` |
| ZLMediaKit RTSP out (AI server đọc) và WebRTC của nó | RTP timestamp = PTS của frame tính bằng ms x 90. RTCP sender report mang đồng hồ của server lúc muxer bắt đầu cộng thời gian đã trôi của stream, không phải thời điểm ghi hình. | `zlm:src/Rtsp/RtpCodec.cpp:49`; `zlm:ext-codec/H264Rtp.cpp:375-381`; `zlm:src/Rtsp/RtspMuxer.cpp:20-33`, `:59` |
| ZLMediaKit RTMP sang SRS, rồi WebRTC | RTMP timestamp = DTS của frame tính bằng ms. Chưa đọc cách SRS đổi nó thành RTP timestamp và sender report. | `zlm:ext-codec/H264Rtmp.cpp:74-77` |
| Trình duyệt | `requestVideoFrameCallback` cho `mediaTime` (fMP4) hoặc `rtpTimestamp` (WebRTC) của frame đang hiển thị. | - |

Hệ quả:

1. **Không viewer nào thấy timestamp mà edge thấy.** Edge đọc RTP timestamp của phiên RTSP riêng của nó; VMS nhận timestamp PS của NVR; mọi output của ZLMediaKit lại rebase chúng, theo từng muxer và, với fMP4 theo yêu cầu, theo từng phiên viewer. Một offset mà edge đo giữa đồng hồ của nó và RTP timestamp của nó không thể áp dụng nguyên dạng cho timestamp của viewer.
2. **Khoảng cách giữa các frame có thể được giữ.** Giữa hai frame, timestamp của viewer chênh nhau đúng bằng mức chênh của edge khi NVR giữ nhịp frame của camera và không mất frame (ZLMediaKit giữ khoảng chênh đến 300 ms ở chế độ 0 và 2 và trong MP4 muxer của nó).
3. **Phương án dự phòng RTCP sender report của tài liệu 04 cho ra đồng hồ của media server**, không phải thời điểm ghi hình. Trên đường NVR, `captureTime` trong player WebRTC tốt nhất là thời điểm server nhận cộng thời gian của stream: một giá trị kém chính xác, đúng như player đã gắn nhãn.

### 4.3 Khi nào edge thấy cùng miền thời gian với VMS

Edge đọc trực tiếp camera hoặc channel RTSP của NVR; VMS nhận stream GB28181 của NVR. Ánh xạ của edge chỉ mang được tới viewer khi các điều kiện sau đúng:

| ID | Điều kiện | Đúng khi | Kiểm tra bằng |
|----|-----------|----------|---------------|
| TD-1 | Cùng ảnh | NVR gửi ảnh đã mã hóa của camera sang GB28181 mà không giải mã và mã hóa lại, và edge đọc cùng encoder stream (main với main, sub với sub). Khi đó byte ảnh (slice NAL unit) giống hệt nhau trên cả hai đường, kể cả khi NVR thêm hoặc bỏ SEI hay parameter set của riêng nó. | M-03: tỷ lệ khớp fingerprint theo từng camera |
| TD-2 | Cùng nhịp frame | PTS của PS mà NVR ghi tăng theo từng frame đúng bằng mức tăng của RTP timestamp mà edge nhận, vì cả hai đều lấy từ đồng hồ encoder của camera. Nếu NVR gán timestamp theo lúc nhận, jitter của nó đi vào timeline của viewer giữa các anchor. | M-04: hiệu số khoảng chênh theo từng frame |
| TD-3 | Cùng giá trị tuyệt đối | Không bao giờ, trên mọi đường xem của VMS hiện tại (mục 4.2, hệ quả 1). Các phiên RTSP cũng bắt đầu ở một timestamp do bên gửi chọn. | Đọc mã nguồn; M-04 xác nhận |
| TD-4 | Timeline liên tục ở viewer | Giữa các lần mất frame lớn hơn 300 ms và các bước lùi; ZLMediaKit nén những chỗ đó (mục 4.2). | M-05 |

Vì vậy phương án 1 hoạt động khi TD-1 và TD-2 đúng, với một hằng số cho mỗi phiên của bên đọc, tìm được bằng cách khớp một frame (TD-3), và tìm lại sau mỗi lần đứt (TD-4). Frame anchor của mục 4.4 làm cả hai việc này.

### 4.4 Edge đo gì và publish gì

**Theo từng stream, edge đo**, trong clock service vốn đã tính `ts_capture` (mục 2):

- `offset`: ánh xạ hiện tại của edge `ts_capture = base_ts_capture + (ticks - base_ticks) / 90 kHz x (1 + drift)`, trong đó `ticks` là RTP timestamp đã mở rộng của stream mà edge pull. Đây chính là anchor hiện có của EDGE-TM-02 đã trừ `camera_offset`.
- `drift`: chênh lệch tốc độ giữa đồng hồ stream của camera và đồng hồ edge được NTP điều chỉnh, tính bằng phần triệu (ppm), từ một đường thẳng khớp qua frame ít trễ nhất của mỗi cửa sổ kiểm tra anchor (giá trị nhỏ nhất của cửa sổ mà clock service đã giữ). **PROPOSED** độ dài khớp 10 phút.
- `jitter`: phân vị 95 của `arrival - predicted` theo từng cửa sổ, tính bằng mili giây.
- `stability`: mức thay đổi của offset đã khớp trong độ dài khớp, tính bằng mili giây.
- Số lần đặt lại anchor, kết nối lại stream và bước nhảy đồng hồ, như hiện nay.

Bản thân `ts_capture` vẫn được tính như hiện nay (EDGE-TM-02); drift chỉ được báo, không được áp dụng, nên bản tin phát hiện không đổi.

**Theo từng keyframe, edge tính một fingerprint**:

- Đầu vào: các slice NAL unit của access unit IDR (NAL loại 5) theo thứ tự giải mã, không có start code hay tiền tố độ dài, có kèm byte chống giả mã (emulation prevention), và không có gì khác. SEI, AUD, SPS và PPS bị loại, nên một NVR thêm SEI riêng hoặc lặp parameter set không làm đổi fingerprint.
- Fingerprint: 8 byte đầu của SHA-256 tính trên tổng độ dài của đầu vào đó (4 byte big-endian) nối với 4096 byte đầu tiên của nó (**PROPOSED**).
- Chi phí: một lần băm tối đa 4 KiB cho mỗi keyframe của mỗi stream, cứ 1 đến 2 s có một keyframe. Bên đọc tính cùng hàm này; SDK cung cấp nó kèm conformance vector.
- Slice header mang `idr_pic_id`, số thứ tự frame và picture order count, nên hai keyframe của một cảnh đứng yên khó giống nhau từng byte; bên đọc vẫn kiểm tra tính nhất quán giữa các anchor (mục 4.5).

**Bản tin ánh xạ**. Bản tin mới `sitesafety.v1.TimeMapping`, một bản tin cho mỗi camera và stream, trên topic mới `site/{site_id}/cam/{camera_id}/timemap` (**PROPOSED**):

| Trường | Kiểu | Ý nghĩa |
|--------|------|---------|
| `camera_id` | string | Như trong bản tin phát hiện. |
| `stream` | enum `MAIN`, `SUB` | Encoder stream mà edge đã pull. |
| `source` | enum `CAMERA`, `NVR` | Edge đọc camera hay channel của NVR. |
| `session_id` | uint64 | Đổi mỗi khi edge đặt lại anchor, kết nối lại hoặc có bước nhảy đồng hồ; bên đọc bỏ các anchor của phiên cũ hơn khi thấy phiên mới hơn. |
| `seq` | uint64 | Tăng theo từng bản tin trong một phiên. |
| `base_ts_capture` | uint64 | Mili giây epoch UTC tại `base_ticks`. |
| `base_ticks` | uint64 | Tick của stream đã mở rộng (90 kHz) tại điểm gốc. |
| `drift_ppm` | sint32 | Drift đã đo, bằng 0 cho đến khi phép khớp có đủ dữ liệu. |
| `valid_from` | uint64 | `ts_capture` từ đó ánh xạ này có hiệu lực (frame đầu tiên của phiên). |
| `anchors` | repeated `FrameAnchor` | Các keyframe kể từ bản tin trước, cũ nhất trước. |
| `quality` | `TimeQuality` | Jitter p95 ms, stability ms, số lần đặt lại trong giờ vừa qua, `clock_synced`, có thấy B-frame không, và `trusted` (chép từ device management, mục 5.3). |

`FrameAnchor`: `fingerprint` (bytes, 8), `ts_capture` (uint64, cùng giá trị edge gán cho frame đó trong bản tin phát hiện), `ticks` (uint64), `size` (uint32, tổng số byte slice).

Publish: mỗi `timemap_period_ms` (**PROPOSED** 5000), QoS 1 với cờ retained, để subscriber mới nhận ngay bản tin mới nhất. Edge gửi ánh xạ từ bộ nhớ, không qua outbox bền: chỉ bản tin mới nhất của mỗi camera và stream là quan trọng (bản mới nhất thắng trên topic retained), và mỗi bản tin gửi lại các anchor còn trong anchor ring của edge, nên một bản tin bị mất khi uplink gián đoạn được bản tin kế tiếp bù lại. Các anchor đã rời khỏi ring trong một lần gián đoạn dài thì không được gửi; bên đọc gắn ở một keyframe sau đó (mục 4.5). Store của edge mở với `NoFreelistSync` (bbolt: danh sách trang trống không được ghi ở mỗi commit và được dựng lại khi store mở), giúp giảm chi phí ghi của outbox mà sự kiện và bản ghi log vẫn dùng. Lưu lượng cho mỗi camera và stream: một bản tin khoảng 30 byte cộng 32 byte cho mỗi anchor, mỗi 5 s. Metadata store giữ các anchor lâu bằng video, vì playback cần chúng. Việc broker của platform có giao retained message cho subscription theo từng camera hay không phải được kiểm tra; nếu không, client hỏi store để lấy các anchor mới nhất.

Subscribe: SDK subscribe topic `timemap` với Retain Handling 0 (broker gửi retained message ở mỗi lần subscribe), nên subscriber mới nhận ngay ánh xạ mới nhất.

Quy tắc topic theo [04](04-detection-metadata-and-overlay.md) mục 2: edge chỉ publish cho camera của chính nó; consumer có quyền `detections` trên một camera được subscribe; bản tin phát hiện và sự kiện không đổi, nên client cũ vẫn chạy.

### 4.5 Bên đọc dùng nó thế nào

Mọi bên đọc theo cùng một quy trình, được hiện thực một lần trong SDK và trong web player:

1. **Thu thập anchor** của camera: `TimeMapping` retained và các bản tin sau đó (live), hoặc một yêu cầu theo khoảng thời gian tới metadata store (playback, overlay renderer cần bắt kịp). Anchor của cả hai stream đều được giữ; bên đọc không cần biết NVR gửi stream nào, vì chỉ fingerprint của stream tương ứng mới khớp.
2. **Tính fingerprint keyframe** trên các frame đã mã hóa mà bên đọc vốn đã thấy trước khi giải mã: sample fMP4 mà player parse trước khi đưa vào Media Source Extensions; frame đã mã hóa trong transform của receiver WebRTC; sample của file MP4 đã ghi; payload RTP mà AI server nhận.
3. **Gắn (bind).** Khi một keyframe có media time `V_a` khớp với một anchor có `ts_capture` `T_a`, bên đọc đặt cho mọi frame sau đó có media time `V_f`: `t_frame = T_a + (V_f - V_a) x (1 + drift_ppm / 10^6)`, với media time tính bằng mili giây. Các frame trước đó trong cùng group of pictures dùng cùng anchor.
4. **Kiểm tra.** Tại keyframe khớp tiếp theo `b`, giá trị dự đoán `T_a + (V_b - V_a)(1 + drift)` được so với `T_b`. Chênh lệch lớn hơn một khoảng frame (**PROPOSED**) được tính là một lần đứt timeline (TD-4); bên đọc gắn lại tại `b` và hạ trạng thái chất lượng. Hai keyframe liên tiếp có khoảng cách trong timeline của bên đọc chênh với khoảng cách của edge hơn một khoảng frame thì không được dùng để gắn (chống khớp nhầm).
5. **Chuyển sang dự phòng** (mục 4.6) khi không keyframe nào khớp trong `anchor_timeout_ms` (**PROPOSED** 3 x `timemap_period_ms`), khi ánh xạ bị đánh dấu không đáng tin, hoặc khi bên đọc không thấy được frame đã mã hóa.

Thứ tự nguồn cho mỗi frame hiển thị: SEI (đường edge, nếu có lúc việc forward của một camera được bật lại) > time mapping > ước lượng độ trễ (kém chính xác) > không có. Nguồn được hiển thị theo từng ô, như hiện nay.

| Bên đọc | Lấy fingerprint ở đâu | Media time dùng |
|---------|----------------------|-----------------|
| Web, fMP4 live | Các sample được parse trước khi đưa vào | Presentation time của sample, rồi `mediaTime` |
| Web, WebRTC | Worker của receiver transform (khi trình duyệt có) | RTP timestamp, rồi `rtpTimestamp` |
| Web, playback | Các sample của file đã ghi (`readMp4FileTimes`); mọi file bắt đầu bằng một IDR | Presentation time của sample |
| SDK (consumer bên ngoài) | Ứng dụng đưa frame đã mã hóa và media time vào `FrameTimeMapper` | Như được đưa vào |
| Overlay renderer vẽ sẵn, phần xác minh, central inference | Payload RTP từ RTSP của ZLMediaKit trước khi giải mã | RTP timestamp |

**Playback.** Client liệt kê các file bản ghi trong khoảng thời gian, nới rộng thêm P, đọc từng file, tính fingerprint các IDR của file và hỏi metadata store các anchor của camera trong khoảng đã nới rộng. Một IDR khớp là đủ để gắn một file; bước kiểm tra 4 chạy bên trong file. Mỗi file dài 300 s và bắt đầu bằng một IDR, nên một file mất các anchor đầu tiên (ví dụ khi uplink gián đoạn lâu hơn bộ đệm của edge) vẫn gắn được ở một keyframe sau.

**Cấu hình ZLMediaKit.** Ánh xạ cần giữ khoảng cách giữa các frame (TD-2, TD-4), không cần giá trị tuyệt đối:

- Stream GB không được dùng `modify_stamp=1`, vì chế độ này thay khoảng cách frame bằng thời điểm server nhận.
- **PROPOSED**: `modify_stamp=0` cho stream GB, đặt theo từng stream trong câu trả lời hook `on_publish` từ một thiết lập mới của VMS, cùng cơ chế đã dùng cho camera push. Nó giữ khoảng cách riêng của NVR, kể cả các khoảng trống, trên output RTSP mà AI server đọc và output RTMP sang SRS. Output fMP4 và MP4 vẫn gán lại timestamp (mục 4.2) và giữ khoảng cách khi khoảng trống không quá 300 ms; bên đọc gắn lại sau mỗi khoảng trống.
- Rủi ro của `0`, cần đo ở M-05: PTS của NVR quay vòng sau 2^33 tick (khoảng 26,5 giờ) và một bước nhảy timestamp của NVR đến bên đọc RTSP và RTMP mà không được làm mượt. Nếu M-05 cho thấy có vấn đề, giữ `2` (hành vi hiện nay); ánh xạ vẫn hoạt động nhờ gắn lại.

### 4.6 Tự động chuyển sang phương án 2, có chẩn đoán

Việc chuyển sang dự phòng là theo từng ô và tự động, không bao giờ làm hỏng video:

| Trạng thái | Vào khi | `t_frame` | Hiển thị |
|-----------|---------|-----------|----------|
| Mapping | Một keyframe đã khớp và ánh xạ là `trusted` | Mục 4.5 bước 3 | Bình thường |
| Mapping, yếu | Có lần đứt trong phút vừa qua, hoặc jitter vượt giới hạn của vendor profile | Mục 4.5 bước 3 | Nhãn "Đồng bộ kém chính xác" |
| Ước lượng | Không khớp trong `anchor_timeout_ms`, hoặc ánh xạ không `trusted`, hoặc bên đọc không thấy frame đã mã hóa | Thời gian client trừ một độ trễ (bên dưới) | Nhãn "Đồng bộ kém chính xác" |
| Không có | Không biết độ trễ | Không có: ẩn bbox, banner cảnh báo vẫn hiển thị | Ghi chú "Không đồng bộ" |

**Độ trễ cho phương án 2.** Hiện nay bộ ước lượng chỉ học từ frame có SEI (mục 2), nên trên stream từ NVR nó sẽ không bao giờ vẽ. Độ trễ được lấy theo thứ tự: từ các frame đã gắn bằng mapping gần nhất trong cùng phiên của ô (thời điểm hiển thị trừ `t_frame` đã ánh xạ); nếu không có thì từ độ trễ xem đo được khi commissioning cho camera và protocol đó (`view_delay_ms` cho fMP4 và WebRTC, mục 5.3); nếu không có nữa thì không có. Playback ở trạng thái ước lượng dùng thời điểm bắt đầu trong chỉ mục bản ghi trừ độ trễ ingest đã đo (đồng hồ server, chính xác trong khoảng độ trễ ingest cộng 1 s).

**Chẩn đoán** theo từng ô (web) và theo từng bên đọc (SDK): nguồn của `t_frame`, tỷ lệ khớp anchor, tuổi của anchor khớp gần nhất, chênh lệch của lần kiểm tra gần nhất, số lần đứt, các trường chất lượng của `TimeMapping` mới nhất, `trusted`. Operations monitoring nhận số ô ở trạng thái ước lượng theo từng camera.

### 4.7 Overlay vẽ sẵn và bằng chứng

- Overlay renderer vẽ bbox lên các frame có `t_frame` lấy từ ánh xạ; khi chuyển sang dự phòng, nó đánh dấu stream vẽ sẵn là kém chính xác trong trạng thái phiên ([05](05-burned-in-streams-and-gpu-server.md)).
- Snapshot và clip bằng chứng được cắt trên edge từ ring buffer của chính nó, với `ts_capture` theo đồng hồ của nó, như hiện nay: chúng không phụ thuộc vào ánh xạ.

## 5. Hỗ trợ nhiều hãng

### 5.1 Vendor profile

Vendor profile là dữ liệu lưu trong device management cho một model NVR hoặc camera và một dải firmware. Khi commissioning, mỗi NVR và camera được gắn với một profile. Hỗ trợ một hãng mới nghĩa là viết và đo một profile, không phải viết code, miễn là thiết bị nói GB28181 (NVR) và RTSP với H.264 (camera hoặc channel của NVR).

| Trường | Nội dung | Ví dụ (hãng của phase 1; mọi giá trị cần xác nhận bằng M-01 đến M-04) |
|--------|----------|-----------|
| `vendor`, `model_pattern`, `firmware_range`, `kind` | Nhận dạng; `kind` là `nvr` hoặc `camera` | Tên hãng, model và firmware lấy từ công trường (hiện chưa biết) |
| `gb.transport` | Transport signalling và media mà thiết bị hỗ trợ | Signalling TCP, media TCP passive |
| `gb.channel_id_scheme` | Cách đặt channel id: `device_assigned` hoặc `installer_assigned`, kèm mẫu mà công trường dùng | `installer_assigned`, mẫu thống nhất theo từng công trường |
| `gb.stream_select` | Tên thuộc tính SDP và các giá trị để chọn main hoặc sub-stream, hoặc `none` | Lấy từ tài liệu của hãng và đo (M-02) |
| `gb.stream_sent_default` | Stream thiết bị gửi khi không có lựa chọn | Đo (M-02) |
| `rtsp.url_template` | Đường dẫn RTSP cho main và sub-stream của một channel, hoặc `onvif` để đọc từ ONVIF | Mẫu đường dẫn của hãng kèm số channel, một cho main và một cho sub |
| `onvif.profile_s` | ONVIF Profile S có trả stream URI hay không | Đo |
| `encoder.b_frames` | Phải tắt; cách tắt | Đo từ bitstream |
| `encoder.gop`, `encoder.sub_fps` | Khoảng keyframe và tốc độ sub-stream cần có (F_inf, cùng trường nhìn) | Theo từng công trường |
| `time.pass_through` | Kết quả TD-1 và TD-2 cho model này: `yes`, `no`, `unknown` | `unknown` cho đến khi có M-03 và M-04 |
| `time.jitter_limit_ms` | Mức jitter mà vượt quá thì ánh xạ được đánh dấu là yếu | **PROPOSED** 20 |
| `time.ntp` | Thiết bị có theo NTP không và cách đặt | Đo |
| `limits.rtsp_sessions` | Số phiên RTSP mà NVR phục vụ cho mỗi channel (khi edge đọc từ NVR) | Đo |
| `status` | `draft`, `measured`, `approved` | `draft` |

Profile có phiên bản và được duyệt như các mục khác của device management. Một camera có thể ghi đè từng trường riêng lẻ, ví dụ channel id của nó. Một profile có `time.pass_through` là `no` làm các camera của nó chạy ở trạng thái ước lượng (mục 4.6) với lý do rõ ràng.

Chưa model nào của hãng khác được kiểm tra với GB28181. Chưa viết profile nào cho một hãng cho đến khi đo một thiết bị.

### 5.2 ONVIF là đường trung lập về hãng cho edge

Edge cần địa chỉ RTSP của main và sub-stream của từng camera. Có hai cách, giữ cả hai:

- **Template** từ vendor profile, điền số channel.
- **ONVIF Profile S**: edge hỏi camera (hoặc NVR) các media profile và stream URI của từng profile, một khả năng mà edge agent của VMS đã có. Không cần Profile T cho H.264. ONVIF cũng báo đồng hồ của thiết bị (GetSystemDateAndTime), được công cụ kiểm tra commissioning dùng.

Edge chưa có code ONVIF (mục 2); một Profile S client được thêm vào edge agent. URI tìm được được device management ghi vào cấu hình camera sau khi duyệt; unit không tự đổi cấu hình của mình (cấu hình có ký, [15](15-edge-platform-contracts.md) mục 5).

### 5.3 Công cụ kiểm tra khi commissioning

Một công cụ đo, cho từng camera và stream, xem ánh xạ có đáng tin không, và lưu kết quả vào device management. Công cụ chạy khi commissioning, sau mỗi lần thay camera, NVR hay firmware, và khi được yêu cầu.

**Phía edge**, do edge agent chạy theo lệnh từ device management hoặc từ dòng lệnh của unit, trong `check_duration_s` (**PROPOSED** 600):

| Đại lượng | Cách đo | Đạt (**PROPOSED**) |
|-----------|---------|---------------------|
| Stream URI | Template hoặc ONVIF; cả hai nếu cả hai đều được định nghĩa, và so sánh | Mở được URI; tìm thấy main và sub |
| Codec và dạng stream | H.264 profile, độ phân giải, tốc độ frame, khoảng keyframe đọc từ bitstream | Khớp các trường `encoder` của profile |
| B-frame | Picture order count so với thứ tự giải mã | Không có |
| Độ đều của timestamp | Khoảng chênh giữa các RTP timestamp liên tiếp so với khoảng frame danh định | 99,9 % trong phạm vi 1 ms so với danh định (camera gán timestamp từ encoder) |
| Jitter | `arrival - predicted` p50, p95, p99 theo từng cửa sổ | p95 dưới `time.jitter_limit_ms` |
| Độ ổn định offset và drift | Phép khớp của mục 4.4 trong suốt lần kiểm tra | Drift dưới 100 ppm; stability dưới 5 ms |
| Đồng hồ camera | Thời gian thiết bị qua ONVIF so với đồng hồ edge | Có báo; không phải tiêu chí đạt |
| Anchor | Fingerprint của mọi keyframe, lưu cùng kết quả | Ít nhất một cho mỗi `encoder.gop` |

**Phía trung tâm dữ liệu**, do một job của platform chạy trong khi kiểm tra phía edge đang chạy: job mở một phiên video cho camera qua integration API, đọc stream GB trong cùng khoảng thời gian, tính fingerprint mọi keyframe và khớp với các anchor của edge:

| Đại lượng | Đạt (**PROPOSED**) |
|-----------|---------------------|
| Tỷ lệ khớp fingerprint (TD-1) | 99 % keyframe của VMS khớp một anchor của edge |
| Mức khớp khoảng cách (TD-2): chênh lệch giữa khoảng chênh trên timeline của VMS và khoảng chênh của edge cho các keyframe khớp liên tiếp | p99 dưới 1 khoảng frame |
| Số lần đứt (TD-4) trong lần kiểm tra | Không có lần nào không rõ nguyên nhân (mất gói đã được ghi log) |
| Stream được gửi | Main hoặc sub đúng như profile dự kiến |

**Bản ghi kết quả**, trong device management theo từng camera và stream: profile và phiên bản, thời điểm kiểm tra, mọi đại lượng, kết luận `mapping_trusted` hoặc `estimate_only`, lý do, và `view_delay_ms` đo được theo từng protocol nếu đã chạy phép đo đồng hồ quay phim của M-07. Device management gửi kết luận tới unit trong cấu hình camera có ký (`time_mapping: trusted` hoặc `untrusted`), và unit chép nó vào `TimeQuality.trusted`; viewer chỉ dùng ánh xạ khi nó là `trusted` (mục 4.6). Người vận hành xem kết quả theo từng camera.

## 6. Các phép đo trên NVR và camera thật

Bố trí: một NVR và ít nhất một camera thuộc các model của phase 1, một Edge AI unit trong cùng mạng, một instance VMS thử nghiệm bật GB28181, kết nối qua loại uplink của công trường (4G nơi có dùng), một màn hình và một camera quay một đồng hồ độ phân giải cao. Kết quả được đưa vào một báo cáo đo và vào vendor profile.

| ID | Nội dung | Cách làm | Tiêu chí đạt |
|----|----------|----------|--------------|
| M-01 | Đăng ký và live | Thêm NVR vào VMS, nhập thiết lập SIP, liên kết hai channel, mở xem live, chạy 24 h với always-send trên một channel | Đăng ký trong 60 s; catalog liệt kê các channel với id ổn định; live trong vòng 5 s sau khi yêu cầu; 24 h không mất dialog trừ các lần cắt uplink có ghi log; đăng ký lại sau khi NVR khởi động lại |
| M-02 | Stream nào được gửi | INVITE không có phần mở rộng, rồi với từng thuộc tính chọn stream ứng viên lấy từ tài liệu của hãng; đọc độ phân giải và bitrate tại ZLMediaKit | Biết stream được gửi khi không có phần mở rộng; tìm được một thuộc tính chọn stream hoạt động, hoặc ghi nhận là không có |
| M-03 | Cùng ảnh (TD-1) | Edge đọc trực tiếp camera và channel của NVR; job ở trung tâm dữ liệu đọc stream GB; so sánh fingerprint keyframe trong 1 h, cho main và sub | 99 % keyframe của VMS khớp một anchor của edge, cho cả cách đọc trực tiếp và đọc qua NVR |
| M-04 | Cùng nhịp frame (TD-2, TD-3) | Cùng lần ghi như M-03; so sánh khoảng chênh theo từng frame của RTP timestamp ở edge và timestamp PS ở VMS (dump bằng `dump_dir` của ZLMediaKit), và offset giữa chúng | p99 chênh lệch khoảng chênh dưới 1 khoảng frame; offset không đổi trong một phiên |
| M-05 | Output của ZLMediaKit | `modify_stamp` 0 và 2 cho stream GB; đọc fMP4 live, bản ghi MP4, RTSP out và WebRTC qua SRS; cắt uplink 1 s và 5 s | Khoảng chênh được giữ trong 1 ms trừ tại các lần cắt; mỗi lần cắt gây tối đa một lần đứt, được gắn lại ở keyframe tiếp theo; không sai thứ tự PTS |
| M-06 | Drift | Khớp trong 24 h đồng hồ stream của camera với đồng hồ edge theo NTP | Có báo drift; dưới 100 ppm hoặc số lần đặt lại anchor dưới 1 lần mỗi giờ |
| M-07 | Đồng bộ end-to-end | Chạy theo tài liệu 04 mục 8.4 với đồng hồ được quay phim: fMP4 và WebRTC trên các trình duyệt mục tiêu, và playback; ghi `view_delay_ms` theo từng protocol | p95 sai số ánh xạ ≤ T_sync (**PROPOSED** 40 ms, một frame ở 25 fps) |
| M-08 | Dự phòng | Chặn bản tin `timemap`; đánh dấu ánh xạ không đáng tin; dùng một trình duyệt không có encoded transform | Ô chuyển sang trạng thái ước lượng trong `anchor_timeout_ms`, có nhãn, bbox nằm trong sai số của ước lượng; trở lại khi có anchor tiếp theo |
| M-09 | Nhiễu loạn | Khởi động lại camera, khởi động lại NVR, khởi động lại edge, bước nhảy NTP trên edge | Ánh xạ được gắn lại trong hai keyframe sau khi video trở lại; không bbox nào được vẽ từ phiên cũ hơn |
| M-10 | Tải của NVR | Edge đọc main và sub của mọi channel từ NVR trong khi NVR ghi hình và phục vụ GB28181 | Không mất frame trên đường nào; ghi lại giới hạn phiên RTSP của NVR |
| M-11 | B-frame | Camera bật B-frame, rồi tắt | Công cụ kiểm tra commissioning báo B-frame; khi tắt B-frame thì mọi phép kiểm tra đều đạt |
| M-12 | Chi phí | CPU của edge cho fingerprint, CPU của trình duyệt cho fingerprint với 16 ô | Edge dưới 1 % của một core cho mỗi 10 camera; trình duyệt dưới 2 % cho mỗi ô (**PROPOSED**) |

Cho đến khi M-03, M-04 và M-07 đạt cho một model, các camera của model đó chạy ở trạng thái ước lượng.

## 7. Các quyết định

**Kết nối camera ở phase 1.** Mọi camera ở công trường có NVR, dù có hay không có phân tích AI, đến VMS qua NVR của công trường bằng GB28181. Edge AI unit không relay video: nó pull sub-stream của từng camera có AI để suy luận và main stream để lấy ring buffer cho bằng chứng, từ camera hoặc từ NVR, còn phần relay vẫn được giữ trong bản build và tắt theo từng camera. Không dùng cách đăng ký cloud riêng của hãng qua gateway. NVR ở phase 1 thuộc một hãng; các hãng khác được thêm qua vendor profile (mục 5). Ở chỗ khác với các tài liệu 02, 11 và 16, vốn mô tả edge chuyển tiếp video, tài liệu này được áp dụng.

**Giữ bbox khớp với frame khi không có SEI của edge.** Time mapping của mục 4 được dùng cho từng camera đã qua bước kiểm tra commissioning trên đúng model NVR và camera thật (mục 5.3 và 6), tự động chuyển sang ước lượng độ trễ phía client, hiển thị là kém chính xác, khi không anchor nào khớp, mapping không được tin cậy hoặc bên đọc không thấy được frame đã mã hóa. Không chèn SEI tại trung tâm dữ liệu, vì cách đó thêm một đường media thứ hai cho mọi camera. SEI thời điểm ghi hình của các tài liệu 02 và 04 vẫn có hiệu lực cho camera nào bật forward; với các camera đó SEI được ưu tiên và mapping không được dùng.

## Điểm còn mở

- Mọi giá trị đánh dấu PROPOSED, trước hết là độ dài đầu vào của fingerprint, `timemap_period_ms`, `anchor_timeout_ms`, các tiêu chí đạt của commissioning và T_sync.
- NVR của phase 1 có chuyển nguyên vẹn ảnh và nhịp frame của camera hay không (M-03, M-04): ẩn số chính của thiết kế.
- Cách SRS đổi RTMP timestamp thành RTP timestamp và sender report của WebRTC (chưa đọc).
- Trình duyệt có hỗ trợ truy cập frame đã mã hóa cho WebRTC (`RTCRtpScriptTransform`) hay không, vốn đã là điểm mở cho SEI ([04](04-detection-metadata-and-overlay.md) mục 8.2).
- Backfill bản ghi ở trung tâm từ NVR sau khi uplink gián đoạn.
- Thuộc tính chọn stream GB28181 của từng hãng (M-02).
- Việc giao retained message cho subscription `timemap` theo từng camera trên broker của platform.

## Tài liệu liên quan

- [02. Edge AI unit](02-edge-ai-unit.md)
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md)
- [11. Giải pháp Edge AI](11-edge-ai-solution.md)
- [12. Đặc tả giao diện cho consumer](12-consumer-interface-specification.md)
- [15. Hợp đồng giữa edge và platform](15-edge-platform-contracts.md)
- [16. Tổng quan kiến trúc](16-architecture-overview.md)
