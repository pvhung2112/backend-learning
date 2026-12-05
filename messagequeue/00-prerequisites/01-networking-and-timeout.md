# 01. Mô Hình Mạng (TCP/IP), Vòng Đời Kết Nối TCP & Bản Chất Timeout

> **Thuộc**: [Chặng 0 — `ROADMAP.md`](../ROADMAP.md)
> **Mục tiêu**: Hiểu rõ mô hình 4 tầng TCP/IP, phân biệt đúng cùng tầng (**HTTP vs AMQP/Kafka** ở Tầng 4; **Short-lived vs Long-lived TCP** ở Tầng 3) và bản chất Timeout sinh ra bài toán Duplicate/Idempotency.
> **Nguồn kiến thức chính**: Tổng hợp từ *Computer Networking: A Top-Down Approach* (Kurose & Ross), *Designing Data-Intensive Applications* (Martin Kleppmann — Chương 8), chuẩn **IETF RFC 1122 / RFC 9112 / RFC 9293**, **AWS Builders' Library**, và tài liệu chính thức của **RabbitMQ & Apache Kafka**.

---

## 1. Tại sao cần Mô hình phân tầng mạng (TCP/IP & OSI)?

Khi 2 máy tính nói chuyện với nhau qua Internet, có quá nhiều việc phải làm cùng lúc (định dạng tin nhắn, kiểm tra mất gói, tìm đường đi giữa hàng triệu router, phát sóng Wifi/cáp quang).

Người ta **chia thành các tầng độc lập** để **mỗi tầng chỉ lo đúng 1 việc**

- Đổi từ Wifi sang 4G/Cáp quang (Tầng 1) → code Backend ở Tầng 4 **không phải sửa 1 dòng nào**.
- Đổi từ HTTP sang AMQP/Kafka (Tầng 4) → TCP/IP ở Tầng 2–3 **vẫn chạy y nguyên**.

### So sánh nhanh TCP/IP (4 tầng thực tế — IETF RFC 1122) vs OSI (7 tầng lý thuyết — ISO/IEC 7498)

| Tầng TCP/IP                | Tương ứng OSI                                | Vai trò chính                                                                           | Giao thức tiêu biểu (*Network Protocol*)                                          |
| :-------------------------- | :---------------------------------------------- | :---------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------- |
| **4. Application**    | Tầng 5–7 (Session, Presentation, Application) | Quy ước **ngôn ngữ / cấu trúc dữ liệu** giữa 2 ứng dụng                  | `HTTP/HTTPS`, `AMQP` (RabbitMQ), `Kafka Protocol`, `WebSocket`, `gRPC`       |
| **3. Transport**      | Tầng 4 (Transport)                             | Giao nhận giữa **2 tiến trình (qua Port)**; đảm bảo tin cậy hoặc tốc độ | `TCP` (bắt tay, không mất gói, đúng thứ tự) / `UDP` (bắn nhanh, kệ mất) |
| **2. Internet**       | Tầng 3 (Network)                               | Định danh máy chủ (**IP**) và tìm đường đi qua các router                | `IP` (IPv4 / IPv6)                                                                   |
| **1. Network Access** | Tầng 1–2 (Physical, Data Link)                | Truyền tín hiệu điện / sóng / ánh sáng trên phần cứng                          | `Ethernet`, `Wi-Fi`                                                                |

> **Cách nhớ thực tế cho Backend**:
>
> - **IP** = *Địa chỉ tòa nhà* (vd: `127.0.0.1` là chính máy bạn).
> - **Port (TCP)** = *Số phòng trong tòa nhà* (vd: `80/443` = Web, `5432` = PostgreSQL, `5672` = RabbitMQ, `9092` = Kafka).
> - **Socket** = cặp `(IP, Port)` tạo thành 1 đầu ống nối 2 chiều giữa 2 chương trình.

---

## 2. Một gói tin đi từ App A sang App B như thế nào? (Encapsulation)

Khi App A gửi chuỗi JSON `{"orderId": 99}` sang RabbitMQ/Kafka, dữ liệu được **bọc từng lớp** giống đóng gói bưu kiện:

```text
[App A]                                                        [Broker / App B]
  │  Tầng 4 (App):       {"orderId": 99}                         ▲  Mở gói đọc JSON
  ▼  Tầng 3 (TCP):       [TCP Header: Port 5672 | Seq#] + Data   │  Kiểm tra đủ gói & đúng thứ tự
  ▼  Tầng 2 (IP):        [IP Header: Src IP → Dst IP]   + ...    │  Kiểm tra đúng địa chỉ máy
  ▼  Tầng 1 (Wifi/Cáp):  ─────── 0101101010011010 ──────────────▶┘  Truyền bit vật lý
```

### TCP 3-Way Handshake (Bắt tay 3 bước — Chuẩn IETF RFC 9293)

Trước khi gửi được byte dữ liệu đầu tiên qua TCP, 2 máy phải bắt tay xác nhận đường dây thông suốt:

1. Client → Server: **`SYN`** (*"Alo, tôi muốn kết nối tới cổng 5672!"*)
2. Server → Client: **`SYN-ACK`** (*"Nghe rõ, tôi sẵn sàng!"*)
3. Client → Server: **`ACK`** (*"Ok, bắt đầu truyền dữ liệu!"*)

→ Việc bắt tay này tốn thời gian vòng đi–về mạng (*RTT — Round Trip Time*). Đó là lý do **mở kết nối mới liên tục rất chậm**.

---

## 3. Phân Biệt Đúng Cùng Tầng: Vòng Đời TCP (Tầng 3) vs Mô Hình Giao Tiếp (Tầng 4)

Cả `HTTP`, `AMQP` (RabbitMQ) lẫn `Kafka Protocol` đều nằm ở **Tầng 4 (Application)** và cùng chạy trên nền **`TCP` (Tầng 3)**. Cần tách bạch 2 cặp so sánh riêng:

### 3.1 Cách dùng kết nối TCP (Vòng đời đường ống)

- **Short-lived TCP (Non-persistent)**: Mở TCP → gửi 1 lượt → đóng luôn (tốn công bắt tay 3 bước liên tục).
- **Long-lived / Persistent TCP**: Mở TCP 1 lần → giữ mở để tái sử dụng nhiều lượt.
  - Theo **IETF RFC 9112 (Section 9.3)**: *"HTTP/1.1 defaults to the use of persistent connections, allowing multiple requests and responses to be carried over a single connection."*
  - Theo **RabbitMQ Official Docs**: *"All protocols supported by RabbitMQ are TCP-based and assume long-lived connections."*

### 3.2 So sánh cùng Tầng 4: `HTTP` (Request–Response) vs `AMQP / Kafka` (Messaging)

| Tiêu chí (Tầng 4 — Application)     | `HTTP` (Request–Response)                                              | `AMQP` (RabbitMQ) / `Kafka Protocol`                                    |
| :-------------------------------------- | :------------------------------------------------------------------------ | :-------------------------------------------------------------------------- |
| **Kiểu giao tiếp**              | Hỏi 1 câu → Đáp 1 câu (Client luôn phải chủ động hỏi trước) | Truyền thông điệp hai chiều liên tục trên kết nối sống dài hạn |
| **Server chủ động đẩy tin?** | Không *(HTTP/1.1 Client phải tự hỏi lặp lại — polling)*          | **Có** *(RabbitMQ đẩy ngay tin mới xuống Consumer)*            |
| **Định dạng khung tin**        | Header text dài lặp lại (HTTP/1.1)                                     | Frame nhị phân (binary) siêu gọn + multiplexing (Channels/Partitions)   |
| **Giữ kết nối sống**          | Thường đóng sau thời gian rảnh ngắn (*idle timeout*)             | Duy trì 24/7 bằng gói **Heartbeat** định kỳ                     |

### 3.3 Tại sao cùng chạy trên Persistent TCP mà RabbitMQ / Kafka không dùng luôn `HTTP`?

Dù cả `HTTP/1.1` lẫn `AMQP` / `Kafka Protocol` đều tái sử dụng đường ống **Persistent TCP** (Tầng 3), các hệ thống Message Queue vẫn cần giao thức Tầng 4 riêng vì **4 lý do kỹ thuật**:

1. **HTTP/1.1 không hỗ trợ Broker tự đẩy tin (Server Push)**: Trong HTTP/1.1, Client luôn phải gửi `Request` trước thì Server mới được trả `Response` → Consumer buộc phải hỏi lặp lại liên tục (*polling*), tốn CPU và tăng độ trễ. Trong khi `AMQP` cho phép giao tiếp hai chiều tự do để RabbitMQ đẩy tin xuống ngay lập tức.
2. **Tránh nghẽn 1 làn (Head-of-Line Blocking) bằng Multiplexing**: Trên 1 kết nối HTTP/1.1, Request 2 phải đợi Response 1 xong mới tới lượt. Trên **1 kết nối Persistent TCP duy nhất** của RabbitMQ (`AMQP`), nhiều **Channels** chạy song song độc lập (gửi tin, nhận tin, gửi `ACK` cùng lúc không chặn nhau).
3. **Hiệu năng & Băng thông (Binary vs Text)**: Mỗi request HTTP/1.1 mang theo hàng trăm byte header text lặp lại (`POST ...`, `Host:`, `User-Agent:`, `Content-Type:`...) cho 1 tin nhắn nhỏ. `AMQP` và `Kafka Protocol` dùng **frame nhị phân (Binary)** siêu gọn, hỗ trợ gom hàng nghìn tin thành 1 **batch nén** + **Zero-copy (`sendfile`)** để đạt hàng trăm nghìn đến hàng triệu message/giây.
4. **Ngữ nghĩa chuyên biệt (Domain Semantics)**: `HTTP` chỉ định nghĩa từ vựng Web (`GET`, `POST`, `URL`, `200 OK`); còn `AMQP` tích hợp sẵn `Exchange`, `Queue`, `Basic.Ack`, `Basic.Nack`, `Prefetch (QoS)`, và `Kafka Protocol` tích hợp sẵn `Topic`, `Partition`, `Offset`, `Fetch`, `CommitOffset`.

> **Ví dụ dễ nhớ**: Cả *xe 4 chỗ (`HTTP`)* lẫn *xe container 40 tấn (`Kafka / AMQP`)* đều chạy chung trên **cùng 1 đường cao tốc (`Persistent TCP`)**, nhưng mỗi loại bài toán cần một "loại xe" (giao thức Tầng 4) thiết kế chuyên dụng riêng. *(RabbitMQ vẫn mở thêm HTTP API ở cổng `15672` cho Web UI quản trị, còn luồng truyền tin chính ở cổng `5672` chạy `AMQP`.)*

---

## 4. Bản Chất Của Partial Failure & Timeout (Cực Quan Trọng Cho Message Queue!)

> Trong *Eight Fallacies of Distributed Computing* (Peter Deutsch & James Gosling — Sun Microsystems), sai lầm số 1 của lập trình viên là tin rằng **"The network is reliable" (Mạng luôn ổn định)**.

### 4.1 `Partial Failure` (Lỗi cục bộ) là gì?

*Nguồn: **Martin Kleppmann** — Designing Data-Intensive Applications (DDIA), **Chapter 8** (Faults and Partial Failures)*

1. **Nguyên văn**:
   > "An individual computer with good software is usually either fully functional or entirely broken, but not something in between. In a distributed system, there may well be some parts of the system that are broken in some unpredictable way, even though other parts of the system are working fine. This is known as a partial failure."
   >
2. **Dịch nghĩa**:
   > "Một chiếc máy tính đơn lẻ có phần mềm tốt thường sẽ hoặc hoạt động hoàn hảo hoàn toàn, hoặc hỏng hoàn toàn, chứ không ở trạng thái lửng lơ ở giữa. Trong một hệ thống phân tán, rất có thể một số phần của hệ thống bị hỏng theo cách không thể lường trước, mặc dù các phần khác của hệ thống vẫn đang hoạt động bình thường. Hiện tượng này được gọi là lỗi cục bộ (partial failure)."
   >
3. **Giải thích & Ví dụ**:
   - Trên 1 máy tính đơn lẻ, code chạy hoặc thành công 100% hoặc sập nguồn 100%.
   - Trong hệ thống nhiều máy nối mạng (`App ↔ RabbitMQ/Kafka ↔ Billing ↔ DB`), App vẫn sống, DB vẫn sống, chỉ có đường mạng ở giữa chập chờn hoặc 1 server treo tạm thời → hệ thống rơi vào trạng thái **nửa sống nửa chết**, bên gửi **không thể biết chắc** chuyện gì đang xảy ra ở máy bên kia.

### 4.2 `Timeout` là gì & Cái bẫy chết người khi bị `Timeout`

*Nguồn: **Martin Kleppmann** — Designing Data-Intensive Applications (DDIA), **Chapter 8** (Unreliable Networks)*

1. **Nguyên văn**:
   > "The usual way of handling this issue is a timeout: after some time you give up waiting and assume that the response is not going to arrive. However, when a timeout occurs, you still don't know whether or not the remote node got your request."
   >
2. **Dịch nghĩa**:
   > "Cách thông thường để xử lý vấn đề này là đặt một khoảng thời gian chờ tối đa (timeout): sau một khoảng thời gian bạn bỏ cuộc không chờ nữa và giả định rằng phản hồi sẽ không đến. Tuy nhiên, khi một timeout xảy ra, bạn vẫn không hề biết liệu máy ở xa đã nhận được yêu cầu của bạn hay chưa."
   >
3. **Giải thích & Phân biệt 2 loại Timeout**:
   - **Connect Timeout** *(Tầng 3 TCP — lúc bắt tay 3 bước)*: Không nối được tới `(IP, Port)` (server tắt, sai firewall) → **An toàn**, chắc chắn 100% bên nhận chưa nhận lệnh, thử lại thoải mái.
   - **Read / Response Timeout** *(Tầng 4 Application — sau khi ĐÃ gửi dữ liệu đi)*: Giống như bạn nhắn Zalo đặt 1 cốc trà sữa, chờ 5 phút không thấy hồi âm nên tắt máy bỏ cuộc (**Timeout**). Bạn **mù hoàn toàn** giữa 3 khả năng:

```text
[Producer / Client] ───(1) Gửi: "Trừ 500k đơn #99"───▶ [Broker / Server]
                                                               │
                                                        (2) ĐÃ XỬ LÝ XONG!
                                                               │
[Producer / Client] ◀── ❌ Mất mạng / Timeout ──────── (3) Trả về "ACK / OK"
```

1. Gói tin bị mất trên đường đi *(Server chưa nhận)*.
2. Server đã nhận nhưng đang quá tải xử lý chậm quá 5 giây.
3. **Server ĐÃ XỬ LÝ XONG**, nhưng gói tin báo `"OK"` bị mất trên đường về!

> **Ghi nhớ sống còn**: **Timeout KHÔNG có nghĩa là "thất bại"** — Timeout chỉ có nghĩa là *"tôi đợi quá lâu nên dừng chờ, và tôi không biết bên kia đã làm xong hay chưa"*.

### 4.3 Liên hệ trực tiếp tới Message Queue: Chuỗi Domino `Partial Failure → Idempotency`

Trước tiên, hiểu đơn giản **`Idempotency` (Tính lũy đẳng)** là gì:

> **Thực hiện 1 lần hay 10 lần thì kết quả cuối cùng vẫn y hệt như 1 lần.**
>
> - *Ví dụ CÓ Idempotency*: **Nút gọi thang máy** — bấm nút đi lên 10 lần liên tiếp thì cũng chỉ gọi đúng 1 chuyến thang máy, không gọi ra 10 cái.
> - *Ví dụ KHÔNG có Idempotency*: Lệnh *"Trừ 500k khỏi ví"* — chạy 2 lần sẽ mất 1 triệu.

Chuỗi nhân–quả nối từ **Partial Failure** sang **Idempotency** trong Message Queue:

```text
1. PARTIAL FAILURE  (Server B ĐÃ trừ 500k xong, nhưng mạng làm rớt đúng gói tin báo "OK" trả về)
         │
         ▼
2. TIMEOUT          (Server A đợi 5s không thấy "OK" → A không biết B đã trừ tiền hay chưa!)
         │
         ▼
3. RETRY            (Vì sợ mất đơn hàng, Server A phải TỰ GỬI LẠI lệnh "Trừ 500k" lần 2)
         │
         ▼
4. DUPLICATE        (Server B nhận lệnh lần 2 → nếu không phòng thủ sẽ TRỪ THÊM 500k NỮA!)
         │
         ▼
=> BẮT BUỘC PHẢI CÓ IDEMPOTENCY:
   Gắn mã duy nhất (vd: event_id / tx_id = #99).
   Khi B nhận lần 2, kiểm tra DB thấy #99 đã xử lý rồi → BỎ QUA, không trừ tiền lần 2!
```

- **Nếu không Retry** khi dính Timeout → nguy cơ **mất dữ liệu** (*At-most-once*).
- **Nếu có Retry + Idempotent Consumer** → vừa **không mất tin**, vừa **nhận trùng vẫn ra đúng 1 kết quả** (*At-least-once + Idempotency* — chuẩn vàng của mọi hệ thống Message Queue ngoài thực tế).

---

## 5. Tự Kiểm Chứng Nhanh Trên Máy (2 phút — PowerShell)

Bạn có thể thử ngay 2 lệnh sau trên Windows PowerShell để "nhìn thấy" tầng IP, Port và TCP Handshake:

```powershell
# 1. Kiểm tra tầng Internet (IP): máy có tới được google.com không?
ping google.com

# 2. Kiểm tra tầng Transport (TCP Handshake tới đúng Port 443 của HTTPS)
Test-NetConnection -ComputerName google.com -Port 443

# 3. Thử gõ nhầm 1 Port đang đóng trên máy bạn (5672 khi chưa bật RabbitMQ)
#    -> Thấy ngay lỗi kết nối TCP (Connect Fail / Refused)
Test-NetConnection -ComputerName localhost -Port 5672
```

---

## 6. Tự Kiểm Tra Hiểu Bài (Trả lời được 4 câu này là đạt!)

1. Tại sao đổi từ Wifi sang cáp quang mà code gửi tin nhắn của bạn không cần sửa?
2. `IP` và `Port` khác nhau thế nào? RabbitMQ (`5672`) và Kafka (`9092`) dùng giao thức nào ở tầng Transport?
3. Cùng chạy trên Persistent TCP, tại sao RabbitMQ/Kafka không dùng luôn `HTTP/1.1` mà cần giao thức riêng (`AMQP` / `Kafka Protocol`)?
4. Tại sao khi gặp **Read Timeout**, việc tự động gửi lại (*Retry*) lại có thể khiến khách hàng bị trừ tiền 2 lần nếu không cẩn thận?

---

## 7. Tài Liệu & Nguồn Dẫn Chứng Uy Tín (Canonical References)

### Sách & Bài viết kinh điển

1. **Martin Kleppmann** — *Designing Data-Intensive Applications (DDIA)*, O'Reilly Media — **Chương 8: "The Trouble with Distributed Systems"** (*Unreliable Networks, Timeouts and Unbounded Delays*).
2. **James F. Kurose & Keith W. Ross** — *Computer Networking: A Top-Down Approach* — **Chương 1** (*Protocol Layers & Encapsulation*) & **Chương 3** (*Transport Layer & TCP*).
3. **AWS Builders' Library (Marc Brooker)** — *Timeouts, retries, and backoff with jitter*: https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
4. **Peter Deutsch & James Gosling** — *Eight Fallacies of Distributed Computing* (Sun Microsystems).

### Chuẩn giao thức & Tài liệu chính thức (Official Docs / RFC)

5. **IETF RFC 1122** — *Requirements for Internet Hosts* (Định nghĩa chính thức mô hình 4 tầng TCP/IP): https://datatracker.ietf.org/doc/html/rfc1122
6. **IETF RFC 9112** — *HTTP/1.1* (Section 9.3 — Persistence): https://datatracker.ietf.org/doc/html/rfc9112
7. **IETF RFC 9293** — *Transmission Control Protocol (TCP)* (Chuẩn TCP hiện đại thay thế RFC 793): https://datatracker.ietf.org/doc/html/rfc9293
8. **MDN Web Docs** — *An overview of HTTP*: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
9. **RabbitMQ Official Docs** — *Connections & Heartbeats*: https://www.rabbitmq.com/docs/connections | https://www.rabbitmq.com/docs/heartbeats
10. **Apache Kafka Official Docs** — *Kafka Protocol Guide*: https://kafka.apache.org/protocol.html
