# 03. Database Cơ Bản Cho Messaging: ACID Transaction & Unique Constraint

> **Thuộc**: [Chặng 0 — `ROADMAP.md`](../ROADMAP.md)
> **Mục tiêu**: Nắm chắc **Transaction (ACID)** và **Unique Constraint** ở mức bản chất để sau này giải được 2 bài toán khó nhất của Message Queue: **Chống xử lý trùng (Idempotent Consumer)** và **Chống lệch dữ liệu DB–Queue (Transactional Outbox)**.
> **Nguồn kiến thức chính**: *PostgreSQL Official Documentation* (Section 3.4 & Section 5.4) và *Designing Data-Intensive Applications (DDIA)* — **Martin Kleppmann** (Chapter 7: Transactions).

---

## 1. `Transaction` & Tính `ACID` Là Gì?

### Trích dẫn 1 — Bản chất của Database Transaction
*Nguồn: **PostgreSQL Official Documentation** — Section 3.4 (Transactions)*

1. **Nguyên văn**:
   > "Transactions are a fundamental concept of all database systems. The essential point of a transaction is that it bundles multiple steps into a single, all-or-nothing operation."
2. **Dịch nghĩa**:
   > "Giao dịch (Transaction) là một khái niệm nền tảng của mọi hệ quản trị cơ sở dữ liệu. Điểm cốt lõi của một transaction là nó gom nhiều bước lại thành một thao tác duy nhất theo nguyên tắc 'được ăn cả, ngã về không' (all-or-nothing)."
3. **Giải thích & Ví dụ**:
   - Ví dụ chuyển 500k từ ví A sang ví B gồm 2 câu lệnh SQL: (1) Trừ 500k của A, (2) Cộng 500k cho B.
   - Nếu gom cả 2 vào 1 `Transaction` (`BEGIN` ... `COMMIT`):
     - Cả 2 cùng xong → lưu chính thức (`COMMIT`).
     - Bước 2 bị lỗi hoặc mất điện giữa chừng → bước 1 tự động bị hoàn tác (`ROLLBACK`), tiền không biến mất vô cớ!

### Trích dẫn 2 — Chữ `A` (Atomicity) trong `ACID` dưới góc nhìn của Martin Kleppmann
*Nguồn: **Martin Kleppmann** — Designing Data-Intensive Applications (DDIA), **Chapter 7** (Transactions)*

1. **Nguyên văn**:
   > "If a transaction's writes are grouped together into an atomic unit, that means you can either successfully run all of them, or if an error occurs, the transaction is aborted and any writes made so far are discarded."
2. **Dịch nghĩa**:
   > "Nếu các thao tác ghi của một transaction được gom lại thành một đơn vị nguyên tử (atomic unit), điều đó có nghĩa là bạn hoặc chạy thành công tất cả chúng, hoặc nếu có lỗi xảy ra, transaction sẽ bị hủy bỏ (aborted) và mọi thao tác ghi đã thực hiện trước đó sẽ bị xóa sạch."
3. **Giải thích ngắn gọn 4 chữ `ACID`**:
   - **A — Atomicity** *(Tính nguyên tử / hủy bỏ sạch)*: Hoặc chạy hết 100%, hoặc lỗi giữa chừng thì hủy sạch như chưa từng chạy (Kleppmann gọi dễ hiểu hơn là **Abortability** — khả năng hủy sạch để yên tâm Retry!).
   - **C — Consistency** *(Tính nhất quán)*: Dữ liệu sau transaction luôn thỏa mãn mọi luật lệ bạn đặt ra (vd: số dư >= 0, không trùng Unique Key).
   - **I — Isolation** *(Tính cô lập)*: Hai transaction chạy song song không nhìn thấy dữ liệu dang dở của nhau.
   - **D — Durability** *(Tính bền vững)*: Một khi DB đã báo `COMMIT` thành công thì dù 1 giây sau server cúp điện, dữ liệu vẫn còn nguyên trên ổ đĩa (nhờ Write-Ahead Log).

---

## 2. `Unique Constraint` (Ràng Buộc Duy Nhất) Là Gì?

*Nguồn: **PostgreSQL Official Documentation** — Section 5.4 (Constraints — Unique Constraints)*

1. **Nguyên văn**:
   > "Unique constraints ensure that the data contained in a column, or a group of columns, is unique among all the rows in the table."
2. **Dịch nghĩa**:
   > "Ràng buộc duy nhất (Unique constraint) đảm bảo rằng dữ liệu nằm trong một cột, hoặc một nhóm cột, là duy nhất trong tất cả các dòng của bảng."
3. **Giải thích & Ví dụ**:
   - Nếu cột `event_id` được gắn `UNIQUE`, Database sẽ đóng vai **người gác cổng tuyệt đối nghiêm khắc**:
     - Gửi `event_id = 'evt-99'` lần 1 → `INSERT` **thành công**.
     - Gửi `event_id = 'evt-99'` lần 2 (kể cả **2 Consumer chạy song song cùng 1 mili-giây!**) → Database lập tức **từ chối** bằng lỗi `Duplicate Key` (mã lỗi `23505` trong PostgreSQL).
   - *Tại sao không dùng lệnh `SELECT` kiểm tra bằng code `if (!exists)` là đủ?*
     → Vì nếu 2 Consumer nhận trùng tin `evt-99` ở **cùng 1 mili-giây**, cả hai cùng `SELECT` thấy *"chưa có"* rồi cả hai cùng trừ tiền → **Race Condition!** Chỉ có `UNIQUE Constraint` ở tầng Database mới chặn được 100% ở mức song song!

---

## 3. Tóm Lại: Học 2 Thứ Này ĐỂ LÀM 2 Việc Sống Còn Nào Khi Code Message Queue?

### Việc 1 — Chống trừ tiền 2 lần khi nhận tin trùng (`Idempotent Consumer`)
Khi Consumer nhận được tin nhắn `{ event_id: "evt-99", user_id: 1, amount: 500000 }` từ RabbitMQ/Kafka, bạn gom **2 lệnh vào chung 1 ACID Transaction**:

```sql
BEGIN;
  -- Bước 1: Ghi dấu event_id vào bảng có cột event_id là UNIQUE
  -- Nếu tin nhắn này là bản TRÙNG -> DB lập tức báo lỗi Duplicate Key -> ROLLBACK, KHÔNG chạy bước 2!
  INSERT INTO processed_events (event_id) VALUES ('evt-99');

  -- Bước 2: Thực hiện nghiệp vụ thật (trừ 500k)
  UPDATE wallets SET balance = balance - 500000 WHERE user_id = 1;
COMMIT;
```
→ Nhờ **`UNIQUE Constraint` + `Atomicity`**: Tin nhắn `evt-99` có bị mạng gửi lặp 5 lần hay 2 worker nhận cùng lúc 1 mili-giây, khách cũng **chỉ bị trừ đúng 1 lần 500k**, không bao giờ sai!

### Việc 2 — Chống lệch dữ liệu giữa Database và Message Queue (`Transactional Outbox`)
Khi tạo đơn hàng, nếu bạn viết tách rời `db.save(order)` rồi gọi `mq.publish(event)` → app crash ở giữa sẽ làm **DB có đơn hàng nhưng Queue không có tin nhắn** (bài toán *Dual Write*).

Cách giải bằng **ACID Atomicity**:
```sql
BEGIN;
  -- Bước 1: Lưu đơn hàng thật
  INSERT INTO orders (id, user_id, total) VALUES (99, 1, 500000);

  -- Bước 2: Lưu luôn tin nhắn cần gửi vào bảng outbox TRONG CÙNG 1 TRANSACTION
  INSERT INTO outbox_events (id, topic, payload) VALUES ('evt-99', 'order.created', '{"orderId":99}');
COMMIT;
```
→ Hoặc **cả đơn hàng + tin nhắn đều được lưu**, hoặc **cả 2 cùng hủy sạch** — không bao giờ bị lệch! Sau đó một tiến trình nền chỉ việc đọc bảng `outbox_events` đẩy lên RabbitMQ/Kafka.

---

## 4. Tự Kiểm Tra Hiểu Bài (Trả lời được 3 câu này là xong Chặng 0!)
1. Tại sao chỉ kiểm tra bằng code `if (chuaTonTai) { truTien(); }` lại **vẫn có thể trừ tiền 2 lần** khi 2 Consumer nhận tin trùng cùng 1 mili-giây? `UNIQUE Constraint` giải quyết chuyện đó thế nào?
2. Trong ví dụ `Idempotent Consumer` ở Mục 3, tại sao phải bọc cả `INSERT INTO processed_events` và `UPDATE wallets` vào **cùng 1 Transaction (`BEGIN ... COMMIT`)** mà không tách làm 2 lệnh riêng?
3. Chữ **`A` (Atomicity)** giúp giải quyết lỗi "lưu đơn vào DB xong thì crash trước khi kịp gửi sang Queue" như thế nào?

---

## 5. Tài Liệu & Nguồn Dẫn Chứng Uy Tín (Canonical References)
1. **PostgreSQL Official Documentation** — *Section 3.4: Transactions*: https://www.postgresql.org/docs/current/tutorial-transactions.html
2. **PostgreSQL Official Documentation** — *Section 5.4: Constraints (Unique Constraints)*: https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS
3. **Martin Kleppmann** — *Designing Data-Intensive Applications (DDIA)*, O'Reilly Media — **Chapter 7: Transactions** (*The Meaning of ACID — Atomicity*).
