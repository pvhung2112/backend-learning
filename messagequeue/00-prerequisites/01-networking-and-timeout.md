# 01. Mô Hình Mạng (TCP/IP), Persistent Connection & Bản Chất Timeout

> **Thuộc**: [Chặng 0 — `ROADMAP.md`](../ROADMAP.md)
> **Mục tiêu**: Hiểu rõ luồng đi của dữ liệu qua mạng ở mức **Backend Engineer**, vì sao Message Queue dùng TCP Persistent Connection và vì sao Timeout sinh ra bài toán Duplicate/Idempotency.
> **Nguồn kiến thức chính**: Tổng hợp từ *Computer Networking: A Top-Down Approach* (Kurose & Ross), *Designing Data-Intensive Applications* (Martin Kleppmann — Chương 8), chuẩn **IETF RFC 1122 / RFC 9293**, **AWS Builders' Library**, và tài liệu chính thức của **RabbitMQ & Apache Kafka**.

---

## 1. Tại sao cần Mô hình phân tầng mạng (TCP/IP & OSI)?

Khi 2 máy tính nói chuyện với nhau qua Internet, có quá nhiều việc phải làm cùng lúc (định dạng tin nhắn, kiểm tra mất gói, tìm đường đi giữa hàng triệu router, phát sóng Wifi/cáp quang).

Người ta **chia thành các tầng độc lập** để **mỗi tầng chỉ lo đúng 1 việc** 
- Đổi từ Wifi sang 4G/Cáp quang (Tầng 1) → code Backend ở Tầng 4 **không phải sửa 1 dòng nào**.
- Đổi từ HTTP sang AMQP/Kafka (Tầng 4) → TCP/IP ở Tầng 2–3 **vẫn chạy y nguyên**.

### So sánh nhanh TCP/IP (4 tầng thực tế — IETF RFC 1122) vs OSI (7 tầng lý thuyết — ISO/IEC 7498)

| Tầng TCP/IP | Tương ứng OSI | Vai trò chính | Giao thức tiêu biểu (*Network Protocol*) |
| :--- | :--- | :--- | :--- |
| **4. Application** | Tầng 5–7 (Session, Presentation, Application) | Quy ước **ngôn ngữ / cấu trúc dữ liệu** giữa 2 ứng dụng | `HTTP/HTTPS`, `AMQP` (RabbitMQ), `Kafka Protocol`, `WebSocket`, `gRPC` |
| **3. Transport** | Tầng 4 (Transport) | Giao nhận giữa **2 tiến trình (qua Port)**; đảm bảo tin cậy hoặc tốc độ | `TCP` (bắt tay, không mất gói, đúng thứ tự) / `UDP` (bắn nhanh, kệ mất) |
| **2. Internet** | Tầng 3 (Network) | Định danh máy chủ (**IP**) và tìm đường đi qua các router | `IP` (IPv4 / IPv6) |
| **1. Network Access** | Tầng 1–2 (Physical, Data Link) | Truyền tín hiệu điện / sóng / ánh sáng trên phần cứng | `Ethernet`, `Wi-Fi` |

> **Cách nhớ thực tế cho Backend**:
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

## 3. HTTP Request–Response vs TCP Persistent Connection (Message Queue)

Cả hai đều chạy trên nền **TCP**, nhưng khác nhau hoàn toàn ở cách vận hành:

| Tiêu chí | HTTP Request–Response (REST API) | TCP Persistent Connection (RabbitMQ / Kafka) |
| :--- | :--- | :--- |
| **Kiểu giao tiếp** | Hỏi 1 câu → Đáp 1 câu (Client luôn phải chủ động hỏi) | Đường ống mở liên tục 24/7, truyền 2 chiều song song |
| **Server chủ động đẩy tin?** | Không (Client phải tự hỏi lặp lại — *polling*) | **Có** (RabbitMQ đẩy ngay tin mới xuống Consumer) |
| **Chi phí gói tin** | Header text dài lặp đi lặp lại mỗi request | Frame nhị phân (binary) siêu gọn, tối ưu throughput |
| **Giữ kết nối sống** | Đóng sau khi xong (hoặc idle timeout với Keep-Alive) | Gửi gói **Heartbeat** định kỳ để phát hiện đứt mạng sớm |

---

## 4. Bản Chất Của Timeout & Partial Failure (Cực Quan Trọng Cho Message Queue!)

> **Trích dẫn kinh điển**: Trong *Fallacies of Distributed Computing* (Peter Deutsch & James Gosling — Sun Microsystems), sai lầm số 1 của lập trình viên là tin rằng **"The network is reliable" (Mạng luôn ổn định)**.
> Trong cuốn **"Kinh thánh" Distributed Systems** — *Designing Data-Intensive Applications (DDIA)*, Chương 8 (*The Trouble with Distributed Systems*), **Martin Kleppmann** chỉ ra rằng khi không nhận được phản hồi qua mạng bất đồng bộ, bên gửi **không bao giờ phân biệt chắc chắn** được giữa mất gói gửi đi, bên nhận xử lý chậm, hay mất gói phản hồi về.

Cần phân biệt rõ **2 loại Timeout**:

1. **Connect Timeout (Tầng TCP — lúc bắt tay 3 bước)**:
   - Không nối được tới `(IP, Port)` (server tắt, sai firewall, đứt mạng).
   - **An toàn**: Chắc chắn 100% bên nhận **chưa nhận được lệnh** → thử lại thoải mái.

2. **Read / Response Timeout (Tầng Application — sau khi ĐÃ gửi dữ liệu đi)**:
   - Bên gửi đã đẩy gói tin qua đường ống TCP, ngồi chờ 5 giây không thấy hồi âm!

```text
[Producer / Client] ───(1) Gửi: "Tạo đơn #99"───▶ [Broker / Server]
                                                          │
                                                   (2) ĐÃ LƯU XONG!
                                                          │
[Producer / Client] ◀── ❌ Mất mạng / Timeout ──── (3) Trả về "ACK / OK"
```

Khi dính **Read Timeout**, bên gửi rơi vào trạng thái **bất định (Partial Failure)** — không thể phân biệt giữa 3 khả năng:
1. Gói tin bị mất trên đường đi *(Server chưa nhận)*.
2. Server đã nhận nhưng đang xử lý chậm quá 5 giây.
3. **Server ĐÃ XỬ LÝ XONG**, nhưng gói tin báo thành công bị mất trên đường về!

### Liên hệ trực tiếp tới Message Queue
- Nếu Producer/Consumer thấy Timeout mà **không Retry** → nguy cơ **mất dữ liệu** (*At-most-once*).
- Nếu **Retry** → khi rơi vào khả năng (3), hệ thống sẽ sinh ra **tin nhắn trùng lặp (Duplicate)** (*At-least-once*).
- **Kết luận sống còn**: Mọi hệ thống dùng Message Queue chuyên nghiệp đều chấp nhận *có thể gửi trùng*, và xử lý triệt để bằng **Idempotent Consumer** (nhận trùng `event_id` 2 lần vẫn chỉ thực thi nghiệp vụ đúng 1 lần).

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

## 6. Tự Kiểm Tra Hiểu Bài (Trả lời được 3 câu này là đạt!)
1. Tại sao đổi từ Wifi sang cáp quang mà code gửi tin nhắn của bạn không cần sửa?
2. `IP` và `Port` khác nhau thế nào? RabbitMQ (`5672`) và Kafka (`9092`) dùng giao thức nào ở tầng Transport?
3. Tại sao khi gặp **Read Timeout**, việc tự động gửi lại (*Retry*) lại có thể khiến khách hàng bị trừ tiền 2 lần nếu không cẩn thận?

---

## 7. Tài Liệu & Nguồn Dẫn Chứng Uy Tín (Canonical References)

### Sách & Bài viết kinh điển
1. **Martin Kleppmann** — *Designing Data-Intensive Applications (DDIA)*, O'Reilly Media — **Chương 8: "The Trouble with Distributed Systems"** (*Unreliable Networks, Timeouts and Unbounded Delays*).
2. **James F. Kurose & Keith W. Ross** — *Computer Networking: A Top-Down Approach* — **Chương 1** (*Protocol Layers & Encapsulation*) & **Chương 3** (*Transport Layer & TCP*).
3. **AWS Builders' Library (Marc Brooker)** — *Timeouts, retries, and backoff with jitter*: https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
4. **Peter Deutsch & James Gosling** — *Eight Fallacies of Distributed Computing* (Sun Microsystems).

### Chuẩn giao thức & Tài liệu chính thức (Official Docs / RFC)
5. **IETF RFC 1122** — *Requirements for Internet Hosts* (Định nghĩa chính thức mô hình 4 tầng TCP/IP): https://datatracker.ietf.org/doc/html/rfc1122
6. **IETF RFC 9293** — *Transmission Control Protocol (TCP)* (Chuẩn TCP hiện đại thay thế RFC 793): https://datatracker.ietf.org/doc/html/rfc9293
7. **MDN Web Docs** — *An overview of HTTP*: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
8. **RabbitMQ Official Docs** — *Connections & Heartbeats*: https://www.rabbitmq.com/docs/connections | https://www.rabbitmq.com/docs/heartbeats
9. **Apache Kafka Official Docs** — *Kafka Protocol Guide*: https://kafka.apache.org/protocol.html
