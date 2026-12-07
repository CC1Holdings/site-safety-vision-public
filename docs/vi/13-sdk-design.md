# 13. Thiết kế SDK

## Mục đích

Tài liệu này là thiết kế của các SDK cho consumer hiện thực [12. Đặc tả giao diện cho consumer](12-consumer-interface-specification.md). Tài liệu mô tả hành vi của các SDK: hình dạng API công khai, các thành phần bên trong, máy trạng thái, thuật toán, mô hình lỗi, quy tắc bảo mật và chiến lược kiểm thử. Tài liệu được viết cho các kỹ sư xây dựng SDK và cho các kỹ sư của hệ thống consumer đầu tiên, ứng dụng web "công trường số" (frontend React và backend Node.js TypeScript, cả hai đều nhận metadata feed). Tài liệu đủ chính xác để SDK TypeScript và SDK Go, do những người khác nhau xây dựng từ đó, hoạt động giống nhau; ở chỗ một quy tắc có thể hiểu theo hai cách, tài liệu này chọn một cách và nói rõ điều đó.

Quan hệ với các tài liệu khác:

- Tài liệu 12 sở hữu hợp đồng trên đường truyền: topic, các trường CONNECT, cách xử lý token, reason code, quy tắc khoảng trống, request và response, giới hạn và danh mục kiểm thử tuân thủ (CI-01 đến CI-49). Tài liệu này không nhắc lại; với mỗi quy tắc giao thức, tài liệu dẫn mục hoặc mục CI tương ứng. **Khi có mâu thuẫn về hợp đồng trên đường truyền, tài liệu 12 được ưu tiên.**
- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md) sở hữu các trường của bản tin (mục 3 và 4), phiên bản (mục 6), đồng bộ overlay (mục 8), hiển thị (mục 9) và playback (mục 10).
- [06. Giao diện tích hợp](06-integration-interfaces.md) sở hữu các thao tác logic (mục 5), tên lỗi (mục 6) và các bước tích hợp profile A (mục 9).

Các điều chủ dự án đã quyết định và được coi là đã cho ở đây:

- SDK được cung cấp bằng TypeScript (một package; trình duyệt qua MQTT 5 trên WebSocket với TLS, Node.js qua MQTT 5 trên TCP với TLS) và bằng Go (MQTT 5 trên TCP với TLS).
- SDK nằm trong một repository riêng, `site-safety-sdk`, không thuộc phần công bố này.
- SDK được kiểm chứng với một bộ giả lập (simulator) publish các bản tin mẫu qua một broker MQTT 5 cục bộ, vì chưa có nền tảng nào được triển khai để kiểm thử với SDK.
- Bản tin phát hiện dùng QoS 0 và sự kiện dùng QoS 1; bản tin phát hiện bị lỡ được tìm ra qua khoảng trống `frame_seq` và được đọc lại từ Metadata store bằng hỏi-đáp MQTT 5.
- Trình duyệt không bao giờ giữ thông tin xác thực phía server của consumer: consumer backend yêu cầu một metadata token có thời hạn ngắn và chuyển nó cho trình duyệt.

Các quy tắc dùng trong tài liệu này:

- Mọi giá trị "cần đặt" của tài liệu 12 mà SDK cần để hành động (timer, số đếm, tỷ lệ) là một tùy chọn bắt buộc **không có giá trị mặc định dựng sẵn**. Các giá trị chỉ giới hạn những gì SDK gửi đi (Receive Maximum, Maximum Packet Size, Topic Alias Maximum, độ dài Client Identifier, số request đồng thời) là tùy chọn; khi không đặt, mặc định của MQTT 5 được áp dụng và không có kiểm tra nào (SD-11).
- Mọi thứ tài liệu 12 đánh dấu **PROPOSED** được hiện thực sau cùng nhãn **PROPOSED** trong mã nguồn SDK (mỗi ngôn ngữ có một module chứa các tên topic, quy tắc property và giá trị trạng thái được đề xuất, nên một thay đổi sau khi chủ dự án xác nhận chỉ chạm vào một chỗ). Ở chỗ tài liệu này chọn một mặc định trong khi một câu hỏi cho chủ dự án còn mở, mặc định đó cũng được gắn nhãn **PROPOSED** và câu hỏi được liệt kê ở mục 13.2.
- Ở chỗ chính SDK phải chọn (thư viện, bố cục, tên API), lựa chọn và lý do được nêu tại chỗ quyết định và được liệt kê ở mục 13.1 với một id SD-nn.
- Hai ngôn ngữ cung cấp cùng các khả năng dưới các tên trong bảng tương đương ở mục 4.6. Chỉ overlay helper và các React hook là chỉ có trong TypeScript.

## 1. Phạm vi và những gì không làm

### 1.1 Những gì SDK làm

| Khả năng | Nguồn trong tài liệu 12 |
|------------|---------------|
| Lấy token từ ứng dụng qua một callback token provider, kết nối, làm mới trước khi hết hạn, kết nối lại | Mục 4, 5.1, 5.2, 5.5, 12 |
| Subscribe bản tin phát hiện và sự kiện theo từng camera hoặc bằng wildcard, và unsubscribe | Mục 6.1 đến 6.3 |
| Giải mã `Detection`, `ViolationEvent` và `StoredDetectionsResponse` thành giá trị có kiểu | Mục 7, 8.1 đến 8.7 |
| Giữ một trạng thái cho mỗi sự kiện và chỉ giao các revision mới hơn; áp dụng bộ lọc sự kiện lúc gửi request ở phía client | Mục 9.2 |
| Báo rằng có thể đã lỡ sự kiện và chạy phần lấy bù sự kiện của ứng dụng | Mục 5.5, 12.4, CI-48 |
| Phát hiện khoảng trống `frame_seq` theo từng camera và, khi được bật, đọc bù chúng từ Metadata store | Mục 10 |
| Đọc bản tin phát hiện đã lưu cho một khoảng, với việc chia trang và chia chunk được ẩn khỏi ứng dụng | Mục 8.6, 8.7, 10.2 |
| Báo trạng thái kết nối, trạng thái subscription, lỗi và bộ đếm theo từng camera | Mục 12, CI-39 |
| Chỉ cho trình duyệt: một buffer theo thời gian cho mỗi camera để khớp overlay | Mục 11; tài liệu 04, mục 8.1 |

### 1.2 Những gì SDK không làm

- **Không có video.** SDK không mở, phát, giải mã hay ghi video, và không gọi Stream access service để lấy session video (tài liệu 12, mục 1.2; tài liệu 06, mục 4).
- **Không có client cho API HTTP.** SDK không gửi request HTTP nào tới nền tảng. Request token, "List cameras", "Fetch event", polling sự kiện và webhook vẫn thuộc về ứng dụng (tài liệu 12, mục 1.4). Các cầu nối duy nhất là callback token provider (mục 3.2) và callback lấy bù sự kiện (mục 3.6), cả hai do ứng dụng hiện thực.
- **Không vẽ.** Overlay helper trả về các box theo tọa độ chuẩn hóa; việc ánh xạ tọa độ, letterbox và kiểu dáng box vẫn thuộc về ứng dụng (tài liệu 04, mục 9).
- **Không phân tích SEI.** Bố cục SEI và UUID chưa được chốt (tài liệu 12, mục 11, điểm còn mở); việc đọc thời điểm ghi hình của frame đang hiển thị được để lại cho phần tích hợp player (mục 7).
- **Không publish** gì ngoài request đọc bản tin phát hiện đã lưu (tài liệu 12, mục 1.2, CI-11). SDK không bao giờ publish will message (CI-38).
- **Không có bản tin health, lệnh, log của edge hay backfill.** SDK không sinh mã cho `health.proto`, `command.proto` hay `edge_log.proto` và không bao giờ subscribe các topic đó (tài liệu 12, mục 1.3 và 13, CI-10).

### 1.3 Những gì bản build cho trình duyệt được và không được làm

| Được | Không được |
|-----|---------|
| Chỉ kết nối qua MQTT 5 trên WebSocket với TLS | Mở kết nối TCP, hoặc cung cấp bất kỳ transport không mã hóa nào (CI-01) |
| Nhận token, subject, thời điểm hết hạn, thời hạn hiệu lực và `cid_prefix` từ token provider của ứng dụng | Nhận, giữ hoặc đòi thông tin xác thực client (CI-06) |
| Giữ token trong bộ nhớ trong suốt vòng đời kết nối | Ghi token vào `localStorage`, `sessionStorage`, IndexedDB hay cookie (CI-42), hoặc đặt nó vào URL, query string hay sub-protocol (CI-41) |
| Kết nối với Clean Start 1 và Session Expiry Interval 0 | Dùng persistent session (CI-07); tùy chọn này bị từ chối lúc chạy |
| Hỏi ứng dụng các sự kiện kể từ trạng thái cuối cùng nó biết sau mỗi lần subscribe (lại) | Tự gọi thao tác liệt kê sự kiện của nền tảng (tài liệu 12, mục 5.5) |
| Dùng overlay helper và các React hook | Import module dựng sẵn của Node.js (mục 3.8) |

## 2. Bố cục repository `site-safety-sdk`

### 2.1 Bố cục

```text
site-safety-sdk/
  proto/sitesafety/v1/        bản sao giống từng byte của sáu file .proto
  proto/SOURCE                repository gốc, commit và SHA-256 của mỗi file được sao chép
  buf.yaml, buf.gen.yaml      lint, kiểm tra thay đổi phá vỡ tương thích và sinh mã cho cả hai ngôn ngữ
  api-map.yaml                tên TypeScript sang tên Go cho mọi mục công khai (mục 4.6); được kiểm tra trong CI
  ts/                         package TypeScript (trình duyệt và Node.js)
    src/core/                 session, registry, codec, sequencer, gap filler, query, events, errors, clock, log
    src/transport/            transport WebSocket (trình duyệt và Node.js), transport TCP (chỉ Node.js)
    src/overlay/              overlay buffer (dùng trong trình duyệt; không truy cập DOM)
    src/react/                các React hook tùy chọn
    src/testing/              entry chỉ cho kiểm thử: đồng hồ giả (fake clock), random có seed, createClient nhận chúng
    src/gen/                  mã sinh tự động, nội bộ, không bao giờ export
    src/index.browser.ts      entry point cho trình duyệt
    src/index.node.ts         entry point cho Node.js
    test/                     kiểm thử đơn vị, bộ chạy vector, kiểm thử tích hợp với bộ giả lập, kiểm thử trình duyệt
  go/                         Go module example.com/site-safety-sdk/go
    sitesafetyv1/             mã sinh tự động; đường dẫn cố định bởi go_package (tài liệu 12, mục 13)
    sitesafety/               API công khai
    internal/                 session, registry, codec, sequencer, gap filler, query, events
    internal/testhooks/       đồng hồ giả và random có seed cho kiểm thử của chính module
  simulator/                  chương trình Go: broker MQTT 5 nhúng, publisher, phần thay thế store, phần thay thế cấp token
    scenarios/                script kịch bản (mục 10.3)
  conformance/
    vectors/                  payload nhị phân và giá trị giải mã mong đợi, dùng chung cho cả hai ngôn ngữ
    sequences/                chuỗi đầu vào cho sequencer và bộ đọc bù cùng hiệu ứng mong đợi, dùng chung cho cả hai ngôn ngữ
    rules/                    file dữ liệu quy tắc (bộ lọc sự kiện, endpoint, Server Reference), dùng chung cho cả hai ngôn ngữ
    gen/                      bộ sinh bằng Go cho các vector, chuỗi và file quy tắc
  examples/
    react-viewer/             frontend React: token từ backend của nó, các ô camera, overlay buffer, bảng sự kiện
    node-backend/             backend Node.js: token provider với thông tin xác thực client, endpoint token cho trình duyệt, endpoint lấy bù sự kiện, bản tin phát hiện có đọc bù khoảng trống
    go-consumer/              consumer backend viết bằng Go có đọc bù khoảng trống
```

### 2.2 Bản sao proto và cách giữ nó đồng bộ

Các file `.proto` trong `site-safety-vision/proto/sitesafety/v1/` được sao chép nguyên vẹn vào `proto/sitesafety/v1/`. Cả sáu file đều được sao chép để bản sao có thể so sánh từng byte với nguồn của nó; mã chỉ được sinh cho `detection.proto`, `event.proto` và `query.proto` (tài liệu 12, mục 13).

- `proto/SOURCE` ghi repository nguồn, commit mà bản sao được lấy từ đó và SHA-256 của mỗi file. Một script đồng bộ làm mới bản sao và file này; đó là cách duy nhất để bản sao thay đổi.
- CI kiểm tra rằng SHA-256 của mỗi file bằng giá trị trong `proto/SOURCE`, chạy `buf lint`, và chạy `buf breaking` so với bản sao của bản phát hành SDK gần nhất. Một thay đổi phá vỡ tương thích làm build thất bại, trừ khi bản phát hành được lên kế hoạch là một lần đổi phiên bản schema (mục 12).
- Repository nào là nguồn của các file `.proto` (repository này hay repository phần mềm edge) là một câu hỏi cho chủ dự án (tài liệu 12, điểm còn mở). `proto/SOURCE` ghi lại nguồn nào đang có hiệu lực; cách kiểm tra là như nhau.

### 2.3 Chính sách build và mã sinh tự động

- Việc sinh mã dùng `buf generate` với `protoc-gen-es` (TypeScript) và `protoc-gen-go` (Go) (SD-03, SD-04, SD-06).
- Mã sinh tự động được commit ở cả hai ngôn ngữ. CI sinh lại và thất bại khi có bất kỳ khác biệt nào (SD-34). Lý do: consumer Go không chạy được bộ sinh mã khi tải module, và mã đã commit làm cho các thay đổi của mã sinh tự động hiện ra khi review.
- Các kiểu sinh tự động là một lớp nội bộ. API công khai cung cấp các kiểu viết tay ở cả hai ngôn ngữ (SD-07), vì giá trị công khai khác giá trị trên đường truyền: `bbox` được giải mã về 0..1 (CI-16), số nguyên 64 bit được kiểm tra phạm vi trong TypeScript (CI-18), và trường vắng mặt phải phân biệt được với giá trị không (CI-17).
- Trong Go, package sinh tự động `sitesafetyv1` import được vì đường dẫn của nó cố định bởi `go_package`, nhưng nó không thuộc API được hỗ trợ và có một chú thích package nói rõ điều đó.

## 3. API công khai, TypeScript

Tên package `@example/site-safety-sdk`, được publish lên npm registry của GitHub Packages thuộc tổ chức (SD-42). Các tên dưới đây là API; phần thân được lược bỏ.

### 3.1 Tạo client và các tùy chọn

```ts
import { createClient } from "@example/site-safety-sdk";

const client = createClient({
  endpoint: "wss://…",            // từ onboarding hoặc từ grant; không bao giờ hard-code (tài liệu 12, mục 3)
  tokenProvider,                  // mục 3.2
  timing: { … },                  // nhóm bắt buộc, xem bảng
  gapFill: { … },                 // nhóm tùy chọn; khi có thì mọi trường của nó đều bắt buộc
  eventRetentionMs,               // bắt buộc khi subscribe sự kiện
  // tùy chọn: instance, useGrantEndpoints, allowedRedirectHosts, tls, persistentSession,
  // receiveMaximum, maximumPacketSize, topicAliasMaximum, maxClientIdLength,
  // maxConcurrentRequests, staleDetectionMs, eventCatchUp, logger, metrics
});
```

Mỗi tùy chọn, tên Go của nó và quy tắc của nó. "Bắt buộc" nghĩa là `createClient` và `NewClient` thất bại với `ConfigError` khi thiếu tùy chọn đó; SDK không giữ giá trị mặc định nào cho nó.

| Tùy chọn TypeScript | Trường hoặc tùy chọn Go | Bắt buộc | Nguồn và quy tắc |
|-------------------|--------------------|----------|-----------------|
| `endpoint` | `Config.Endpoint` | Có | Tài liệu 12 mục 3. Scheme `wss://` (trình duyệt) hoặc `mqtts://` hoặc `wss://` (Node.js, Go: chỉ `mqtts://`); các scheme khác bị từ chối (CI-01). Cú pháp (**PROPOSED**, SD-28): `mqtts://host:port` với port bắt buộc (tài liệu 12 mục 3 không đặt mặc định), từ 1 đến 65535 và không có path, kể cả `/`; `wss://host[:port]/path` với port tùy chọn và cho phép path; host gồm một hay nhiều ký tự `a-z`, `0-9`, `.`, `-`, hoặc một địa chỉ IPv6 đặt trong ngoặc vuông, chữ hoa bị từ chối; thông tin người dùng, query (kể cả `?` rỗng) và fragment bị từ chối |
| `tokenProvider` | `Config.Tokens` | Có | Mục 3.2 |
| `timing.keepAliveS` | `Config.Timing.KeepAlive` | Có | Tài liệu 12, mục 4.2, cần đặt; Server Keep Alive từ CONNACK được ưu tiên |
| `timing.renewAtFraction` | `Config.Timing.RenewAtFraction` | Có | Tài liệu 12, mục 5.5, cần đặt; lớn hơn 0 và nhỏ hơn 1 |
| `timing.backoff.baseMs`, `.capMs`, `.resetAfterMs` | `Config.Timing.Backoff.Base`, `.Cap`, `.ResetAfter` | Có | Tài liệu 12, mục 12.4, cần đặt |
| `timing.request.requestTimeoutMs` | `Config.Timing.Request.RequestTimeout` | Có | Tài liệu 12, mục 10.2 (Message Expiry Interval), cần đặt |
| `timing.request.firstChunkTimeoutMs` | `Config.Timing.Request.FirstChunkTimeout` | Có | Tài liệu 12, mục 10.2, cần đặt. Bị từ chối khi nhỏ hơn `requestTimeoutMs` làm tròn lên số giây nguyên (**PROPOSED**, câu hỏi cho chủ dự án OQ-2) |
| `timing.request.interChunkTimeoutMs` | `Config.Timing.Request.InterChunkTimeout` | Có | Tài liệu 12, mục 10.2, cần đặt |
| `timing.request.maxConsecutiveFailures` | `Config.Timing.Request.MaxConsecutiveFailures` | Có | Tài liệu 12, mục 10.2, cần đặt |
| `timing.lateStreakLimit` | `Config.Timing.LateStreakLimit` | Có | Tài liệu 12, mục 10.1, dòng 5, cần đặt |
| `gapFill.firstDelayMs`, `.repeatEveryMs`, `.maxGapAgeMs` | `WithGapFill(GapFill{FirstDelay, RepeatEvery, MaxGapAge, …})` | Khi dùng đọc bù | Tài liệu 12, mục 10.1, cần đặt |
| `gapFill.pageLimit` | `GapFill.PageLimit` | Khi dùng đọc bù | Tài liệu 12, mục 8.6 và 10.1 |
| `gapFill.maxRangeMs`, `.maxRangesPerGap` | `GapFill.MaxRange`, `GapFill.MaxRangesPerGap` | Khi dùng đọc bù | Tài liệu 12 mục 10.1 và 14 (độ dài khoảng tối đa và số khoảng tối đa cho mỗi khoảng trống, cả hai đều phải được đặt); khoảng trống có khoảng đọc dài hơn `maxRangeMs × maxRangesPerGap` sẽ không bao giờ được đọc (mục 5.8, **PROPOSED**) |
| `gapFill.maxOpenGaps` | `GapFill.MaxOpenGaps` | Khi dùng đọc bù | Giới hạn của SDK, mục 5.8 (SD-65) |
| `eventRetentionMs` | `WithEventRetention(d)` | Khi subscribe sự kiện | Mục 3.6; `Infinity` (Go: `sitesafety.KeepAllEvents`) giữ mọi thứ và phải được truyền tường minh (SD-16) |
| `instance` | `WithInstance(s)` | Không (có khi dùng `persistentSession`) | Bộ ký tự của tài liệu 12, mục 4.2. Khi bỏ trống: 12 ký tự hex chữ thường lấy từ nguồn ngẫu nhiên |
| `useGrantEndpoints` | `WithGrantEndpoints()` | Không | Mục 3.2 (**PROPOSED**, tài liệu 12, mục 3 và 5.2) |
| `allowedRedirectHosts` | `WithAllowedRedirectHosts(...string)` | Không; mặc định rỗng | Mục 5.2, Server Reference (**PROPOSED**, OQ-3) |
| `tls: { ca, minVersion }` | `WithTLS(TLSOptions{RootCAs, MinVersion})` | Không | Chỉ Node.js và Go; mục 9.2. Go: `MinVersion` thấp hơn TLS 1.2 hoặc cao hơn TLS 1.3 là `ConfigError` |
| `persistentSession: { sessionExpiryS }` | `WithPersistentSession(d)` | Không | Chỉ Node.js và Go; bị từ chối trong trình duyệt (CI-07). Tài liệu 12, mục 4.2, cần đặt |
| `receiveMaximum`, `maximumPacketSize`, `topicAliasMaximum` | `WithConnectLimits(receiveMaximum, maximumPacketSize, topicAliasMaximum)` | Không | Tài liệu 12, mục 4.2; không có trong CONNECT khi không đặt (CI-36, SD-27) |
| `maxClientIdLength` | `WithMaxClientIDLength(n)` | Không | Tài liệu 12, mục 4.2; chỉ kiểm tra khi được đặt |
| `maxConcurrentRequests` | `WithMaxConcurrentRequests(n)` | Không | Tài liệu 12, mục 14; khi được đặt, các request vượt mức này vào hàng đợi |
| `staleDetectionMs` | (không áp dụng) | Không | Chỉ trình duyệt, mục 5.9 |
| `eventCatchUp` | `WithEventCatchUp(fn)` | Trình duyệt: khi subscribe sự kiện. Trường hợp khác: không | Mục 3.6 |
| `logger` | `WithLogger(*slog.Logger)` | Không | Mục 8.2 |
| `metrics` | `WithMetrics(sink)` | Không | Mục 5.10 |
| `clock`, `random` | (`testhooks` nội bộ) | Chỉ khi kiểm thử | Chỉ được `createClient` từ subpath `./testing` nhận; các entry point production từ chối chúng (SD-56) |

Các quy tắc khác khi tạo client:

- `ConfigError` chỉ nêu tên của mỗi tùy chọn thiếu hoặc không hợp lệ; nó không bao giờ chứa giá trị của tùy chọn (mục 9.1).
- `persistentSession` mà không có `instance` tường minh bị từ chối, vì một instance ngẫu nhiên ở mỗi lần tiến trình khởi động sẽ để lại các session mồ côi trên bus (tài liệu 12, mục 5.4, quy tắc 8).
- `instance` phải khớp bộ ký tự của tài liệu 12, mục 4.2. Khi `maxClientIdLength` được đặt, Client Identifier dựng được sẽ được kiểm tra theo giá trị đó.
- Các mục `allowedRedirectHosts` là tên host chính xác hoặc mẫu `*.suffix`; mẫu `*.suffix` chỉ khớp với host có ít nhất một nhãn đứng trước hậu tố.
- Client chưa kết nối cho đến khi gọi `start()`.

### 3.2 Token provider

```ts
type TokenProvider = (request: {
  reason: "initial" | "renewal" | "expired" | "rejected";
  signal: AbortSignal;
}) => Promise<TokenGrant>;

interface TokenGrant {
  token: string;            // mờ đục; được bọc ngay trong một Secret (mục 9.1)
  subject: string;          // gửi làm User Name (tài liệu 12, mục 4.2, CI-05)
  expiresAt: number;        // epoch UTC tính bằng ms (tài liệu 12, mục 5.2)
  lifetimeMs?: number;      // từ đầu ra thời hạn hiệu lực của token (tài liệu 12, mục 5.2 và 5.5, PROPOSED)
  cidPrefix: string;        // tài liệu 12, mục 4.2 và 5.2, CI-04
  endpoints?: { tcp?: string; websocket?: string };  // PROPOSED, tài liệu 12, mục 3 và 5.2
}

class TokenRefusedError extends Error {}  // provider ném ra khi request token bị từ chối
```

- Trong trình duyệt, ứng dụng hiện thực provider bằng cách gọi backend của chính nó qua HTTPS (tài liệu 12, mục 5.1). Trong Node.js, provider gọi Stream access service bằng thông tin xác thực client, thứ mà SDK không bao giờ thấy.
- SDK không bao giờ giải mã token (CI-04, CI-05). Thời điểm làm mới được tính từ `lifetimeMs` khi có, nếu không thì từ `expiresAt` (mục 5.2, SD-30).
- Một grant được kiểm tra trước khi dùng: `token` không rỗng, có `subject`, có `cidPrefix` dưới dạng chuỗi, `expiresAt` là số hữu hạn (Go: khác không), và `lifetimeMs`, nếu được cung cấp, là số hữu hạn. Grant không đạt kiểm tra sẽ gây `TokenProviderError` và không được dùng. `cidPrefix` hiện diện nhưng vi phạm quy tắc ký tự của tài liệu 12 mục 4.2 sẽ gây `ConfigError` và client dừng (mục 8.1; SD-72). SDK không so sánh `expiresAt` với đồng hồ cục bộ để chấp nhận hoặc từ chối grant (tài liệu 12 mục 5.5): grant có `expiresAt` không muộn hơn giờ cục bộ vẫn được dùng; khi không có `lifetimeMs`, không lên lịch làm mới grant đó, báo `ClockSkewWarning` một lần và client dựa vào DISCONNECT 0xA0; khi có `lifetimeMs`, hoàn toàn không tham chiếu đồng hồ cục bộ (mục 5.2).
- **Ghim subject (PROPOSED, câu hỏi cho chủ dự án OQ-7).** Grant đầu tiên cố định `subject` và `cidPrefix` trong suốt vòng đời của client (mục 5.2). Một grant sau đó có `subject` hoặc `cidPrefix` khác không bao giờ được dùng cho CONNECT; client dừng với `SubjectChangedError` và ứng dụng tạo một client mới cho người dùng kia (SD-45).
- Khi có `endpoints` và `useGrantEndpoints` được đặt, SDK dùng endpoint của grant cho kết nối kế tiếp (**PROPOSED**, tài liệu 12 mục 3). Endpoint của grant phải qua cùng các kiểm tra như `endpoint` (mục 3.1). Khi đặt `useGrantEndpoints`, grant có endpoint dành cho transport của nền tảng không qua các kiểm tra này là grant không hợp lệ (`TokenProviderError`, backoff) (**PROPOSED**).
- `reason` cho ứng dụng biết vì sao nó được hỏi: kết nối đầu tiên, làm mới theo kế hoạch, hết hạn (tài liệu 12, mục 5.5 và 12.4), hoặc token bị từ chối (CONNACK 0x86, CONNACK 0x87 với `not_authorized` hoặc không có `error`, DISCONNECT 0x98 hoặc 0x87, tài liệu 12, mục 12.1 và 12.2).
- **Lỗi của provider.** Provider được gọi bởi một bên gọi tại một thời điểm; một nhu cầu token thứ hai trong khi một lần gọi đang diễn ra sẽ chờ lần gọi đó và dùng kết quả của nó. `signal` của nó bị hủy bởi `close()`. Lỗi của provider là lỗi có thể thử lại: client chuyển sang backoff (cùng bộ đếm với kết nối lại) và báo `TokenProviderError`. Lỗi không thể thử lại, và client dừng, khi provider ném `TokenRefusedError` hoặc khi lý do của request là `rejected` (mục 6.1, SD-60).

### 3.3 Vòng đời

| Thành phần | Ý nghĩa |
|--------|---------|
| `start(options?: { signal?: AbortSignal }): Promise<void>` | Yêu cầu token và kết nối. Resolve tại CONNACK 0x00 đầu tiên. Reject khi client vào `stopped` hoặc `closed` trước đó. Vẫn chờ trong lúc backoff; hủy `signal` thì bỏ cuộc, đóng client và reject với `signal.reason`. Lần gọi thứ hai trả về cùng promise khi promise còn đang chờ; khi gọi ở `stopped`, nó khởi động lại, hỏi provider với reason `initial` và giữ nguyên các token bị từ chối, cờ thử lại sau khi bị từ chối, bộ đếm backoff và subject đã ghim (mục 6.1; SD-73) |
| `close(): Promise<void>` | Idempotent; được phép gọi từ mọi trạng thái và từ bên trong một handler. Gửi DISCONNECT 0x00 khi đang kết nối, hủy lần gọi provider, làm các request đang chờ thất bại với `ClosedError`, xóa mọi bản sao của token. Sau khi nó resolve, không handler nào được gọi và không còn timer nào. Trạng thái đã đóng là cuối cùng: mọi lần gọi sau đó thất bại với `ClosedError` |
| `state` | Trạng thái kết nối hiện tại (mục 6.1) |
| `on("state", fn)` | Các thay đổi trạng thái, kèm reason code và user property `error` gây ra chúng |
| `on("error", fn)` | Lỗi và cảnh báo được báo cho ứng dụng (mục 8); mỗi lỗi có `fatal: boolean` |
| `on("eventsMayBeMissed", fn)` | Mục 3.6 (CI-48) |
| `stats(camera?)` | Bộ đếm theo từng camera (CI-39) và tổng (mục 5.10) |

`on(name, fn)` trả về một hàm gỡ listener. Handler có thể gọi `close()` trên client hoặc trên bất kỳ handle nào; lời gọi có hiệu lực trước callback kế tiếp.

### 3.4 Subscription

```ts
const sub = client.detections({ siteId, cameraId }, onDetection, {
  onGap,          // phát hiện một khoảng trống đếm được (mục 5.6)
  onRecovered,    // bản tin phát hiện được đọc lại từ store (mục 5.8)
  onGapClosed,    // khoảng trống đủ, bỏ cuộc, đóng do lỗi hoặc quá lớn để đọc, kèm số đã khôi phục, số bị mất và số không khôi phục được
  onReset,        // thấy frame_seq bị đặt lại (dòng 4); không bao giờ là khoảng trống
  onLate,         // bản tin của dòng 5, với lý do "late" hoặc "duplicate" (mục 5.6)
  onState,        // thay đổi trạng thái của subscription
});
await sub.ready;  // resolve ở lần cấp quyền đầu tiên, reject ở lần từ chối đầu tiên
sub.close();      // giải phóng handle này; xem bên dưới

const evSub = client.events({ siteId, cameraId }, onEvent, {
  filter: { rules, minSeverity, verification, alertRaised },  // phía client, PROPOSED (tài liệu 12, mục 9.2)
  onState,
});
```

- Dạng mặc định và được khuyến nghị là topic chính xác cho mỗi camera (tài liệu 12, mục 6.2). Trình duyệt subscribe khi một ô camera hiện ra và đóng handle khi ô bị ẩn hoặc bị đóng (tài liệu 12, mục 6.2, đoạn cuối; tài liệu 04, mục 9, các nút bật tắt).
- Các dạng wildcard là `client.detectionsForSite(siteId, …)`, `client.detectionsForAll(…)`, `client.eventsForSite(siteId, …)` và `client.eventsForAll(…)`. Chúng chỉ tạo ra các filter được tài liệu 12, mục 6.2 cho phép (CI-10). SDK không bao giờ cần wildcard để hoạt động (CI-46).
- Tùy chọn subscription và QoS tối đa theo tài liệu 12, mục 6.3 và CI-09.
- **Trạng thái của handle.** Mỗi handle có `state`: `pending` (chưa được báo nhận trên kết nối hiện tại), `active`, `refused` (kèm `error`), `closed`; tùy chọn `onState(state, error?)`; và `ready: Promise<void>`. Một lần từ chối cũng được gửi tới `on("error")` kèm handle; một wildcard bị từ chối bằng SUBACK 0x87 mang `wildcardRefused: true`, để ứng dụng có thể chuyển về subscription chính xác. Sau một grant mới, filter bị từ chối được thử lại và trạng thái có thể thay đổi. Việc tạo subscription không bao giờ ném lỗi vì lý do trên đường truyền và không bao giờ chờ; nó chỉ ném `ConfigError` (định danh không hợp lệ, thiếu `eventRetentionMs`, thiếu `eventCatchUp` trong trình duyệt) hoặc `ClosedError`.
- **Nhiều handle.** Registry đếm số handle theo từng topic filter. SUBSCRIBE được gửi khi handle đầu tiên của một filter được tạo, UNSUBSCRIBE khi handle cuối cùng bị đóng. Trạng thái sequencer, các khoảng trống đang mở và nguồn cấp overlay của một camera tồn tại chừng nào còn handle nào bao phủ camera đó. Một camera được bao phủ bởi một wildcard filter đã đăng ký thì không được subscribe thêm bằng topic chính xác: registry chỉ gửi filter rộng nhất đã đăng ký và chuyển mỗi bản tin tới mọi handle bao phủ camera của nó; khi handle wildcard bị đóng, các filter chính xác còn được giữ sẽ được subscribe trước khi wildcard bị unsubscribe (tài liệu 12, mục 6.2). Với persistent session, các filter có handle cuối cùng bị đóng trong lúc mất kết nối được giữ trong một danh sách chờ unsubscribe và UNSUBSCRIBE được gửi sau CONNACK 0x00 kế tiếp. `close()` trên một handle là idempotent; sau khi nó trả về, các callback của handle không được gọi nữa (SD-51, SD-52).
- Một filter đã đăng ký được gửi lại sau mỗi CONNACK 0x00, trừ filter đã bị từ chối với token đang dùng (mục 5.4, CI-08).

**Hình dạng: listener callback, không phải async iterator (SD-08).** Một subscription live giao bản tin qua callback và trả về một handle. Lý do: bản tin phát hiện dùng QoS 0 và giá trị mới nhất là quan trọng nhất, nên một async iterator đệm bản tin cho đến khi consumer lấy sẽ hoặc phình ra không có giới hạn, hoặc cần một chính sách bỏ bản tin ẩn sau `for await`; callback cũng ánh xạ thẳng vào `useSyncExternalStore` của React (mục 3.9) và không cần `EventEmitter` của Node.js trong trình duyệt. Handler được gọi đồng bộ từ message handler của transport. Một handler ném lỗi sẽ bị bắt, được đếm và được báo qua `on("error")` mà không kèm nội dung payload.

### 3.5 Bản tin có kiểu

Các kiểu công khai được viết tay và dùng tên camelCase (SD-19): `Detection`, `DetectedObject`, `ViolationEvent`, `Alert`, `AlertAck`. Ý nghĩa của trường theo tài liệu 04, mục 3 và 4; việc trường có mặt hay không theo tài liệu 12, mục 8.

- `bbox` là một tuple chỉ đọc `[x, y, w, h]` trong 0..1 (CI-16). Việc kẹp giá trị được làm trên các số nguyên của đường truyền trước khi chia, như tài liệu 12, mục 7.5 nêu: nếu x + w > 65535 thì w = 65535 − x, tương tự với y và h; sau đó mỗi giá trị được chia cho 65535 bằng số thực dấu phẩy động 64 bit (SD-68).
- Các trường có theo dõi có mặt (tài liệu 12, mục 8, cột "Presence"; CI-17) là property tùy chọn có giá trị vắng mặt là `undefined`, không bao giờ là `null`, `0` hay `""` (SD-18).
- Các bộ từ vựng mở (`cls`, `flags`, `rule`, `action`, `severity`) và các danh sách đóng được mang dưới dạng chuỗi (`verification` và các trường khác, tài liệu 12, mục 7.4) có kiểu `string`; các giá trị đã biết được export thành hằng (`Verification.Pending`, `Severity.High`, …), và giá trị chưa biết được chuyển tiếp nguyên vẹn (CI-15).
- **Số nguyên 64 bit.** `tsCapture`, `frameSeq`, `trackId`, `rev`, `tsStart`, `tsEnd`, `tsAlert`, `tsStop`, `ack.ts` và `trackIds` là số JavaScript. Codec đọc chúng dưới dạng `bigint` từ lớp sinh tự động và chuyển từng giá trị có kiểm tra phạm vi: một giá trị lớn hơn 2^53 − 1, hoặc với trường có dấu là nhỏ hơn −(2^53 − 1), làm bản tin phát hiện hoặc sự kiện thành lỗi giải mã, bị bỏ qua và được đếm (tài liệu 12, mục 7.4, CI-18; SD-21).
- Mỗi `Detection` được giao mang `origin: "live" | "store"` (mục 5.8).
- Các giá trị truyền cho handler được dùng chung giữa các handler và phải được coi là chỉ đọc; việc freeze chúng trong các bản build phát triển của TypeScript được lên kế hoạch cho một bản phát hành sau và chưa được hiện thực.

### 3.6 Sự kiện

- **Quy tắc revision.** SDK giữ trạng thái mới nhất cho mỗi `event_id` và chỉ giao một lần publish khi `rev` của nó cao hơn giá trị đã lưu (tài liệu 12, mục 9.2, CI-19).
- **Thời gian lưu giữ (SD-16, PROPOSED, câu hỏi cho chủ dự án OQ-6).** `eventRetentionMs` là bắt buộc khi subscribe sự kiện. Một sự kiện bị loại khi đã qua `eventRetentionMs` kể từ lần publish được chấp nhận cuối cùng của nó, có `tsEnd` và không có cảnh báo đang hoạt động (`alert` vắng mặt, hoặc `alert.raised` là false, hoặc `alert.tsStop` đã được đặt). Mọi sự kiện khác (không có `tsEnd`, hoặc cảnh báo vẫn đang hoạt động) bị loại sau `eventRetentionMs` × 10 mà không có lần publish được chấp nhận nào. Sau khi bị loại, một lần publish đến muộn của `event_id` đó được giao như một sự kiện mới; tài liệu API nói rõ điều này.
- `client.eventsSnapshot(filter?)` trả về trạng thái mới nhất của các sự kiện đang giữ, sắp theo `tsStart` (tài liệu 12, mục 9.2). Event store giữ một bộ đếm phiên bản; snapshot cho cùng filter và cùng phiên bản là cùng một đối tượng mảng (mục 3.9). Callback được gọi theo thứ tự đến.
- **Bộ lọc (tài liệu 12 mục 9.2).** Bộ lọc phía client được áp dụng sau kiểm tra revision, nên một sự kiện bắt đầu khớp ở revision sau sẽ được giao vào lúc đó. `severity` chưa biết vẫn qua được bộ lọc mức độ nghiêm trọng tối thiểu và `verification` chưa biết vẫn qua được bộ lọc xác minh (SD-17). Danh sách `rules` hoặc `verification` rỗng cũng giống như không có danh sách đó; `minSeverity` không phải `low`, `medium` hoặc `high` sẽ là `ConfigError` khi tạo subscription (Go: `WithEventFilter`, trường `MinSeverity`); `alertRaised` so sánh với `alert.raised`, còn alert vắng mặt nghĩa là "không được nâng" (**PROPOSED**, SD-81). Sự kiện có một revision đã được giao cho subscription sẽ tiếp tục được theo dõi bởi subscription đó: mọi revision sau đều được giao cho nó dù có khớp hay không, kèm `matchesFilter: false` khi không khớp, để ứng dụng có thể xóa hoặc cập nhật nội dung đã hiển thị. Tập các giá trị `event_id` đang được theo dõi bị xóa cùng subscription và tuân theo quy tắc loại bỏ (SD-67).
- **Báo cáo sự kiện có thể bị lỡ (PROPOSED, tài liệu 12, mục 5.5 và 12.4, CI-48; câu hỏi cho chủ dự án OQ-1).** SDK phát `eventsMayBeMissed` với

  ```ts
  { reason: "sessionLost" | "subscribed", scope: EventScope,  // { kind: "camera", siteId, cameraId } | { kind: "site", siteId } | { kind: "all" }
    cameras: [{ siteId, cameraId, lastEventReceivedAt?, lastEventTsStart? }] }  // Go: MissedEvents{Reason, Scopes []EventScope, Cameras}
  ```

  - `sessionLost`: sau CONNACK 0x00 có Session Present 0 tiếp nối một kết nối trước đó, trong mọi bản build và bao phủ mọi scope sự kiện đã đăng ký: trong TypeScript báo cáo một lần cho mỗi scope, trong Go là một `MissedEvents` có `Scopes` liệt kê tất cả các scope đó.
  - `subscribed`: trong trình duyệt, sau mỗi SUBSCRIBE được cấp quyền cho một filter sự kiện, ứng với scope của filter đó: camera, công trường hoặc tất cả. Với scope wildcard, SDK không thể liệt kê các camera được bao phủ (SDK không đọc token); khi đó `cameras` chỉ liệt kê các camera mà SDK lưu thời điểm, còn ứng dụng lấy sự kiện của mọi camera trong scope, chỉ dùng thời điểm cho các camera được liệt kê (**PROPOSED**, SD-50).
  - Các thời điểm được giữ theo từng camera trong suốt vòng đời của client, kể cả sau khi một subscription bị đóng. `lastEventReceivedAt` là thời điểm nhận cục bộ (epoch UTC tính bằng ms, đồng hồ cục bộ) của lần publish sự kiện cuối cùng của camera đó. `lastEventTsStart` là `ts_start` cao nhất trong các sự kiện đã nhận cho camera đó (đồng hồ nền tảng). Cả hai đều vắng mặt với một camera chưa nhận sự kiện nào, kể cả camera được subscribe lần đầu; khi đó ứng dụng phải lấy mọi sự kiện nó cần cho camera đó. Vì đồng hồ cục bộ có thể khác đồng hồ nền tảng, backend ví dụ trừ đi một khoảng dự trữ và dựa vào quy tắc revision để loại bản trùng.
  - Backend có Session Present 1 không nhận báo cáo `sessionLost` (tài liệu 12, mục 12.4).
- **Callback lấy bù.** Khi `eventCatchUp({ reason, cameras, signal })` được cấu hình, SDK gọi nó ngay sau mỗi báo cáo với cùng payload và cho các sự kiện trả về đi qua quy tắc revision. Trong trình duyệt, ứng dụng hiện thực nó bằng cách gọi backend của chính mình (tài liệu 12, mục 5.5), nên nó là bắt buộc trong trình duyệt khi subscribe sự kiện. Trong Node.js và Go nó là tùy chọn; ứng dụng backend đọc thao tác liệt kê sự kiện bằng thông tin xác thực client của nó (tài liệu 12, mục 12.4). Nếu callback reject, SDK báo `EventCatchUpError` (không fatal) qua `on("error")` kèm cùng danh sách camera và không tự thử lại; ứng dụng có thể gọi `client.catchUpEvents(cameras)` để chạy lại. Mục 5 của tài liệu 06 chưa có dòng cho thao tác liệt kê sự kiện (tài liệu 12, điểm còn mở).

### 3.7 Bản tin phát hiện đã lưu

```ts
for await (const d of client.storedDetections({
  siteId, cameraId,
  range: { tsCapture: { from, to } } | { frameSeq: { from, to, window: { from, to } } },
  pageLimit,                        // bắt buộc; mức tối đa cần đặt (tài liệu 12, mục 8.6)
  cls, flags, trackId,              // bộ lọc tùy chọn (tài liệu 12, mục 8.6)
  signal,
})) { … }
```

- Việc chia trang được ẩn đi: iterator gửi request đầu tiên, yield các bản tin phát hiện theo thứ tự `ts_capture` khi mỗi trang đã đủ, và yêu cầu trang kế tiếp bằng `continuation` của chunk cuối cho đến khi nó rỗng (CI-26).
- Iterator chỉ yêu cầu trang kế tiếp khi consumer đã lấy mục cuối cùng của trang hiện tại; bộ nhớ giữ tối đa một trang.
- Bản tin phát hiện được yield theo từng trang đã đủ, không bao giờ từ một trang dở dang, vì một trang thiếu chunk bị bỏ (CI-25).
- Thoát khỏi vòng lặp hoặc hủy `signal` sẽ kết thúc request ở trạng thái `Cancelled` (mục 6.3); các chunk đến sau bị bỏ qua (CI-27).
- Lỗi được ném ra dưới dạng các lớp của mục 8. Việc thử lại theo mục 5.7. Khi client dừng, iterator ném lỗi đã làm client dừng; khi client bị đóng, `ClosedError`.
- `client.storedDetectionPages(…)` cho cùng kết quả dưới dạng iterator của các trang `{ detections, final: boolean }`, cho bên gọi muốn biết ranh giới trang (tải trước khi playback, tài liệu 04, mục 10), với cùng quy tắc đi trước một trang.

### 3.8 Entry point cho trình duyệt và Node.js

- `exports` của `package.json` có các điều kiện `browser` (tới `index.browser.js`) và `node` (tới `index.node.js`), cùng các subpath `./overlay`, `./react` và `./testing` (SD-01).
- Entry cho trình duyệt chỉ import transport WebSocket. MQTT.js được phân giải về bản build trình duyệt đã đóng gói sẵn qua điều kiện export `browser` của chính nó (`dist/mqtt.esm.js` trong `mqtt` 5.17.0), nên bundle trình duyệt của SDK không chứa module dựng sẵn nào của Node.js. Entry cho trình duyệt từ chối `persistentSession` và `tls` bằng `ConfigError`.
- Entry cho Node.js thêm transport TCP với TLS (`mqtts://`) và giữ WebSocket với TLS cho các backend không mở được TCP thuần (tài liệu 12, mục 3).
- Package chỉ dùng ESM, được build bằng `tsc`, với `"sideEffects": false` để bundler loại bỏ các phần không dùng (overlay, React hook) (SD-39).
- CI đóng gói entry cho trình duyệt bằng esbuild cho nền tảng trình duyệt và thất bại nếu chạm tới bất kỳ import `node:` hay module dựng sẵn nào của Node.js.
- Phụ thuộc lúc chạy: `mqtt` và `@bufbuild/protobuf`. `react` là peer dependency tùy chọn, chỉ được `./react` dùng.

### 3.9 React hook

Giữ mỏng: không lấy token, không vẽ.

| Hook | Trả về | Ghi chú |
|------|---------|-------|
| `useSiteSafetyClient(options)` | Client, hoặc `undefined` trước khi client tồn tại | Tạo và khởi động client bên trong một effect và đóng nó trong phần cleanup |
| `<SiteSafetyProvider client={client}>` | Context | Nhận client từ `useSiteSafetyClient` hoặc từ ứng dụng |
| `useConnectionState()` | Trạng thái kết nối và lỗi gần nhất | |
| `useDetections(camera, { enabled })` | `Detection` mới nhất hoặc `undefined` | Cho các cách dùng tần suất thấp (một số đếm, một huy hiệu); nó render lại ở tần suất F_inf cho mỗi camera |
| `useOverlayBuffer(camera, { enabled })` | Overlay buffer của camera (mục 7) | Phần vẽ đọc `buffer.lookup(tFrame)` từ `requestVideoFrameCallback` và không gây render lại |
| `useEvents(filter)` | Các sự kiện sắp theo `tsStart` | Snapshot của event store |

- Mọi hook dùng `useSyncExternalStore`, có từ React 18; khoảng phiên bản của peer dependency là React 18 trở lên (SD-41).
- Hook lưu đệm snapshot của mình: `useEvents` trả về cùng một mảng cho đến khi bộ đếm phiên bản của event store hoặc filter thay đổi.
- Tham số `camera` và `filter` được so sánh theo giá trị (site id, camera id, các trường của filter), không theo định danh đối tượng.
- Client đã đóng là trạng thái cuối cùng (mục 6.1). Dưới React StrictMode, lần setup và cleanup thêm của `useSiteSafetyClient` tạo rồi đóng một client dùng một lần trước client thật; ví dụ dùng hook này (SD-57).
- Việc subscribe và unsubscribe từ các hook được hoãn sang một microtask, nên chuỗi mount, unmount, mount của StrictMode chỉ gửi một SUBSCRIBE.

## 4. API công khai, Go

Module `example.com/site-safety-sdk/go`, package `sitesafety`, tối thiểu Go 1.26 (mức sàn do `github.com/eclipse/paho.golang` v0.24.0 khai báo) (SD-37, SD-40).

### 4.1 Tạo client

```go
c, err := sitesafety.NewClient(sitesafety.Config{
    Endpoint:      "mqtts://…",        // từ onboarding hoặc từ grant
    Tokens:        provider,           // TokenProvider
    Timing:        sitesafety.Timing{ /* các giá trị bắt buộc của bảng ở mục 3.1 */ },
    DeliveryQueue: n,                  // bắt buộc; mục 5.9
},
    sitesafety.WithInstance("ingest-1"),
    sitesafety.WithGapFill(sitesafety.GapFill{ /* mục 3.1 */ }),
    sitesafety.WithEventRetention(retention),
    sitesafety.WithPersistentSession(sessionExpiry),
    sitesafety.WithTLS(sitesafety.TLSOptions{RootCAs: pool, MinVersion: tls.VersionTLS12}),  // TLS 1.2 đến 1.3; giá trị khác bị từ chối
    sitesafety.WithLogger(logger),
)
```

Các giá trị bắt buộc nằm trong `Config` và được `NewClient` kiểm tra; hàm này trả về `*ConfigError` nêu tên từng giá trị bị thiếu. Hành vi tùy chọn dùng functional option; mọi tùy chọn trong bảng ở mục 3.1 đều có dạng Go ở đó. Lý do: một struct làm cho các giá trị không có mặc định hiện rõ tại chỗ gọi, và option giữ phần tùy chọn nhỏ gọn (SD-43). `WithTLS` chỉ nhận một CA pool và một phiên bản tối thiểu, không bao giờ nhận `*tls.Config` (mục 9.2, SD-47).

### 4.2 Token provider

```go
type TokenReason int
const (TokenReasonInitial TokenReason = iota; TokenReasonRenewal; TokenReasonExpired; TokenReasonRejected)

type TokenRequest struct{ Reason TokenReason }

type TokenProvider interface {
    Token(ctx context.Context, req TokenRequest) (Grant, error)
}
type Grant struct {
    Token     Secret        // tạo bằng sitesafety.NewSecret(string); wrapper che giá trị, mục 9.1
    Subject   string
    ExpiresAt time.Time
    Lifetime  time.Duration // bằng không khi response token không có giá trị này (PROPOSED)
    CIDPrefix string
    Endpoints *Endpoints    // PROPOSED
}
```

Các quy tắc của mục 3.2 áp dụng nguyên vẹn: kiểm tra grant, ghim subject (`ErrSubjectChanged`), mỗi lúc một lần gọi provider, `ctx` bị hủy bởi `Close`. Một lỗi provider bọc `ErrNotAuthorized` hoặc `ErrQuotaExceeded` là dạng Go của `TokenRefusedError` (không thử lại được); mọi lỗi khác đều thử lại được.

### 4.3 Vòng đời, subscription và truy vấn

| Lời gọi | Ý nghĩa |
|------|---------|
| `c.Start(ctx) error` | `ctx` chỉ giới hạn thời gian chờ CONNACK 0x00 đầu tiên; hủy nó làm `Start` trả về `ctx.Err()` và đóng client. Trả về lỗi gây dừng nếu client vào `Stopped` trước. Khi gọi ở `Stopped`, nó khởi động lại như mô tả ở mục 3.3 |
| `c.Close() error` | Idempotent. Dừng các goroutine session, giao bản tin và timer, rồi trả về khi chúng đã kết thúc, trừ khi được gọi từ một handler: khi đó nó trả về ngay và các goroutine kết thúc sau khi handler trả về. Trạng thái đã đóng là cuối cùng |
| `c.State() State`, `c.OnState(func(StateChange))` | Mục 6.1 |
| `c.OnError(func(error))` | Lỗi và cảnh báo bất đồng bộ (mục 8) |
| `c.OnEventsMayBeMissed(func(MissedEvents))` | Mục 3.6 (CI-48); `MissedEvents{Reason, Scopes []EventScope, Cameras}`, `EventScope{Kind ScopeKind, SiteID, Camera}`, `ScopeKind` là một trong `ScopeCamera`, `ScopeSite`, `ScopeAll` |
| `c.SubscribeDetections(cam, h, opts...)`, `c.SubscribeDetectionsForSite(site, h, opts...)`, `c.SubscribeDetectionsForAll(h, opts...)` | Các option `WithGapHandler`, `WithRecoveredHandler`, `WithGapClosedHandler`, `WithResetHandler`, `WithLateHandler`, `WithSubStateHandler` |
| `c.SubscribeEvents(cam, h, opts...)`, `c.SubscribeEventsForSite(site, h, opts...)`, `c.SubscribeEventsForAll(h, opts...)` | Các option `WithEventFilter`, `WithSubStateHandler` |
| `(*Subscription).State()`, `(*Subscription).Ready(ctx) error`, `(*Subscription).Close()` | Mục 3.4. Sau khi `Close` trả về, không handler nào của subscription đó chạy, trừ handler đã gọi nó |
| `c.StoredDetections(ctx, Query) iter.Seq2[*Detection, error]` | Mục 3.7; dừng ở lỗi đầu tiên |
| `c.StoredDetectionPages(ctx, Query) iter.Seq2[*Page, error]` | Mục 3.7 |
| `c.EventsSnapshot(filter) []*ViolationEvent` | Mục 3.6 |
| `c.CatchUpEvents(ctx, cameras) error` | Mục 3.6 |
| `c.Stats(cam Camera) Stats` | CI-39, mục 5.10 |

- Các lời gọi `Subscribe…` kiểm tra tham số, đăng ký subscription và trả về ngay; lỗi trả về chỉ có thể là `*ConfigError` hoặc `ErrClosed`.
- Client sở hữu đúng: một goroutine session, một goroutine giao bản tin, và các goroutine của paho cho mỗi kết nối; không goroutine nào sống lâu hơn `Close`.
- Giá trị truyền cho handler được dùng chung và chỉ đọc.

**Callback trên một goroutine giao bản tin, không phải channel (SD-09).** Handler được gọi từ một goroutine giao bản tin cho mỗi client, được cấp dữ liệu bởi các hàng đợi có giới hạn (mục 5.9). Lý do: SDK phải áp dụng các quy tắc tràn khác nhau cho bản tin phát hiện (bỏ bản cũ nhất, có đếm) và cho sự kiện (không bao giờ bỏ), điều mà một channel trao cho ứng dụng không diễn đạt được nếu không phơi ra các quy tắc đóng và rút cạn; callback cũng giữ cho hình dạng của Go và TypeScript giống nhau. Truy vấn dùng `iter.Seq2` để `for d, err := range` đọc giống như `for await` của TypeScript. Việc hủy luôn dùng `context.Context`.

Các kiểu dùng tên Go (`TsCapture int64`, `FrameSeq uint64`). Trường vắng mặt là con trỏ nil (`TsEnd *int64`, `Alert *Alert`, `Ack *AlertAck`) (CI-17). `BBox` là `[4]float64` trong 0..1, được giải mã như ở mục 3.5. Go giữ đầy đủ phạm vi 64 bit (tài liệu 12 mục 7.4). Lý do đóng khoảng trống là `GapCloseReason`: `GapComplete`, `GapMaxAge`, `GapError`, `GapOverflow` hoặc `GapTooLarge` (TypeScript `complete`, `maxAge`, `error`, `overflow`, `tooLarge`; mục 5.8).

### 4.4 Các kiểu lỗi

Lỗi sentinel cho `errors.Is`: `ErrNotAuthorized`, `ErrQuotaExceeded`, `ErrMetadataUnavailable`, `ErrRangeNotAvailable`, `ErrInvalidRequest`, `ErrGenericFailure`, `ErrSessionTakenOver`, `ErrSubjectChanged`, `ErrDroppedLocally`, `ErrClosed`. Lỗi có kiểu cho `errors.As`: `*ReasonCodeError` (loại gói, reason code, user property `error`, reason string), `*QueryStatusError` (trạng thái, `error_reason`), `*ConfigError`, `*TokenProviderError`, `*EventCatchUpError`, `*TLSError`, `*ClockSkewWarning`. Mục 8 ánh xạ chúng.

### 4.5 Quy tắc sở hữu và luồng thực thi chung cho cả hai ngôn ngữ

- Handler có thể gọi `close` trên client hoặc trên bất kỳ subscription nào.
- Không handler nào chạy sau khi `close` của client đã hoàn tất, hoặc sau khi `close` của một subscription đã trả về (trừ handler đã gọi nó).
- Không timer hay goroutine nào của SDK sống lâu hơn `close`.

### 4.6 Sự tương đương của hai API

Mọi khả năng của mục 3, trừ overlay helper và các React hook, đều có trong Go. `api-map.yaml` ánh xạ mỗi tên TypeScript sang tên Go của nó; CI thất bại khi một mục thiếu ở một bên (SD-70).

| TypeScript | Go |
|------------|----|
| `createClient(options)` | `NewClient(Config, ...Option)` |
| `start({ signal })`, `close()` | `Start(ctx)`, `Close()` |
| `on("state")`, `on("error")`, `on("eventsMayBeMissed")` | `OnState`, `OnError`, `OnEventsMayBeMissed` |
| `detections`, `detectionsForSite`, `detectionsForAll` | `SubscribeDetections`, `SubscribeDetectionsForSite`, `SubscribeDetectionsForAll` |
| `events`, `eventsForSite`, `eventsForAll` | `SubscribeEvents`, `SubscribeEventsForSite`, `SubscribeEventsForAll` |
| `onGap`, `onRecovered`, `onGapClosed`, `onReset`, `onLate`, `onState` | `WithGapHandler`, `WithRecoveredHandler`, `WithGapClosedHandler`, `WithResetHandler`, `WithLateHandler`, `WithSubStateHandler` |
| `sub.state`, `sub.ready`, `sub.close()` | `State()`, `Ready(ctx)`, `Close()` |
| `storedDetections`, `storedDetectionPages` | `StoredDetections`, `StoredDetectionPages` |
| `eventsSnapshot`, `catchUpEvents` | `EventsSnapshot`, `CatchUpEvents` |
| `stats` | `Stats` |
| `TokenRefusedError` | lỗi provider bọc `ErrNotAuthorized` hoặc `ErrQuotaExceeded` |
| Các lớp lỗi của mục 8.1 | Các sentinel và kiểu của mục 4.4 |

## 5. Các thành phần bên trong

Cả hai ngôn ngữ có cùng các thành phần với cùng tên. Phần lõi được viết dựa trên các interface cho transport, đồng hồ và nguồn ngẫu nhiên, nên nó chạy được trong kiểm thử đơn vị mà không cần broker.

```mermaid
flowchart LR
    APP["Ứng dụng"]
    subgraph SDK["SDK"]
        API["API công khai"]
        SES["Bộ quản lý session và xác thực"]
        REG["Registry subscription"]
        COD["Codec"]
        SEQ["Sequencer cho mỗi camera"]
        GAP["Bộ đọc bù"]
        QRY["Request engine"]
        EVS["Event store"]
        DEL["Giao bản tin"]
        OVL["Overlay buffer"]
        TRA["Transport adapter"]
        CLK["Đồng hồ và nguồn ngẫu nhiên"]
    end
    BUS["Metadata bus, endpoint phía consumer"]
    APP -->|"token provider"| SES
    APP --> API
    API --> REG
    API --> QRY
    SES --> TRA
    REG --> TRA
    TRA --> COD
    COD --> SEQ
    COD --> EVS
    COD --> QRY
    SEQ --> GAP
    GAP --> QRY
    SEQ --> DEL
    GAP --> DEL
    EVS --> DEL
    DEL --> APP
    DEL --> OVL
    QRY --> TRA
    TRA <--> BUS
    CLK -.-> SES
    CLK -.-> GAP
    CLK -.-> QRY
```

### 5.1 Transport adapter

Một interface hẹp trên một kết nối MQTT 5: `connect(params)` trả về CONNACK (reason code, Session Present, Server Keep Alive, Server Reference, user property, reason string); `subscribe` trả về reason code cho từng filter; `unsubscribe`; `publish` trả về reason code của PUBACK; và các sự kiện cho gói PUBLISH nhận được (topic sau khi phân giải alias, payload, property), DISCONNECT nhận được (reason code, property) và mất kết nối.

| | TypeScript | Go |
|--|-----------|----|
| Thư viện | `mqtt` (MQTT.js) 5.17.0 (SD-02) | `github.com/eclipse/paho.golang` v0.24.0, package cấp thấp `paho` (SD-05) |
| Kết nối lại của thư viện | Tắt (`reconnectPeriod: 0`); bộ quản lý session sở hữu việc kết nối lại (SD-10) | Client cấp thấp không có. Không dùng `autopaho`: nó có thể đổi password cho mỗi kết nối qua `ConnectPacketBuilder`, nhưng nó sở hữu thời điểm kết nối lại, trong khi tài liệu 12, mục 12.1 đến 12.4 cần một hành động khác nhau cho mỗi reason code, một request token giữa các lần thử và một kết nối thứ hai trong lúc làm mới |
| Request và response | Tự tương quan trong request engine | Tự tương quan; không dùng handler `paho/extensions/rpc`, vì nó cố định topic response của riêng nó và chờ một response cho mỗi request, trong khi tài liệu 12, mục 10.2 cố định topic response và cho phép nhiều chunk |
| Reason code và property | CONNACK, SUBACK và DISCONNECT lấy từ các gói nhận được (sự kiện `packetreceive` và `disconnect`). Reason code của PUBACK được đọc từ `packetreceive` và khớp theo packet identifier, vì callback publish của MQTT.js báo 0x10 là thành công mà không kèm mã | `paho.Connack`, `paho.Disconnect` (`OnServerDisconnect`), kết quả PUBACK và SUBACK |
| Topic alias từ bus | Thư viện phân giải khi Topic Alias Maximum được thông báo (CI-37) | Bảng alias chiều vào của client phân giải (CI-37) |
| TLS | Tùy chọn `tls` của Node.js do adapter dựng, `rejectUnauthorized: true` được đặt tường minh trên cả hai transport; trình duyệt dùng TLS của chính nó | Kết nối `crypto/tls` do adapter quay số và truyền cho client dưới dạng `net.Conn` (mục 9.2) |
| Log của thư viện | Tùy chọn `log` của MQTT.js luôn được đặt bằng một hàm bỏ đi các tham số của nó (mục 8.2) | Logger `Debug` và `Errors` của paho không bao giờ được đặt bằng một logger nhận gói tin |
| Password | Truyền dưới dạng chuỗi, không bao giờ dưới dạng buffer | `[]byte` dựng từ `Secret` chỉ vào lúc CONNECT |
| Sub-protocol WebSocket | `mqtt` cho MQTT 5 (CI-02) | Không dùng |

Adapter đặt các trường CONNECT của tài liệu 12, mục 4.2 từ tham số của bộ quản lý session: protocol version 5, Client Identifier, User Name, Password, Clean Start, Session Expiry Interval, Keep Alive, Receive Maximum và Maximum Packet Size khi được cấu hình (CI-36), Topic Alias Maximum (SD-27), Request Problem Information 1, không có will (CI-38).

### 5.2 Bộ quản lý session và xác thực

Sở hữu vòng đời kết nối của mục 6.1:

- **Token.** Hỏi token provider lấy grant trước mỗi kết nối cần token, theo quy tắc chỉ một bên gọi tại mục 3.2. Chỉ giữ đúng một grant hiện tại trong bộ nhớ; thay thế và xóa grant trước đó khi làm mới. Mỗi lần thử kết nối giữ grant đã gửi cùng lần thử đó, nên việc bị từ chối sẽ đánh dấu grant đó, không phải grant mới hơn. Mỗi lúc chỉ có một CONNECT đang thực hiện, và không gửi CONNECT khi lời gọi provider đang diễn ra (SD-75).
- **Ghim subject (PROPOSED, OQ-7).** Grant đầu tiên cố định `subject` và `cidPrefix` trong suốt vòng đời của client. Một grant sau đó có `subject` hoặc `cidPrefix` khác không bao giờ được dùng cho CONNECT: SDK xóa nó, đóng kết nối hiện tại bằng DISCONNECT 0x00, xóa event store, trạng thái sequencer, các overlay buffer và các request đang chờ, vào `stopped` và phát `SubjectChangedError` (Go: `ErrSubjectChanged`) (SD-45).
- **Client Identifier.** `{cid_prefix}-{instance}` (tài liệu 12, mục 4.2, CI-04). Instance giữ nguyên trong suốt vòng đời của client, nên khi làm mới, client kết nối lại với cùng định danh (CI-31).
- **Làm mới (tài liệu 12 mục 5.5, PROPOSED; SD-30).** Việc làm mới được lên lịch theo đồng hồ đơn điệu tại thời điểm `renewAtFraction × lifetime` sau khi nhận grant, trong đó `lifetime` là `lifetimeMs` nếu provider cung cấp, nếu không thì là `expiresAt − receivedAt` theo đồng hồ cục bộ. Nếu lifetime tính được không dương, không lên lịch làm mới grant đó, báo `ClockSkewWarning` một lần và SDK dựa vào DISCONNECT 0xA0. Mỗi grant chỉ bắt đầu tối đa một lần làm mới theo kế hoạch. Đến giờ làm mới, SDK lấy grant mới và mở kết nối thứ hai với cùng Client Identifier. Khi kết nối đó nhận CONNACK 0x00, nó trở thành kết nối hiện tại, registry subscribe lại trên kết nối đó, và DISCONNECT 0x8E trên kết nối cũ được dự kiến, không báo lỗi, bất kể xảy ra trước hay sau CONNACK đó (CI-44). Chỉ dự kiến 0x8E sau khi đã gửi CONNECT làm mới; trước thời điểm đó, đây là takeover từ client khác và client dừng với `SessionTakenOverError` (tài liệu 12 mục 12.2; SD-76). Nếu lần làm mới thất bại (lỗi provider, hoặc kết nối mới bị từ chối hay mất), thử lại với backoff của tài liệu 12 mục 12.4 khi kết nối cũ còn hoạt động, không bao giờ thường xuyên hơn mức backoff cho phép. Thời điểm kết thúc lifetime của grant được giữ dưới dạng deadline đơn điệu (thời điểm nhận cộng lifetime); việc "grant đã hết hạn" (ghi chú mục 6.1) được kiểm tra theo deadline đó, và `expiresAt` không bao giờ được so với đồng hồ cục bộ. Khi timer làm mới chạy vào hoặc sau deadline (thiết bị ngủ, tab bị giới hạn), bỏ qua việc làm mới và dùng luồng xử lý hết hạn. Nếu đến giờ làm mới khi client không ở trạng thái `Connected`, việc làm mới bắt đầu sau CONNACK 0x00 tiếp theo nếu deadline chưa qua.
- **Hết hạn (tài liệu 12 mục 12.4, CI-30).** Khi có DISCONNECT 0xA0 hoặc CONNACK 0x87 với `error` = `token_expired`, SDK yêu cầu grant mới với reason `expired` và kết nối lại không có backoff, đúng một lần cho mỗi lần hết hạn: sau một yêu cầu token do hết hạn kích hoạt, mọi kết quả của CONNECT tiếp theo trừ CONNACK 0x00 (bao gồm CONNACK 0x87 `token_expired` cho grant mới) đều chuyển sang backoff, và lần thử tiếp theo yêu cầu token sau khoảng trễ. Khi có 0xA0 và khi có CONNACK 0x87 `token_expired`, grant bị xóa. Chỉ có thể kết nối lại miễn phí sau khi kết nối đã hoạt động liên tục trong `resetAfterMs`, không phải sau mỗi CONNACK 0x00; DISCONNECT 0xA0 trên kết nối chưa đạt thời gian đó sẽ chuyển sang backoff, và lần thử sau khoảng trễ sẽ yêu cầu token (tài liệu 12 mục 12.4; SD-74).
- **Token bị từ chối (tài liệu 12 mục 12.1, 12.2, 12.4; CI-32).** SDK giữ một cờ `rejectedRetryUsed`. Khi có CONNACK 0x86, CONNACK 0x87 với `not_authorized` hoặc không có `error`, và DISCONNECT 0x98 hoặc 0x87: nếu cờ đang tắt, SDK bật cờ, hỏi provider với reason `rejected` và kết nối bằng grant mới; nếu cờ đã bật, client chuyển sang `stopped` với `NotAuthorizedError`. Cờ chỉ được xóa khi kết nối đã hoạt động liên tục trong `resetAfterMs` sau CONNACK 0x00. SDK không bao giờ gửi CONNECT với token đã bị từ chối; provider trả lại cùng giá trị token lần nữa cũng được xem là bị từ chối (SD-59). Token bị từ chối được ghi nhớ dưới dạng digest SHA-256 cho đến khi client đóng, kể cả qua các trạng thái `stopped` và `start()`, tối đa 8 token, quên token cũ nhất trước (**PROPOSED**).
- **Kết nối lại và backoff (tài liệu 12 mục 12.4, CI-34).** Mọi lần kết nối lại khác dùng backoff lũy thừa với full jitter. Với lần thử n (bắt đầu từ 0), giới hạn được tính bằng min(cap, base × 2^min(n, 30)) theo số thực mili giây trước khi chuyển đổi, nên không thể tràn số; độ trễ là `floor(random × bound)` mili giây với `random` thuộc [0, 1), và có thể bằng 0. Sau phản hồi vượt quota (CONNACK hoặc DISCONNECT 0x97, PUBACK 0x97, `QUERY_STATUS_QUOTA_EXCEEDED`), độ trễ là `max(baseMs, floor(random × bound))`, không bao giờ bằng 0 (tài liệu 12 mục 12.4, **PROPOSED**). n được đặt lại sau khi kết nối đã hoạt động liên tục trong `resetAfterMs`. Cùng n cũng được dùng để đếm lỗi của token provider. Lỗi xác minh TLS được báo ngay dưới dạng `TLSError`, sau đó tuân theo backoff (SD-58).
- **Reason code.** Mỗi mã CONNACK và DISCONNECT được xử lý như tài liệu 12, mục 12.1 và 12.2 nói, kể cả dòng "Other"; mục 6.1 cho thấy các chuyển trạng thái kết quả và mục 8 cho thấy các lỗi.
- **Server Reference (tài liệu 12 mục 12.1 và 12.2, CI-35; chính sách host PROPOSED, OQ-3).** Server Reference được tách như mô tả ở tài liệu 12 mục 12.1; SDK dùng mục đầu tiên vượt qua các kiểm tra sau: mục có `://` phải qua cú pháp endpoint ở mục 3.1 dành cho nền tảng đó (Go bỏ qua mục `wss://`); mọi mục khác có dạng `host[:port]` (host theo mục 3.1, port từ 1 đến 65535), giữ nguyên scheme hiện tại, port (khi không có port được chỉ định) và WebSocket path; host của mục đó phải là host đã biết (host của endpoint được cấu hình, host của `endpoints` trong grant hiện tại, hoặc host của endpoint được cài bởi 0x9D trước đó) hoặc khớp `allowedRedirectHosts` (mặc định rỗng, nên theo mặc định chỉ theo các host đã biết). Chỉ theo Server Reference nhận được trong DISCONNECT ngay lập tức khi kết nối mà nó kết thúc đã hoạt động liên tục trong `resetAfterMs`; nếu không, dùng server được tham chiếu sau khoảng trễ backoff (tài liệu 12 mục 12.4; SD-74). Mỗi lần thử kết nối chỉ theo tối đa một redirect; 0x9C hoặc 0x9D thứ hai liên tiếp, hoặc không có mục nào dùng được, sẽ chuyển sang backoff. Sau 0x9D, server được tham chiếu thay thế endpoint cho đến khi client đóng hoặc một grant chỉ định endpoint khác; sau 0x9C, server đó chỉ được dùng cho lần thử này. Việc xác minh TLS áp dụng cho host mới (mục 9.2) (SD-29, SD-48).
- **Clean Start và session.** Trình duyệt: Clean Start 1, Session Expiry 0 (CI-07). Node.js và Go: Clean Start 1 trừ khi `persistentSession` được cấu hình, khi đó là Clean Start 0 và Session Expiry Interval đã cấu hình (tài liệu 12, mục 4.2). Sau DISCONNECT 0x97 trên một kết nối dùng persistent session, CONNECT kế tiếp dùng Clean Start 1 với Session Expiry Interval đã cấu hình (tài liệu 12, mục 5.4, quy tắc 9, mục 12.2); các lần kết nối sau quay lại Clean Start 0. Vì bus không cho biết nó đã hủy session hay chưa, việc này được làm sau mọi DISCONNECT 0x97 (**PROPOSED**, OQ-5); Session Present 0 sinh ra từ đó kích hoạt báo cáo sự kiện có thể bị lỡ (mục 3.6) (SD-49).

### 5.3 Đồng hồ và timer

Một interface `Clock` (`now()` theo epoch UTC tính bằng ms cho giờ thực, `monotonicNow()` cho khoảng thời gian, `setTimer`, `clearTimer`) và một interface `Random` (số thực phân bố đều trong [0, 1) cho jitter, 16 byte ngẫu nhiên cho Correlation Data, instance mặc định). Production dùng đồng hồ hệ thống (giá trị đơn điệu của `performance.now()` và `time.Now()` cho khoảng thời gian), `crypto.getRandomValues` (một biến toàn cục trong trình duyệt và Node.js, nên không cần import module dựng sẵn nào của Node.js) và `crypto/rand` trong Go. Các entry point production không nhận các interface này; kiểm thử tới được chúng qua `./testing` (TypeScript) và `internal/testhooks` (Go) (SD-56). Timer của thư viện (keep-alive bên trong MQTT.js và paho) không nằm dưới đồng hồ giả; vì vậy kiểm thử đơn vị dùng một transport giả, và timer của các thư viện chỉ được chạy thử trong kiểm thử với bộ giả lập.

### 5.4 Registry subscription

- Giữ mọi handle mà ứng dụng đã tạo: topic filter, loại topic, phạm vi camera hoặc wildcard, các handler, trạng thái. Đếm số handle theo từng filter và chỉ gửi filter rộng nhất đã đăng ký cho mỗi camera và loại topic (mục 3.4, SD-51).
- Chỉ dựng topic filter theo các dạng của tài liệu 12, mục 6.2, từ các định danh đã kiểm tra (tài liệu 12, mục 6.1) (CI-10).
- Sau mỗi CONNACK 0x00, gửi SUBSCRIBE cho mọi filter đã đăng ký dù Session Present có là 1 hay không, trừ filter đã bị từ chối với token đang dùng (tài liệu 12, mục 4.4, mục 12.3; CI-08), với các tùy chọn của tài liệu 12, mục 6.3 (CI-09). Gửi các gói UNSUBSCRIBE đang chờ sau SUBSCRIBE.
- Khi có SUBACK, đặt trạng thái của từng handle (mã dưới 0x80 là được cấp quyền) và ánh xạ mỗi filter bị từ chối thành một lỗi (tài liệu 12 mục 12.3); filter bị từ chối sẽ không được gửi lại cho đến khi có grant mới (CI-32, CI-33).
- Subscribe topic response `client/{client_id}/detections/response` theo yêu cầu, khi có request đầu tiên để đọc bản tin phát hiện đã lưu trong một kết nối, và chờ SUBACK trước khi publish request đó (tài liệu 12 mục 10.2, bước request 1, CI-24) (SD-22). SUBACK từ chối topic response sẽ làm mọi request đang chờ topic đó thất bại với lỗi tương ứng mã đó (mục 8.1), và không subscribe lại topic response cho đến khi có grant mới (**PROPOSED**, SD-79).

### 5.5 Codec

- Chọn loại bản tin theo topic, không bao giờ theo Content Type hay Payload Format Indicator (tài liệu 12, mục 7.2, CI-12). Một bản tin trên topic không khớp dạng đã đăng ký nào bị bỏ và được đếm.
- Giải mã bằng mã sinh tự động, giữ các trường chưa biết (mặc định của cả `@bufbuild/protobuf`, `readUnknownFields`, và `google.golang.org/protobuf`, `DiscardUnknown` false); SDK không bao giờ đổi các thiết lập này (tài liệu 12, mục 7.3, CI-14).
- Kiểm tra `v` trước khi dùng bất kỳ trường nào khác: bản tin có `v` không thuộc tập được hỗ trợ, kể cả 0 hoặc không có, sẽ bị bỏ qua và tính vào bộ đếm (tài liệu 12 mục 7.3, CI-13, CI-47). Mọi giá trị của `v` đều là phiên bản chính (tài liệu 12 mục 7.3); tập được hỗ trợ trong bản phát hành này là {1}. Thứ tự được cố định trong cả hai ngôn ngữ (**PROPOSED**, SD-78): trước tiên, duyệt các trường cấp cao nhất bằng wire-format reader; nếu quá trình duyệt thất bại thì đó là lỗi giải mã; tiếp theo, đọc `v` từ kết quả duyệt (trường 1 cuối cùng có wire type varint) và bỏ qua phiên bản không được hỗ trợ trước khi giải mã đầy đủ; sau đó mã sinh tự động giải mã bản tin, và trường đã biết có wire type khác ở bất kỳ độ sâu nào, `uint32` varint lớn hơn 2^32 − 1, `string` không phải UTF-8 hợp lệ hoặc `event_id` rỗng đều là lỗi giải mã (tài liệu 12 mục 7.3 và 8.3, CI-49).
- Kiểm tra rằng `site_id` và `camera_id` trong một bản tin phát hiện hoặc sự kiện bằng các cấp của topic; không khớp là một lỗi giải mã, bị bỏ qua và được đếm (SD-20).
- Áp dụng các quy tắc `bbox` của tài liệu 12, mục 7.5 cho từng đối tượng (CI-16; mục 3.5) và, trong TypeScript, quy tắc phạm vi 64 bit (mục 3.5, CI-18).
- **Response (tài liệu 12 mục 10.2, timeout và lặp lại).** Trong `StoredDetectionsResponse`, các kiểm tra áp dụng ở hai cấp. Envelope: áp dụng các quy tắc trên cho envelope nhưng bỏ trường 3; `v` không được hỗ trợ của response khiến chunk được xem là "chưa nhận" (mục 6.3). Sau đó, kiểm tra riêng từng `Detection` nhúng (các quy tắc trên, `v`, phạm vi 64 bit trong TypeScript, `site_id` và `camera_id` khớp với request, `bbox` theo từng object): detection không đạt sẽ bị bỏ qua và được tính dưới camera của request, phần còn lại của chunk vẫn được dùng. Để kiểm tra hoàn tất một khoảng trống được tính (mục 5.8), bộ đọc bù tính cặp (`frame_seq`, `ts_capture`) của detection bị bỏ qua bất cứ khi nào bản thân cặp đó đọc được, nên detection mà một ngôn ngữ không thể biểu diễn sẽ không làm khoảng trống chỉ bị xem là chưa hoàn tất trong ngôn ngữ đó (SD-55). "Đọc được" nghĩa là: bị bỏ qua do quy tắc 64 bit trong khi bản thân `frame_seq` và `ts_capture` vẫn nằm trong giới hạn; detection bị bỏ qua do `v` không được hỗ trợ thì không được tính, vì các trường khác của nó không được đọc trước `v` (**PROPOSED**).
- Việc giải mã `bbox` là một hàm duy nhất trong mỗi ngôn ngữ, nên một thay đổi về cách mang dữ liệu (tài liệu 12, mục 7.5, điểm còn mở) chỉ chạm vào một chỗ.

### 5.6 Sequencer cho mỗi camera

Bộ sắp thứ tự (sequencer) giữ `last_seq`, `last_ts` và một bộ đếm chuỗi bản tin muộn cho mỗi camera, và xét các dòng của tài liệu 12, mục 10.1 **từ trên xuống, dòng khớp đầu tiên được áp dụng**:

| Thứ tự | Dòng của tài liệu 12, mục 10.1 | Hành động của sequencer | Giao bản tin |
|-------|-------------------------|------------------|----------|
| 1 | Chưa có trạng thái cho camera | Ghi nhận `seq`, `ts`; đặt lại chuỗi | Handler live |
| 2 | `seq = last_seq + 1` | Ghi nhận; đặt lại chuỗi; nếu `ts ≤ last_ts` thì đếm một lần đồng hồ lùi | Handler live |
| 3 | `seq > last_seq + 1` và `ts > last_ts` | Phát một khoảng trống đếm được (số thiếu = `seq − last_seq − 1`, cận `last_ts`, `ts` không bao gồm) tới `onGap` và bộ đọc bù; ghi nhận; đặt lại chuỗi | Handler live |
| 4 | `seq ≤ last_seq` và `ts > last_ts` | Phát một lần đặt lại: `onReset` được gọi và bộ đếm `resets` tăng; `onGap` không được gọi và các bộ đếm `gaps` và `lost` không đổi; khi đọc bù được bật, lên lịch một lần đọc sau đặt lại (mục 5.8); ghi nhận; đặt lại chuỗi | Handler live |
| 5 | `seq ≠ last_seq + 1` và `ts ≤ last_ts` | Không ghi nhận; tăng chuỗi; khi tới `lateStreakLimit` thì bỏ trạng thái của camera | Chỉ `onLate`, với lý do `duplicate` (`seq = last_seq` và `ts = last_ts`) hoặc `late`; có đếm |

Đây là CI-20 và CI-21. Các quy tắc khác:

- Trạng thái được giữ qua các lần kết nối lại và làm mới chừng nào còn handle bao phủ camera, ở mọi bản build, nên các bản tin bị lỡ trong lúc mất kết nối hiện ra thành một khoảng trống (tài liệu 12, mục 10.1, phần quy tắc; SD-15). Trạng thái bị bỏ khi handle cuối cùng bao phủ camera bị đóng.
- Bản tin của dòng 5 không bao giờ được chuyển cho handler bản tin phát hiện hay overlay buffer (tài liệu 12, mục 10.1: không vẽ trong live view). Chúng chỉ đi tới handler tùy chọn `onLate` (Go: `WithLateHandler`). Backend cần mọi bản tin thì đặt `onLate`; không có gì đọc lại bản tin của dòng 5 từ store, vì dòng 5 không ghi nhận khoảng trống nào (SD-14; **PROPOSED**, OQ-4).
- Việc bỏ trạng thái sequencer khi tới `lateStreakLimit` không ảnh hưởng tới các khoảng trống đang mở.
- Bộ đếm theo camera: received, gaps (chỉ hàng 3), lost (chỉ khoảng trống hàng 3), unrecovered, resets (hàng 4), late, duplicate, clock steps back (CI-39). Khi tắt đọc bù khoảng trống, khoảng trống vẫn được báo cáo và tính vào bộ đếm nhưng `lost` không tăng, vì tài liệu 12 chỉ định nghĩa bản tin bị mất tại thời điểm đạt tuổi tối đa của đọc bù khoảng trống (**PROPOSED**).

### 5.7 Request engine

Một engine phục vụ cả truy vấn của ứng dụng (mục 3.7) lẫn bộ đọc bù. Với mỗi trang, nó chạy máy trạng thái của mục 6.3:

- Tạo `StoredDetectionsRequest` theo tài liệu 12 mục 8.6 và publish theo các bước request 2 và 3 ở mục 10.2: QoS 1, query topic của camera, Response Topic, 16 byte ngẫu nhiên cho Correlation Data, Message Expiry Interval = `requestTimeoutMs` làm tròn lên giây nguyên (CI-11, CI-23; SD-44), và không có Content Type (tài liệu 12 mục 7.2). Giá trị Correlation Data mới được kiểm tra với giá trị của các request đang thực hiện và 1024 request đã hoàn tất gần nhất của kết nối; bộ kiểm thử xác nhận tính duy nhất trong toàn bộ các lần chạy (SD-62).
- Ánh xạ reason code của PUBACK như bước 3 của phần Request trong tài liệu 12, mục 10.2 và CI-28.
- Ghép response bản tin bằng Correlation Data; lắp ráp chunk theo `chunk_seq` từ 0 liên tục, không có lỗ, đến `final_chunk` (CI-25); bỏ qua `chunk_seq` trùng lặp (CI-43); loại bỏ trang nếu có lỗ hoặc timeout; chunk có `status` không phải OK sẽ kết thúc và loại bỏ trang bất kể `final_chunk` có được đặt hay không (tài liệu 12 mục 10.2, bước response 5, CI-43); quên Correlation Data khi trang kết thúc và bỏ qua Correlation Data đến sau hoặc không xác định (CI-27). Trang thất bại với `GenericFailureError`, bị loại bỏ và không được thử lại nguyên trạng khi tổng số detection trong request, tính cả những detection được giải mã và bị bỏ qua, vượt `page_limit`, hoặc khi chunk đến có `chunk_seq` lớn hơn `page_limit`, để luồng vô hạn gồm các chunk rỗng chưa cuối không thể giữ trang mở mãi (tài liệu 12 mục 10.2, bước request 2, CI-25; **PROPOSED**, SD-79).
- **Timeout và lặp lại.** Áp dụng timeout chunk đầu tiên, bắt đầu khi gửi PUBLISH (không phải tại PUBACK), và timeout giữa các chunk; lặp lại một trang với Correlation Data mới sau khoảng trễ backoff (tài liệu 12 mục 10.2, CI-27). Bộ đếm lỗi của query tính số lần liên tiếp đi qua `RetryWait` và được đặt lại về 0 sau mỗi trang hoàn tất; độ trễ trước lần lặp k (bắt đầu từ 0) dùng công thức ở mục 5.2 với các giá trị backoff của kết nối. Khi đạt `maxConsecutiveFailures`, request thất bại: với `MetadataUnavailableError` sau timeout, `METADATA_UNAVAILABLE` hoặc PUBACK 0x10, và với `QuotaExceededError` sau `QUOTA_EXCEEDED` hoặc PUBACK 0x97 (tài liệu 12 mục 10.2, Errors; SD-26).
- **Tạm dừng do quota.** Sau `QUOTA_EXCEEDED` hoặc PUBACK 0x97, engine không gửi bất kỳ request nào (đọc bù khoảng trống hay từ ứng dụng) cho đến khi hết một khoảng trễ quota ở mục 5.2, không bao giờ bằng 0; bộ đếm khoảng trễ được dùng chung cho mọi request của client và được đặt lại sau trang hoàn tất đầu tiên (tài liệu 12 mục 10.2, Errors; SD-54).
- Xử lý các giá trị `QueryStatus` khác như phần "Lỗi" của tài liệu 12, mục 10.2 nói (CI-29). `RANGE_NOT_AVAILABLE` được ném ngay; SDK không biết R_meta và không tự thu hẹp khoảng. Trạng thái chưa biết và `UNSPECIFIED`: `GenericFailureError`, không thử lại.
- **Continuation không hợp lệ.** `INVALID_REQUEST` trên request có continuation sẽ khởi động lại khoảng từ `ts_capture` của detection cuối cùng trong trang hoàn tất cuối cùng cộng 1 (từ cận dưới ban đầu nếu chưa hoàn tất trang nào có detection), không có continuation; với khoảng `frame_seq`, chỉ dịch cận dưới của window. Mỗi trang hoàn tất cho phép một lần khởi động lại: nếu chính request được khởi động lại lại nhận `INVALID_REQUEST` trước khi hoàn tất một trang, hoặc request không có continuation, thì ném `InvalidRequestError` (tài liệu 12 mục 10.2, Errors; SD-25). Việc khởi động lại có khoảng `ts_capture` hoặc window rỗng sẽ kết thúc query mà không có lỗi (tài liệu 12 mục 10.2, Errors).
- **Mất kết nối.** Khi mất kết nối, mọi request đang chờ bị bỏ và được gửi lại sau khi kết nối lại với Correlation Data mới, tiếp tục từ trang đang dở (CI-45). Một lần làm mới bằng cách thay thế kết nối (takeover) là một lần mất kết nối đối với các request đang chờ (tài liệu 12, mục 10.2); chúng bị bỏ khi kết nối mới trở thành kết nối hiện tại, không phải khi việc làm mới bắt đầu (SD-24).
- **Dừng và đóng.** Khi client vào `stopped`, mọi request thất bại với lỗi đã làm client dừng; khi đóng, với `ClosedError`.
- Khi `maxConcurrentRequests` được đặt, các request vượt mức này chờ trong một hàng đợi theo thứ tự được tạo.

### 5.8 Bộ đọc bù

Chỉ hoạt động khi `gapFill` được cấu hình (SD-12). Nó hiện thực các quy tắc của tài liệu 12, mục 10.1 và CI-22:

- Với mỗi khoảng trống được tính, chờ `firstDelayMs` kể từ lúc phát hiện, sau đó đọc khoảng `ts_capture` từ `last_ts + 1` (bao gồm) đến `ts` (không bao gồm) mà không có filter và `page_limit` = `gapFill.pageLimit`, thông qua request engine, theo mọi continuation. Khoảng trống có độ dài lớn hơn `gapFill.maxRangeMs` được đọc thành các khoảng liên tiếp, mỗi khoảng không dài hơn giới hạn đó, theo thứ tự `ts_capture`; kiểm tra hoàn tất áp dụng cho tổng các khoảng (tài liệu 12 mục 10.1). Các khoảng con được tính lần lượt khi khoảng trước kết thúc, không bao giờ được liệt kê trước, và dùng phép tính an toàn khi tràn số. Khoảng đọc rỗng (`ts = last_ts + 1`) không bao giờ được đọc: khoảng trống được tính sẽ đóng tại `maxGapAgeMs` với reason `maxAge` và các bản tin của nó được tính là mất, còn reset bị loại ngay lập tức mà không gọi handler. Khoảng trống hoặc reset có khoảng đọc dài hơn `maxRangeMs × maxRangesPerGap` (mili giây của `ts_capture`) sẽ không bao giờ được đọc và không tạo request nào: khoảng trống được tính sẽ đóng ngay với reason `tooLarge` (Go `GapTooLarge`) và các bản tin của nó được tính là `unrecovered`, còn reset bị loại ngay lập tức mà không gọi handler (tài liệu 12 mục 10.1; **PROPOSED**, SD-77).
- **Khoảng trống được tính.** Thu thập các detection trả về có `frame_seq` nằm sau `last_seq` và trước `seq`, chỉ tính một lần cho mỗi (`frame_seq`, `ts_capture`) qua các lần lặp và khoảng đọc (tài liệu 12 mục 10.1). Khoảng trống hoàn tất khi số lượng giá trị riêng biệt bằng số lượng bị thiếu. Nếu response hoàn tất (status OK, continuation rỗng) vẫn chưa đủ, lặp lại mỗi `repeatEveryMs` cho đến `maxGapAgeMs` tính từ lúc phát hiện, rồi tính phần còn thiếu là mất. Lần lặp sau response hoàn tất nhưng thiếu hoặc sau lỗi có thể thử lại sẽ đến hạn `repeatEveryMs` sau khi lần đọc trước kết thúc. Khoảng trống hoàn tất ngay khi số lượng giá trị riêng biệt bằng số lượng bị thiếu, kể cả sau tuổi tối đa.
- **Đọc reset.** Với reset (hàng 4), đọc khoảng một lần sau `firstDelayMs` và một lần nữa tại `maxGapAgeMs`, rồi lấy những gì store trả về, loại trùng theo cùng cách. Các detection tìm thấy được giao qua `onRecovered`; không gọi `onGap` và `onGapClosed` cho reset, và không tính gì là mất (tài liệu 12 mục 10.1, SD-66). Khi lần đọc reset đầu tiên kết thúc tại hoặc sau `maxGapAgeMs`, lần đọc thứ hai được thực hiện ngay khi slot trống. `NOT_AUTHORIZED`, `RANGE_NOT_AVAILABLE` hoặc `INVALID_REQUEST` sẽ kết thúc reset; lỗi đọc của reset không bao giờ được báo (**PROPOSED**).
- **Lập lịch (SD-23, SD-65).** Mỗi camera chỉ có tối đa một request đọc bù khoảng trống đang truyền tại một thời điểm. Khoảng trống chỉ chiếm slot từ lúc PUBLISH đến khi chuỗi trang của nó kết thúc; giữa các lần lặp, slot được giải phóng. Các khoảng trống đang chờ được phục vụ theo thời điểm đến hạn (độ trễ đầu tiên hoặc lần lặp kế tiếp), cũ nhất trước: mỗi lượt bắt đầu với mục đang chờ đến hạn sớm nhất, khi bằng nhau thì detection cũ nhất trước. Mỗi khoảng trống tiếp tục tăng tuổi kể từ lúc phát hiện dù đã được phục vụ hay chưa; khoảng trống đạt `maxGapAgeMs` sẽ được đọc lần cuối nếu chưa từng đọc, khi slot trống, rồi đóng lại; nếu lúc đó còn một lần đọc đang truyền thì sẽ chờ nó. Lượt xử lý lấy các mục đang chờ liền kề (khoảng trống và reset; liền kề nghĩa là `to_ts` của mục này bằng `from_ts` của mục kia) ở cả hai phía của mục đầu tiên đã qua độ trễ đầu tiên, miễn là khoảng đọc gộp vẫn nằm trong `maxRangeMs × maxRangesPerGap`, rồi đọc chúng thành một khoảng; detection trả về được gán cho từng mục theo khoảng `ts_capture` của nó, và với khoảng trống còn phải có `frame_seq` nằm sau cận dưới và trước cận trên. Số mục đang mở (khoảng trống và reset) trên mỗi camera bị giới hạn bởi `gapFill.maxOpenGaps`; mục mới vượt giới hạn sẽ loại mục cũ nhất: khoảng trống đóng lại với phần còn thiếu được tính là mất và reason `overflow`, reset bị loại mà không gọi handler (**PROPOSED**).
- **Đóng khi có lỗi (tài liệu 12 mục 10.1).** Khoảng trống chỉ đóng trước `maxGapAgeMs` khi hoàn tất, hoặc khi có `NOT_AUTHORIZED`, PUBACK 0x87, `RANGE_NOT_AVAILABLE` hoặc `INVALID_REQUEST` không kèm continuation; khi đó nó đóng với lỗi đó, phần còn thiếu được báo là `unrecovered` chứ không cộng vào bộ đếm lost. Mọi lỗi khác (`METADATA_UNAVAILABLE`, PUBACK 0x10, `QUOTA_EXCEEDED`, PUBACK 0x97, timeout, lỗi chung, mất kết nối) giữ khoảng trống ở trạng thái mở; bộ đọc bù thử lại vào thời điểm lặp tiếp theo cho đến `maxGapAgeMs`, và chỉ khi đó mới tính phần còn thiếu là mất (CI-22). Khoảng trống chỉ đóng sớm do lỗi từ chính lần đọc của nó, không bao giờ do lỗi khiến client dừng.
- **Vòng đời.** Đóng handle cuối cùng của một camera sẽ hủy request đang truyền và loại bỏ mọi khoảng trống đang mở của camera mà không gọi handler. Khi ở trạng thái `stopped`, lần đọc đang truyền bị bỏ dở (các trang đến sau bị bỏ qua) và không bắt đầu lần đọc mới; các khoảng trống đang mở tiếp tục tăng tuổi và đóng tại `maxGapAgeMs` với reason `maxAge`, phần còn thiếu được tính là mất chứ không phải lỗi. Khi đóng client, tất cả đều bị loại bỏ mà không gọi handler.
- **Giao bản tin.** Các bản tin phát hiện được khôi phục được giao qua `onRecovered` với `origin: "store"`, theo thứ tự `ts_capture` trong một khoảng trống, khi mỗi trang đã đủ. Chúng không được hợp nhất vào stream live và không làm thay đổi trạng thái sequencer (SD-13). Trang tiếp theo của một khoảng trống chỉ được yêu cầu sau khi handler đã trả về cho trang trước đó (cả hai ngôn ngữ; trong Go là trên goroutine giao bản tin), vì vậy các bản tin phát hiện được khôi phục không bao giờ bị bỏ. Cặp của bản tin phát hiện bị bỏ qua theo SD-55 được tính là hoàn tất và nằm trong số lượng `recovered` của `onGapClosed`, nhưng không bao giờ được giao.

### 5.9 Giao bản tin, thứ tự và back-pressure

Các bảo đảm về thứ tự dành cho ứng dụng:

- Bản tin phát hiện live của một camera được giao theo thứ tự đến, cũng là thứ tự publish với một bên publish trên một topic (tài liệu 12, mục 10.1, phần quy tắc), không gồm bản tin của dòng 5.
- Bản tin phát hiện đọc bù được giao theo từng khoảng trống, theo thứ tự `ts_capture` (tài liệu 12, mục 10.2, bước 2 của phần Response), trên handler riêng của chúng.
- Các lần publish sự kiện được giao theo thứ tự đến, chỉ khi mới hơn theo `rev`; thứ tự theo `tsStart` do snapshot cung cấp (mục 3.6).
- Không có bảo đảm thứ tự nào giữa các camera, hoặc giữa bản tin phát hiện và sự kiện.

Back-pressure:

- **TypeScript.** Handler chạy đồng bộ bên trong message handler; SDK không giữ hàng đợi bản tin phát hiện nào. Trong Node.js, một handler chậm làm chậm việc đọc từ socket, và khi đó bus bỏ các bản tin phát hiện cũ hơn của client này (tài liệu 12, mục 5.4, quy tắc 9). Trong trình duyệt, các bản tin đến khi main thread đang bận được trình duyệt đệm lại, nên handler phải trả về nhanh. Khi tùy chọn `staleDetectionMs` được đặt, SDK bỏ qua việc giao tới handler bản tin phát hiện một bản tin có `ts_capture` cũ hơn bản mới nhất đã giao cho camera quá giá trị đó, sau khi sequencer đã thấy nó, và đếm nó (SD-61).
- **Go.** Callback nhận giải mã, chạy sequencer và event store, rồi đưa vào hàng đợi; callback không bao giờ gọi mã ứng dụng. Các bản tin bị bỏ cục bộ xảy ra sau sequencer, nên chúng không bao giờ là khoảng trống và không bao giờ khiến có yêu cầu store. Hàng đợi bản tin phát hiện cho mỗi subscription được giới hạn bởi `DeliveryQueue` (bản tin cũ nhất bị bỏ); các lần bỏ được đếm là `droppedLocally` và được báo một lần cho mỗi đợt qua `OnError` dưới dạng `ErrDroppedLocally`. Mọi hàng đợi đều có giới hạn: các bản tin phát hiện ở hàng 5 dành cho handler đến muộn dùng chung hàng đợi bản tin phát hiện của subscription đó, còn các báo cáo gap, reset và gap-closed có hàng đợi riêng cho mỗi subscription với cùng giới hạn `DeliveryQueue`, bản tin cũ nhất bị bỏ và được đếm (**PROPOSED**, SD-80); các trang được khôi phục vẫn bị giới hạn theo quy tắc một trang của mục 5.8. Hàng đợi sự kiện không bao giờ bị cắt bớt: hàng đợi được gộp theo `event_id` (revision mới hơn thay thế bản tin cũ hơn chưa được giao), nên độ dài của nó được giới hạn bởi số sự kiện riêng biệt có thay đổi chưa được giao; độ dài là một metric. Một goroutine giao bản tin phục vụ mọi handler của một client theo thứ tự đến, nên handler chậm làm trì hoãn mọi camera và các sự kiện; ứng dụng chuyển công việc nặng sang goroutine riêng của mình (SD-53).
- **Báo nhận.** Sự kiện QoS 1 được thư viện báo nhận ngay khi nhận được và đặt vào event store; SDK không giữ lại báo nhận.

### 5.10 Metric và khả năng quan sát

`stats()` (TypeScript) và `Stats()` (Go) trả về, cho mỗi camera, các bộ đếm của CI-39 (đã nhận, khoảng trống, bị mất, bị bỏ qua do phiên bản chưa biết, lỗi giải mã) cùng với: đặt lại, không đọc bù được, muộn, trùng, đồng hồ lùi, đối tượng sai dạng, bị bỏ qua do cũ (trình duyệt), bị bỏ cục bộ (Go); và trong phần tổng: độ dài hàng đợi sự kiện, số lần thử lại request, trạng thái kết nối hiện tại. Một metrics sink tùy chọn nhận cùng các giá trị dưới dạng counter và gauge, được đặt tên trong một bảng duy nhất trong mã nguồn SDK mà cả hai ngôn ngữ sinh ra từ `api-map.yaml`.

## 6. Máy trạng thái

### 6.1 Vòng đời kết nối

Các chuyển trạng thái tuân theo tài liệu 12, mục 5.5, 12.1, 12.2 và 12.4.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> FetchingToken: start
    FetchingToken --> Connecting: grant được chấp nhận
    FetchingToken --> Backoff: provider thất bại, thử lại được
    FetchingToken --> Stopped: TokenRefusedError, hoặc bị từ chối sau lý do rejected
    FetchingToken --> Stopped: grant cho subject hoặc cid_prefix khác
    FetchingToken --> Closed: close, hủy signal của provider
    Connecting --> Connected: CONNACK 0x00, subscribe lại
    Connecting --> FetchingToken: CONNACK 0x87 token_expired, chưa dùng lần thử lại do hết hạn
    Connecting --> Backoff: CONNACK 0x87 token_expired, đã dùng lần thử lại do hết hạn
    Connecting --> FetchingToken: CONNACK 0x86 hoặc 0x87 not_authorized hoặc không có error, chưa dùng lần thử lại sau từ chối
    Connecting --> Stopped: CONNACK 0x86 hoặc 0x87 not_authorized hoặc không có error, đã dùng lần thử lại sau từ chối
    Connecting --> Stopped: CONNACK 0x85
    Connecting --> Backoff: CONNACK 0x88 0x89 0x97 0x9F hoặc mã khác
    Connecting --> Connecting: CONNACK 0x9C 0x9D, reference dùng được, redirect đầu tiên của lần thử này
    Connecting --> Backoff: CONNACK 0x9C 0x9D, không có reference dùng được hoặc redirect thứ hai
    Connecting --> Backoff: lỗi mạng hoặc TLS
    Connecting --> Closed: close, bỏ socket
    Connected --> Renewing: tới thời điểm làm mới
    Renewing --> Connected: kết nối mới nhận CONNACK 0x00, kết nối cũ nhận 0x8E và không báo
    Renewing --> Connected: làm mới thất bại, kết nối cũ còn sống, thử làm mới lại với backoff
    Renewing --> Connecting: kết nối cũ kết thúc và CONNECT mới còn đang chờ
    Renewing --> Backoff: kết nối cũ kết thúc và CONNECT mới thất bại
    Renewing --> FetchingToken: DISCONNECT 0xA0 trên kết nối cũ, nhập vào lần gọi provider
    Renewing --> Stopped: grant cho subject hoặc cid_prefix khác
    Renewing --> Stopped: DISCONNECT 0x8E trước khi gửi CONNECT làm mới
    Renewing --> Closed: close, cả hai socket
    Connected --> FetchingToken: DISCONNECT 0xA0, chưa dùng lần thử lại khi hết hạn, đánh dấu đã dùng
    Connected --> Backoff: DISCONNECT 0xA0, đã dùng lần thử lại khi hết hạn
    Connected --> FetchingToken: DISCONNECT 0x98 hoặc 0x87, chưa dùng lần thử lại sau từ chối
    Connected --> Stopped: DISCONNECT 0x98 hoặc 0x87, đã dùng lần thử lại sau từ chối
    Connected --> Stopped: DISCONNECT 0x8E ngoài lúc làm mới
    Connected --> Connecting: DISCONNECT 0x9C 0x9D có reference dùng được, kết nối đã ổn định
    Connected --> Backoff: DISCONNECT 0x89 0x8B 0x8D 0x97 0x95 0x96 hoặc mã khác, hoặc mất kết nối, hoặc 0x9C 0x9D trên kết nối chưa ổn định
    Connected --> Closed: close
    Backoff --> FetchingToken: hết độ trễ, cần token mới hoặc đang có lời gọi provider
    Backoff --> Connecting: hết độ trễ, grant vẫn dùng được, không có lời gọi provider
    Backoff --> Closed: close
    Stopped --> FetchingToken: start
    Stopped --> Closed: close
    Closed --> [*]
```

Ghi chú:

- `Backoff` dùng độ trễ ở mục 5.2 (CI-34). Các mã quota (CONNACK hoặc DISCONNECT 0x97) không bao giờ thử lại ngay lập tức: độ trễ là độ trễ quota ở mục 5.2, không bao giờ bằng 0 (CI-33); ứng dụng được thông báo qua một lỗi để có thể đóng các kết nối không dùng hoặc giảm số subscription (tài liệu 12 mục 12.1 và 12.2).
- "Expiry retry" và "rejected retry" là hai quy tắc ở mục 5.2. Cần token mới sau `Backoff` khi thời hạn đơn điệu của grant đã qua (mục 5.2), expiry retry đã được dùng, hoặc grant bị từ chối. Grant đến trong lúc `Backoff` được dùng khi độ trễ đã hết. Khi kết nối cũ của một lần làm mới kết thúc với 0x8E như dự kiến và CONNECT mới không thành công, SDK báo mất kết nối cho các thành phần của nó (registry, request engine, bộ đọc bù) trước khi backoff.
- DISCONNECT 0x95 và 0x96 cũng phát `ClientBugError` ("sửa client", tài liệu 12, mục 12.2).
- Sau DISCONNECT 0x97 trên một kết nối dùng persistent session, CONNECT kế tiếp dùng Clean Start 1 (mục 5.2).
- Sau mọi CONNACK 0x00 có Session Present 0 đi sau một kết nối trước đó, registry subscribe lại như mọi khi và SDK phát `eventsMayBeMissed` (mục 3.6, CI-48).
- `Stopped` giữ các subscription trong registry; `start()` bắt đầu lại từ `FetchingToken`, hỏi provider với lý do `initial` và giữ lại các token bị từ chối, cờ rejected-retry, bộ đếm backoff n và subject được ghim (SD-73) (ví dụ với `instance` mới sau một lần takeover bất ngờ, tài liệu 12 mục 12.2, hoặc sau khi ứng dụng sửa provider của nó). Sau `SubjectChangedError`, các store đã được xóa và `start()` bị từ chối; ứng dụng tạo client mới.
- `Closed` là trạng thái cuối cùng: `close()` là idempotent, có thể được gọi từ mọi trạng thái và từ bên trong một handler, và sau khi nó hoàn tất, không handler nào được gọi và không còn timer nào.

### 6.2 Sequencer cho mỗi camera

```mermaid
stateDiagram-v2
    [*] --> NoState
    NoState --> Tracking: bản tin bất kỳ, dòng 1, ghi nhận seq và ts, handler live
    Tracking --> Tracking: dòng 2 seq kế tiếp, ghi nhận, handler live
    Tracking --> Tracking: dòng 3 nhảy tới, phát khoảng trống đếm được, ghi nhận, handler live
    Tracking --> Tracking: dòng 4 seq không lớn hơn last và ts muộn hơn, phát đặt lại, lên lịch lần đọc sau đặt lại, ghi nhận, handler live
    Tracking --> LateStreak: dòng 5 muộn hoặc trùng, handler late, chuỗi là 1
    LateStreak --> LateStreak: lại dòng 5, handler late, chuỗi dưới giới hạn
    LateStreak --> NoState: lại dòng 5, handler late, chuỗi tới giới hạn, bỏ trạng thái
    LateStreak --> Tracking: dòng 2 3 hoặc 4, đặt lại chuỗi
    NoState --> [*]: handle cuối cùng bị đóng
    Tracking --> [*]: handle cuối cùng bị đóng
    LateStreak --> [*]: handle cuối cùng bị đóng
```

Trạng thái sequencer được giữ qua các lần kết nối lại (mục 5.6). Giới hạn chuỗi là `lateStreakLimit` (tài liệu 12, mục 10.1, dòng 5, cần đặt). Việc bỏ trạng thái không đóng các khoảng trống đang mở.

### 6.3 Một request đọc bản tin phát hiện đã lưu

Một trang của một request. Engine chạy nó một lần cho mỗi trang và chạy lại cho mỗi lần lặp lại.

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> SubscribingResponse: chưa có subscription response trên kết nối này
    Queued --> Publishing: subscription response đã được cấp, không tạm dừng do hạn mức
    SubscribingResponse --> Publishing: SUBACK được cấp
    SubscribingResponse --> Failed: SUBACK bị từ chối, mọi request đang chờ đều thất bại
    Publishing --> AwaitFirstChunk: PUBACK 0x00
    Publishing --> RetryWait: PUBACK 0x10 hoặc 0x97
    Publishing --> Failed: PUBACK 0x87 hoặc mã khác không bằng 0
    AwaitFirstChunk --> Assembling: chunk_seq 0 OK, chưa phải chunk cuối
    AwaitFirstChunk --> PageDone: chunk_seq 0 OK và là chunk cuối
    AwaitFirstChunk --> StatusAction: chunk không phải OK, cuối hay không
    AwaitFirstChunk --> RetryWait: hết timeout chunk đầu tiên hoặc chunk_seq lớn hơn 0
    AwaitFirstChunk --> Failed: số bản tin phát hiện hoặc chunk_seq vượt page_limit, lỗi chung
    Assembling --> Assembling: chunk_seq kế tiếp OK, bản trùng bị bỏ qua
    Assembling --> PageDone: chunk cuối OK, không có lỗ hổng
    Assembling --> RetryWait: hết timeout giữa các chunk hoặc có lỗ hổng, trang bị bỏ
    Assembling --> Failed: số bản tin phát hiện hoặc chunk_seq vượt page_limit, lỗi chung
    Assembling --> StatusAction: chunk không phải OK, cuối hay không, trang bị bỏ
    StatusAction --> RetryWait: METADATA_UNAVAILABLE hoặc QUOTA_EXCEEDED
    StatusAction --> Restart: INVALID_REQUEST có continuation, được phép khởi động lại
    StatusAction --> Failed: trạng thái khác, trạng thái chưa biết, hoặc không được phép khởi động lại
    Restart --> Queued: khoảng từ ts_capture hoàn tất cuối cùng cộng 1, không có continuation
    RetryWait --> Queued: hết backoff, Correlation Data mới
    RetryWait --> Failed: tới maxConsecutiveFailures
    PageDone --> Queued: continuation không rỗng, consumer đã lấy trang
    PageDone --> Done: continuation rỗng
    Queued --> Abandoned: mất kết nối
    SubscribingResponse --> Abandoned: mất kết nối
    Publishing --> Abandoned: mất kết nối
    AwaitFirstChunk --> Abandoned: mất kết nối
    Assembling --> Abandoned: mất kết nối
    RetryWait --> Abandoned: mất kết nối
    Abandoned --> Queued: đã kết nối lại, Correlation Data mới
    Abandoned --> Failed: client đã dừng hoặc bị đóng
    Queued --> Failed: client đã dừng hoặc bị đóng
    Queued --> Cancelled: bị hủy
    SubscribingResponse --> Cancelled: bị hủy
    Publishing --> Cancelled: bị hủy
    AwaitFirstChunk --> Cancelled: bị hủy
    Assembling --> Cancelled: bị hủy
    RetryWait --> Cancelled: bị hủy
    Abandoned --> Cancelled: bị hủy
    Done --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

Ghi chú:

- Mọi mũi tên vào `Queued` đều dùng Correlation Data mới (tài liệu 12 mục 10.2, CI-27, CI-45). Chunk mà codec bỏ qua (không hỗ trợ `v` của response envelope) được xem như chưa nhận. Timeout chunk đầu tiên bắt đầu khi request được publish, không phải tại PUBACK (mục 5.7).
- Bộ đếm thất bại đếm số lần liên tiếp đi qua `RetryWait` và được đặt lại về 0 bởi mỗi `PageDone`; độ trễ trước lần lặp lại thứ k (k từ 0) dùng công thức của mục 5.2 với các giá trị backoff của kết nối (mục 5.7).
- Trong lúc làm mới, các request bị bỏ khi kết nối mới trở thành kết nối hiện tại, không phải khi việc làm mới bắt đầu.
- Khi client vào `stopped`, kết nối kết thúc, nên mọi request tới `Abandoned` rồi tới `Failed` với lỗi đã làm client dừng; khi đóng, tới `Failed` với `ClosedError`.
- Một request đã bị hủy không gửi gì thêm; các chunk đến sau mang Correlation Data của nó bị bỏ qua.
- "Được phép khởi động lại" là quy tắc mỗi trang hoàn tất một lần của mục 5.7.

## 7. Overlay helper cho trình duyệt

Overlay helper hiện thực các bước 1, 3, 5 và 6 của tài liệu 04, mục 8.1 cho một camera, trên dữ liệu mà SDK đã có. Nó được export từ `./overlay` và không truy cập DOM.

### 7.1 Những gì SDK cung cấp

```ts
const buf = createOverlayBuffer({ windowMs, stalenessMs });   // cả hai cần đặt (tài liệu 04, mục 8.1; tài liệu 12, mục 11)
buf.push(detection);            // nguồn cấp live (tự động với useOverlayBuffer) hoặc bản tin phát hiện đã lưu khi playback
const frame = buf.lookup(tFrame);
// frame.state: "boxes" | "empty" | "stale" | "noData"
// frame.objects: [{ trackId, cls, flags, conf, bbox, how: "exact" | "interpolated" | "extrapolated" | "held" }]
// frame.source: { w, h, tsCapture }  cho phép kiểm tra tỷ lệ khung hình của tài liệu 04, mục 9
buf.clear();                    // khi tua (tài liệu 04, mục 9)
```

- **Buffer.** Các bản tin phát hiện sắp theo `ts_capture`, giới hạn bởi `windowMs` tính lùi từ mục mới nhất. Chỉ bản tin phát hiện live (dòng 1 đến 4) và bản tin phát hiện đã lưu được đưa vào; bản tin của dòng 5 không bao giờ tới đây (tài liệu 12, mục 10.1).
- **Chọn bản tin.** Bản tin có `ts_capture` lớn nhất không muộn hơn `tFrame` (tài liệu 04, mục 8.1, bước 3). Một bản tin được chọn mà không có đối tượng nào cho kết quả `empty`, kết quả này xóa các box (tài liệu 04, mục 3).
- **Nội suy.** Với mỗi đối tượng của bản tin được chọn, nếu một bản tin muộn hơn trong buffer có cùng `trackId`, box được nội suy tuyến tính giữa hai bản tin tại `tFrame` (bước 5).
- **Ngoại suy.** Nếu không, box được dịch theo chuyển động gần đây của track, ước lượng tuyến tính từ hai lần quan sát cuối của track trong buffer, trong tối đa `stalenessMs`; một track chỉ có một lần quan sát được giữ nguyên vị trí (`held`) (bước 6). Mô hình chuyển động là lựa chọn của SDK; tài liệu 04 nói "chuyển động gần đây" mà không nêu mô hình (SD-36).
- **Ẩn.** Khi `tFrame − ts_capture` của bản tin được chọn vượt quá `stalenessMs`, `lookup` trả về `stale` và không có box nào (bước 6; tài liệu 12, mục 11).
- Box được kẹp về 0..1 sau khi nội suy và ngoại suy.
- Tạm dừng không cần gì thêm: `tFrame` không tiến lên (tài liệu 04, mục 9).
- Playback cấp dữ liệu cho cùng buffer từ `storedDetectionPages` với một cửa sổ đọc trước do ứng dụng chọn (tài liệu 04, mục 10, cần đặt).
- `lookup` không cấp phát gì khi kết quả không đổi, nên nó có thể chạy trong mọi `requestVideoFrameCallback` mà không gây render lại React (mục 3.9).

### 7.2 Những gì để lại cho phần tích hợp player

- Lấy `tFrame` cho mỗi frame được hiển thị: đọc SEI của frame đã mã hóa (WebRTC encoded-frame transform cùng `requestVideoFrameCallback`, hoặc phân tích SEI trong một player Media Source Extensions cho HLS) và các phương án dự phòng, như tài liệu 04, mục 8.2 mô tả. SDK không phân tích SEI khi bố cục và UUID của nó còn mở (tài liệu 12, mục 11).
- Vẽ, ánh xạ tọa độ, letterbox, device pixel ratio, kiểu dáng box và cảnh báo (tài liệu 04, mục 9).
- Quyết định một sự không khớp tỷ lệ khung hình giữa `source.w`/`source.h` và video đã giải mã có nghĩa là gì; tài liệu 04, mục 9 gọi đó là lỗi cấu hình và ẩn overlay. Helper chỉ trả về hai kích thước.
- Hiển thị "overlay không khả dụng" khi mất kết nối (tài liệu 12, mục 12.4, quy tắc cuối); helper báo `stale` hoặc `noData`, và trạng thái kết nối có sẵn từ client.

## 8. Mô hình lỗi và log

### 8.1 Các lớp lỗi

Mọi lỗi đều có `fatal` (true khi client vào `stopped` hoặc một request thất bại) và, khi lỗi đến từ bus, loại gói, reason code, user property `error` và Reason String (tài liệu 12, mục 12). Các vấn đề giải mã không phải là lỗi: chúng được đếm (mục 5.5, 5.10).

| Lớp (TypeScript) | Go | Phát sinh từ | SDK có thử lại không | Báo cho ứng dụng |
|--------------------|----|-------------|--------------------|----------|
| `ConfigError` | `*ConfigError` | Tùy chọn không hợp lệ hoặc bị thiếu; `cidPrefix` của grant nếu có nhưng vi phạm quy tắc ký tự ở tài liệu 12 mục 4.2 (SD-72); CONNACK 0x85 (tài liệu 12 mục 12.1) | Không | `createClient`/`NewClient` và `Subscribe…` ném lỗi; khi chạy, trạng thái `stopped` |
| `TokenProviderError` | `*TokenProviderError` | Provider của ứng dụng gặp lỗi, hoặc trả về grant không hợp lệ (mục 3.2), bao gồm `cidPrefix` bị thiếu hoặc không phải chuỗi và, khi có `useGrantEndpoints`, grant endpoint không dùng được | Có, kèm backoff (mục 3.2) | Mỗi lỗi, không fatal |
| `TokenRefusedError` (do ứng dụng ném) | lỗi provider bọc `ErrNotAuthorized` hoặc `ErrQuotaExceeded` | Request token bị từ chối | Không | Trạng thái `stopped` |
| `SubjectChangedError` | `ErrSubjectChanged` | Một grant cho subject hoặc `cid_prefix` khác (mục 5.2) | Không | Trạng thái `stopped`, các kho trạng thái bị xóa |
| `NotAuthorizedError` | `ErrNotAuthorized` | CONNACK 0x86, CONNACK 0x87 với `not_authorized` hoặc không có `error`, DISCONNECT 0x98 hoặc 0x87, mỗi trường hợp sau lần thử lại sau từ chối; SUBACK 0x87; PUBACK 0x87; `QUERY_STATUS_NOT_AUTHORIZED` (tài liệu 12, mục 10.2, 12.1 đến 12.4; tài liệu 06, mục 6) | Không bao giờ với cùng token (CI-32) | Có |
| (không có: token hết hạn không phải là lỗi) | | DISCONNECT 0xA0, CONNACK 0x87 `token_expired` (tài liệu 12, mục 12.4) | Có, không qua backoff, một lần cho mỗi lần hết hạn (CI-30) | Chỉ thay đổi trạng thái |
| `QuotaExceededError` | `ErrQuotaExceeded` | CONNACK, SUBACK, PUBACK hoặc DISCONNECT 0x97, `QUERY_STATUS_QUOTA_EXCEEDED` (tài liệu 12, mục 12, 14) | Kết nối: với backoff. Request: mục 5.7. Subscription: không, cho đến khi có grant mới (CI-33) | Có |
| `MetadataUnavailableError` | `ErrMetadataUnavailable` | PUBACK 0x10, `QUERY_STATUS_METADATA_UNAVAILABLE`, timeout (tài liệu 12, mục 10.2) | Có, tới `maxConsecutiveFailures` | Sau khi tới giới hạn |
| `RangeNotAvailableError` | `ErrRangeNotAvailable` | `QUERY_STATUS_RANGE_NOT_AVAILABLE` | Không | Có |
| `InvalidRequestError` | `ErrInvalidRequest` | `QUERY_STATUS_INVALID_REQUEST` | Một lần cho mỗi trang hoàn tất khi đã dùng continuation (mục 5.7) | Có, dưới dạng lỗi của client |
| `GenericFailureError` | `ErrGenericFailure` | `QueryStatus` chưa biết, `QUERY_STATUS_UNSPECIFIED`, các mã PUBACK khác (tài liệu 12, mục 7.3, 10.2; tài liệu 06, mục 10) | Không, không thử lại nguyên vẹn (CI-28) | Có |
| `ConnectionError` | `*ReasonCodeError` | CONNACK 0x88, 0x89, 0x9F, mã khác; DISCONNECT 0x89, 0x8B, 0x8D, mã khác; mất kết nối | Có, với backoff | Sau mỗi lần thử thất bại, không fatal, kèm số thứ tự lần thử |
| `TLSError` | `*TLSError` | Kiểm tra chuỗi chứng chỉ hoặc tên host thất bại | Có, với backoff | Ngay lập tức, không fatal |
| `SessionTakenOverError` | `ErrSessionTakenOver` | DISCONNECT 0x8E ngoài lúc làm mới (tài liệu 12, mục 12.2) | Không | Trạng thái `stopped` |
| `ClientBugError` | `*ReasonCodeError` | DISCONNECT 0x95, 0x96 | Với backoff | Có |
| `EventCatchUpError` | `*EventCatchUpError` | Callback `eventCatchUp` thất bại (promise bị từ chối) (mục 3.6) | Không | Không fatal, kèm danh sách camera |
| `ClockSkewWarning` | `*ClockSkewWarning` | Thời hạn token được tính không dương: không có `lifetimeMs` và `expiresAt` không muộn hơn giờ cục bộ; grant vẫn được dùng (mục 3.2, 5.2) | Không áp dụng | Không fatal, một lần cho mỗi grant |
| (chỉ Go) | `ErrDroppedLocally` | Tràn hàng đợi giao bản tin (mục 5.9) | Không áp dụng | Không fatal, một lần cho mỗi đợt |
| `ClosedError` | `ErrClosed` | Các lời gọi sau `close()`, các request đang chờ lúc đóng | Không | Có |

### 8.2 Log

- SDK ghi log qua một logger được truyền vào (TypeScript: một đối tượng có `debug`, `info`, `warn`, `error`; Go: `*slog.Logger`). Không có logger thì nó không ghi gì.
- Được ghi log: thay đổi trạng thái, reason code, user property `error`, Reason String (tài liệu 12, mục 12), tên topic, id camera, số đếm, kết quả request, Correlation Data dạng hex.
- Không bao giờ ghi log: token, bất kỳ phần nào của token, Password của CONNECT, thông tin xác thực client (CI-40), byte của payload hay nội dung payload đã giải mã, các user property khác `error`, và thông điệp của lỗi do token provider trả về.
- Kiểu token là một wrapper có dạng chuỗi, JSON và dạng inspect đều là `[redacted]` (mục 9.1), nên một lời gọi log vô tình không in ra gì bí mật.
- **Đầu ra debug của thư viện (CI-40).** MQTT.js in mọi gói gửi đi, kể cả CONNECT có password, trên kênh debug `mqttjs:client` của nó (`_writePacket :: packet: %O`, mqtt 5.17.0). Vì vậy transport adapter luôn truyền tùy chọn `log` của MQTT.js được đặt bằng một hàm bỏ đi các tham số của nó, để kênh đó không tồn tại với các kết nối của SDK, bất kể `DEBUG` hay `localStorage.debug` nói gì. Adapter truyền password dưới dạng chuỗi, không bao giờ dưới dạng buffer. Với paho.golang, SDK không bao giờ đặt logger `Debug` hay `Errors` của paho bằng một logger nhận gói tin. Kiểm thử CI-40 chạy mọi kịch bản với `DEBUG=*` (Node.js) và `localStorage.debug = "*"` (trình duyệt) và quét toàn bộ đầu ra để tìm token dưới dạng văn bản thô, hex, base64 và base64url; kiểm thử này phải đạt trước mọi bản phát hành và sau mỗi lần đổi phiên bản `mqtt` hoặc `mqtt-packet` (SD-46).

## 9. Yêu cầu bảo mật đối với SDK

### 9.1 Xử lý token

- SDK cho trình duyệt tuân theo tài liệu 12, mục 5.1, "Xử lý token trong trình duyệt" (**PROPOSED**), và CI-06, CI-41, CI-42: token chỉ đi vào Password của CONNECT; nó chỉ được giữ trong bộ nhớ; nó không bao giờ được đặt vào URL, query string, sub-protocol, cookie, HTTP header hay bộ nhớ lưu trữ của trình duyệt.
- SDK không dùng `transformWsUrl` hay `createWebsocket` của MQTT.js, hai hook có thể thay đổi URL hoặc sub-protocol của WebSocket.
- **Secret wrapper (SD-38).** TypeScript: một lớp giữ giá trị trong một trường `#private`, với `toString`, `toJSON`, `valueOf` và phương thức `Symbol.for("nodejs.util.inspect.custom")` trả về `[redacted]`. Go: một struct có một trường không export và `String`, `GoString`, `Format`, `MarshalText`, `MarshalJSON` và `LogValue` trả về `[redacted]`, được tạo bằng `sitesafety.NewSecret`. Giá trị chỉ được mở ra bên trong transport adapter khi dựng CONNECT.
- **Lỗi.** Lỗi không bao giờ mang grant, token hay giá trị tùy chọn: `ConfigError` chỉ nêu tên tùy chọn; `TokenProviderError` giữ lỗi của provider làm `cause` mà không chép thông điệp của nó vào log của SDK.
- **Đối tượng của thư viện.** Đối tượng client của thư viện MQTT (đối tượng giữ password trong các tùy chọn của nó) không bao giờ bị phơi ra qua API, sự kiện hay lỗi. Adapter giải phóng nó khi kết nối đóng.
- Khi làm mới, stop, đổi subject và close, SDK loại bỏ mọi tham chiếu mà nó giữ tới token cũ, ngoại trừ các digest SHA-256 của token bị từ chối, được giữ đến khi close để token bị từ chối không bao giờ được gửi lại (mục 5.2, SD-59).
- SDK không bao giờ giải mã hay kiểm tra token (CI-04, CI-05); nó không phụ thuộc vào thư viện JSON Web Token nào.
- SDK cho Node.js và Go cũng không nhận thông tin xác thực client nào. Các ví dụ cho thấy thông tin xác thực được giữ bởi token provider riêng của backend.
- **Ghim subject** (mục 5.2) ngăn trạng thái dựng cho một người dùng bị phục vụ cho người dùng khác trong cùng một tab trình duyệt.

### 9.2 TLS

- Không bản build nào có tùy chọn cho kết nối không mã hóa (CI-01). Các scheme URL khác `mqtts://` và `wss://` bị từ chối, với `endpoint`, endpoint của grant và Server Reference.
- **Luôn bật xác minh (CI-03, SD-47).** Node.js: adapter đặt rõ `rejectUnauthorized: true` trên cả hai transport (TCP và WebSocket), nên biến môi trường `NODE_TLS_REJECT_UNAUTHORIZED` không có tác dụng với các kết nối SDK; các tùy chọn TLS duy nhất mà ứng dụng có thể truyền là `ca` và `minVersion`; `rejectUnauthorized`, `checkServerIdentity`, `servername` và `agent` bị từ chối bằng `ConfigError`. Go: `WithTLS` chỉ nhận `TLSOptions{RootCAs *x509.CertPool; MinVersion uint16}`, không nhận `*tls.Config`, và từ chối `MinVersion` thấp hơn TLS 1.2 hoặc cao hơn TLS 1.3 bằng `ConfigError`; SDK tự xây dựng `tls.Config` với `ServerName` bằng host mà nó kết nối (kể cả sau Server Reference) và `InsecureSkipVerify` là false. CA riêng được cung cấp bằng cách thêm nó vào tập tin cậy, không bao giờ bằng cách tắt xác minh.
- Phiên bản TLS tối thiểu là 1.2 trong Node.js và Go (**PROPOSED**, tài liệu 12, mục 4.1), được nâng qua tùy chọn khi đặc tả bảo mật đặt mức sàn. Trong trình duyệt, phiên bản TLS do trình duyệt chọn.
- Bộ giả lập không cần ngoại lệ: nó phục vụ TLS bằng một chứng chỉ từ một CA cục bộ dùng một lần được tạo lúc khởi động, và kiểm thử thêm CA đó vào tập tin cậy (mục 10.1). Không có "profile cho bộ giả lập" nào làm yếu TLS trong SDK.
- **Redirect.** Server Reference chỉ được đi theo tới các host được phép (mục 5.2), nên một endpoint cấu hình sai không thể gửi token sang domain khác (**PROPOSED**, OQ-3).

### 9.3 Chính sách phụ thuộc và chuỗi cung ứng

- Phụ thuộc lúc chạy chỉ gồm transport và codec: TypeScript `mqtt` và `@bufbuild/protobuf`; Go `github.com/eclipse/paho.golang` và `google.golang.org/protobuf`. Thêm một phụ thuộc lúc chạy cần một mục quyết định (mục 13).
- Phiên bản được ghim chính xác (không dùng khoảng) trong `package.json` và `go.mod`. `package-lock.json` và `go.sum` được commit; CI cài đặt bằng `npm ci --ignore-scripts` và build Go với `-mod=readonly`.
- Lockfile chỉ bảo vệ các bản build của chính SDK, vì lockfile của một thư viện không được publish: một consumer Node.js phân giải các phụ thuộc của `mqtt` (khoảng dạng caret) lúc cài đặt. README hướng dẫn consumer commit lockfile của chính họ và gắn scope bằng `@example:registry=https://npm.pkg.github.com` trong `.npmrc`. Tổ chức cũng đăng ký scope `@example` trên npm registry công khai, để tên này không bị người khác chiếm ở đó (SD-69).
- Package npm được publish từ CI kèm provenance. Với Go, consumer của module riêng đặt `GOPRIVATE` theo đường dẫn của module; các phụ thuộc công khai vẫn được kiểm tra bởi checksum database.
- CI chạy `npm audit` và `govulncheck` (module `golang.org/x/vuln`, đã thấy v1.10.0) cho mỗi thay đổi; một phát hiện có mức độ nghiêm trọng cao chặn bản phát hành.
- `mqtt` 5.17.0 khai báo các phụ thuộc dùng cho công cụ dòng lệnh của nó (ví dụ `commist`, `help-me`, `minimist`). Chúng được cài trong consumer Node.js nhưng không có trong bản build trình duyệt, vốn dùng file đã đóng gói sẵn của thư viện. Điều này được chấp nhận và ghi lại (SD-02).
- Việc cập nhật được làm qua pull request, có đọc change log của thư viện, chạy toàn bộ bộ kiểm thử tuân thủ (kể cả lần quét debug của CI-40) và cập nhật bảng quyết định khi phiên bản được nêu tên ở đây.
- Bản phát hành được build trong CI từ một tag; package và tag của Go module được tạo từ cùng một commit, và release note ghi lại các hash trong `proto/SOURCE`.

## 10. Bộ giả lập

### 10.1 Bộ giả lập là gì

Một chương trình Go duy nhất trong `simulator/`, chạy trong một tiến trình:

| Phần | Việc nó làm | Xây dựng trên |
|------|--------------|----------|
| Broker | MQTT 5 qua TCP với TLS và qua WebSocket với TLS trên localhost, với một CA dùng một lần | `github.com/mochi-mqtt/server/v2` v2.7.9, nhúng (SD-31) |
| Phần thay thế token | Phát hành token ngẫu nhiên opaque có thời hạn hết hạn, thời hạn hiệu lực, subject, `cid_prefix` và danh sách camera qua endpoint HTTPS cục bộ cho các ví dụ, và qua lời gọi Go cho kiểm thử; kiểm tra chúng khi CONNECT. Control endpoint HTTPS yêu cầu `Content-Type: application/json` trên request có body, từ chối request có `Origin` bên ngoài, và kiểm tra `Host` | Broker hooks |
| Phần thay thế thực thi | Áp dụng các kiểm tra của tài liệu 12, mục 5.4 mà hook của broker áp dụng được: User Name bằng subject, tiền tố Client Identifier, từ chối will, các dạng subscription của tài liệu 12, mục 6.2, phạm vi camera và loại topic, quy tắc publish cho request | Các hook `OnConnect`, `OnACLCheck`, `OnSubscribe`, `OnPublish` |
| Publisher | Publish bản tin phát hiện (QoS 0) và sự kiện (QoS 1) theo một kịch bản | Inline client |
| Phần thay thế store | Subscribe `site/+/cam/+/detections/query`, giữ mọi bản tin phát hiện nó đã publish, trả lời bằng các trang chia chunk, continuation, trạng thái và độ trễ theo kịch bản | Subscription của inline client và chèn gói tin với các property MQTT 5 |
| Bộ ghi packet | Ghi lại mọi packet client gửi và nhận, quá trình bắt tay WebSocket (path, query, headers được lưu nguyên văn, nhờ đó có thể phát hiện token được đặt ngoài Password, sub-protocol) và các kiểu WebSocket frame. Với CONNECT, nó lưu SHA-256 của Password, không bao giờ lưu Password. Trường `remote` và thứ tự tương đối của các bản ghi từ các kết nối khác nhau không nằm trong kết quả được so sánh giữa các lần chạy (quy tắc 5 của mục 10.4) | Hooks và wrapper quanh WebSocket listener |

Bằng chứng cho các tính năng broker được dựa vào (mã nguồn mochi-mqtt v2.7.9):

- `OnConnect` có thể từ chối một kết nối sau khi hook gửi CONNACK của riêng nó bằng `SendConnack` (reason code và property).
- `DisconnectClient` gửi DISCONNECT với reason code, và `OnPacketEncode` cho phép hook thêm user property như `error` vào packet gửi đi. `Server.Close` có thể deadlock khi client ngắt kết nối cùng lúc (`Clients.GetByListener` lấy read lock hai lần), vì vậy simulator tự ngắt kết nối từng client trước khi gọi nó. Thư viện ghi log toàn bộ packet dưới các key `pk` và `packet` trên một số lỗi, còn CONNECT chứa token, nên log của nó đi qua một redaction handler.
- Mã SUBACK cho từng filter đến từ `OnACLCheck` (0x87) hoặc `OnSubscribe`.
- PUBACK 0x87 đến từ `OnACLCheck`. PUBACK 0x10, 0x97 và các mã khác được ghi bởi hook `OnPacketEncode`, hook này thay reason code của PUBACK gửi đi cho một request được kịch bản đánh dấu (0x10 bất cứ khi nào phần thay thế store đã dừng); broker không tự gửi 0x10. Thư viện chỉ ghi reason code xác nhận nhỏ hơn 0x80 khi packet có properties, nên simulator gửi PUBACK 0x10 kèm Reason String; Reason String đó là sản phẩm phụ của simulator (bước 3 của request ở tài liệu 12 mục 10.2).
- Inline client có thể subscribe kèm một handler, và `InjectPacket` có thể publish một gói tin kèm property.
- WebSocket listener đưa ra sub-protocol `mqtt`, từ chối bắt tay nếu không có sub-protocol này, và chấp nhận mọi `Origin`.
- Topic alias chiều ra được gán khi client thông báo Topic Alias Maximum.

### 10.2 Những gì bộ giả lập tái hiện được và không tái hiện được

| Hành vi của tài liệu 12 | Tái hiện được | Ghi chú |
|------------------|------------|-------|
| Kiểm tra các trường CONNECT, CONNACK 0x85, 0x86, 0x87 kèm `error`, 0x88, 0x89, 0x97, 0x9C, 0x9D, 0x9F (mục 4.2, 12.1) | Có | Theo script hoặc theo quy tắc |
| Từ chối will (mục 5.4, quy tắc 5) | Có | |
| DISCONNECT 0xA0 khi token hết hạn với `error` = `token_expired` (mục 5.4, quy tắc 7) | Có | Kích hoạt bởi một bước của kịch bản |
| DISCONNECT 0x98, 0x87, 0x8E, 0x89, 0x8B, 0x8D, 0x97, 0x95, 0x96, 0x9C, 0x9D và các mã khác (mục 12.2) | Có | 0x8E sinh ra tự nhiên khi một kết nối bị thay thế |
| Thay thế kết nối với cùng Client Identifier (mục 5.5) | Có | Hành vi chuẩn của broker |
| SUBACK 0x87, 0x8F, 0x97, 0x9E; mở rộng wildcard theo token; chế độ chỉ chính xác; QoS được cấp (mục 6.1, 6.2, 12.3) | Có | Mở rộng trong hook; chế độ chỉ chính xác là thiết lập kịch bản; QoS được cấp bị giới hạn ở mức tối đa của topic; `site/+/cam/{camera_id}/…` bị từ chối với 0x87; giới hạn subscription (0x97) là giá trị kịch bản cho mỗi kết nối, hoặc được lập script |
| Quy tắc publish request và PUBACK 0x10, 0x87, 0x97, mã khác (mục 5.4, quy tắc 4, 10.2) | Có | 0x87 do `OnACLCheck`; các mã khác do `OnPacketEncode` ghi |
| Chia chunk, bản trùng, lỗ hổng, chunk không phải OK, continuation, trạng thái, timeout (mục 10.2) | Có | Theo script cho từng request |
| Topic alias hướng tới client (mục 4.2) | Có | |
| Persistent session, Session Present 1, sự kiện QoS 1 trong hàng đợi (mục 5.5) | Có | Session cơ bản của broker |
| Cắt tỉa persistent session theo token mới, thời gian ân hạn (quy tắc 8 của mục 5.4) | Một phần | Cắt tỉa trong hook, bật mặc định (một kịch bản có thể tắt), trước khi bất kỳ thứ gì được giao; không có thời gian ân hạn và không loại bỏ tại `exp` |
| Từ chối quyền sở hữu session (quy tắc 2 của mục 5.4) | Có | Theo quy tắc (owner = subject và `cid_prefix`), và có thể lập script thành CONNACK 0x85 |
| Kiểm tra token phía bus như nền tảng làm: chữ ký, `iss`, `aud`, claim (mục 5.3) | Không | Token của phần thay thế là các byte ngẫu nhiên mờ đục; SDK coi mọi token là mờ đục, nên hành vi của nó không phụ thuộc vào điều này |
| Chuyển tiếp danh tính tới store dưới dạng user properties (bước 1 của response ở mục 10.2) | Một phần | `azp`, `sub`, `client_id` do client gửi bị loại bỏ, rồi `sub`, `client_id` được đặt; không có `azp`; client không nhìn thấy |
| Kiểm tra `Origin` trong handshake WebSocket (mục 5.1) | Không | Listener có sẵn chấp nhận mọi origin; thay vào đó handshake được ghi lại |
| Giới hạn hàng đợi theo client và DISCONNECT 0x97 dưới tải thật (mục 5.4, quy tắc 9) | Chỉ theo script | Việc ngắt kết nối theo script, không do tải gây ra |
| Lặng lẽ bỏ bản tin lớn hơn Maximum Packet Size của client (mục 4.2) | Không | Phụ thuộc broker |
| Điều khiển luồng theo Receive Maximum | Không | Không được chạy thử |
| Các subscription chồng lấn giao một bản sao cho mỗi subscription (mục 6.2) | Chỉ theo script | Publisher gửi bản trùng |
| Message Expiry của request và response (mục 7.2) | Không | Response không có; các câu trả lời đến muộn được lập script thay thế. Các bản tin phát hiện và sự kiện được giao không có Message Expiry Interval, như mục 7.2 nêu |
| Giới hạn, timeout, thời hạn hiệu lực token, mức sàn TLS thật (mục 4.1, 14) | Không | Chỉ có giá trị của kịch bản |
| Broker hoặc dịch vụ fan-out phía trước (mục 3) | Không | Hành vi đối với client được dự định là như nhau |
| Ghi theo lô của store và thời điểm backfill (mục 10.1, phần quy tắc) | Chỉ theo script | Phần thay thế store có thể làm trễ hoặc giữ lại bản tin theo kịch bản |

### 10.3 Script kịch bản

Một kịch bản là một file YAML: các camera, kế hoạch token, dòng thời gian publish, hành vi của store, các lỗi được chèn, và các kết quả mong đợi mà client nhìn thấy được. Các bước được kích hoạt bởi gói tin client đã được ghi lại hoặc bởi các bước trước đó ("sau SUBACK", "sau 50 bản tin phát hiện", "sau CONNECT làm mới"), không bao giờ bởi đồng hồ của bộ giả lập (mục 10.4).

| ID | Kịch bản | Kiểm tra |
|----|----------|-----------|
| SC-01 | Luồng ổn định trên nhiều camera, topic chính xác, sự kiện có nhiều revision | Giải mã, giao bản tin, bộ đếm |
| SC-02 | Khoảng trống đếm được: bản tin phát hiện bị giữ lại khỏi nguồn cấp live nhưng đã được lưu; store trả chúng về sau một độ trễ; một khoảng trống dài được chia theo `maxRangeMs` | Dòng 3 của sequencer, bộ đọc bù, hoàn tất |
| SC-03 | `frame_seq` bị đặt lại với `ts_capture` muộn hơn | Dòng 4, lần đọc sau đặt lại, `gaps` không đổi |
| SC-04 | Bản tin phát hiện muộn và trùng, một chuỗi bản tin muộn tới giới hạn chuỗi, một lần đồng hồ lùi | Dòng 2 và 5, handler late, bỏ trạng thái |
| SC-05 | Store ngừng hoạt động: không có bên trả lời (PUBACK 0x10), `METADATA_UNAVAILABLE`, bên trả lời im lặng (timeout) | Thử lại và bỏ cuộc của request engine; khoảng trống được giữ mở |
| SC-06 | Token hết hạn: DISCONNECT 0xA0 với `token_expired`; CONNACK 0x87 với `token_expired`; Session Present 1 trên persistent session | Làm mới ngay một lần, subscribe lại |
| SC-07 | Làm mới theo kế hoạch bằng takeover; làm mới thất bại; kết nối cũ kết thúc trong lúc làm mới; publish sau khi làm mới chờ resubscription | 0x8E bị bỏ qua, giữ kết nối cũ, các chuyển trạng thái Renewing |
| SC-08 | Hạn mức: CONNACK, SUBACK, PUBACK và DISCONNECT 0x97, `QUERY_STATUS_QUOTA_EXCEEDED`, session bị hủy; Clean Start 1 sau 0x97 trên persistent session | Backoff, tạm dừng do hạn mức, báo cáo sự kiện có thể bị lỡ |
| SC-09 | Không được phép: CONNACK 0x87 `not_authorized`, CONNACK 0x86 hai lần, DISCONNECT 0x98 và 0x87, CONNACK 0x00 rồi ngay sau đó là 0x98 hai lần, SUBACK 0x87, PUBACK 0x87 | Lần thử lại sau từ chối, không dùng lại token đã bị từ chối |
| SC-10 | Trang chia chunk, chunk trùng, chunk bị thiếu, chunk không phải OK có và không có `final_chunk`, continuation qua nhiều trang, `INVALID_REQUEST` cho một continuation hai lần cách nhau bởi một trang hoàn tất, một chunk có một bản tin phát hiện không giải mã được | Ráp chunk và chia trang |
| SC-11 | Sự kiện: bản trùng, `rev` thấp hơn đến sau giá trị cao hơn, sự kiện đến muộn, kết quả lấy bù chồng lấn với sự kiện live, một revision không còn khớp bộ lọc | Quy tắc revision, theo dõi tiếp sau bộ lọc |
| SC-12 | Wildcard bị từ chối, chỉ dùng topic chính xác; handle chính xác và handle wildcard trên cùng một camera | Hoạt động chỉ với topic chính xác, filter rộng nhất |
| SC-13 | 0x9C và 0x9D với một danh sách Server Reference trỏ tới một listener thứ hai; một reference tới host không được phép; hai redirect liên tiếp | Chính sách redirect |
| SC-14 | Topic alias từ broker | Phân giải alias |
| SC-15 | Cấu hình sai: CONNACK 0x85; `cid_prefix` không hợp lệ từ phần thay thế cấp token; CA không tin cậy; sai tên host; `NODE_TLS_REJECT_UNAUTHORIZED=0` với CA không tin cậy trên wss | Lỗi cấu hình và lỗi TLS |
| SC-16 | Server bận, đang tắt, timeout keep-alive, mã DISCONNECT không xác định, kết nối bị ngắt giữa request; các lần publish chờ SUBACK của subscription mang chúng | Backoff, phát hành lại request |
| SC-17 | Bị một client khác có cùng định danh thay thế kết nối ngoài dự kiến | `SessionTakenOverError` |
| SC-18 | Lần chạy ghi lại: đối chiếu mọi gói tin và handshake với tài liệu 12 | Các trường CONNECT, tùy chọn SUBSCRIBE, property của request, không có will, không có token ngoài Password |
| SC-19 | Làm mới bằng cách thay thế kết nối trong khi một request nhiều chunk đang chờ | Request được gửi lại một lần, không giao trùng |
| SC-20 | Subscription bị đóng trong lúc đọc bù; client bị đóng trong lúc CONNECT | Không gọi handler và không có gói tin nào sau khi đóng |
| SC-21 | Phần thay thế cấp token trả về subject hoặc `cid_prefix` khác khi làm mới | Không CONNECT với grant đó, `SubjectChangedError` |
| SC-22 | Trình duyệt: ví dụ được mount dưới React StrictMode | Một kết nối, một SUBSCRIBE cho mỗi camera |

### 10.4 Tính tất định

Các khẳng định dựa trên kết quả mà client phơi ra (chuỗi bản tin được giao, bộ đếm, lỗi, gói tin được ghi lại), không bao giờ dựa trên thời gian đã trôi qua. Để kết quả không phụ thuộc vào tốc độ máy:

1. Bộ giả lập không bao giờ hành động theo đồng hồ của chính nó. Việc token hết hạn (DISCONNECT 0xA0), các câu trả lời của store và các lỗi được kích hoạt bởi các bước kịch bản chờ một gói tin client đã được ghi lại (ví dụ: cho token hết hạn sau khi CONNECT làm mới của SC-07 đã được thấy, hoặc chưa được thấy, tùy bước đó nói gì).
2. Mỗi kịch bản nêu rõ, với từng timer SDK mà kịch bản dựa vào, packet nào được ghi nhận chứng minh timer đã chạy; simulator chờ packet đó với giới hạn rộng chỉ khiến kiểm thử thất bại. Một kịch bản giữ một request sẽ liệt kê timeout request trong các timer của nó. Một bước publish cho client sẽ chờ SUBACK của subscription mang bản publish, không bao giờ chờ CONNACK hoặc SUBSCRIBE đến; một disconnect được lập script ngay sau CONNACK không bao giờ được theo sau bởi trigger đếm SUBACK của kết nối đó.
3. Các giá trị thời gian của SDK trong kịch bản được chọn sao cho không có hai timer nào của một kịch bản cách nhau trong phạm vi hệ số mười. Đó là giá trị kiểm thử, không phải giá trị của nền tảng, và SDK không kèm theo giá trị nào trong số đó.
4. Kiểm thử tích hợp TypeScript và Go có thể chèn đồng hồ của SDK qua `./testing` hoặc `internal/testhooks` để rút ngắn thời gian chờ, nhưng không bao giờ khẳng định dựa trên nó.
5. Mỗi kịch bản được chạy 20 lần trong CI khi được đưa vào và phải cho ra các bản ghi kết quả giống hệt nhau. Mọi kịch bản SC-01 đến SC-22 cũng được chạy end to end với client tham chiếu trong các kiểm thử riêng của simulator, để mỗi script có thể chạy đến cuối với một client tuân theo tài liệu 12.

Payload được sinh từ một seed trong kịch bản, và phần thay thế store phục vụ đúng những bản tin mà publisher đã lưu, với ranh giới chunk và lỗi lấy từ script. Tính ngẫu nhiên bên trong SDK (jitter, Correlation Data, instance) đến từ nguồn được chèn vào và có seed trong kiểm thử; tính duy nhất của Correlation Data vẫn được khẳng định (SD-64).

## 11. Chiến lược kiểm thử

### 11.1 Kiểm thử đơn vị với đồng hồ giả

Phần lõi (bộ quản lý session, registry, codec, sequencer, bộ đọc bù, request engine, event store, overlay buffer) chạy với một transport giả, một đồng hồ giả và một nguồn ngẫu nhiên có seed. Kiểm thử đơn vị bao phủ mọi dòng và mọi chuyển trạng thái của mục 5 và 6, bao gồm:

- các cận của backoff và công thức của mục 5.2 trên nhiều seed, với cùng giá trị mong đợi ở cả hai ngôn ngữ;
- một provider luôn trả về token đã hết hạn: thời điểm các lần thử theo backoff sau lần kết nối lại không qua backoff đầu tiên;
- CONNACK 0x00 rồi ngay sau đó là DISCONNECT 0x98, hai lần: `stopped` sau đúng hai token;
- một đồng hồ giả đi trước thời điểm hết hạn của grant hai lần thời hạn hiệu lực: không có vòng lặp làm mới, một `ClockSkewWarning`;
- hai handle trên một camera, và handle chính xác cùng handle wildcard;
- một grant cho subject khác.

TypeScript dùng Vitest (đã thấy 5.1.2); Go dùng package `testing` chuẩn.

### 11.2 Dữ liệu tuân thủ dùng chung

- `conformance/vectors/` (định dạng 1): mỗi trường hợp gồm một payload nhị phân (`<case>.bin`) và một file JSON có `topic` (kiểu bản tin được suy ra từ đó, CI-12), tên `message`, `payload_size` và `payload_sha256`, `wire` (payload được mã sinh tự động giải mã theo ánh xạ JSON proto3, hoặc null khi hoàn toàn không thể giải mã) và `expect`: `result` (`decoded` hoặc `skipped`), với bản tin bị bỏ qua là `counter` tăng lên (`skipped_unknown_versions` hoặc `decoding_errors`), `malformed_objects`, `value` được giải mã công khai, và với response là `counters` và `skipped_pairs` tùy chọn (SD-55). Giá trị 64 bit là chuỗi thập phân; mỗi giá trị `bbox` là thương số float64 `value / 65535` sau khi kẹp trên các số nguyên, chính xác trong JSON; `conf` là số thập phân ngắn nhất của giá trị 32 bit và được so sánh sau khi làm tròn về 32 bit (`Math.fround`, `float32`) (SD-68).
- Các trường hợp: mọi trường được đặt, mọi trường tùy chọn vắng mặt, trường không xác định ở số trường đã biết và số mới, `v` = 0, vắng mặt và 2, giá trị từ vựng không xác định, `bbox` có 3 và 5 giá trị và có 65536, tổng `bbox` lớn hơn 65535, giá trị 64 bit tại 2^53 − 1, 2^53 và −2^53, payload id không bằng topic, response chunk của mọi trạng thái, response chunk chứa một bản tin phát hiện hợp lệ và một bản tin không thể biểu diễn, mọi dạng cảnh báo của tài liệu 04 mục 4, và các trường hợp định dạng wire ở mục 5.5 (payload bị cắt cụt, kiểu wire sai ở cấp cao nhất và lồng nhau, `v` không phải varint, varint `uint32` lớn hơn 2^32 − 1, UTF-8 không hợp lệ, `event_id` rỗng; CI-49).
- Vector, sequence và file quy tắc được chương trình Go `conformance/gen` ghi theo cách xác định (vector dùng wire encoder cấp thấp để có thể ghi các trường hợp sai định dạng) rồi commit. Oracle trong generator áp dụng quy tắc lên `wire` trong khi mỗi trường hợp cũng khai báo kết quả; generator từ chối trường hợp có kết quả tính được khác với khai báo, hoặc trường hợp đã giải mã có payload không mã hóa lại thành cùng các byte.
- `conformance/sequences/` (định dạng 1): mỗi kịch bản có một camera, `config` (`late_streak_limit`; `gap_fill` với `first_delay_ms`, `repeat_every_ms`, `max_gap_age_ms`, `max_range_ms`, `max_ranges_per_gap` và `max_open_gaps`, vắng mặt khi tắt gap filling) và `steps` trên đồng hồ đơn điệu giả (`at_ms`), mỗi bước là một input (`message`, `advance`, `answer` cho một lần đọc cùng trạng thái, detections, skipped pairs và `final`, hoặc `stop`) với hàng tương ứng ở tài liệu 12 mục 10.1, các hiệu ứng theo thứ tự (`clock_step_back`, `gap`, `reset`, `live`, `late`, `state_dropped`, `read`, `recovered`, `gap_closed` với lý do `complete`, `max_age`, `error`, `overflow` hoặc `too_large`) và trạng thái sequencer, cùng các bộ đếm và trạng thái `final`. Chúng bao quát mọi hàng của tài liệu 12 mục 10.1 và thứ tự của chúng, một trường hợp khẳng định `gaps` = 0 sau reset, và các quy tắc gap-filler ở mục 5.8.
- `conformance/rules/`: `event-filters.json` (xác thực, so khớp và lưu giữ filter, mục 3.6), `endpoints.json` (cú pháp endpoint theo platform `go`, `node` và `browser`, mục 3.1) và `server-references.json` (tách và chọn target cho `go` và `node`, mục 5.2). Cả hai ngôn ngữ chạy cùng các file (SD-32); trường hợp một ngôn ngữ không thể biểu đạt (quy tắc 2^53, chỉ TypeScript) có `expect_by_language`. `conformance/README.md` liệt kê các quy tắc dùng chung mà những file này cố định (codec R1 đến R7, event filter E1 đến E5, endpoint U1 đến U4, Server Reference S1 đến S4, gap filler G1 đến G9, request engine Q1 đến Q6); các quy tắc request-engine được cố định bằng unit test trong từng ngôn ngữ, vì không file dùng chung nào bao quát request engine.

### 11.3 Kiểm thử tích hợp với bộ giả lập

- Client Node.js và Go chạy mọi kịch bản của mục 10.3 qua TCP với TLS; Node.js chạy thêm qua WebSocket với TLS.
- Bản build trình duyệt chạy các kịch bản liên quan tới trình duyệt trong trình duyệt headless qua Playwright (đã thấy 1.65.2; SD-33), với listener WebSocket của bộ giả lập; trình duyệt kiểm thử tin cậy CA dùng một lần.
- Mỗi lần chạy kịch bản, với `DEBUG=*` (Node.js) và `localStorage.debug = "*"` (trình duyệt), quét mọi log của SDK, đầu ra debug của thư viện và gói tin được ghi lại để tìm token dưới dạng văn bản thô, hex, base64 và base64url (CI-40, CI-41).
- Sau mỗi lần chạy trên trình duyệt, kiểm thử đọc `localStorage`, `sessionStorage`, IndexedDB và cookie và khẳng định token không có trong nơi nào (CI-42).

### 11.4 Truy vết từ các mục kiểm tra tuân thủ của tài liệu 12

"Kiểm thử đơn vị" là mục 11.1, "Vector" và "Chuỗi" là mục 11.2, "SC-nn" là kịch bản của mục 10.3, "Xem xét" là một mục review trong checklist phát hành.

| CI | Được bao phủ bởi |
|----|-----------|
| CI-01 | Kiểm thử đơn vị (từ chối scheme trong tùy chọn, grant và reference); Xem xét (không có transport không mã hóa trong mã); SC-18 |
| CI-02 | SC-18 (sub-protocol đã thương lượng và các loại frame được ghi lại); WebSocket trên trình duyệt và Node.js |
| CI-03 | Kiểm thử đơn vị (từ chối các tùy chọn tắt việc kiểm tra); SC-15 (CA không tin cậy, sai tên host, `NODE_TLS_REJECT_UNAUTHORIZED=0`); mức sàn TLS: không kiểm thử được cho đến khi mức sàn được đặt |
| CI-04 | Kiểm thử đơn vị (bộ dựng định danh, kiểm tra `cid_prefix` và `instance`); SC-18; Xem xét (không giải mã token) |
| CI-05 | SC-18; Xem xét (không giải mã token, không phụ thuộc thư viện JSON Web Token) |
| CI-06 | Xem xét (tùy chọn của trình duyệt không có trường thông tin xác thực); kiểm thử kiểu |
| CI-07 | SC-18 (trình duyệt); Kiểm thử đơn vị (entry cho trình duyệt từ chối `persistentSession`) |
| CI-08 | Kiểm thử đơn vị (subscribe lại sau mỗi CONNACK 0x00, trừ filter bị từ chối với token đang dùng); SC-06 (Session Present 1) |
| CI-09 | SC-18 |
| CI-10 | Kiểm thử đơn vị (bộ dựng filter trên mọi đầu vào của API); SC-18 |
| CI-11 | Kiểm thử đơn vị; SC-18 |
| CI-12 | Vector; SC-18 (bộ giả lập không gửi Content Type lẫn Payload Format Indicator) |
| CI-13 | Vector |
| CI-14 | Vector |
| CI-15 | Vector |
| CI-16 | Vector |
| CI-17 | Vector |
| CI-18 | Vector (TypeScript; cận trên và cận dưới) |
| CI-19 | Kiểm thử đơn vị; SC-11 |
| CI-20 | Chuỗi; SC-02 |
| CI-21 | Chuỗi; SC-03; SC-04 |
| CI-22 | Unit (đồng hồ giả); Sequences (khoảng rỗng, quá lớn, hợp nhất, tràn, stop); SC-02; SC-03; SC-05 |
| CI-23 | Kiểm thử đơn vị; SC-18 |
| CI-24 | SC-18 (thứ tự gói tin) |
| CI-25 | Unit (bao gồm quy tắc `page_limit`); SC-10 |
| CI-26 | SC-10 |
| CI-27 | Kiểm thử đơn vị (đồng hồ giả); SC-05; SC-10 |
| CI-28 | Kiểm thử đơn vị; SC-05; SC-08; SC-09 |
| CI-29 | Kiểm thử đơn vị; Vector (trạng thái response); SC-10 |
| CI-30 | Unit (đồng hồ giả: độ trễ 0 ở lần hết hạn đầu tiên, độ trễ backoff ở lần thứ hai, provider được gọi một lần mỗi lần thử, kết nối lại miễn phí chỉ được kích hoạt lại sau `resetAfterMs`); SC-06 |
| CI-31 | Kiểm thử đơn vị (đồng hồ giả, thời điểm làm mới theo đồng hồ đơn điệu); SC-07 |
| CI-32 | Kiểm thử đơn vị (không CONNECT nào mang token đã bị từ chối); SC-09 (bộ ghi lưu SHA-256 của Password trong mỗi CONNECT; không có hai gói CONNECT liên tiếp nào sau một lần từ chối mang cùng hash) |
| CI-33 | Unit (đồng hồ giả, `random` 0: độ trễ trước CONNECT, SUBSCRIBE hoặc request kế tiếp là độ trễ quota ở mục 5.2, không bao giờ bằng 0); SC-08 |
| CI-34 | Unit (giới hạn trên các seed, độ trễ có thể là 0 ms, reset, không tràn); SC-16 |
| CI-35 | Unit (kết nối ổn định và mới thiết lập); SC-13 |
| CI-36 | Kiểm thử đơn vị; SC-18 |
| CI-37 | SC-14 |
| CI-38 | SC-18 |
| CI-39 | Kiểm thử đơn vị; SC-02; SC-04 |
| CI-40 | Xem xét; lần quét có bật debug trong mọi kịch bản (mục 11.3) |
| CI-41 | Xem xét; SC-18 (handshake của trình duyệt được ghi lại) |
| CI-42 | Xem xét; kiểm tra bộ nhớ lưu trữ của trình duyệt (mục 11.3) |
| CI-43 | Kiểm thử đơn vị; SC-10 |
| CI-44 | Unit (0x8E trước và sau CONNECT làm mới); SC-07; SC-19 |
| CI-45 | Kiểm thử đơn vị; SC-16; SC-19 |
| CI-46 | SC-12 |
| CI-47 | Vector |
| CI-48 | Unit (transport giả: Session Present 0 sau một kết nối trước đó; trình duyệt subscribe lại; thời gian theo từng camera; phạm vi); SC-08; SC-11 |
| CI-49 | Vectors (các trường hợp codec của mục 11.2); Unit (một bản tin phát hiện nhúng vi phạm quy tắc) |

### 11.5 Chưa kiểm chứng được cho đến khi có nền tảng thật

- Việc cấp và kiểm tra token bởi Stream access service và bus: chữ ký, claim, audience, dung sai đồng hồ (tài liệu 12, mục 5.3), và định dạng response token thật của "Request metadata token" (tài liệu 06, mục 5), kể cả đầu ra thời hạn hiệu lực.
- Mọi giá trị của nền tảng: endpoint, Keep Alive, Receive Maximum, kích thước bản tin và request tối đa, timeout, thời hạn hiệu lực token, thời điểm làm mới, giới hạn (tài liệu 12, mục 4.2 và 14). SDK chỉ được kiểm thử với giá trị của kịch bản.
- Mức sàn TLS (CI-03) và hành vi TLS của trình duyệt với endpoint thật.
- Kiểm tra `Origin` và cách endpoint xử lý handshake WebSocket (tài liệu 12, mục 5.1).
- Việc mở rộng wildcard bởi endpoint thật, và endpoint có hỗ trợ việc đó hay không (tài liệu 12, mục 6.2).
- Độ trễ thật của store, việc ghi theo lô và backfill sau khi mất uplink, những yếu tố quyết định các độ trễ của bộ đọc bù có tìm thấy bản tin hay không (tài liệu 12, mục 10.1).
- Cắt bớt persistent session và giới hạn hàng đợi dưới tải thật (tài liệu 12, mục 5.4, quy tắc 8 và 9), lặng lẽ bỏ bản tin lớn hơn Maximum Packet Size, điều khiển luồng theo Receive Maximum, Message Expiry.
- Khả năng tương tác với sản phẩm broker hoặc dịch vụ fan-out được chọn (tài liệu 12, mục 3).
- Thao tác liệt kê sự kiện dùng cho việc lấy bù (tài liệu 12, mục 5.5). Nó đã được xây trong platform (`GET /v1/events` với cursor) nhưng chưa chạy với SDK; SDK dùng một stand-in của simulator.
- Độ chính xác khi khớp overlay với video thật (tài liệu 04, mục 8.4), điều này cũng phụ thuộc vào phần tích hợp player.

## 12. Phiên bản và phát hành

- **Phiên bản SDK.** Semantic versioning, độc lập với phiên bản schema `v`. Package TypeScript và Go module được phát hành cùng nhau với cùng số phiên bản từ một commit; tag của Go là `go/vX.Y.Z` vì module nằm trong thư mục `go/` (SD-35, SD-40).
- **Trước khi phiên bản schema 1 được phát hành** (tài liệu 04, mục 6, quy tắc 2) và trong khi các mục của tài liệu 12 còn là **PROPOSED**, SDK giữ ở 0.x. Mọi thay đổi đã được xác nhận cho một mục đề xuất đều có thể phá vỡ API 0.x.
- **Thay đổi schema dạng bổ sung** (tài liệu 12, mục 7.3): một trường tùy chọn mới được các SDK cũ chuyển tiếp như trường chưa biết; một bản phát hành SDK minor phơi trường đó ra.
- **Thay đổi schema phá vỡ tương thích** (một `v` mới): một bản phát hành SDK minor thêm việc giải mã phiên bản mới trong khi vẫn giữ phiên bản cũ, trong thời gian publish song song (tài liệu 04, mục 6, quy tắc 7). Cách một consumer chọn phiên bản còn mở (tài liệu 12, mục 7.3); SDK hiện thực khi điều đó được quyết định. Bỏ một phiên bản cũ khỏi tập được hỗ trợ là một bản phát hành SDK major.
- **Thay đổi API của SDK** phá vỡ bên gọi: bản phát hành major.
- **Bản ghi tương thích.** Mỗi bản phát hành ghi lại các giá trị `v` được hỗ trợ, commit và hash trong `proto/SOURCE`, revision của tài liệu 12 đã được đối chiếu, và những mục nào đang nằm sau nhãn **PROPOSED**.
- **Phân phối.** TypeScript lên npm registry của GitHub Packages dưới scope `@example` (SD-42, SD-69); Go qua đường dẫn module riêng với `GOPRIVATE`. Consumer cần quyền đọc repository riêng.

## 13. Quyết định thiết kế và điểm còn mở

### 13.1 Quyết định thiết kế

Các dòng SD-01 đến SD-44 giữ nguyên id; các dòng đã sửa ghi "đã sửa". Các dòng mới bắt đầu từ SD-45.

| ID | Lựa chọn | Lý do | Phương án khác |
|----|--------|--------|--------------|
| SD-01 | Một package TypeScript với các điều kiện export `browser` và `node` và các subpath `./overlay`, `./react`, `./testing` (đã sửa: `./testing`) | Tài liệu 12, mục 13 yêu cầu một package; các điều kiện giữ mã TCP ngoài trình duyệt | Hai package; một entry có phát hiện môi trường lúc chạy |
| SD-02 | `mqtt` (MQTT.js) 5.17.0 cho TypeScript | Hỗ trợ property MQTT 5 (Response Topic, Correlation Data, user property), WebSocket trong trình duyệt với bản build trình duyệt đóng gói sẵn, TCP với TLS trong Node.js, topic alias chiều vào, tắt cơ chế kết nối lại riêng của nó, và thay logger của nó (tùy chọn `log`) | Các client MQTT 5 khác cho trình duyệt, ít được dùng hơn và có ít tính năng này hơn |
| SD-03 | `@bufbuild/protobuf` và `@bufbuild/protoc-gen-es` 2.17.0 để sinh mã TypeScript, dưới dạng một lớp nội bộ | Mặc định giữ trường chưa biết và đọc số nguyên 64 bit dưới dạng `bigint`, nên SDK tự áp dụng được quy tắc 2^53 | `ts-proto` (có bản 2.23.13), với các tùy chọn 64 bit riêng |
| SD-04 | `buf` (npm `@bufbuild/buf` 1.76.0) cho lint, kiểm tra thay đổi phá vỡ tương thích và sinh mã ở cả hai ngôn ngữ | Một công cụ cho cả hai ngôn ngữ và cho kiểm tra phá vỡ tương thích của mục 2.2 | `protoc` với plugin và không có kiểm tra phá vỡ tương thích |
| SD-05 | `github.com/eclipse/paho.golang` v0.24.0, package cấp thấp `paho` (đã sửa lý do) | MQTT 5 với property, topic alias chiều vào, property của DISCONNECT và CONNACK kể cả Server Reference; client cấp thấp để thời điểm kết nối lại, request token giữa các lần thử và kết nối làm mới thứ hai cho SDK | `autopaho` (vòng lặp kết nối lại và thời điểm riêng; mỗi lúc một kết nối); extension `rpc` của nó (topic response cố định, một response) |
| SD-06 | `google.golang.org/protobuf` v1.36.11 với `protoc-gen-go` | Runtime Go chuẩn; mặc định giữ trường chưa biết; `optional` cho ra con trỏ | Bộ sinh mã của bên thứ ba |
| SD-07 | Kiểu công khai viết tay bên trên mã sinh tự động, ở cả hai ngôn ngữ | Giá trị công khai khác giá trị trên đường truyền (bbox, 64 bit, sự có mặt) | Phơi ra các kiểu sinh tự động |
| SD-08 | Nguồn cấp live trong TypeScript dưới dạng listener callback trả về một handle; async iterator chỉ cho truy vấn dữ liệu đã lưu | Mục 3.4 | Async iterator cho nguồn cấp live; `EventEmitter` của Node.js |
| SD-09 | Handler Go được gọi từ một goroutine giao bản tin với hàng đợi có giới hạn; `iter.Seq2` cho truy vấn | Mục 4.3 | Channel trả về cho bên gọi |
| SD-10 | Bộ quản lý session của SDK sở hữu việc kết nối lại; kết nối lại của thư viện bị tắt | Tài liệu 12, mục 12.1 đến 12.4 cần hành vi theo từng mã và một token mới cho mỗi lần thử | Kết nối lại của thư viện kèm hook |
| SD-11 | Các giá trị "cần đặt" của tài liệu 12 mà SDK cần để hành động là tùy chọn bắt buộc không có mặc định; các giá trị chỉ giới hạn những gì SDK gửi đi là tùy chọn (đã sửa) | Tránh phát hành các giá trị nền tảng tự đặt ra mà không chặn các giới hạn MQTT tùy chọn | Mặc định, ghi đè về sau |
| SD-12 | Phát hiện khoảng trống luôn bật; đọc bù tắt trừ khi được cấu hình | Overlay live không cần đọc bù (tài liệu 12, mục 10); bộ đếm thì luôn cần (CI-39) | Mặc định bật đọc bù |
| SD-13 | Bản tin phát hiện đọc bù đi trên một handler riêng với `origin: "store"`, không trộn vào thứ tự live | Tài liệu 12 không nói gì; trộn vào sẽ làm trễ việc giao bản tin live | Buffer sắp xếp lại để trộn |
| SD-14 | Bản tin của dòng 5 chỉ đi tới một handler late tùy chọn, không bao giờ tới handler live hay overlay; có đếm (đã sửa; PROPOSED, OQ-4) | Tài liệu 12, mục 10.1, dòng 5 cấm vẽ chúng; không có gì đọc lại chúng, nên một backend cần chúng phải nhận được chúng | Bỏ chúng; giao chúng kèm cờ muộn trên handler live |
| SD-15 | Trạng thái sequencer được giữ qua các lần kết nối lại ở mọi bản build chừng nào còn handle bao phủ camera | Làm cho khoảng trống do mất kết nối hiện ra (tài liệu 12, mục 10.1, phần quy tắc) | Trình duyệt bỏ trạng thái khi kết nối lại |
| SD-16 | `eventRetentionMs` bắt buộc khi subscribe sự kiện; quy tắc loại bỏ ở mục 3.6, trong đó sự kiện có cảnh báo đang hoạt động được tính là đang mở (đã sửa đổi hai lần); QoS 1 được xác nhận khi chấp nhận (đã sửa đổi; **PROPOSED**, OQ-6) | Không có mặc định không có giới hạn một cách âm thầm; các backend chạy lâu dài vẫn có giới hạn | Mặc định giữ mọi thứ |
| SD-17 | `severity` chưa biết qua được bộ lọc mức độ nghiêm trọng tối thiểu; `verification` chưa biết qua được bộ lọc xác minh (đã sửa) | Ẩn một giá trị chưa biết là lỗi rủi ro hơn (tài liệu 12, mục 9.2) | Giá trị chưa biết không qua bộ lọc |
| SD-18 | Trường vắng mặt là `undefined` trong TypeScript | Khớp với property tùy chọn và lớp sinh tự động | `null` |
| SD-19 | Tên trường camelCase trong TypeScript, tên Go trong Go | Đúng thói quen của từng ngôn ngữ; tên của tài liệu 04 được ánh xạ một-một | snake_case trong TypeScript |
| SD-20 | `site_id`/`camera_id` trong payload không bằng topic (hoặc, trong response, không bằng request): bỏ qua và đếm (đã sửa) | Topic quyết định việc định tuyến (tài liệu 12, mục 6.1); không khớp là lỗi của bên publish | Tin payload |
| SD-21 | Giá trị 64 bit có dấu nhỏ hơn −(2^53 − 1) là lỗi giải mã trong TypeScript | Tài liệu 12, mục 7.4 như đã sửa | Chỉ cận trên |
| SD-22 | Subscribe topic phản hồi khi có request đầu tiên của mỗi kết nối; SUBACK bị từ chối làm thất bại mọi request đang xếp hàng chờ nó (đã sửa đổi) | Các client không bao giờ truy vấn sẽ không giữ thêm subscription | Subscribe ở mỗi lần kết nối |
| SD-23 | Mỗi camera có một request đọc bù trên đường truyền tại một thời điểm; một khoảng trống chỉ giữ chỗ trong khi request của nó đang trên đường truyền (đã sửa) | Giới hạn tải đối với store mà không bỏ đói các khoảng trống sau | Song song theo từng khoảng trống; giữ chỗ trong suốt đời của khoảng trống |
| SD-24 | Làm mới bằng cách thay thế kết nối sẽ bỏ các request đang chờ khi kết nối mới trở thành kết nối hiện tại, rồi gửi lại chúng (đã sửa) | Tài liệu 12, mục 10.2 như đã sửa | Tiếp tục chờ câu trả lời trên kết nối mới |
| SD-25 | `INVALID_REQUEST` sau một continuation: khởi động lại từ `ts_capture` cuối cùng của trang hoàn tất gần nhất + 1, một lần cho mỗi trang hoàn tất (đã sửa) | Tài liệu 12, mục 10.2 như đã sửa; các lần đọc chia trang chậm sống sót qua việc dấu tiếp trang hết hạn nhiều lần mà không lặp vô tận | Một lần cho mỗi truy vấn; không có giới hạn |
| SD-26 | Giới hạn thử lại cho timeout, `METADATA_UNAVAILABLE` và hạn mức của request là `maxConsecutiveFailures`, đếm theo từng trang (đã sửa) | Tài liệu 12, mục 10.2 như đã sửa | Thử lại không có giới hạn; đếm theo truy vấn |
| SD-27 | Topic Alias Maximum là một tùy chọn; khi không đặt, CONNECT không mang giá trị nào (0, tắt alias) | Tài liệu 12, mục 4.2 cho phép mọi giá trị; không có con số nào được tự đặt ra | Một giá trị khác không cố định |
| SD-28 | Từ chối URL endpoint có thông tin người dùng hoặc query string; đã sửa đổi: toàn bộ ngữ pháp ở mục 3.1 (bắt buộc có port cho `mqtts://`, không có path ở đó, host chữ thường, không có fragment), cũng áp dụng cho endpoint của grant, khiến grant không hợp lệ khi dùng `useGrantEndpoints` (**PROPOSED**) | Không bí mật nào được phép truyền trong URL (CI-41); hai ngôn ngữ chấp nhận và từ chối cùng các chuỗi (`conformance/rules/endpoints.json`) | Cho phép và tin cậy cấu hình |
| SD-29 | Server Reference: danh sách phân tách bằng dấu cách, URL `mqtts://`/`wss://` hoặc `host[:port]` đầu tiên được chấp nhận, một lần chuyển hướng mỗi lần thử, 0x9D duy trì và 0x9C chỉ một lần (đã sửa đổi); tách theo dấu cách đơn, kiểm tra các mục bằng ngữ pháp endpoint, host đã biết bao gồm endpoint 0x9D, chỉ làm theo reference trong DISCONNECT ngay lập tức khi kết nối ổn định (đã sửa đổi lần nữa; **PROPOSED**) | Tài liệu 12 mục 12.1, 12.2 và 12.4 đã sửa đổi; giữ CI-01 và tránh vòng lặp chuyển hướng; hai ngôn ngữ chọn cùng mục tiêu (`conformance/rules/server-references.json`) | Tùy ý; chuyển hướng không có giới hạn |
| SD-30 | Lên lịch làm mới trên đồng hồ đơn điệu dựa trên thời hạn hiệu lực của grant (hoặc `expiresAt` trừ thời điểm nhận), có phần bảo vệ sai lệch (đã sửa đổi); sửa đổi lần nữa: thời hạn hiệu lực kết thúc tại một deadline đơn điệu, grant có `expiresAt` không muộn hơn giờ cục bộ được dùng với `ClockSkewWarning`, không bao giờ so sánh `expiresAt` với đồng hồ thực, và lần làm mới đến hạn trong khi mất kết nối bắt đầu sau khi kết nối lại (quyết định rà soát (a)) | SDK không được giải mã token (CI-04); tài liệu 12 mục 5.2 và 5.5 đã sửa đổi | So sánh đồng hồ thực với `expiresAt` |
| SD-31 | Bộ giả lập viết bằng Go nhúng `github.com/mochi-mqtt/server/v2` v2.7.9, chỉ TLS, CA dùng một lần | Hook cho quyền kiểm soát mã và property của CONNACK, SUBACK, PUBACK và DISCONNECT (mục 10.1); không có ngoại lệ TLS trong SDK | Mosquitto trong Docker với plugin |
| SD-32 | Vectors nhị phân, tệp trình tự và tệp quy tắc dùng chung cho cả hai ngôn ngữ, theo định dạng ở mục 11.2 (đã sửa đổi) | Một kết quả dự kiến cho mỗi trường hợp | Bộ kiểm thử riêng cho từng ngôn ngữ |
| SD-33 | Vitest 5.1.2 cho kiểm thử TypeScript; Playwright 1.65.2 cho kiểm thử trình duyệt | Chạy kiểm thử đơn vị nhanh; trình duyệt thật cho các kiểm tra WebSocket và bộ nhớ lưu trữ | Jest; mock trình duyệt |
| SD-34 | Mã sinh tự động được commit; CI sinh lại và so sánh | Mục 2.3 | Sinh mã lúc cài đặt |
| SD-35 | Semver của SDK độc lập với `v`; 0.x cho đến khi schema 1 được phát hành | Mục 12 | Phiên bản major của SDK gắn với `v` |
| SD-36 | Ngoại suy tuyến tính từ hai lần quan sát cuối của một track | Tài liệu 04, mục 8.1 không nêu mô hình nào | Làm mượt vận tốc trên nhiều lần quan sát hơn |
| SD-37 | Tối thiểu Go 1.26 | Mức sàn do `paho.golang` v0.24.0 khai báo | Go cũ hơn với paho cũ hơn |
| SD-38 | Token trong wrapper `Secret` che giá trị với trường private (đã sửa đổi: `#private`, các phương thức Go marshal và `LogValue`, `NewSecret`; đã sửa đổi: devtools) | CI-40 được bảo đảm trong log, dạng chuỗi, JSON và `slog`; debugger kiểm tra trường private vẫn có thể hiển thị giá trị | Chuỗi thuần |
| SD-39 | TypeScript chỉ dùng ESM, build bằng `tsc`; esbuild (đã thấy 0.28.2) dùng trong CI để kiểm tra bundle trình duyệt không có module dựng sẵn của Node.js | Build đơn giản; kiểm tra tự động | ESM và CommonJS song song |
| SD-40 | Gốc Go module là `go/`, module `example.com/site-safety-sdk/go` | Khớp `go_package` của tài liệu 12, mục 13 | Module ở gốc repository |
| SD-41 | React hook dựa trên `useSyncExternalStore` với snapshot được lưu đệm và so sánh theo giá trị; React 18 trở lên là peer tùy chọn (hiện tại 19.3.1) (đã sửa) | Đọc store bên ngoài không bị xé hình mà không có vòng lặp render lại | State trong context với effect |
| SD-42 | Package TypeScript `@example/site-safety-sdk` trên GitHub Packages | Repository là riêng tư trên GitHub dưới cùng tổ chức | npm công khai; một registry riêng |
| SD-43 | Go: giá trị bắt buộc trong struct `Config`, giá trị tùy chọn dưới dạng functional option | Mục 4.1 | Chỉ dùng functional option |
| SD-44 | Message Expiry Interval của request là `requestTimeoutMs` làm tròn lên số giây nguyên | MQTT 5 tính khoảng này bằng giây | Làm tròn xuống |
| SD-45 | Subject và `cid_prefix` được ghim trong suốt vòng đời của client; subject khác làm client dừng và xóa trạng thái của nó (PROPOSED, OQ-7) | Ngăn lộ dữ liệu giữa các người dùng trong một tab trình duyệt và ngăn hai kết nối sống với định danh khác nhau | Đổi danh tính tại chỗ |
| SD-46 | Tùy chọn `log` của MQTT.js luôn được đặt bằng một hàm bỏ dữ liệu; password truyền dưới dạng chuỗi | MQTT.js in các gói CONNECT kèm password trên `mqttjs:client`; điều này loại bỏ kênh đó với các kết nối của SDK | Tài liệu cấm dùng `DEBUG` |
| SD-47 | Tùy chọn TLS giới hạn ở CA và phiên bản tối thiểu; `rejectUnauthorized: true` tường minh trong Node.js; Go tự dựng `tls.Config` với `ServerName` = host được quay số tới | Đóng các công tắc tắt kiểm tra qua `NODE_TLS_REJECT_UNAUTHORIZED` và `ServerName` | Nhận các đối tượng TLS của thư viện và kiểm tra chúng |
| SD-48 | Redirect chỉ được đi theo tới các host đã cấu hình, đã được cấp hoặc thuộc `allowedRedirectHosts` (PROPOSED, OQ-3) | Một endpoint cấu hình sai không thể gửi token sang domain khác | Đi theo mọi reference |
| SD-49 | Clean Start 1 sau mọi DISCONNECT 0x97 trên persistent session; `persistentSession` đòi `instance` và bị từ chối trong trình duyệt (PROPOSED, OQ-5) | Tài liệu 12, mục 5.4, quy tắc 9; client không biết được session đã bị hủy hay chưa | Giữ Clean Start 0 |
| SD-50 | Báo cáo sự kiện bị lỡ theo từng camera với thời điểm nhận cục bộ và `ts_start` cao nhất; lý do `subscribed` trong trình duyệt (**PROPOSED**, OQ-1); đã sửa đổi: báo cáo nêu phạm vi của nó (camera, công trường hoặc tất cả; Go `Scopes`), và với phạm vi wildcard, thời gian chỉ áp dụng cho các camera được liệt kê (quyết định rà soát (e)) | Một thời điểm cho nhiều camera sẽ bỏ qua các sự kiện đang mở của camera mới subscribe | Một thời điểm cho tất cả camera |
| SD-51 | Registry đếm handle theo từng filter và chỉ gửi filter rộng nhất cho mỗi camera và loại topic; danh sách chờ unsubscribe cho persistent session | Nhiều hook trên một camera; tài liệu 12, mục 6.2 như đã sửa cấm subscription chồng lấn | Một subscription cho mỗi handle |
| SD-52 | Handle của subscription có trạng thái, `onState`, `ready` (Go: `State`, `Ready`, `WithSubStateHandler`); việc tạo không bao giờ chờ hay ném lỗi vì lý do trên đường truyền | Kết quả theo từng ô camera và phương án dự phòng cho wildcard cần một kết quả theo từng handle | Chỉ có lỗi toàn cục |
| SD-53 | Go: sequencer chạy trước hàng đợi có giới hạn; bỏ bản tin cục bộ không bao giờ là khoảng trống; một goroutine giao bản tin | Việc bỏ cục bộ không được gây tải cho store; bộ đếm tất định | Sequencer sau hàng đợi |
| SD-54 | Tạm dừng do hạn mức trên toàn client cho mọi request sau một câu trả lời về hạn mức | Tài liệu 12, mục 10.2 như đã sửa; N camera không được dồn dập vào một hạn mức đã cạn | Chỉ backoff theo từng request |
| SD-55 | Chunk response được kiểm tra theo từng bản tin phát hiện bên trong; bản tin phát hiện bị bỏ qua vẫn được tính cho việc hoàn tất khoảng trống khi cặp của nó đọc được | Một bản tin phát hiện đã lưu không biểu diễn được không được làm cả một khoảng thành không đọc được ở một ngôn ngữ | Bỏ cả chunk |
| SD-56 | `clock` và `random` chỉ từ `./testing` (TypeScript) và `internal/testhooks` (Go) | Mã production không thể bị truyền vào một nguồn ngẫu nhiên yếu hay một đồng hồ giả | Tùy chọn công khai |
| SD-57 | `useSiteSafetyClient(options)` tạo, khởi động và đóng client bên trong một effect; subscription của hook được hoãn sang một microtask | Đúng dưới React StrictMode; client đã đóng là trạng thái cuối cùng | Chỉ client do ứng dụng quản lý |
| SD-58 | Giới hạn backoff min(cap, base × 2^min(n, 30)) ở dạng dấu phẩy động; độ trễ `floor(random × bound)`, có thể là 0; các lỗi provider dùng chung n; đã sửa đổi: sau phản hồi quota, độ trễ là `max(baseMs, floor(random × bound))` (**PROPOSED**, quyết định rà soát (b)) | Cùng giá trị ở cả hai ngôn ngữ; không tràn số trong Go | Dịch bit số nguyên |
| SD-59 | Một cờ `rejectedRetryUsed`, được xóa sau khi kết nối duy trì trong `resetAfterMs`; không bao giờ dùng lại token bị từ chối; đã sửa đổi: giữ token bị từ chối dưới dạng digest SHA-256 đến khi đóng, kể cả qua `stopped`, tối đa 8 (**PROPOSED**) | Tài liệu 12 mục 12.4 đã sửa đổi; không có vòng lặp từ chối, không có trạng thái fatal vĩnh viễn | Theo grant; theo vòng đời client |
| SD-60 | Token provider được gọi bởi một bên gọi tại một thời điểm; lỗi thử lại được, trừ `TokenRefusedError` và lý do `rejected` | Một lỗi tạm thời của backend không được làm client dừng; không có request token đồng thời | Mọi lỗi provider đều fatal |
| SD-61 | `staleDetectionMs` tùy chọn trong trình duyệt bỏ qua việc giao các bản tin phát hiện tụt xa phía sau bản mới nhất | Trình duyệt đệm dữ liệu WebSocket mà không có điều khiển luồng | Không có quy tắc cho trình duyệt |
| SD-62 | Correlation Data được kiểm tra với các request đang chờ và 1024 request đã hoàn tất gần nhất | Bộ nhớ có giới hạn với một nguồn ngẫu nhiên mật mã | Tập mọi giá trị của kết nối |
| SD-63 | `firstChunkTimeoutMs` không nhỏ hơn `requestTimeoutMs` làm tròn lên giây, nếu không thì `ConfigError` (PROPOSED, OQ-2) | SDK không bao giờ lặp lại một request mà store có thể vẫn đang phục vụ, việc đó sẽ bị tính hai lần vào hạn mức truy vấn | Các giá trị độc lập |
| SD-64 | Các bước của bộ giả lập được kích hoạt bởi gói tin client đã ghi lại; các timer cách nhau một hệ số mười; 20 lần chạy giống hệt nhau khi đưa vào | Kết quả không phụ thuộc vào tốc độ máy | Script theo thời gian thực |
| SD-65 | Bộ đọc bù gộp các khoảng trống đang chờ liền kề và giới hạn số khoảng trống đang mở theo từng camera bằng `gapFill.maxOpenGaps`; đã sửa đổi: gộp các khoảng trống liền kề và reset ở cả hai phía trong `maxRangeMs × maxRangesPerGap`, giới hạn tính cả reset (**PROPOSED**) | Giới hạn bộ nhớ và tải store khi camera mất nhiều bản tin | Hàng đợi khoảng trống không có giới hạn |
| SD-66 | Dòng 4 tạo ra một lần đặt lại (handler `onReset`, bộ đếm `resets`) và một lần đọc sau đặt lại, không bao giờ là khoảng trống | Tài liệu 12, mục 10.1, dòng 4, CI-20, CI-21 | Khoảng trống do đặt lại |
| SD-67 | Một subscription theo dõi mọi sự kiện mà nó đã giao và gửi các revision không khớp về sau kèm `matchesFilter: false` | Tài liệu 12, mục 9.2 như đã sửa; ứng dụng phải biết được rằng một cảnh báo đã bị bác bỏ | Lọc từng revision một cách độc lập |
| SD-68 | `bbox` được giới hạn trong các số nguyên trên đường truyền trước khi chia; vectors lưu các thương float64 sau khi giới hạn số nguyên và `conf` dưới dạng số thập phân ngắn nhất của giá trị 32-bit, so sánh sau khi làm tròn về 32 bit (đã sửa đổi) | So sánh chính xác giữa các ngôn ngữ (tài liệu 12 mục 7.5 đã sửa đổi) | Giới hạn sau khi chia |
| SD-69 | Quy tắc chuỗi cung ứng phía consumer: gắn scope trong `.npmrc`, đăng ký scope công khai, provenance, `npm ci --ignore-scripts` | Lockfile của thư viện không bảo vệ consumer | Dựa vào lockfile của SDK |
| SD-70 | `api-map.yaml` ánh xạ mọi tên TypeScript công khai sang tên Go của nó; CI thất bại khi thiếu một bên | Hai SDK do những người khác nhau xây dựng và không được lệch nhau | Chỉ review |
| SD-71 | `instance` mặc định: 12 ký tự hex chữ thường lấy từ nguồn ngẫu nhiên | Cùng độ dài ở cả hai ngôn ngữ | Định danh do thư viện chọn |
| SD-72 | Grant có `cidPrefix` nhưng vi phạm quy tắc ký tự là `ConfigError` và dừng client; `cidPrefix` bị thiếu hoặc không phải chuỗi là `TokenProviderError` có thể thử lại (quyết định rà soát (c)) | Dạng phía client của CONNACK 0x85 ("không thử lại khi chưa thay đổi"); thử lại sẽ nhận cùng prefix và cấp token mỗi lần, trong khi phản hồi sai định dạng giống như thiếu subject | Cả hai đều có thể thử lại; cả hai đều fatal |
| SD-73 | `start()` trong `stopped` gọi provider với lý do `initial` và giữ lại các token bị từ chối, cờ thử lại sau khi bị từ chối, bộ đếm backoff và subject đã ghim | Khởi động lại là quyết định mới của ứng dụng, nên lỗi provider vẫn có thể thử lại; trạng thái được giữ lại ngăn vòng lặp từ chối qua các lần khởi động lại | Lý do `rejected`; đặt lại toàn bộ trạng thái |
| SD-74 | Chỉ một kết nối duy trì trong `resetAfterMs` mới kích hoạt lại kết nối lại không backoff sau khi hết hạn; chỉ làm theo Server Reference trong DISCONNECT ngay lập tức nếu kết nối duy trì như vậy (**PROPOSED**) | Bus chấp nhận rồi kết thúc session ngay lập tức không được tạo vòng lặp request token và gói CONNECT không có giới hạn (tài liệu 12 mục 12.4) | Kích hoạt lại ở mọi CONNACK 0x00 |
| SD-75 | Chỉ một CONNECT đang chờ xử lý; không gửi CONNECT khi đang có lời gọi provider; mỗi lần thử giữ grant đã được gửi cùng nó | Việc từ chối phải đánh dấu token bị từ chối, và CONNECT tuyệt đối không được chạy đua với grant mới hơn | Grant hiện tại dùng chung |
| SD-76 | DISCONNECT 0x8E trong lúc làm mới chỉ được dự kiến sau khi đã gửi CONNECT làm mới; trước đó là takeover bởi client khác (**PROPOSED**) | Trước CONNECT đó, takeover bởi client này không thể xảy ra | Dự kiến trong toàn bộ quá trình làm mới |
| SD-77 | Bộ đọc bù: không bao giờ đọc một phạm vi đọc rỗng; khoảng trống hoặc reset dài hơn `maxRangeMs × maxRangesPerGap` được đóng là `tooLarge` mà không request; tính từng phạm vi con một (**PROPOSED**) | Lỗi đồng hồ publisher hoặc payload độc hại không được gây ra việc đọc store vô tận hay danh sách phạm vi khổng lồ | Chỉ giới hạn tuổi tối đa của khoảng trống; liệt kê trước các phạm vi con |
| SD-78 | Thứ tự codec: duyệt wire, rồi `v`, rồi giải mã đầy đủ; sai kiểu wire, tràn `uint32`, UTF-8 không hợp lệ và `event_id` rỗng là lỗi giải mã (**PROPOSED**) | Nếu không, hai runtime chấp nhận, cắt cụt hoặc từ chối các payload khác nhau | Dựa vào mặc định của từng runtime |
| SD-79 | Request engine: timeout chunk đầu tính từ PUBLISH; không có Content Type trên request; page vượt `page_limit` (detection hoặc `chunk_seq`) là lỗi chung; lần khởi động lại để lại một phạm vi rỗng thì kết thúc truy vấn; SUBACK topic phản hồi bị từ chối làm thất bại mọi request đang xếp hàng (**PROPOSED**) | Một hành vi ở cả hai ngôn ngữ; luồng chunk vô tận không thể giữ page mở | Timer bắt đầu từ PUBACK; page không có giới hạn |
| SD-80 | Go: mọi hàng đợi delivery đều có giới hạn, hàng 5 bản tin phát hiện cùng hàng đợi phát hiện và báo cáo có cùng giới hạn cho mỗi subscription; chỉ lấy page gap-fill tiếp theo sau khi handler phục hồi đã trả về (**PROPOSED**) | Không có bộ nhớ không có giới hạn phía sau handler chậm; các bản tin phát hiện được phục hồi không bao giờ bị bỏ | Hàng đợi báo cáo không có giới hạn |
| SD-81 | Bộ lọc sự kiện: danh sách rỗng tương đương với không có danh sách; `minSeverity` không xác định là `ConfigError`; cảnh báo không có nghĩa là "chưa được kích hoạt" (**PROPOSED**) | Cả hai ngôn ngữ chấp nhận và khớp cùng bộ lọc (`conformance/rules/event-filters.json`) | Danh sách rỗng không khớp gì |
| SD-82 | `start()` bị hủy bởi `signal` thì reject với `signal.reason`; Go `WithTLS` từ chối `MinVersion` cao hơn TLS 1.3 | Ứng dụng nhận lý do hủy của chính nó; không chấp nhận phiên bản TLS mà runtime Go không nhận biết | Reject với `ClosedError`; chấp nhận mọi giá trị |
| SD-83 | Simulator: mặc định bật việc cắt bớt session được tiếp tục, không có Message Expiry Interval trên các bản tin được giao, bắt buộc sub-protocol `mqtt`, QoS được cấp bị giới hạn, endpoint điều khiển kiểm tra `Content-Type`, `Origin` và `Host`, mọi kịch bản chạy end to end với client tham chiếu (mục 10) | Simulator phải hoạt động theo mặc định như tài liệu 12 quy định và không được điều khiển bởi các trang web cục bộ khác | Chỉ bật fidelity theo từng kịch bản |

### 13.2 Điểm còn mở

**Các câu hỏi còn mở phát sinh từ thiết kế này**, mỗi câu kèm mặc định mà SDK dùng trong lúc chờ (tất cả là **PROPOSED**; cũng được liệt kê trong tài liệu 12, điểm còn mở):

| ID | Câu hỏi | Mặc định của SDK trong lúc chờ |
|----|----------|-----------------------|
| OQ-1 | Thao tác liệt kê sự kiện nhận gì làm giá trị "kể từ" (thời điểm publish của nền tảng, `ts_start`, hay một con trỏ)? | Báo theo từng camera thời điểm nhận cục bộ và `ts_start` cao nhất; backend ví dụ trừ đi một khoảng dự trữ (mục 3.6, SD-50) |
| OQ-2 | Timeout chunk đầu tiên có bắt buộc không được ngắn hơn timeout của request (Message Expiry Interval) không? | Có: nếu không thì `ConfigError` (SD-63) |
| OQ-3 | Bus có được trỏ client tới một host không được giao lúc onboarding hoặc kèm token không? | Không: chỉ các host đã cấu hình, đã được cấp và thuộc `allowedRedirectHosts` (SD-48) |
| OQ-4 | Một backend cần mọi bản tin phát hiện có phải nhận bản tin của dòng 5, được đánh dấu muộn, không? | Handler `onLate` tùy chọn; bị bỏ khi handler không được đặt (SD-14) |
| OQ-5 | Bus có báo cho client biết nó đã hủy session khi gửi DISCONNECT 0x97 không? | Không giả định có thông tin này: Clean Start 1 sau mọi 0x97 (SD-49) |
| OQ-6 | Bao lâu sau `ts_end` một sự kiện vẫn còn có thể nhận revision mới? | `eventRetentionMs` do ứng dụng chọn, bắt buộc (SD-16) |
| OQ-7 | Một token cho subject khác trên cùng client có phải bị từ chối, buộc tạo client mới, không? | Có: `SubjectChangedError` (SD-45) |
| OQ-8 | Dấu tiếp trang chỉ cố định vị trí sau bản tin cuối cùng được trả về, hay tập kết quả của request đầu tiên (tài liệu 12 mục 8.6)? | Chỉ vị trí; các lần lặp của bộ đọc bù tìm thấy các bản tin được lưu sau đó (mục 5.8) |
| OQ-9 | `site/+/cam/{camera_id}/…` (wildcard chỉ ở cấp site) có phải là filter được phép không (tài liệu 12 mục 6.2)? | SDK không tạo ra; bị từ chối với SUBACK 0x87 trong simulator |
| OQ-10 | Có thể ngăn bus thêm Message Expiry Interval vào các bản tin phát hiện và sự kiện mà nó giao không (tài liệu 12 mục 7.2)? | SDK bỏ qua property này trên các bản tin phát hiện và sự kiện nhận được |

Các điểm còn mở của tài liệu 12 làm thay đổi hành vi SDK, kèm những gì SDK làm trong lúc chờ:

| Điểm còn mở (tài liệu 12) | Hành vi của SDK trong lúc chờ |
|---------------------|-------------------------|
| Mọi mục **PROPOSED** (điểm còn mở, danh sách thứ nhất) | Hiện thực như đã viết, sau nhãn **PROPOSED** trong một module cho mỗi ngôn ngữ |
| Mọi giá trị "cần đặt" (điểm còn mở, danh sách thứ hai) | Tùy chọn bắt buộc không có mặc định, hoặc giới hạn tùy chọn (SD-11) |
| Làm mới dưới một `instance` thứ hai trước khi đóng kết nối cũ | Không hiện thực; khi làm mới, client kết nối lại với cùng Client Identifier (mục 5.2, CI-31). Bộ quản lý session được xây dựng để có thể thêm chế độ instance thứ hai mà không đổi API |
| Giá trị của `frame_seq` sau khi khởi động lại | Việc đặt lại được xử lý như tài liệu 12, mục 10.1, dòng 4 nói, với một lần đọc sau đặt lại và không đếm |
| Nguồn của các file `.proto` | Bản sao được ghim bằng hash trong `proto/SOURCE` (mục 2.2) |
| Mức sàn phiên bản TLS | Tối thiểu 1.2 trong Node.js và Go, **PROPOSED** (mục 9.2) |
| Cửa sổ `ts_capture` cho khoảng `frame_seq` | Bắt buộc trong API truy vấn, như tài liệu 12, mục 8.6 nêu |
| Bộ lọc sự kiện lúc onboarding là giới hạn truy cập hay là ưu tiên | Bộ lọc phía client được coi là ưu tiên khi giao bản tin (mục 3.6) |
| JSON Web Token trong Password của CONNECT | Không ảnh hưởng: token là mờ đục đối với SDK |
| Thiếu thao tác liệt kê sự kiện trong tài liệu 06, mục 5 | Việc lấy bù đi qua callback của ứng dụng, với hợp đồng do SDK định nghĩa (mục 3.6) |
| Người dùng của External consumer trong identity provider của công ty | Không ảnh hưởng tới SDK |
| Enhanced authentication của MQTT 5 | Không hiện thực; token đi trong Password (tài liệu 12, mục 4.3) |
| Mutual TLS cho consumer backend | Không hiện thực; transport của Node.js và Go có thể nhận chứng chỉ client về sau mà không đổi API |
| Cách mang bounding box | `repeated uint32` dạng packed, giải mã trong một hàm cho mỗi ngôn ngữ (mục 5.5) |
| Chọn phiên bản trong thời gian publish song song | Tập được hỗ trợ {1}; không có lựa chọn (mục 12) |
| Bố cục SEI và UUID | Overlay helper nhận `tFrame` từ phần tích hợp (mục 7.2) |
| Broker hoặc dịch vụ fan-out | Dự kiến không ảnh hưởng; kiểm tra khi nền tảng tồn tại (mục 11.5) |
| Lọc sự kiện phía server | Bộ lọc phía client (mục 3.6) |
| Shared subscription | Không dùng (tài liệu 12, mục 6.2) |
| Repository SDK, bộ sinh mã, phiên bản và phát hành (tài liệu 12, mục 13) | Quyết định ở đây: mục 2, 12; SD-03 |

Các điểm còn mở của SDK:

- Danh sách trình duyệt được hỗ trợ, danh sách này cũng giới hạn những gì phần tích hợp overlay có thể dựa vào (tài liệu 04, mục 8.2).
- Giấy phép và quy tắc truy cập cho package và module riêng.
- Sau này SDK có nên kèm một bộ đọc SEI khi bố cục đã được chốt hay không.

### 13.3 Những chỗ tài liệu 12 chưa đủ chính xác

Các mục 1 đến 13 là của phiên bản đầu tiên của tài liệu này; các mục 14 đến 22 được phát hiện trong quá trình rà soát; các mục 23 đến 35 được phát hiện khi rà soát các SDK đã hiện thực và simulator. "Đã sửa đổi" nghĩa là tài liệu 12 hiện có quy tắc đó (vẫn là **PROPOSED** khi tài liệu 12 ghi như vậy); "OQ-n" nghĩa là câu hỏi cho chủ dự án với mặc định SDK ở mục 13.2.

| STT | Chỗ trong tài liệu 12 | Điều chưa chính xác | Cách giải quyết |
|-----|-----------------|----------------------|------------|
| 1 | Mục 7.4, "a value above 2^53 − 1 is counted as a decoding error" | Giá trị `int64` âm | Đã sửa (mục 7.4, CI-18); SD-21 |
| 2 | Mục 10.2, Lỗi, "restart the range from the `ts_capture` of the last message received plus 1" | Khoảng `frame_seq`, trang rỗng, bao nhiêu lần | Đã sửa (mục 10.2, Lỗi); SD-25, mục 5.7 |
| 3 | Mục 10.2, Lỗi, "Retry with backoff" cho `METADATA_UNAVAILABLE` | Không có giới hạn thử lại; khoảng trống bị đóng sớm; backoff hạn mức theo từng request | Đã sửa (mục 10.2, Lỗi; mục 10.1); SD-26, SD-54, mục 5.8 |
| 4 | Mục 10.2, "When the connection is lost, all requests in flight are abandoned" | Làm mới bằng cách thay thế kết nối có được tính không | Đã sửa (mục 10.2, timeout và lặp lại); SD-24 |
| 5 | Mục 5.5, làm mới "at a point of the lifetime to be set" | Không có mốc bắt đầu cho thời hạn hiệu lực; lệch đồng hồ | Đã sửa (mục 5.2 và 5.5, đầu ra thời hạn hiệu lực và đồng hồ đơn điệu); SD-30 |
| 6 | Mục 12.1 và 12.2, "Connect to the Server Reference given, if any" | Định dạng, số lần redirect, host được phép | Định dạng và một redirect đã sửa (mục 12.1); chính sách host OQ-3; SD-29, SD-48 |
| 7 | Mục 7.3, "A message with an unknown major version is skipped" | `v` không có phần major | Đã sửa (mục 7.3) |
| 8 | Mục 10.1, "A counted gap (row 3) is complete when the store has returned" | Các lần lặp lại có cộng dồn không | Đã sửa (mục 10.1, "Khi nào ngừng chờ") |
| 9 | Mục 10.1, dòng 5, "Ignore for gap tracking; do not draw it in live view." | Backend có nhận bản tin đó không | OQ-4; SD-14 |
| 10 | Mục 12.1 và 12.2, "Request a new token once; if refused again, stop and report" | Phạm vi của "refused again" | Đã sửa (mục 12.4); SD-59 |
| 11 | Mục 10.2, timeout của request, timeout chunk đầu tiên và timeout giữa các chunk | Quan hệ giữa các giá trị | OQ-2; SD-63 |
| 12 | Mục 9.2, bộ lọc phía client | Giá trị chưa biết; revision không còn khớp | Đã sửa (mục 9.2); SD-17, SD-67 |
| 13 | Mục 12.4, "the SDK reports this to the application with the time of the last event it received" | Thời điểm nào, theo từng camera hay cho tất cả | OQ-1; SD-50 |
| 14 | Mục 5.4, quy tắc 9 và mục 12.2 (0x97), "If the session was discarded, reconnect with Clean Start 1" | Client không biết được session đã bị hủy hay chưa | OQ-5; SD-49 |
| 15 | Mục 5.5, token được làm mới | Một token cho subject hoặc `cid_prefix` khác | OQ-7; SD-45 |
| 16 | Mục 10.1, dòng 4 | Cách báo một lần đặt lại | Đã sửa (mục 10.1, dòng 4); SD-66 |
| 17 | Mục 10.2, bước 5 của phần Response | Một chunk không phải OK mà không có `final_chunk` | Đã sửa (mục 10.2, bước 5 của phần Response) |
| 18 | Mục 10.2, giải mã response | Một bản tin phát hiện không giải mã được bên trong một chunk | Đã sửa (mục 10.2, timeout và lặp lại); SD-55 |
| 19 | Mục 12.2 | Không có dòng cho các mã DISCONNECT khác | Đã sửa (mục 12.2, dòng "Other") |
| 20 | Mục 12.3 và CI-08 | Subscribe lại các filter đã bị từ chối với cùng token | Đã sửa (CI-08) |
| 21 | Mục 6.2 | Subscription chính xác và wildcard cùng bao phủ một camera | Đã sửa (mục 6.2); SD-51 |
| 22 | Mục 7.5 và CI-40 | Miền áp dụng việc kẹp giá trị; đầu ra debug của thư viện | Đã sửa (mục 7.5, CI-40); SD-46, SD-68 |
| 23 | Mục 12.4, "tối đa một lần cho mỗi token" | Bus chấp nhận và ngay lập tức kết thúc mỗi session sẽ kích hoạt lại kết nối lại miễn phí không có giới hạn | Đã sửa đổi (mục 12.4, CI-30); SD-74 |
| 24 | Mục 12.4, "không bao giờ ngay lập tức" với `quota_exceeded` | Full jitter bắt đầu từ 0 có thể tạo độ trễ 0 ms | Đã sửa đổi (mục 12.4, CI-33, CI-34); SD-58 |
| 25 | Mục 12.2, dòng 0x8E, "Dự kiến trong lúc làm mới token" | 0x8E trước khi gửi CONNECT làm mới | Đã sửa đổi (mục 12.2, CI-44); SD-76 |
| 26 | Các mục 12.1 và 12.2, Server Reference | Tách danh sách, ngữ pháp mục, reference trong DISCONNECT từ kết nối mới thiết lập | Đã sửa đổi (các mục 12.1, 12.2, 12.4, CI-35); SD-29, SD-74 |
| 27 | Mục 10.1, "Khi nào ngừng chờ" | Không có giới hạn độ dài phạm vi đọc khoảng trống; phạm vi đọc rỗng | Đã sửa đổi (mục 10.1, CI-22); SD-77 |
| 28 | Mục 10.2, bước phản hồi 2, "theo các page tối đa `page_limit` bản tin" | Page vượt `page_limit`; luồng chunk vô tận | Đã sửa đổi (mục 10.2 bước phản hồi 2, CI-25); SD-79 |
| 29 | Mục 10.2, bước request 3 và timeout | Reason String trên PUBACK; thời điểm bắt đầu timeout chunk đầu; lần khởi động lại để lại phạm vi rỗng | Đã sửa đổi (mục 10.2); SD-79 |
| 30 | Các mục 7.3 và 8.3 | Sai kiểu wire, payload bị cắt cụt, tràn `uint32`, UTF-8 không hợp lệ, `event_id` rỗng, cách đọc `v` | Đã sửa đổi (các mục 7.3, 8.3; CI-49); SD-78 |
| 31 | Mục 7.2, Message Expiry Interval và Content Type | Bus thêm Expiry vào các bản tin được giao; Content Type trên request | Đã sửa đổi (mục 7.2); OQ-10 |
| 32 | Quy tắc 4 mục 5.4 | Message Expiry Interval bằng 0 trên request | Đã sửa đổi (quy tắc 4 mục 5.4) |
| 33 | Các mục 6.1, 6.2 và 12.3 | QoS được cấp cao hơn mức tối đa; filter `site/+/cam/{camera_id}/…`; mã SUBACK dưới 0x80 | Đã sửa đổi (các mục 6.1, 6.2, 12.3); OQ-9 |
| 34 | Mục 8.6, filter và tiếp trang | Nhiều giá trị trong một filter; giới hạn rỗng, thiếu window, `page_limit` ngoài phạm vi; dấu tiếp trang cố định điều gì | Đã sửa đổi (mục 8.6); OQ-8 |
| 35 | Mục 5.5, "dựa vào DISCONNECT 0xA0" | Token có thời hạn hết hạn theo đồng hồ cục bộ có được dùng không | Đã sửa đổi (mục 5.5); SD-30 |

## 14. Tài liệu liên quan

- [04. Metadata phát hiện và overlay](04-detection-metadata-and-overlay.md)
- [06. Giao diện tích hợp](06-integration-interfaces.md)
- [12. Đặc tả giao diện cho consumer](12-consumer-interface-specification.md)
- [Các file hợp đồng bản tin (`proto/sitesafety/v1/`)](../../proto/sitesafety/v1/)
