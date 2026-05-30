# Kiến Trúc và Vận Hành XXTCloudControl

Tài liệu này mô tả sơ đồ vận hành của mã nguồn `XXTCloudControl`, những yêu cầu cần thiết để thiết bị iPhone có thể kết nối được tới máy chủ, và phân tích chi tiết về cơ chế Tunnel (TURN/WebRTC).

## 1. Quyết định kiến trúc & Sơ đồ vận hành tổng thể

`XXTCloudControl` là một hệ thống đám mây để quản lý và điều khiển từ xa các thiết bị iOS (iPhone/iPad) đã cài đặt XXTouch. Hệ thống bao gồm 3 thành phần chính:

1. **Frontend (Bảng quản trị Web):** Được viết bằng SolidJS (nằm trong thư mục `frontend/`). Đây là giao diện người dùng để quản lý các thiết bị, nhóm, tập lệnh, tệp tin và xem màn hình thiết bị theo thời gian thực.
2. **Server (Máy chủ backend):** Được viết bằng Golang (nằm trong thư mục `server/`). Nó phục vụ tĩnh cho phần Frontend, cung cấp HTTP API để xác thực/quản lý, và chạy một **WebSocket Server** để giao tiếp hai chiều với các thiết bị iPhone. Ngoài ra, nó còn chứa một TURN server tích hợp để hỗ trợ WebRTC.
3. **Device Client (Thiết bị iPhone):** Các thiết bị iPhone đã được jailbreak và cài đặt ứng dụng XXTouch. Các thiết bị này chạy một thư viện client bằng Lua để kết nối liên tục đến WebSocket của Server.

### Tại sao lại chọn Golang làm Backend Server?
Có những lý do cốt lõi để tác giả sử dụng Golang thay vì Node.js hay Python:
- **Hiệu năng WebSocket (Concurrency):** Hệ thống cần duy trì hàng nghìn kết nối WebSocket kéo dài (long-lived) tới các thiết bị để nhận nhịp tim và đẩy lệnh. Nhờ mô hình *Goroutines*, Go xử lý hàng ngàn luồng đồng thời cực kỳ nhẹ và tiêu tốn ít RAM.
- **Biên dịch độc lập (Standalone Binary):** Go có thể biên dịch mã nguồn thành một file nhị phân duy nhất (`.exe` trên Windows hoặc file binary trên Linux). Người dùng chỉ cần tải về và chạy, không cần cài đặt môi trường (runtime) rườm rà.
- **Network Programming:** Go xử lý socket mạng lưới cực tốt ở mức thấp. Nhờ đó dự án đã có thể tự viết hẳn một máy chủ TURN UDP/TCP nhúng sâu bên trong mà không cần phụ thuộc thư viện đồ sộ bên ngoài.

### Mối quan hệ giữa Frontend và Server (Mô hình triển khai)
Mặc dù Frontend và Backend nằm ở hai thư mục độc lập, bạn có thể triển khai hệ thống theo 2 cách:
- **Mô hình Tích hợp (All-in-one / Khuyến nghị):** Server Golang được thiết kế để tự động host (phục vụ tĩnh) bộ file Frontend. Khi Frontend được build ra thư mục `dist/`, cấu hình Golang `frontend_dir` sẽ trỏ tới đây. Khi đó chỉ cần chạy 1 file Golang duy nhất là bạn có cả giao diện Web lẫn API.
- **Mô hình Phân tách (Decoupled):** Bạn có thể mang bộ build Frontend đẩy lên các CDN tĩnh (Vercel, Cloudflare Pages, Nginx), và chạy file nhị phân Golang trên một VPS riêng lẻ. Tại giao diện đăng nhập của Web, bạn chỉ cần gõ địa chỉ IP của VPS Golang là hệ thống sẽ hoạt động.

### Luồng kết nối (Connection Flow)

```text
+----------------+        (1) HTTP / WebSocket       +------------------+
|                |  <------------------------------  |                  |
| Web Dashboard  |        (4) WebRTC (P2P/TURN)      |   Server (Go)    |
| (Trình duyệt)  |  <==============================  | - HTTP API       |
|                |                                   | - WebSocket API  |
+----------------+                                   | - TURN Server    |
                                                     +------------------+
                                                               ^
                                                               |
                                            (2) WebSocket      |  (3) WebRTC
                                             (Liên tục)        |  (P2P/TURN)
                                                               v
                                                     +------------------+
                                                     |    iPhone        |
                                                     |  (XXTouch App)   |
                                                     +------------------+
```

1. **Web Dashboard <-> Server:** Trình duyệt tải giao diện từ Server và kết nối tới WebSocket để nhận luồng cập nhật thiết bị, gửi lệnh điều khiển.
2. **iPhone <-> Server:** iPhone khởi tạo kết nối WebSocket (`ws://<server_ip>:<port>/api/ws`) tới máy chủ. Nhờ kết nối này, máy chủ có thể đẩy lệnh điều khiển xuống (ví dụ: touch, key, run script) và nhận lại trạng thái của thiết bị (ví dụ: log, tình trạng màn hình).
3. & 4. **WebRTC Tunnel:** Khi người dùng mở chức năng điều khiển màn hình theo thời gian thực (Remote Desktop), một luồng kết nối WebRTC sẽ được thiết lập giữa trình duyệt và thiết bị iPhone. Nếu mạng của cả hai không thể kết nối P2P (Peer-to-Peer) trực tiếp (do NAT/Firewall), luồng WebRTC này sẽ được chuyển tiếp (relay) qua TURN server tích hợp trong phần Server.


## 2. iPhone cần những gì để kết nối đến Server?

Để một thiết bị iPhone kết nối thành công tới hệ thống máy chủ `XXTCloudControl`, các điều kiện sau cần được đáp ứng:

### A. Yêu cầu về phần mềm (Trên thiết bị)
- Thiết bị đã được Jailbreak.
- Cài đặt ứng dụng **XXTouch** phiên bản `1.3.8-20260122000000+`. XXTouch là phần mềm cho phép tự động hóa trên iOS và cung cấp thư viện để chạy các tệp Lua.
- Các script client (Lua WebSocket) của dự án. Thực chất, trong XXTouch đã tích hợp sẵn thư viện cloud client tại đường dẫn `/var/mobile/Media/1ferver/bin/open-cloud-control-client.lua`.

### B. Yêu cầu cấu hình địa chỉ Server
Bạn phải khai báo cho iPhone biết địa chỉ của Server. Điều này có thể làm bằng 3 cách:
1. Chạy đoạn script `XXT Vân Không Thiết Lập.lua` (hoặc `XXT 云控设置.lua`) trên ứng dụng XXTouch và nhập địa chỉ WebSocket của Server: `ws://<host>:<port>/api/ws` (Hoặc `wss://` nếu Server dùng TLS/HTTPS).
2. Tải script tự động sinh ra từ giao diện dashboard hoặc qua API: `http://<host>:46980/api/download-bind-script?host=<host>&port=46980` rồi cho chạy trên XXTouch.
3. Gửi HTTP request trực tiếp tới API nội bộ của ứng dụng XXTouch đang chạy trên iPhone (API này mặc định chạy ở port `46952` trên localhost của máy):
```json
PUT http://127.0.0.1:46952/api/config
{
  "cloud": {
    "enable": true,
    "address": "ws://<host>:46980/api/ws"
  }
}
```

### C. Yêu cầu về mạng lưới
- Nếu triển khai ở trong **Mạng LAN**: Điện thoại iPhone phải cùng mạng Wi-Fi/LAN với máy chủ và không bị tường lửa chặn cổng (mặc định là `46980`).
- Nếu triển khai ở **Internet**: iPhone cần có kết nối internet và máy chủ Server phải có địa chỉ IP công cộng (Public IP) hoặc tên miền (Domain Name) với cổng dịch vụ được mở.

### D. Triển khai máy chủ lên Cloudflare Workers có được không?
Mã nguồn máy chủ hiện tại **không thể chạy trực tiếp** trên các nền tảng Serverless Edge Computing như Cloudflare Workers.
Lý do là Cloudflare Workers chạy V8 Isolates, không phải là một hệ điều hành thực sự. Do đó nó không đáp ứng được yêu cầu của hệ thống:
1. Thiếu File System để lưu trữ cấu hình, tập lệnh và dữ liệu thiết bị xuống ổ cứng (`server/data/`).
2. Khó khăn trong việc duy trì hàng ngàn WebSocket chạy nền (Long-lived connections) và giữ state (Stateful) nếu không cấu trúc lại kiến trúc sang Durable Objects và viết lại bằng TypeScript.
Tuy nhiên, có một thành phần bạn **rất nên sử dụng của Cloudflare**, đó chính là dịch vụ TURN (Cloudflare Calls) để cấu hình vào mục `customIceServers` (Sẽ phân tích rõ hơn ở phần 3).


### E. Khả năng tự phát triển Custom Client (Không dùng XXTouch)
Hoàn toàn có thể tự phát triển một ứng dụng iOS riêng để kết nối tới server mà không cần dựa vào XXTouch, miễn là bạn đáp ứng được chuẩn giao thức:
1. **Quản lý kết nối WebSocket:** Ứng dụng phải tự quản lý kết nối tới `ws://<host>:<port>/api/ws`, phản hồi các bản tin Ping/Pong và thực thi các lệnh điều khiển (Touch, Key, System) nhận được dưới dạng JSON.
2. **Xác thực an toàn:** Mọi giao tiếp kiểm soát đều yêu cầu chữ ký HMAC-SHA256 gồm các tham số `ts`, `nonce`, và `sign` hợp lệ.
3. **Vấn đề truyền luồng Video (H.264):**
   - Mặc dù server có thể trung chuyển luồng video (base64/binary) qua WebSocket, nhưng **không khuyến khích**.
   - Nếu bạn chuyển luồng video qua WebSocket, bạn sẽ phá vỡ kiến trúc Frontend hiện tại (được thiết kế cho WebRTC). Bạn sẽ phải tự viết lại Frontend (dùng Jmuxer, WebCodecs) để vẽ video từ WebSocket.
   - Quan trọng hơn, WebSocket chạy trên TCP. Truyền video thời gian thực qua TCP dễ gây ra hiện tượng *Head-of-line blocking*, dẫn đến giật lag và tăng độ trễ theo thời gian. Do đó, Custom Client vẫn nên tích hợp SDK WebRTC (sử dụng UDP) để giao tiếp đồng bộ với luồng xử lý chuẩn của hệ thống.

## 3. Phân tích sâu phần Tunnel (TURN / WebRTC)

Tính năng quan trọng nhất để mang lại trải nghiệm độ trễ thấp khi điều khiển màn hình (truyền hình ảnh từ iPhone lên trình duyệt, gửi thao tác vuốt/chạm xuống iPhone) là sử dụng công nghệ **WebRTC**. Tuy nhiên, WebRTC cần cơ chế NAT Traversal (vượt tường lửa) để hai điểm đầu cuối (Browser và iPhone) tìm thấy nhau.

### Vấn đề của WebRTC trong Môi trường Thực Tế
Thường thì cả thiết bị iPhone (đang dùng 4G, hoặc sau router Wifi) và Trình duyệt người dùng (ở một văn phòng khác) đều nằm sau NAT (Network Address Translation). Chúng không có IP public để nói chuyện trực tiếp.
-> Giải pháp: Sử dụng ICE (Interactive Connectivity Establishment) cùng với **STUN/TURN server**.

### Cơ chế hoạt động của TURN Server trong mã nguồn

1. **TURN Tích hợp bằng Golang:**
   - Thay vì phải phụ thuộc vào phần mềm bên ngoài (như Coturn), `XXTCloudControl` **tự tích hợp một TURN Server bằng Golang** ngay bên trong (xem file `server/turn.go`).
   - Server này lắng nghe mặc định ở cổng UDP/TCP `43478` cho việc thiết lập và trao đổi bản tin STUN/TURN, và sử dụng dải cổng UDP `49152 - 65535` để relay (chuyển tiếp) lưu lượng dữ liệu (âm thanh/hình ảnh).

2. **Cách cấu hình Tunnel:**
   Để kích hoạt tính năng này, quản trị viên khởi chạy máy chủ kèm IP Public.
   ```bash
   ./xxtcloudserver -set-turn-ip <IP_Public>
   ```
   Điều này ghi vào cấu hình `xxtcloudserver.json` cờ `turnEnabled: true` và `turnPublicIP: <IP_Public>`.

3. **Cơ chế Customize ICE Servers (Tùy biến máy chủ STUN/TURN):**
   Mặc dù hệ thống có sẵn máy chủ TURN nội bộ, nhưng quản trị viên hoàn toàn có thể tự cấu hình thêm máy chủ ICE bên ngoài qua mảng `customIceServers` trong `xxtcloudserver.json`.

   *Ví dụ về cấu hình ICE từ bên thứ 3:*
   ```json
   "customIceServers": [
     {
       "urls": ["stun:stun.l.google.com:19302"]
     },
     {
       "urls": ["turn:turn.example.com:3478"],
       "username": "my-user",
       "credential": "my-password"
     }
   ]
   ```

   **Mục đích sử dụng:**
   - Khi bạn không muốn mở cổng UDP/TCP trên máy chủ của mình (hoặc bị giới hạn bởi Cloud Provider). Lúc này bạn tắt Local TURN (`"turnEnabled": false`) và hoàn toàn dựa vào dịch vụ TURN bên ngoài (như Twilio, Metered).
   - Khi bạn muốn gia tăng tỷ lệ đâm thủng NAT: Mở Local TURN nhưng kết hợp thêm STUN công cộng của Google.

   **Hành vi hợp nhất (Merging) của hệ thống:**
   - Nếu *cả hai* đều bật (Turn nội bộ `true` + Có cấu hình `customIceServers`): Hệ thống sẽ gộp cả hai danh sách lại và đẩy xuống thiết bị.
   - Nếu Turn nội bộ `false` + Có cấu hình `customIceServers`: Chỉ dùng máy chủ bên ngoài.
   - Nếu *cả hai* đều tắt: WebRTC sẽ cố gắng dò đường trực tiếp P2P (chỉ khả thi trong nội bộ LAN).

   **Cảnh báo bảo mật quan trọng:**
   Các thông tin nằm trong mảng `customIceServers` (bao gồm cả `username` và `credential`) sẽ được đóng gói lại thành chuỗi Base64 JSON và **gửi dưới dạng Plain Text (có thể đọc được)** xuống thiết bị qua tín hiệu WebSocket. Do đó, **không bao giờ sử dụng mật khẩu tĩnh quan trọng** tại đây. Hãy sử dụng những dịch vụ TURN cho phép sinh Temporary Credentials (chứng chỉ tạm thời) hoặc là những credential chia sẻ công khai không ảnh hưởng tới bảo mật.

4. **Cơ chế thiết lập kết nối (Signaling) qua `control/http` WebSocket:**
   Để thiết lập phiên WebRTC, hai bên cần trao đổi thông tin SDP (Session Description Protocol) và các ICE Candidates.
   Trong `XXTCloudControl`, quá trình Signaling này không cần phải có một server báo hiệu riêng lẻ. Trình duyệt gửi các gói tin có dạng `control/http` (xem file `server/request_translator.go`) tới WebSocket của Server. Server sẽ đóng gói yêu cầu HTTP ảo này và gửi xuống iPhone qua kênh WebSocket đã có sẵn.
   - Khi iPhone nhận được HTTP request giả lập này, nó sẽ chuyển đổi thành cuộc gọi API WebRTC ở cổng nội bộ của thiết bị.
   - Nhờ đó, máy chủ tự động "tiêm" (inject) danh sách `iceServers` (IP/thông tin xác thực của máy chủ TURN nội bộ) vào thiết bị.

5. **Luồng dữ liệu trong quá trình WebRTC chạy:**
   - Nếu điều kiện mạng lý tưởng (cùng LAN), WebRTC trên trình duyệt và iPhone sẽ truyền thẳng P2P với nhau. Không tốn băng thông máy chủ.
   - Nếu không thể P2P, chúng sẽ gửi các gói dữ liệu Video (H.264) thông qua dải cổng relay `49152 - 65535` (UDP) của Server. Lúc này Server đóng vai trò trung chuyển lưu lượng lớn. Do đó WebRTC rất nhạy cảm với việc đóng mở port. Hệ thống yêu cầu tường lửa phải cho phép giao tiếp qua các cổng TURN.

### Tóm tắt luồng Tunnel
- **Bước 1:** Trình duyệt yêu cầu xem màn hình -> Gửi lệnh Signaling bằng gói `control/http` có đích đến là iPhone, đi qua đường hầm WebSocket tới Server.
- **Bước 2:** Server dịch lệnh này, chèn thêm cấu hình TURN nội bộ vào, rồi gửi tiếp qua WebSocket xuống iPhone.
- **Bước 3:** iPhone nhận lệnh, tạo SDP Answer và ICE Candidate gửi ngược về Trình duyệt (cũng qua WebSocket).
- **Bước 4:** Trình duyệt và iPhone kết nối thành công WebRTC. Từ lúc này luồng hình ảnh/chuột sẽ truyền qua kênh TURN (UDP `43478`, UDP `49152-65535`) mà **không qua WebSocket nữa**, giúp đảm bảo độ trễ siêu thấp.
