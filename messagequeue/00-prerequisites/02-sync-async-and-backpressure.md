# 02. Đồng Bộ vs Bất Đồng Bộ, Tight Coupling, Cascading Failure & Backpressure

> **Thuộc**: [Chặng 0 — `ROADMAP.md`](../ROADMAP.md)
> **Mục tiêu**: Hiểu rõ vì sao gọi đồng bộ trực tiếp giữa các service dễ làm sập dây chuyền hệ thống (*Tight/Temporal Coupling* → *Cascading Failure*), và cách xử lý chênh lệch tốc độ giữa đầu gửi–đầu nhận (*Buffering* & *Backpressure*).
> **Nguồn kiến thức chính**: *Enterprise Integration Patterns* (Gregor Hohpe & Bobby Woolf), *Building Microservices* (Sam Newman), *Release It!* (Michael T. Nygard), *Designing Data-Intensive Applications* (Martin Kleppmann — Chương 11), và *The Reactive Manifesto*.

---

## 1. Đồng Bộ (Sync) vs Bất Đồng Bộ (Async) & `Tight / Temporal Coupling`

### 1.1 Bản chất khác biệt
- **Đồng bộ (Synchronous — Sync)**: Bên gửi gọi xong phải **đứng chờ (block)** tới khi bên nhận xử lý xong và trả kết quả về rồi mới làm tiếp việc khác. *(Ví dụ đời thường: **Gọi điện thoại** — cả 2 người phải nhấc máy cùng một lúc.)*
- **Bất đồng bộ (Asynchronous — Async)**: Bên gửi đẩy yêu cầu qua một kênh trung gian (Message Queue) rồi **đi làm việc khác ngay**, không cần chờ bên nhận xử lý xong ngay lập tức. *(Ví dụ đời thường: **Nhắn Zalo / Gửi thư** — người nhận đang bận hay tắt máy thì lúc khác mở lên đọc vẫn được.)*

### 1.2 `Temporal Coupling` (Phụ thuộc chặt về thời gian)
Theo **Gregor Hohpe** (*Enterprise Integration Patterns*) và **Sam Newman** (*Building Microservices*), giao tiếp đồng bộ tạo ra **Temporal Coupling** — tức là **cả bên gửi lẫn bên nhận bắt buộc phải đang sống và hoạt động cùng một thời điểm** thì thao tác mới thành công.

```text
[Synchronous — Tight / Temporal Coupling]
Client ──▶ OrderService ──(chờ 200ms)──▶ InventoryService ──(chờ 3s)──▶ EmailService
  ▲                                                                           │
  └───────────────────── Tổng thời gian chờ = 3.2s; Email chết = Order chết! ──┘

[Asynchronous — Loose / Temporal Decoupling với Message Queue]
Client ──▶ OrderService ──▶ [Message Queue] ──▶ EmailService (xử lý khi sẵn sàng)
  ▲              │
  └── Trả OK sau 50ms! Email chết 10 phút → khách vẫn đặt hàng bình thường!
```

> **Lưu ý quan trọng — Chọn sai chiều Sync/Async sẽ ra sao?**
> - **Dùng Async (Queue) cho việc cần kết quả ngay** *(vd: Đăng nhập, Xem số dư)*: FE nhận câu trả lời cụt lủn *"Đã tiếp nhận"* mà chưa có Token/dữ liệu → phải chế Polling/WebSocket hỏi lại, code phức tạp gấp 10 lần và nếu Queue nghẽn thì khách phải đứng chờ rất lâu.
> - **Dùng Sync (chờ xong hết) cho việc hậu xử lý nặng** *(vd: Gửi Email, Xuất PDF, Cộng điểm)*: Khách phải đợi 5–6 giây, dễ sập dây chuyền khi dịch vụ phụ chết, và dễ tràn RAM/Thread lúc Flash Sale.
> - **Mẹo 1 câu**: Nếu trả về màn hình *"Đã tiếp nhận, hệ thống đang xử lý ngầm"* mà user vẫn đi tiếp được → dùng **Async (Message Queue)**; ngược lại → dùng **Sync**.

### 1.3 Cảnh báo dễ nhầm: `async/await` (Tầng Code) ≠ `Async Messaging` (Tầng Kiến Trúc)

| Tầng | Từ "Async" nghĩa là gì? | FE / Bên gọi có đứng chờ kết quả không? |
| :--- | :--- | :---: |
| **Tầng Code** (`async/await` trong Node.js, Non-blocking I/O) | Không khóa Event Loop / Thread của server trong lúc chờ DB/HTTP trả lời | **CÓ** — FE vẫn chờ nhận JSON ngay trong cùng HTTP request đó (về mặt kiến trúc vẫn là **giao tiếp Sync**!) |
| **Tầng Kiến Trúc** (Message Queue: RabbitMQ / Kafka) | Đẩy tin vào hàng đợi rồi trả `OK` ngay (*Temporal Decoupling*) | **KHÔNG** — việc nặng để Consumer xử lý ngầm phía sau |

---

## 2. `Cascading Failure` (Sập Dây Chuyền)

*Nguồn: **Michael T. Nygard** — Release It! Design and Deploy Production-Ready Software*

1. **Nguyên văn**:
   > "A cascading failure occurs when a crack in one layer triggers a crack in a calling layer."
2. **Dịch nghĩa**:
   > "Một sự cố sập dây chuyền xảy ra khi một vết nứt ở một tầng kích hoạt một vết nứt ở tầng đang gọi nó."
3. **Giải thích & Ví dụ thực tế**:
   - **Hình ảnh "vết nứt nhảy tầng"**:
     1. Giả sử `EmailService` (tầng dưới) bị lỗi chậm 30 giây (*vết nứt 1*).
     2. `OrderService` (tầng gọi nó) gọi đồng bộ sang `EmailService` mà không có timeout chặt hoặc hàng đợi đệm → toàn bộ 200 luồng (thread) của `OrderService` đứng treo chờ `EmailService` → `OrderService` hết sạch thread, không nhận thêm được request nào nữa (*vết nứt nhảy lên tầng 2!*).
     3. `API Gateway` gọi `OrderService` cũng treo theo (*vết nứt nhảy lên tầng 3!*) → chỉ vì hỏng 1 dịch vụ phụ (Gửi Email) mà **sập toàn bộ hệ thống bán hàng**!
   - **Message Queue giúp chặn đứng sập dây chuyền thế nào?**
     - Bằng cách đặt **Message Queue** chen vào giữa `OrderService` và `EmailService`: `EmailService` có sập hay chậm 30 phút thì tin nhắn chỉ nằm yên chờ trong Queue, **`OrderService` không hề bị treo luồng**!
     - *(Với các lời gọi Sync bắt buộc không bỏ được, Michael Nygard khuyến nghị dùng bộ 3 bảo vệ: **Timeout**, **Circuit Breaker**, và **Bulkhead**.)*

---

## 3. Bài Toán Chênh Lệch Tốc Độ & `Backpressure` (Áp Suất Ngược)

Giả sử trong đợt Flash Sale / iPhone Pre-order:
- **Producer** (API Đặt hàng) bắn ra **10,000 tin nhắn / giây**.
- **Consumer** (Worker ghi vào Database) chỉ xử lý tối đa **1,000 tin nhắn / giây**.

Theo **Martin Kleppmann** (*Designing Data-Intensive Applications*, **Chapter 11: Stream Processing**), khi đầu gửi nhanh hơn đầu nhận, mọi hệ thống chỉ có đúng **3 lựa chọn**:

| Chiến lược | Cách làm | Ưu điểm | Nhược điểm / Giới hạn |
| :--- | :--- | :--- | :--- |
| **1. Drop (Vứt bỏ bớt)** | Quá tải thì hủy luôn tin thừa | Bảo vệ hệ thống không bao giờ sập | **Mất dữ liệu** (chỉ chấp nhận được cho log/metrics, cấm dùng cho đơn hàng/tiền!) |
| **2. Buffer (Đệm vào Queue)** | Đổ phần dư 9,000 tin/s vào **Message Queue** để Consumer xử lý dần (*Load Leveling*) | Hấp thụ cực tốt các **đợt tăng tải đột biến ngắn hạn (spike)** mà không mất tin | Nếu tốc độ gửi > tốc độ nhận **kéo dài mãi**, hàng đợi cũng sẽ **đầy tràn RAM/ổ đĩa** rồi sập! |
| **3. Backpressure (Áp suất ngược)** | Đầu nhận báo ngược lên đầu gửi: *"Tao đang quá tải, gửi chậm lại!"* | Giữ hệ thống ổn định bền vững, không mất tin, không tràn RAM | Cần cơ chế phản hồi ngược hoặc giới hạn ở biên (*Rate Limiting / `429 Too Many Requests`*) |

### Định nghĩa chuẩn về `Backpressure`
*Nguồn: **The Reactive Manifesto** (Glossary — Back-Pressure; tác giả: Jonas Bonér, Dave Farley, Roland Kuhn, Martin Thompson)*

1. **Nguyên văn**:
   > "When one component is struggling to keep-up, the system as a whole needs to respond in a sensible way. It is unacceptable for the component under stress to fail catastrophically or to drop messages in an uncontrolled fashion. Since it can't cope and it can't fail it should communicate the fact that it is under stress to upstream components and so get them to reduce the load. This back-pressure is an important feedback mechanism that allows systems to gracefully respond to load rather than collapse under it."
2. **Dịch nghĩa**:
   > "Khi một thành phần đang chật vật để theo kịp tải, cả hệ thống cần phản ứng một cách hợp lý. Không thể chấp nhận việc thành phần bị quá tải sụp đổ thảm khốc hoặc đánh rơi tin nhắn một cách mất kiểm soát. Vì nó không thể gánh nổi và cũng không được phép sập, nó cần thông báo tình trạng quá tải đó ngược về các thành phần phía trên (upstream) để yêu cầu chúng giảm tải xuống. Cơ chế áp suất ngược (back-pressure) này là một vòng phản hồi quan trọng giúp hệ thống thích ứng êm ái với tải thay vì sụp đổ dưới sức ép của nó."
3. **Giải thích & Ví dụ thực tế**:
   - **Ví dụ đời thường**: Trong quán phở, khách gọi 50 bát/phút nhưng bếp chỉ nấu được 10 bát/phút.
     - *Không có Backpressure*: Nhân viên bàn cứ nhét mãi hóa đơn vào bếp → bếp loạn, cháy nồi, khách đợi 2 tiếng bỏ về hết (**Sập hệ thống**).
     - *Có Buffer (Message Queue)*: Đặt 1 bảng ghim tối đa 30 hóa đơn (xử lý được giờ cao điểm ngắn).
     - *Có Backpressure*: Khi bảng ghim đầy 30 đơn, bếp báo ngược ra quầy lễ tân: *"Đang full, tạm ngừng nhận thêm khách 10 phút!"* (**Feedback ngược lên Upstream**).
   - **Ứng dụng sống còn trong code Message Queue (Tại sao PHẢI biết Backpressure?)**:
     - *Tình huống thật*: Giả sử `EmailService` tắt bảo trì 30 phút → RabbitMQ dồn lại **100,000 tin nhắn**. Lúc bạn bật `EmailService` lên lại:
       - **Không có Backpressure**: RabbitMQ dội 1 phát cả 100,000 tin vào RAM của `EmailService` trong 1 giây → **tràn RAM (`OutOfMemoryError`) và sập vòng lặp không dậy nổi**!
       - **Có Backpressure**:
         - Ở **RabbitMQ**: Thêm đúng 1 dòng cấu hình **`prefetch = 10`** → Broker chỉ gửi tối đa 10 tin chưa ACK; Consumer xử lý xong gửi `ACK` thì Broker mới đẩy tiếp → gặm êm ru 100,000 tin mà không sập RAM.
         - Ở **Kafka**: Dùng sẵn mô hình **Pull** (`poll()` + **`max.poll.records = 50`**) → Consumer tự thò tay kéo đúng số lượng nó xử lý nổi, không bị Broker nhồi chết.

---

## 4. Tóm Lại: Học Bài Này ĐỂ LÀM 3 Việc Gì Khi Viết Code?
1. **Tách API cho nhanh (`Sync vs Async`)**: Giữ phần cốt lõi chạy Sync, ném phần hậu xử lý nặng (Email, PDF, Analytics) sang Message Queue để API phản hồi trong vài chục ms.
2. **Chống sập dây chuyền (`Cascading Failure`)**: Ngăn cách dịch vụ chính và dịch vụ phụ bằng Message Queue để dịch vụ phụ có chết thì hệ thống chính vẫn sống.
3. **Bảo vệ Consumer khỏi tràn RAM (`Backpressure`)**: Luôn cấu hình **`prefetch`** (RabbitMQ) hoặc **`max.poll.records`** (Kafka) để Broker không dội hàng trăm nghìn tin tồn kho làm sập Consumer.

---

## 5. Tự Kiểm Tra Hiểu Bài (Trả lời được 4 câu này là đạt!)
1. `async/await` khi đọc DB trong Node.js khác gì với `Async Messaging` qua Message Queue?
2. Giải thích bằng ví dụ cách 1 dịch vụ phụ (như Gửi Email) có thể gây ra `Cascading Failure` làm sập dịch vụ Đặt Hàng chính.
3. Khi Producer gửi 10,000 msg/s nhưng Consumer chỉ xử lý được 1,000 msg/s, **chỉ thêm Message Queue làm Buffer có giải quyết được mãi mãi không?** Tại sao?
4. Nếu Queue đang tồn 100,000 tin nhắn và bạn bật Consumer lên mà **quên đặt `prefetch` (RabbitMQ)** thì chuyện gì xảy ra?

---

## 6. Tài Liệu & Nguồn Dẫn Chứng Uy Tín (Canonical References)
1. **Gregor Hohpe & Bobby Woolf** — *Enterprise Integration Patterns* (Addison-Wesley): https://www.enterpriseintegrationpatterns.com/
2. **Sam Newman** — *Building Microservices* (O'Reilly Media) — *Temporal Coupling & Asynchronous Communication*.
3. **Michael T. Nygard** — *Release It! Design and Deploy Production-Ready Software* (Pragmatic Bookshelf) — *Stability Antipatterns: Cascading Failures*.
4. **Martin Kleppmann** — *Designing Data-Intensive Applications (DDIA)* (O'Reilly Media) — **Chapter 11: Stream Processing** (*Messaging Systems & Backpressure*).
5. **The Reactive Manifesto** — *Glossary: Back-Pressure*: https://www.reactivemanifesto.org/glossary#Back-Pressure
