# Message Queue & Event-Driven Learning Roadmap

> Lộ trình học công nghệ **Message Queue & Event-Driven Architecture** theo hướng **không phụ thuộc ngôn ngữ lập trình** (áp dụng chung cho Node.js, Java, Go...).
> Học lần lượt từ **Chặng 0 → Chặng 5**, kết hợp dựng lab thực hành bằng Docker Compose.

---

## Chặng 0 — Nền Tảng Công Nghệ Trước Khi Học *(1–2 ngày)*

Hiểu rõ *tại sao* Message Queue tồn tại trước khi đụng vào công cụ:

- [X] **Mạng & Lỗi mạng (Networking & Partial Failure)** → Xem tài liệu: [`00-prerequisites/01-networking-and-timeout.md`](./00-prerequisites/01-networking-and-timeout.md)
  - Phân biệt mô hình giao tiếp tầng 4 (**HTTP Request–Response** vs **AMQP/Kafka Messaging**) và vòng đời kết nối tầng 3 (**Short-lived vs Long-lived/Persistent TCP**).
  - Hiểu bản chất của **Timeout**: không thể biết bên nhận chưa nhận được hay đã xử lý xong nhưng mất gói tin phản hồi.
- [X] **Đồng bộ vs Bất đồng bộ (Sync vs Async)** → Xem tài liệu: [`00-prerequisites/02-sync-async-and-backpressure.md`](./00-prerequisites/02-sync-async-and-backpressure.md)
  - Hiểu Tight Coupling, Cascading Failure và bài toán chênh lệch tốc độ (**Backpressure**).
- [ ] **Bộ nhớ & Lưu trữ (RAM vs Disk)**
  - Hiểu RAM vs Disk persistence; **Random I/O vs Sequential I/O (Append-only Log)** và OS Page Cache.
- [ ] **Serialization & Data Contract**
  - Dữ liệu truyền qua queue là chuỗi byte (`JSON`, `Protobuf`, `Avro`) và tính tương thích ngược (**Backward Compatibility**).
- [ ] **Database cơ bản cho Messaging** → Xem tài liệu: [`00-prerequisites/03-database-acid-unique-for-messaging.md`](./00-prerequisites/03-database-acid-unique-for-messaging.md)
  - Nắm khái niệm **ACID Transaction** và **Unique Constraint** (nền tảng cho Idempotency & Outbox).
- [ ] **Công cụ bắt buộc**: Cài **Docker Desktop** & biết dùng `docker compose up -d` / `down` / `logs`.

---

## Chặng 1 — Khái Niệm Cốt Lõi Của Message Queue *(1 ngày)*

- [ ] 4 thành phần cơ bản: `Producer` → `Broker` → `Queue / Topic` → `Consumer`.
- [ ] Phân biệt **Message Queue (Task Queue / Command)** vs **Event-Driven Architecture (Pub/Sub / Event)**.
- [ ] Hai mô hình giao tiếp: **Point-to-Point** (1 tin → 1 worker) vs **Pub/Sub** (1 sự kiện → nhiều service).
- [ ] Cơ chế **ACK / NACK** (Auto-ACK vs Manual-ACK) và lý do không dùng Auto-ACK cho nghiệp vụ quan trọng.
- [ ] Pull model vs Push model.

---

## Chặng 2 — Thực Hành RabbitMQ (Hiểu Sâu Bản Chất Queue) *(2–3 ngày)*

*Lý tưởng để thực hành đầu tiên vì trực quan, có Web Management UI (`localhost:15672`).*

- [ ] Kiến trúc **AMQP**: `Producer → Exchange → Binding → Queue → Consumer`.
- [ ] 4 loại Exchange: **Direct**, **Fanout**, **Topic**, **Headers**.
- [ ] **Competing Consumers & Fair Dispatch**: Cấu hình `prefetch` (QoS) + **Manual ACK**.
- [ ] **Durability**: `durable` queue + `persistent` message + Publisher Confirms (chống mất tin khi restart broker).
- [ ] **Retry & Dead Letter Exchange (DLX / DLQ)**: Xử lý tin lỗi (*Poison Pill*) mà không làm tắc queue chính.
- [ ] **Lab 1 (`labs/01-rabbitmq-basics/`)**: Dựng RabbitMQ bằng Docker, thử tắt nóng 1 consumer đang xử lý và quan sát DLQ trên Web UI.

---

## Chặng 3 — Apache Kafka (Distributed Event Streaming) *(4–5 ngày)*

*Chuyển tư duy từ Queue truyền thống sang **Distributed Append-only Commit Log**.*

- [ ] Kiến trúc lõi: **Broker**, **Topic**, **Partition**, **Offset**, **KRaft** (không còn ZooKeeper).
- [ ] **Partitioning & Ordering**: Hiểu vì sao thứ tự chỉ đảm bảo trong cùng 1 Partition (`Partition Key`) và bẫy **Hot Partition**.
- [ ] **Consumer Group & Rebalance**:
  - Quan hệ giữa số Partition và số Consumer trong cùng Group.
  - Eager vs `CooperativeStickyAssignor`, vai trò `max.poll.records` & `max.poll.interval.ms`.
- [ ] **Replication & Durability**: Leader/Follower, **ISR (In-Sync Replicas)**, `replication.factor >= 3`, `min.insync.replicas = 2`, `acks=all`, `enable.idempotence=true`.
- [ ] Tại sao Kafka cực nhanh: Sequential Disk I/O, OS Page Cache, Zero-copy (`sendfile`), Batching & Compression.
- [ ] **Lab 2 (`labs/02-kafka-basics/`)**: Dựng Kafka (KRaft) bằng Docker, tạo topic 2–3 partition, chạy nhiều consumer cùng/khác group và kiểm chứng ordering + rebalance.

---

## Chặng 4 — Các Bài Toán Production Kinh Điển *(3–4 ngày)*

*Phần phân biệt giữa người chỉ "biết dùng" và kỹ sư Backend làm hệ thống thật.*

- [ ] **Delivery Semantics**: Phân biệt **At-most-once**, **At-least-once**, **Exactly-once (EOS)** và giới hạn của Kafka EOS khi ghi ra DB bên ngoài.
- [ ] **Idempotent Consumer**: Dùng `event_id` + DB `UNIQUE` constraint (hoặc Redis) để nhận trùng 2 lần vẫn cho kết quả đúng 1 lần.
- [ ] **Dual Write & Transactional Outbox Pattern**: Ghi nghiệp vụ + bảng `outbox_events` trong cùng 1 DB transaction, relay sang Kafka bằng Polling (`SKIP LOCKED`) hoặc **CDC (Debezium)**.
- [ ] **Non-blocking Retry & DLQ Strategy**: Tách lỗi tạm thời (network/DB timeout → Retry Topic có backoff) và lỗi hỏng dữ liệu (Poison Pill → DLQ + Alert).
- [ ] **So sánh tổng hợp công nghệ**: Khi nào chọn **RabbitMQ**, khi nào chọn **Kafka**, và hiểu thêm vai trò của **JMS** trong hệ thống Enterprise Java.
- [ ] **Lab 3 (`labs/03-outbox-idempotency/`)**: Mô phỏng gửi trùng message + crash consumer giữa chừng và chứng minh không mất, không xử lý trùng.

---

## Chặng 5 — Mở Rộng & Hệ Thống Real-Time *(1–2 ngày)*

- [ ] **WebSocket / SSE kết hợp Pub/Sub**: Cách scale ngang hệ thống Chat / Notification nhiều server bằng Redis Pub/Sub hoặc Message Broker ở giữa.
- [ ] **Monitoring & vận hành**: Theo dõi **Consumer Lag**, DLQ depth, Throughput và đặt cảnh báo trước khi hàng đợi phình quá tải.
- [ ] **Tự kiểm tra tổng kết**: Có thể tự vẽ sơ đồ và giải thích mạch lạc các bài toán: *Dual Write*, *Duplicate Delivery*, *Poison Pill*, *Ordering & Partition Scaling*, *Kafka vs RabbitMQ*.
