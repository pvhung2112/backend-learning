# Java Backend Roadmap — Chuẩn Fresher → Junior (16 Tuần)

> **Mục tiêu đầu ra**: Không dừng ở mức Intern làm CRUD cơ bản — hoàn thành lộ trình này bạn đạt **chuẩn Fresher vững → Junior Java Backend**, đủ năng lực làm Đồ án tốt nghiệp chất lượng cao và phỏng vấn các vị trí Fresher / Graduate Program / Junior.
>
> **Phân cấp rõ ràng trong từng chặng**:
>
> - **`[FRESHER]`**: Kiến thức **bắt buộc** để code được sản phẩm sạch, đúng chuẩn doanh nghiệp và qua vòng phỏng vấn Fresher/Intern.
> - **`[JUNIOR]`**: Kiến thức **đào sâu bản chất & tối ưu production** (internals, chống lỗi ngầm, hiệu năng, testing thật) — yếu tố giúp bạn vượt trội 85% ứng viên mới ra trường.

---

## Lịch Chia Giờ Hàng Ngày (Tổng ~3.5 giờ/ngày, 6 ngày/tuần)

| Khung giờ / ngày      | Mảng học                                                           | Cách làm để không bị quá tải                                                                                                                                    |
| :---------------------- | :------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **60 phút**      | **Tiếng Anh (TOEIC)**                                         | Cố định mỗi ngày (từ vựng + ngữ pháp + nghe ETS)                                                                                                               |
| **35–45 phút**  | **DSA mức thực dụng *(code bằng Java)***                 | Chỉ tập trung **6 dạng nền tảng**: Array/String, HashMap/Set, Two Pointers/Sliding Window, Stack/Queue, Binary Search, Tree/BFS/DFS cơ bản (~1 bài/ngày) |
| **1.5 – 2 giờ** | **Trục chính: Java Backend** *(theo 5 Chặng bên dưới)* | Tập trung đúng 1 chặng mỗi giai đoạn + tự tay code kiểm chứng                                                                                                 |

---

## Chặng 1 — Java Core (Java 17 / 21 LTS), Collections & Đa Luồng *(Tuần 1–3)*

### Mức `[FRESHER]` — Nền tảng bắt buộc

- [ ] **Kiến trúc Java cơ bản**: JDK vs JRE vs JVM; quy trình biên dịch `.java → .class (bytecode) → chạy trên JVM`.
- [ ] **Bộ nhớ & Biến**: Stack vs Heap; Primitive (`int`, `long`, `boolean`) vs Reference (Object); phân biệt **`==` vs `.equals()`**; String Pool (`String` vs `StringBuilder`).
- [ ] **OOP chuẩn chỉnh**: Encapsulation, Inheritance, Polymorphism, Abstraction; `abstract class` vs `interface`; nguyên lý **SOLID** cơ bản.
- [ ] **Exception Handling**: `Checked` vs `Unchecked (RuntimeException)`; `try-with-resources`; tạo Custom Exception sạch.
- [ ] **Generics & Collections cơ bản**:
  - `List` (`ArrayList` vs `LinkedList`)
  - `Set` (`HashSet`, `LinkedHashSet`, `TreeSet`)
  - `Map` (`HashMap`, `LinkedHashMap`) — hiểu hợp đồng **`equals()` và `hashCode()`**.
- [ ] **Java 8 → 17/21 hiện đại**: `Lambda`, `Functional Interface`, **`Stream API`** (`map`, `filter`, `reduce`, `collect`, `groupingBy`), `Optional`, `java.time` (`LocalDateTime`, `Instant`), `record`, `switch expression`.
- [ ] **Maven cơ bản**: Cấu trúc thư mục chuẩn (`src/main/java`, `src/main/resources`, `src/test/java`), `pom.xml`, lifecycle (`clean`, `compile`, `test`, `package`).

### Mức `[JUNIOR]` — Đào sâu Internals & Concurrency

- [ ] **`HashMap` Internals**: Cơ chế hash → bucket → xử lý đụng độ (LinkedList chuyển thành **Red-Black Tree** khi bucket ≥ 8 từ Java 8+), load factor & rehashing.
- [ ] **Đa luồng (Multithreading & Concurrency)**:
  - `Process` vs `Thread`; vòng đời Thread (`NEW → RUNNABLE → BLOCKED/WAITING → TERMINATED`).
  - `Runnable` vs `Callable` + `Future`.
  - Tái hiện & xử lý 2 lỗi kinh điển: **Race Condition** và **Deadlock**.
  - Công cụ an toàn đa luồng: `synchronized`, `volatile`, `AtomicInteger`, **`ConcurrentHashMap`**.
  - **`ThreadPoolExecutor` / `ExecutorService`** (vì sao không dùng `new Thread()` bừa bãi và không dùng `newFixedThreadPool` unbounded queue).
  - **`CompletableFuture`** (gọi song song nhiều tác vụ và gộp kết quả).
  - Tổng quan **Java 21 Virtual Threads** (hiểu khi nào thắng Platform Threads — I/O-bound vs CPU-bound).
- [ ] **JVM Memory & Garbage Collection cơ bản**: Heap (Young/Old Gen), Metaspace, Direct Memory; hiểu vai trò **G1GC** và dấu hiệu **Memory Leak** (`OutOfMemoryError`).

---

## Chặng 2 — Spring Framework Core & Spring Boot *(Tuần 4–5)*

### Mức `[FRESHER]` — Xây REST API chuẩn doanh nghiệp

- [ ] **Spring Framework Core**:
  - Hiểu bản chất **IoC Container** & **Dependency Injection (DI)** (vì sao ưu tiên **Constructor Injection** thay vì `@Autowired` trên field).
  - Các Stereotype Annotations: `@Component`, `@Service`, `@Repository`, `@RestController`, `@Configuration`, `@Bean`.
  - **Bean Scopes** (`singleton` mặc định — cảnh báo không lưu state của request vào field `@Service`!).
- [ ] **Spring Boot**:
  - Hiểu **Auto-Configuration** & Starter dependencies.
  - Cấu hình `application.yml` & **Spring Profiles** (`dev`, `test`, `prod`), biến môi trường (không hardcode mật khẩu).
- [ ] **Spring Web (RESTful APIs)**:
  - Kiến trúc 3 lớp sạch: `Controller → Service → Repository` (chia thư mục *Package-by-Feature*).
  - Tách biệt **Entity** và **DTO** (`Request` / `Response` dùng Java `record` + MapStruct hoặc mapper rõ ràng).
  - **Validation** (`@Valid`, `@NotBlank`, `@Min`, custom validator).
  - **Global Exception Handling** (`@RestControllerAdvice` + `@ExceptionHandler`) trả JSON lỗi nhất quán.
  - **Logging** chuẩn với SLF4J/Logback (không dùng `System.out.println`) + **Swagger / OpenAPI** (`springdoc-openapi`).

### Mức `[JUNIOR]` — Hiểu cơ chế ngầm của Spring

- [ ] **Spring Bean Lifecycle**: Thứ tự khởi tạo, `@PostConstruct`, `@PreDestroy`.
- [ ] **Spring AOP & Dynamic Proxy (CGLIB / JDK Proxy)**:
  - Hiểu cách `@Transactional`, `@Async`, `@Cacheable` hoạt động qua Proxy.
  - Biết và tránh **bẫy Self-Invocation** (gọi `this.methodB()` trong cùng class làm mất tác dụng `@Transactional`).
- [ ] **Chuẩn hóa API nâng cao**:
  - Trả lỗi chuẩn **RFC 7807 (`ProblemDetail`)**.
  - Thiết kế **`Idempotency-Key`** cho API tạo đơn / thanh toán (`POST` gọi lại 2 lần không tạo trùng đơn).
  - Gọi API ngoài bằng **`RestClient`** (Spring Boot 3.2+) / `WebClient` luôn có **Connect Timeout & Read Timeout**.

---

## Chặng 3 — Database, Spring Data JPA, Hibernate & Liquibase *(Tuần 6–8)*

### Mức `[FRESHER]` — Thao tác DB chuẩn chỉnh

- [ ] **Database & SQL nền tảng** *(PostgreSQL hoặc MySQL)*:
  - Thiết kế bảng chuẩn hóa (1NF–3NF), vẽ **ERD**, Primary Key / Foreign Key / `UNIQUE Constraint`.
  - Thành thạo `INNER/LEFT JOIN`, `GROUP BY`, `HAVING`, Aggregate Functions, Subquery.
  - Hiểu **ACID Transaction** (`BEGIN`, `COMMIT`, `ROLLBACK`).
- [ ] **Spring Data JPA & Hibernate cơ bản**:
  - Khác biệt giữa **JPA** (bộ chuẩn interface) và **Hibernate** (thư viện triển khai thực tế).
  - Mapping Entity: `@Entity`, `@Id`, `@GeneratedValue`, quan hệ `@ManyToOne`, `@OneToMany`, `@ManyToMany`.
  - Luôn đặt **`FetchType.LAZY`** cho quan hệ; dùng `JpaRepository`, Derived Queries, `@Query` (JPQL & Native SQL).
  - Phân trang & Sắp xếp (`Pageable`, `Page<T>`, `Slice<T>`).
- [ ] **Liquibase (Database Migration)**:
  - Quản lý thay đổi schema bằng changelog YAML/SQL (tắt `ddl-auto: update` trên môi trường thật, dùng `validate`!).

### Mức `[JUNIOR]` — Tối ưu Hibernate & SQL Tuning *(Điểm phân cấp mạnh nhất!)*

- [ ] **Hibernate Internals**:
  - Entity Lifecycle: `Transient → Managed (Persistence Context) → Detached → Removed`.
  - Cơ chế **Dirty Checking** & tối ưu API chỉ đọc bằng **`@Transactional(readOnly = true)`** + **DTO Projection**.
- [ ] **Trị dứt điểm 3 "sát thủ hiệu năng" của Spring JPA**:
  1. **N+1 Query Problem**: Bật SQL log để phát hiện, giải quyết bằng `JOIN FETCH`, `@EntityGraph`, hoặc `@BatchSize`.
  2. **Tắt `spring.jpa.open-in-view=false`**: Tránh giữ DB connection mở suốt vòng đời HTTP request.
  3. **Bẫy `@Transactional`**: Chỉ rollback mặc định với `RuntimeException` (cần `rollbackFor = Exception.class` khi có Checked Exception); **tuyệt đối không gọi API ngoài / Kafka / Email bên trong `@Transactional`**.
- [ ] **SQL & Database Performance Tuning**:
  - **B+Tree Index**, **Leftmost Prefix Rule**, **Composite Index** (thứ tự *Equality → Sort → Range*), **Covering Index**, **Partial Index**, và các lỗi làm vô hiệu hóa Index (`LOWER(col)`, `LIKE '%abc'`).
  - Đọc hiểu **`EXPLAIN (ANALYZE, BUFFERS)`** trên bảng vài triệu dòng tự seed (Seq Scan vs Index Scan).
  - **Keyset / Cursor Pagination** thay cho `OFFSET` lớn.
  - **Isolation Levels** (`Read Committed` vs `Repeatable Read`), chống **Lost Update** & **Deadlock** bằng **Optimistic Lock (`@Version`)**, **Pessimistic Lock (`SELECT ... FOR UPDATE`)**, hoặc Atomic Update.
  - Hiểu cấu hình **HikariCP Connection Pool** (không đặt pool quá lớn gây nghẽn DB).

---

## Chặng 4 — Spring Security & Testing Chuẩn Production *(Tuần 9–10)*

### Mức `[FRESHER]` — Bảo mật & Unit Test cơ bản

- [ ] **Spring Security 6**:
  - Hiểu luồng đi của request qua **`SecurityFilterChain`**.
  - Phân biệt **Authentication** (Xác thực) vs **Authorization** (Phân quyền).
  - Mã hóa mật khẩu bằng **`BCryptPasswordEncoder`** (không bao giờ lưu plain text hay MD5).
  - Xây luồng **JWT Authentication** hoàn chỉnh (`Access Token` sống ngắn + `Refresh Token` lưu DB/Redis để có thể đăng xuất/thu hồi).
  - Phân quyền theo Role (`@PreAuthorize("hasRole('ADMIN')")`) & cấu hình **CORS** đúng cách.
- [ ] **Unit Testing (JUnit 5 + Mockito)**:
  - Viết Unit Test cho tầng `Service` (mock `Repository`, kiểm tra cả happy path lẫn edge cases/exception).

### Mức `[JUNIOR]` — Security thực chiến & Integration Testing

- [ ] **Bảo mật API thực chiến (OWASP API Top 10)**:
  - Chống **BOLA** (Broken Object Level Authorization — kiểm tra quyền sở hữu bản ghi `owner_id == currentUserId`, không chỉ kiểm tra đã đăng nhập).
  - Chống **SQL Injection** (luôn dùng Parameterized Query) & **Mass Assignment** (chỉ nhận DTO).
- [ ] **OAuth 2.0 & OIDC**:
  - Hiểu luồng **Authorization Code + PKCE** (SSO Google/Azure Entra ID) và vai trò Spring Boot làm **OAuth2 Resource Server** verify chữ ký JWT qua **JWKS**.
- [ ] **Integration Testing với Testcontainers**:
  - Chạy **PostgreSQL thật trong Docker** tự động khi chạy test (`@ServiceConnection` của Spring Boot 3.1+) thay vì dùng H2 in-memory → test được SQL thật, Index thật, Liquibase thật!

---

## Chặng 5 — Công Nghệ Thực Chiến & Đồ Án Chuẩn Junior *(Tuần 11–16)*

*(Kết hợp trực tiếp với lộ trình [`../messagequeue/ROADMAP.md`](../messagequeue/ROADMAP.md)!)*

### Mức `[FRESHER]` — Đóng gói & Tích hợp hệ sinh thái

- [ ] **Docker & Docker Compose**:
  - Viết **Multi-stage `Dockerfile`** cho Spring Boot (stage build Maven + stage chạy JRE nhẹ, non-root user).
  - Dựng `docker-compose.yml` chạy trọn bộ: `Spring Boot App + PostgreSQL + Redis + RabbitMQ/Kafka`.
- [ ] **Spring Data Redis cơ bản**: Cache-Aside (`@Cacheable` / `RedisTemplate`), đặt TTL hợp lý, xóa cache khi update DB.
- [ ] **Spring AMQP (RabbitMQ) hoặc Spring Kafka**: Producer gửi event, Consumer đọc với **Manual ACK**, cấu hình `prefetch` / `max.poll.records`, và **Dead Letter Queue (DLQ)**.
- [ ] **CI/CD cơ bản (GitHub Actions)**: Viết `.github/workflows/ci.yml` tự động chạy `mvn test` + build Docker image mỗi lần push/tạo PR.

### Mức `[JUNIOR]` — Reliability, Event-Driven Architecture & Production Readiness

- [ ] **Event-Driven Architecture (EDA) thực chiến**:
  - Phân biệt **Command** vs **Event**; **Event Notification** vs **Event-Carried State Transfer** *(Martin Fowler)*.
  - Hiểu **Eventual Consistency** (nhất quán cuối cùng) và cách thiết kế API/UI chấp nhận độ trễ bất đồng bộ.
  - Thực hành **Modular Monolith / 2–3 Microservices nhẹ** giao tiếp qua sự kiện (bắt đầu từ `Spring Application Events` nội bộ → nâng lên RabbitMQ/Kafka).
  - Hiểu tư duy **Saga Pattern** (xử lý hoàn tác khi bước sau lỗi — *Choreography vs Orchestration*) & **CQRS cơ bản** (tách luồng ghi DB và luồng đọc Cache/Search) để vẽ được **Sequence Diagram** chuẩn khi bảo vệ Đồ án & phỏng vấn.
- [ ] **Idempotent Consumer + Transactional Outbox Pattern**: Chống trừ tiền 2 lần khi nhận tin trùng (`processed_events` UNIQUE + ACID Transaction) và chống lệch dữ liệu giữa DB & Queue.
- [ ] **Caching nâng cao trên Redis**: Chống **Cache Penetration / Stampede / Avalanche** (Random Jitter TTL, Singleflight/Lock) + **Rate Limiter / Distributed Lock** bằng Lua Script.
- [ ] **Resilience4j**: Áp dụng **Timeout + Retry (with Backoff) + Circuit Breaker** cho các lời gọi HTTP ra service ngoài.
- [ ] **Observability & Graceful Shutdown**:
  - Bật **Spring Boot Actuator** (`/actuator/health/readiness`, `/liveness`).
  - Bật `server.shutdown=graceful`.
  - Log định dạng JSON có **`traceId`** (MDC / Micrometer) để truy vết 1 request xuyên suốt các tầng.

---

## Dự Án Tốt Nghiệp Chuẩn Junior (Nghiệm Thu Cả 5 Chặng)

**Đề xuất 1 dự án "xương sống" duy nhất** (ví dụ: *Hệ thống Đặt hàng / Flash Sale / Quản lý Đặt dịch vụ & Thanh toán*):

- **Stack**: `Java 21` + `Spring Boot 3` + `PostgreSQL (Liquibase)` + `Redis` + `RabbitMQ/Kafka` + `Docker Compose` + `GitHub Actions CI`.
- **Bộ tài liệu đi kèm trong `README.md` (ăn điểm cực mạnh với JD & Hội đồng)**:
  1. Sơ đồ **ERD** (thiết kế bảng + giải thích các Index đã đánh).
  2. Sơ đồ **Sequence Diagram** cho 2 luồng quan trọng nhất (vd: *Luồng Đặt hàng + Xử lý thanh toán Idempotent + Gửi thông báo bất đồng bộ qua Queue*).
  3. **Bằng chứng số liệu**: Ảnh chụp `EXPLAIN ANALYZE` chứng minh tối ưu query từ chậm → nhanh (nhờ Index & xử lý N+1) + kịch bản test chứng minh gửi trùng tin nhắn vẫn chỉ xử lý 1 lần.
  4. **Tiêu chuẩn vàng**: Tự tin giải thích **từng dòng code** mình viết khi bị review!
