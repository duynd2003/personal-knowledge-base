# Multithreading và Asynchronous – Tài liệu ôn phỏng vấn Backend

**Mục tiêu:** Hiểu bản chất đa luồng, xử lý đồng thời và bất đồng bộ; biết lựa chọn cơ chế phù hợp; trình bày được các quyết định kỹ thuật, trade-off (sự đánh đổi) và tình huống lỗi khi phỏng vấn CTO.

**Phạm vi:** 20 câu hỏi trọng tâm đã thống nhất, 11 ví dụ từ TCEX và iOptima/Maserati, một số câu hỏi đào sâu và checklist ôn tập. Kiến thức chung được dùng để giải thích các ví dụ. Thông tin dự án dựa trên kết quả khảo sát source/config/test do người dùng cung cấp, không phải kiểm chứng trực tiếp repository hoặc production. Code minh họa được rút gọn, không phải implementation hoàn chỉnh. Không quy các cơ chế đã có trong hệ thống thành đóng góp cá nhân.

## Mục lục

- [1. Đơn vị thực thi và mô hình xử lý](#1-đơn-vị-thực-thi-và-mô-hình-xử-lý)
- [2. Thread Safety và Concurrency Control](#2-thread-safety-và-concurrency-control)
- [3. CPU-bound và IO-bound](#3-cpu-bound-và-io-bound)
- [4. Thread Pool và quản lý tài nguyên](#4-thread-pool-và-quản-lý-tài-nguyên)
- [5. Future, CompletableFuture và Async](#5-future-completablefuture-và-async)
- [6. Virtual Thread và Backpressure](#6-virtual-thread-và-backpressure)
- [7. Ứng dụng trong hệ thống phân tán](#7-ứng-dụng-trong-hệ-thống-phân-tán)
- [8. Các ví dụ thực tế iOptima](#8-các-ví-dụ-thực-tế-ioptima)
- [9. Các ví dụ thực tế TCEX](#9-các-ví-dụ-thực-tế-tcex)
- [10. Tư duy kỹ thuật khi phỏng vấn CTO](#10-tư-duy-kỹ-thuật-khi-phỏng-vấn-cto)
- [11. Câu hỏi đào sâu](#11-câu-hỏi-đào-sâu)
- [12. Mental Model và checklist](#12-mental-model-và-checklist)

> Các liên kết mục lục theo quy tắc heading GitHub Markdown; nếu IDE không hỗ trợ, dùng Outline hoặc tìm theo số chương. Sơ đồ dùng text để dễ đọc trong mọi editor.

---

## 1. Đơn vị thực thi và mô hình xử lý

### Câu 1. Process và Thread khác nhau như thế nào?

**Kiến thức:** Process (tiến trình) là một chương trình đang chạy với không gian địa chỉ và tài nguyên riêng. Thread (luồng) là đơn vị thực thi bên trong process. Các thread trong cùng JVM chia sẻ heap (vùng chứa object), nhưng mỗi thread có stack và trạng thái thực thi riêng. Platform Thread của Java thường tương ứng với thread hệ điều hành; Virtual Thread được JVM quản lý theo cách khác.

```text
Process A – Maserati instance 1
    Heap: Spring Bean, object dùng chung
    ├── HTTP request thread (stack riêng)
    ├── RabbitMQ listener thread (stack riêng)
    └── Async worker thread (stack riêng)

Process B – Maserati instance 2
    Heap và các thread riêng
```

| Đặc điểm | Process | Thread |
|---|---|---|
| Bộ nhớ | Không gian địa chỉ riêng | Chia sẻ bộ nhớ trong process |
| Giao tiếp | Network, IPC, shared memory được thiết lập riêng | Có thể dùng object chung |
| Chi phí | Thường lớn hơn | Thường nhỏ hơn process |
| Rủi ro | Lỗi giao tiếp, trạng thái phân tán | Race condition, deadlock |

**Ví dụ:** Hai request cùng gọi một Spring singleton bean có thể truy cập cùng field mutable. Hai instance Maserati lại có hai object khác nhau, nên khóa Java trên một object không bảo vệ được instance còn lại. Local variable không mặc định an toàn nếu nó tham chiếu tới object mutable dùng chung.

**Trả lời mẫu:** Em hiểu process là một chương trình đang chạy với không gian bộ nhớ riêng, còn thread là đơn vị thực thi bên trong process. Các thread trong một JVM chia sẻ heap nhưng có stack riêng. Việc chia sẻ dữ liệu giúp giao tiếp dễ hơn nhưng cũng phát sinh race condition. Ví dụ Maserati có nhiều HTTP thread, consumer thread và async worker; nếu triển khai nhiều instance thì mỗi instance có JVM riêng nên local lock không đủ để phối hợp giữa các instance.

### Câu 2. Concurrency và Parallelism khác nhau như thế nào?

Concurrency (xử lý đồng thời) là tổ chức nhiều công việc cùng tiến triển trong một khoảng thời gian. Parallelism (xử lý song song) là nhiều công việc thực sự được thực thi cùng lúc trên nhiều đơn vị thực thi.

```text
Concurrency trên một đơn vị thực thi:
Core 1: [A][B][A][B][A][B] --> thời gian

Parallelism:
Core 1: [A---------]
Core 2: [B---------]
```

Một đầu bếp chuẩn bị thịt trong lúc chờ nước sôi là concurrency. Hai đầu bếp thực sự thái thịt và rau cùng lúc là parallelism. Nhiều thao tác I/O có thể diễn ra đồng thời mà không cần CPU chạy nhiều đoạn code cùng lúc.

**Liên hệ TCEX:** Business Management upload nhiều file S3 bằng CompletableFuture. Lợi ích chính là chồng lấp thời gian chờ network; nếu có đủ tài nguyên, một số bước tính toán cũng có thể thực thi song song.

**Trả lời mẫu:** Concurrency là nhiều công việc cùng tiến triển, còn parallelism là nhiều công việc thực sự thực thi cùng lúc. Một core có thể hỗ trợ concurrency bằng cách luân phiên thực thi các task. Ví dụ upload nhiều file S3 có thể tận dụng khoảng thời gian chờ I/O của file này để xử lý file khác. Không nhất thiết phải có nhiều core mới đạt được lợi ích của concurrency.

### Câu 3. Synchronous và Asynchronous khác nhau như thế nào?

Synchronous (đồng bộ): caller chờ thao tác hoàn thành trước khi tiếp tục. Asynchronous (bất đồng bộ): caller có thể nhận kết quả sau qua Future, callback hoặc event mà không phải đợi toàn bộ thao tác kết thúc ngay tại lời gọi.

```java
// Đồng bộ
sendNotification();
return response;

// Bất đồng bộ – ví dụ minh họa
CompletableFuture.runAsync(() -> sendNotification(), executor);
return response;
```

```text
Sync:  Caller -> gửi yêu cầu -> chờ kết quả -> tiếp tục
Async: Caller -> submit task -> tiếp tục
                 Worker -> xử lý -> kết quả/callback sau
```

**Khi nào chọn?** Nếu cần kết quả để quyết định bước tiếp theo, ví dụ kiểm tra hạn mức, có thể chọn gọi đồng bộ vì dễ theo dõi. Nếu workflow dài hoặc tác vụ phụ không cần hoàn tất trước response, có thể chọn async. Bản thân tác vụ async vẫn có thể thất bại; cần cơ chế báo lỗi, timeout, retry và quản lý trạng thái phù hợp.

**Liên hệ iOptima:** HTTP create order chỉ xác nhận pha tạo lệnh ban đầu, sau đó RabbitMQ kích hoạt snapshot, ký hợp đồng, payment, hedging; kết quả hedging được nhận qua Kafka. Notification Teams cũng có method @Async. Hai cơ chế async này khác về phạm vi và độ bền công việc.

**Trả lời mẫu:** Synchronous là caller phải chờ thao tác hoàn thành, còn asynchronous cho phép caller tiếp tục và nhận kết quả sau. Trong iOptima, đặt lệnh là workflow dài nên API tạo lệnh không chờ toàn bộ payment và hedging. Hệ thống dùng message queue để tiếp tục xử lý. Đổi lại phải quản lý trạng thái trung gian và tình huống lỗi, vì HTTP 200 không đồng nghĩa toàn bộ lệnh đã hoàn tất.

### Câu 4. Asynchronous có đồng nghĩa với Multithreading hoặc Non-blocking không?

Không. Ba khái niệm trả lời ba câu hỏi khác nhau:

| Khái niệm | Câu hỏi |
|---|---|
| Async/Sync | Caller có phải đợi kết quả ngay không? |
| Multithreading | Có nhiều thread thực thi công việc không? |
| Blocking/Non-blocking | Thread đang xét có phải chờ thao tác hoàn thành không? |

Một event loop có thể tổ chức nhiều tác vụ I/O async trên một thread. Một server có nhiều HTTP thread nhưng mỗi thread gọi DB đồng bộ vẫn là multithreading kết hợp synchronous I/O.

```java
CompletableFuture<Response> future =
    CompletableFuture.supplyAsync(() -> blockingHttpCall(), executor);
// Caller có thể làm việc khác tại đây
Response result = future.join(); // Chờ nếu chưa hoàn thành
```

Worker vẫn block trong `blockingHttpCall()`. Việc chuyển blocking I/O sang thread khác không biến nó thành non-blocking I/O. Nếu dùng API I/O non-blocking, thread có thể phục vụ công việc khác trong thời gian chờ, kết quả được báo qua event hoặc completion.

**Liên hệ TCEX:** Upload S3 bằng CompletableFuture có thể chạy đồng thời; `allOf().join()` vẫn chặn thread tổng hợp kết quả nếu còn task chưa hoàn thành. Async không tự làm từng upload nhanh hơn.

**Trả lời mẫu:** Async nói về cách caller nhận kết quả, còn multithreading nói về cách thực thi task. Async cũng không mặc định là non-blocking. Ví dụ @Async chuyển việc sang worker thread nhưng nếu worker gọi HTTP đồng bộ thì worker vẫn phải chờ. Trong TCEX, upload nhiều file dùng CompletableFuture giúp chồng lấp thời gian chờ I/O, nhưng join vẫn có thể block caller.

---

## 2. Thread Safety và Concurrency Control

### Câu 5. Thread-safe là gì? Làm sao đảm bảo Thread-safe trong Java?

Thread-safe (an toàn luồng) nghĩa là code hoặc đối tượng vẫn duy trì hành vi đúng khi nhiều thread sử dụng đồng thời theo hợp đồng được hỗ trợ. Rủi ro chính là Shared Mutable State (trạng thái dùng chung có thể thay đổi).

| Cách xử lý | Phù hợp khi |
|---|---|
| Thread confinement / local state | Không cần chia sẻ trạng thái |
| Immutable object | Dữ liệu có thể không thay đổi sau khởi tạo và được công bố an toàn |
| synchronized / ReentrantLock | Cần bảo vệ nhiều thao tác thành một vùng |
| AtomicInteger / AtomicLong | Cập nhật nguyên tử một giá trị |
| ConcurrentHashMap | Nhiều thread cùng truy cập map |

```java
private final AtomicInteger count = new AtomicInteger(0);

public void increment() {
    count.incrementAndGet();
}
```

Concurrent collection không đảm bảo mọi chuỗi thao tác tự trở thành nguyên tử:

```java
// Có thể race dù map là ConcurrentHashMap
if (!map.containsKey(key)) {
    map.put(key, value);
}
// Nếu chỉ cần thêm khi chưa có:
map.putIfAbsent(key, value);
```

Nếu cần thực hiện side effect bên ngoài hoặc bảo vệ invariant liên quan nhiều key, `putIfAbsent` một mình không đủ. Không nên dùng `computeIfAbsent` cho công việc kéo dài tùy tiện vì có thể cản trở các cập nhật khác.

**Liên hệ iOptima:** Job maturity sử dụng parallelStream để lấy dữ liệu theo nhóm product, các thread ghi vào ConcurrentHashMap. Map thread-safe không biến các entity mutable bên trong thành thread-safe, cũng không tự bảo vệ toàn bộ nghiệp vụ.

**Trả lời mẫu:** Thread-safe nghĩa là nhiều thread truy cập đồng thời nhưng kết quả vẫn đúng. Em ưu tiên giảm shared mutable state, dùng immutable object khi phù hợp, dùng atomic operation cho bộ đếm hoặc lock khi cần bảo vệ nhiều thao tác. Trong job maturity, ConcurrentHashMap được dùng vì nhiều task song song cùng ghi kết quả. Tuy nhiên các thao tác check-then-act vẫn cần cơ chế atomic riêng.

### Câu 6. Race Condition là gì? Cho ví dụ thực tế và cách xử lý.

Race Condition (điều kiện tranh chấp) xảy ra khi tính đúng đắn của kết quả phụ thuộc vào thời điểm/thứ tự các thao tác đồng thời. Data race là khái niệm hẹp hơn liên quan đến truy cập bộ nhớ xung đột không có quan hệ đồng bộ thích hợp.

`count++` gồm đọc, tăng, ghi. Hai thread đều đọc 0 rồi ghi 1 sẽ làm mất một lần tăng (Lost Update).

```text
Thread A: đọc 0 ------------ ghi 1
Thread B:       đọc 0 ------------ ghi 1
Kết quả: 1 thay vì 2
```

**Ví dụ TCEX:** Available balance = 100 triệu. Hai request đều muốn hold 70 triệu. Nếu cả hai cùng đọc 100 và validate trước khi cập nhật, cả hai có thể được chấp nhận dù tổng yêu cầu vượt số dư. Kết quả thực tế phụ thuộc cách ghi database.

Cần bảo vệ cả vùng đọc – kiểm tra – cập nhật, không chỉ khóa một dòng code ghi. Trong một JVM có thể dùng local lock; giữa nhiều instance có thể dùng DB row lock, atomic conditional update hoặc distributed lock kết hợp transaction.

```sql
-- Phương án minh họa, không phải SQL đã xác nhận của TCEX
UPDATE account
SET available = available - :amount,
    hold = hold + :amount
WHERE id = :id AND available >= :amount;
```

Kiểm tra số row affected; giả định amount dương đã được validate và các thao tác liên quan nằm trong transaction phù hợp.

**Trả lời mẫu:** Race condition là khi kết quả phụ thuộc vào thứ tự thực thi của các tác vụ đồng thời. Ví dụ hai request cùng đọc số dư 100 triệu và đều hold 70 triệu, cả hai có thể vượt qua validate. Em cần bảo vệ toàn bộ vùng đọc, kiểm tra và cập nhật bằng lock hoặc atomic update. TCEX có Redis lock theo sub-account và currency để hạn chế cạnh tranh giữa instance, kết hợp database transaction để bảo vệ dữ liệu.

### Câu 7. Deadlock là gì? Nguyên nhân và cách phòng tránh?

Deadlock (khóa chết) xảy ra khi các bên giữ tài nguyên và chờ nhau theo vòng, khiến không bên nào tiến triển được.

```text
Thread A giữ Account 1 --> chờ Account 2
Thread B giữ Account 2 --> chờ Account 1
```

Bốn điều kiện cần của deadlock cổ điển: Mutual Exclusion (loại trừ), Hold and Wait (giữ và chờ), No Preemption (không cưỡng chế thu hồi), Circular Wait (vòng chờ). Phá vỡ ít nhất một điều kiện để phòng tránh.

```java
// Tất cả luồng đều phải dùng cùng thứ tự lock
synchronized (lock1) {
    synchronized (lock2) {
        transfer();
    }
}
```

Đối với khóa tài khoản động, có thể chuẩn hóa key và lấy theo thứ tự tăng dần; tránh giữ lock khi gọi external service lâu; dùng tryLock với timeout và giải phóng các khóa đã lấy khi thất bại. Database có thể phát hiện deadlock, rollback một transaction; retry phải giới hạn và an toàn với side effect.

**Liên hệ TCEX:** Asset Management có MultiLock cho trường hợp cần nhiều khóa. Việc sắp xếp key được nhắc tới trong tài liệu khảo sát nhưng chưa xác minh đầy đủ source; không khẳng định MultiLock tự loại bỏ mọi deadlock.

**Trả lời mẫu:** Deadlock xảy ra khi các thread hoặc transaction giữ tài nguyên và chờ tài nguyên của nhau. Ví dụ hai giao dịch chuyển tiền lấy khóa hai tài khoản theo thứ tự ngược nhau. Em có thể phòng tránh bằng thứ tự lấy lock thống nhất, giảm phạm vi giữ lock và sử dụng timeout phù hợp. Nếu database phát hiện deadlock thì có thể retry transaction đã rollback, nhưng phải đảm bảo retry không tạo side effect trùng.

### Câu 8. synchronized hoạt động như thế nào?

`synchronized` dùng Monitor Lock của Java. Chỉ một thread có thể sở hữu cùng monitor tại một thời điểm; thread khác muốn lấy monitor phải chờ. Lock tự giải phóng khi thoát vùng synchronized, kể cả exception. Cơ chế này hỗ trợ reentrant (tái nhập).

```java
private int count;
private final Object lock = new Object();

public void increment() {
    synchronized (lock) { count++; }
}
public int getCount() {
    synchronized (lock) { return count; }
}
```

| Cách viết | Monitor |
|---|---|
| Instance synchronized method | this |
| Static synchronized method | Class object tương ứng |
| synchronized(lock) | Object lock chỉ định |

Hai thread chỉ loại trừ nhau nếu dùng cùng monitor. Hai instance object khác nhau có thể có monitor khác nhau. Unlock một monitor happens-before (quan hệ thứ tự và khả năng quan sát theo Java Memory Model) lần lock tiếp theo trên cùng monitor, nên synchronized đảm bảo cả Mutual Exclusion và Memory Visibility cho các truy cập được đồng bộ đúng.

**Trả lời mẫu:** synchronized khóa theo monitor của object hoặc class. Thread đang giữ lock được thực thi vùng code tương ứng, thread khác sử dụng cùng lock phải chờ. Ngoài loại trừ tương hỗ, synchronized còn đảm bảo visibility giữa các thread dùng cùng monitor. Tuy nhiên nó chỉ hoạt động trong một JVM; nhiều instance cần cơ chế phối hợp khác như DB lock hoặc distributed lock.

### Câu 9. volatile là gì? Có đảm bảo Thread-safe không?

Ba khái niệm cần phân biệt: Atomicity (tính nguyên tử), Visibility (khả năng nhìn thấy thay đổi) và Ordering (thứ tự quan sát thao tác).

```java
private volatile boolean running = true;

public void run() {
    while (running) {
        doWork();
    }
}
public void stop() { running = false; }
```

Ghi vào biến volatile happens-before lần đọc volatile tương ứng sau đó. Điều này đảm bảo visibility và ordering thích hợp, không phải cam kết thread sẽ được scheduler chạy ngay. Không nên giải thích đơn giản rằng volatile luôn bắt CPU đọc từ RAM vật lý.

```java
private volatile int count;
public void increment() { count++; } // Vẫn có thể mất cập nhật
```

| Cơ chế | Visibility | Tăng counter nguyên tử | Loại trừ tương hỗ |
|---|---|---|---|
| volatile | Có | Không đối với count++ | Không |
| synchronized | Có nếu dùng đúng monitor | Có nếu bảo vệ cả đọc/ghi | Có |
| AtomicInteger | Có | Có với incrementAndGet | Không cần monitor cho thao tác này |

Volatile phù hợp với flag đơn giản; nếu cần thay đổi nhiều field nhất quán, cần cơ chế bổ sung. Volatile reference không tự làm tất cả field của object trở thành volatile.

**Trả lời mẫu:** volatile đảm bảo visibility và ordering theo Java Memory Model, nhưng không biến thao tác đọc–sửa–ghi như count++ thành nguyên tử. Em có thể dùng volatile cho cờ dừng worker. Với bộ đếm nhiều thread cùng tăng, em dùng AtomicInteger hoặc synchronized. Nếu cần bảo vệ nhiều field cùng nhau thì volatile đơn lẻ không đủ.

---

## 3. CPU-bound và IO-bound

### Câu 10. CPU-bound và I/O-bound khác nhau như thế nào?

CPU-bound (giới hạn bởi CPU) dành phần lớn thời gian tính toán. I/O-bound (giới hạn bởi I/O) dành nhiều thời gian chờ network, database, disk hoặc external service. Một task có thể kết hợp cả hai; phân loại theo bottleneck đo được.

| CPU-bound | I/O-bound |
|---|---|
| Tính payoff, tính biểu đồ | Truy vấn DB |
| Tính toán khớp lệnh | Upload S3 |
| Nén, mã hóa | REST/gRPC/Redis call |

```text
Thread A: [CPU][----------- chờ DB -----------][CPU]
Thread B:      [CPU][----------- chờ DB -----------][CPU]
Thread C:           [CPU][----------- chờ DB -----------][CPU]
```

Khi A chờ I/O, B và C có thể tận dụng CPU. CPU-bound thường bắt đầu với số worker gần số core khả dụng; tăng quá nhiều có thể gây context switching (chuyển đổi ngữ cảnh) và tranh chấp. I/O-bound có thể dùng concurrency lớn hơn, nhưng phải xét DB connection pool, HTTP connection pool, downstream rate limit và memory.

**Ví dụ:** 200 worker đều cần một DB connection nhưng pool chỉ còn 20 kết nối khả dụng. Tối đa 20 worker lấy được connection ở thời điểm đó, phần còn lại phải chờ hoặc timeout. Thêm thread không làm DB tự tăng capacity.

**Trả lời mẫu:** CPU-bound chủ yếu tính toán nên thường giới hạn concurrency gần số core CPU. I/O-bound dành nhiều thời gian chờ DB hoặc network nên có thể dùng nhiều task đồng thời hơn. Tuy nhiên em không chọn số thread chỉ dựa trên CPU mà còn xem khả năng của downstream. Ví dụ trong TCEX, virtual thread phù hợp với retry job nhiều I/O nhưng vẫn cần semaphore để giới hạn tải.

---

## 4. Thread Pool và quản lý tài nguyên

### Câu 11. Thread Pool là gì? Tại sao không tạo Thread tùy ý?

Thread Pool (nhóm luồng thực thi) quản lý worker để nhận và thực thi nhiều task, thường tái sử dụng platform thread. Tạo một platform thread cho mỗi công việc có thể tốn stack, chi phí scheduling và khó kiểm soát số lượng. Pool giúp quản lý vòng đời, queue, concurrency và quá tải.

```text
Caller -> Submit task -> Task Queue -> Worker 1/2/3 -> Kết quả
```

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
    Future<Integer> result = pool.submit(() -> calculate());
    // Thực hiện công việc độc lập khác nếu cần
    int value = result.get();
} finally {
    pool.shutdown();
}
```

Ví dụ chỉ minh họa vòng đời executor; trong Spring thường khai báo bean dùng lâu dài và để container quản lý shutdown, không tạo pool mới cho mỗi request. `newFixedThreadPool` dùng queue không giới hạn theo mặc định, nên cần cân nhắc bounded queue trong production.

Runnable không trả giá trị trực tiếp; Callable có thể trả kết quả và ném checked exception. ExecutorService hỗ trợ submit, Future và shutdown. ThreadPoolTaskExecutor là abstraction của Spring bao bọc cơ chế thread pool.

**Trả lời mẫu:** Thread pool quản lý một nhóm worker để thực thi các task thay vì tạo platform thread tùy ý. Nó giúp giới hạn concurrency, quản lý queue và vòng đời thread. Trong TCEX, callback cập nhật sequence sau khi Kafka gửi thành công được chuyển sang pool riêng để tránh block producer I/O thread. Tuy nhiên vẫn phải cấu hình queue, rejection policy và theo dõi downstream capacity.

### Câu 12. ThreadPoolExecutor hoạt động như thế nào? Core, Max và Queue có quan hệ gì?

Với ThreadPoolExecutor chuẩn, khi submit task (giả định executor đang hoạt động):

```text
Task mới
  ├── Số worker < corePoolSize? -> tạo worker
  └── Không -> thử đưa vào queue
                ├── Queue nhận được -> chờ worker
                └── Queue đầy -> số worker < maximumPoolSize?
                                 ├── Có -> tạo worker bổ sung
                                 └── Không -> Rejection Policy
```

Core threads được tạo theo nhu cầu trừ khi prestart; keepAliveTime thường áp dụng cho worker vượt core (có thể cấu hình timeout cho core). Queue quyết định khi nào pool có thể tăng vượt core.

```java
ExecutorService pool = new ThreadPoolExecutor(
    4, 8, 60, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(20),
    new ThreadPoolExecutor.CallerRunsPolicy()
);
```

Ví dụ không có task hoàn thành trong lúc submit: 4 task đầu tạo worker, 20 task tiếp theo vào queue, 4 task sau tạo thêm worker, task kế tiếp bị xử lý theo rejection policy. Trong thực tế worker hoàn thành task liên tục nên thứ tự và số lượng thay đổi. Tác vụ chạy trực tiếp trên worker mới cũng có thể bắt đầu trước một số task đang chờ queue.

**Điểm sáng TCEX:** Asset Orchestrator khảo sát được `core=200`, `max=1000`, `new LinkedBlockingQueue<>()`. Vì queue gần như không giới hạn (giới hạn mặc định Integer.MAX_VALUE), task thường được enqueue khi đã đạt core; max size hầu như không phát huy trong điều kiện thông thường. Backlog và memory có thể tăng. Đây là phân tích hành vi code, không phải kết quả benchmark.

**Trả lời mẫu:** ThreadPoolExecutor ưu tiên tạo worker đến core size, sau đó đưa task vào queue. Chỉ khi queue không nhận được task thì pool mới thử tăng đến max size. Nếu cả pool và queue đều không đáp ứng, rejection policy được gọi. Em nhận thấy trong Asset Orchestrator có unbounded queue nên max size 1000 không có nghĩa pool thực tế sẽ tự tăng tới 1000 thread khi tải tăng.

### Câu 13. Làm sao chọn số lượng Thread phù hợp? Tăng Thread có luôn tăng hiệu năng không?

Không có một con số tối ưu chung. Trước hết xác định workload là CPU-bound hay I/O-bound; xác định CPU thực sự khả dụng (kể cả container limit), connection pool, latency, rate limit, memory và mục tiêu throughput. Sau đó thử tải, quan sát và điều chỉnh.

Một heuristic tham khảo cho platform thread với workload ổn định là N ≈ CPU cores × target utilization × (1 + wait time / compute time). Ví dụ 4 core, utilization mục tiêu 0,8, thời gian chờ 40 ms và tính toán 10 ms cho khoảng 16 worker. Đây chỉ là điểm bắt đầu, không vượt qua giới hạn DB hay external service và không phải công thức tối ưu phổ quát.

Cần theo dõi: active worker, queue depth, queue wait time, rejection, CPU, memory, DB connection pending, downstream latency, timeout, throughput và p95/p99 latency.

**Trả lời mẫu:** Em chọn thread pool theo đặc điểm workload và capacity của toàn hệ thống. CPU-bound thường bắt đầu gần số core; I/O-bound có thể dùng nhiều concurrency hơn. Nhưng nếu DB chỉ phục vụ được một số request đồng thời thì thêm thread chỉ làm tăng thời gian chờ. Em sẽ đo queue depth, latency, CPU và DB connection pool trước khi quyết định tăng pool, thay vì giả định tăng thread luôn tốt.

---

## 5. Future, CompletableFuture và Async

### Câu 14. Future và CompletableFuture khác nhau như thế nào? get và join có block không?

Future đại diện cho kết quả của một tác vụ có thể chưa hoàn thành, hỗ trợ `get`, `isDone`, `cancel`. CompletableFuture triển khai Future và CompletionStage, cho phép ghép các bước, xử lý callback và kết hợp nhiều kết quả.

```java
CompletableFuture<Integer> a =
    CompletableFuture.supplyAsync(() -> loadA(), executor);
CompletableFuture<Integer> b =
    CompletableFuture.supplyAsync(() -> loadB(), executor);
CompletableFuture<Integer> sum = a.thenCombine(b, Integer::sum);
int result = sum.join();
```

| API | Ý nghĩa |
|---|---|
| runAsync | Chạy công việc không trả giá trị |
| supplyAsync | Chạy công việc có kết quả |
| thenApply | Biến đổi kết quả |
| thenCompose | Ghép bước tiếp theo trả về Future, tránh Future lồng nhau |
| thenCombine | Kết hợp hai Future |
| allOf | Chờ completion của nhiều Future; không tự gom các giá trị |
| exceptionally | Chuyển exception thành kết quả thay thế |
| whenComplete | Quan sát kết quả hoặc lỗi |

`get()` và `join()` đều có thể block khi Future chưa hoàn tất. `get()` dùng checked exception, có overload timeout; `join()` thường báo lỗi bằng CompletionException (cancellation có thể ném CancellationException). Các method async không truyền executor thường dùng common ForkJoinPool theo mặc định của CompletableFuture (có ngoại lệ tùy cấu hình/runtime). Method không có hậu tố Async có thể chạy trên thread hoàn thành stage hoặc thread đăng ký tùy thời điểm.

**Liên hệ TCEX:** Batch transfer dùng Future để submit từng transaction rồi tổng hợp; upload S3 dùng CompletableFuture và `allOf().join()` để đợi các file. Xử lý exception riêng từng file giữ được kết quả các file khác. Async không có nghĩa API không chờ.

**Trả lời mẫu:** Future chủ yếu đại diện kết quả của task và cho phép chờ bằng get. CompletableFuture bổ sung khả năng chaining, callback và kết hợp nhiều task, nên phù hợp khi workflow có nhiều bước phụ thuộc hoặc độc lập. Cả get và join đều có thể block. Trong TCEX, upload nhiều file dùng CompletableFuture để chạy đồng thời và allOf để đợi toàn bộ kết quả; cần giới hạn executor vì S3 vẫn là downstream có capacity hữu hạn.

### Câu 15. @Async trong Spring hoạt động như thế nào? Có những hạn chế gì?

Spring thường dùng proxy intercept lời gọi tới method @Async trên bean được quản lý. Proxy submit task tới executor rồi trả về cho caller; worker chạy method. Cần bật async support (ví dụ @EnableAsync). Với proxy mode thông thường, self-invocation (gọi nội bộ cùng object) không đi qua proxy nên có thể không chạy async.

```java
@Service
class NotificationService {
    @Async("notificationExecutor")
    public CompletableFuture<Void> notifyTeams(String msg) {
        sendToTeams(msg);
        return CompletableFuture.completedFuture(null);
    }
}
// Bean khác gọi notificationService.notifyTeams(...)
```

Ví dụ dùng executor có tên đã được khai báo; không phải cấu hình thực tế đã xác nhận trong Maserati. Method `void @Async` không trả exception trực tiếp về caller; có thể dùng AsyncUncaughtExceptionHandler hoặc log/monitor. Future cho phép theo dõi kết quả và lỗi. Transaction context thường gắn với thread, không tự truyền sang worker; security context/MDC/ThreadLocal cũng cần cơ chế truyền riêng nếu cần. Nếu task phải đọc dữ liệu vừa ghi, cần đảm bảo commit trước khi worker đọc hoặc dùng cơ chế after-commit/outbox phù hợp.

**Liên hệ iOptima:** `NotifyTeamsService` có @Async, source có @EnableAsync nhưng khảo sát chưa xác định executor cụ thể. Không suy diễn mặc định pool nào, vì còn phụ thuộc cấu hình Spring Boot, bean và production.

**Trả lời mẫu:** @Async trong Spring thường hoạt động qua proxy, khi bean khác gọi method thì proxy chuyển task sang executor. Caller không cần chờ toàn bộ method hoàn thành. Tuy nhiên self-invocation có thể bỏ qua proxy, exception của void method không trả trực tiếp về caller và transaction không tự truyền sang thread mới. Em dùng @Async cho tác vụ phụ phù hợp; với workflow tài chính cần phục hồi sau restart thì message queue hoặc cơ chế durable phù hợp hơn.

---

## 6. Virtual Thread và Backpressure

### Câu 16. Virtual Thread là gì? Giải quyết vấn đề gì và khi nào nên sử dụng?

Virtual Thread (luồng ảo, chính thức từ Java 21) là thread nhẹ được JVM quản lý, được mount lên carrier platform thread khi thực thi. Với nhiều thao tác blocking I/O được hỗ trợ, JVM có thể unmount virtual thread khi chờ, để carrier phục vụ task khác. Nhờ vậy thread-per-task có thể mở rộng tốt hơn so với tạo rất nhiều platform thread.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> result = executor.submit(() -> callRemoteService());
    System.out.println(result.get());
}
```

Virtual Thread không làm CPU-bound chạy nhanh hơn, không tự biến API thành non-blocking và không làm DB tăng connection. Không cần pool virtual thread để tái sử dụng như platform thread; giới hạn truy cập tài nguyên bằng semaphore, connection pool, rate limiter hoặc cấu trúc phù hợp. Một số blocking operation có thể giữ carrier tùy Java version và loại code; không nên khẳng định mọi thao tác block đều unmount. Pinning liên quan monitor đã được cải thiện ở các Java version mới hơn Java 21, nên cần xét version thực tế.

**Liên hệ TCEX:** Retry OLAP của Trading Data Hub dùng virtual-thread-per-task executor và Semaphore(10). Virtual thread giảm chi phí quản lý task I/O; semaphore giới hạn vùng xử lý downstream. Phải xác nhận vị trí acquire/release khi phân tích giới hạn cụ thể.

**Trả lời mẫu:** Virtual thread là thread nhẹ do JVM quản lý, phù hợp với nhiều task blocking I/O vì trong nhiều trường hợp JVM có thể giải phóng carrier khi virtual thread chờ. Nó không làm công việc CPU-bound nhanh hơn và không làm database phục vụ được vô hạn request. Ví dụ retry OLAP trong TCEX dùng virtual thread nhưng vẫn kết hợp semaphore để bảo vệ downstream.

### Câu 17. Backpressure là gì? Điều gì xảy ra khi Thread Pool và Queue đầy?

Backpressure (áp lực ngược) là cơ chế làm chậm hoặc giới hạn bên gửi khi bên xử lý không theo kịp, nhằm tránh backlog tăng vô hạn và cạn tài nguyên.

| Rejection Policy | Hành vi khi executor đang chạy nhưng quá tải |
|---|---|
| AbortPolicy | Ném RejectedExecutionException |
| CallerRunsPolicy | Caller tự thực thi task |
| DiscardPolicy | Bỏ task mới |
| DiscardOldestPolicy | Bỏ task đầu queue rồi thử submit lại |

CallerRuns làm caller chậm lại, từ đó có thể giảm tốc độ submit. Không đảm bảo không mất task trong mọi tình huống: khi executor shutdown, CallerRunsPolicy không chạy task; process crash vẫn mất task trong memory. Nếu caller là Kafka I/O thread, nó có thể bị block khi quá tải. Discard policy không phù hợp cho task nghiệp vụ quan trọng nếu không có cơ chế xử lý bổ sung.

```text
Producer nhanh -> Queue đầy -> Worker không theo kịp
                           -> CallerRuns / Reject / giới hạn admission
                           -> tốc độ nhận việc giảm
```

**Liên hệ TCEX:** Callback sequence order dùng bounded queue 500 và CALLER_RUNS theo cấu hình khảo sát. Go Market Data cũng dùng channel buffer 1000 theo partition; gửi vào channel có thể block khi buffer đầy. Cả hai là ví dụ backpressure ở các phạm vi khác nhau.

**Trả lời mẫu:** Backpressure là cách hệ thống hạn chế tốc độ nhận việc khi khả năng xử lý không đủ. Với thread pool, nếu worker đã đạt max và queue đầy thì rejection policy được kích hoạt. TCEX có CallerRuns để caller tự chạy task thay vì bỏ ngay khi pool đang hoạt động; đổi lại caller bị chậm và có thể ảnh hưởng Kafka I/O thread. Em cần cân nhắc timeout, giới hạn queue và đo queue depth để tránh quá tải kéo dài.

---

## 7. Ứng dụng trong hệ thống phân tán

### Câu 18. Multithreading và Asynchronous được sử dụng thế nào trong TCEX và iOptima?

Có ba phạm vi: trong JVM (thread pool, CompletableFuture, @Async, concurrent collection), trong Go process (goroutine, channel, mutex), giữa các instance/service (Kafka, RabbitMQ, Redis lock, DB transaction và state check). Các cơ chế có thể kết hợp trong cùng một workflow.

**Trả lời mẫu:** Trong iOptima, RabbitMQ được dùng để tách các pha đặt lệnh như snapshot, payment và hedging; @Async được dùng cho notification và một số tác vụ phụ. Job maturity dùng parallelStream và ConcurrentHashMap để lấy và gom dữ liệu. Trong TCEX, Trading Orchestrator có pool riêng cho callback Kafka; Asset Orchestrator dùng Future cho batch transfer; Business Management dùng CompletableFuture upload file và Trading Data Hub dùng virtual thread kết hợp semaphore. Các service Go dùng goroutine, channel và mutex. Điểm em rút ra là message queue tổ chức workflow bất đồng bộ, còn thread pool hoặc goroutine tổ chức việc thực thi bên trong service. Khi có dữ liệu chung, vẫn phải xử lý concurrency control và tính nhất quán.

### Câu 19. Thread Pool và Message Queue khác nhau thế nào? Tại sao RabbitMQ phù hợp Background Job hơn tạo Thread trực tiếp?

| Thread Pool | Message Queue |
|---|---|
| Quản lý thực thi bên trong process | Truyền công việc giữa process hoặc các pha |
| Task queue thường trong RAM | Broker có thể lưu message tùy cấu hình |
| Restart có thể mất task | Có thể redelivery/replay tùy broker và cấu hình |
| Quản lý worker, queue, rejection | Routing, delivery, ACK/offset, retry theo thiết kế |

Không phải mọi background task cần broker. Với notification không quan trọng có thể dùng executor; với payment hoặc workflow dài cần phục hồi, phải có cơ chế durable phù hợp. Broker không mặc định đảm bảo message không mất: cần xem publisher confirm/ack, durability, consumer ACK, retry và idempotency.

**Liên hệ iOptima:** Take Profit job tạo Early Exit order, cập nhật trạng thái và publish snapshot để tiếp tục workflow. Create Order trả HTTP response sau pha ban đầu; các bước tiếp theo dùng message. Nếu chỉ tạo Thread, process restart có thể làm mất công việc đang chờ mà không có bản ghi phục hồi.

**Trả lời mẫu:** Thread pool giải quyết cách một process thực thi và giới hạn task, còn message queue giúp tách workflow giữa các thành phần và thời điểm xử lý. Với payment và hedging của iOptima, dùng RabbitMQ phù hợp hơn tự tạo thread vì có thể lưu và giao lại message theo cấu hình, đồng thời consumer có thể chạy ở instance khác. Tuy nhiên message queue không tự đảm bảo exactly-once, nên em vẫn cần quản lý trạng thái, retry và idempotency.

### Câu 20. Tại sao cần Distributed Lock thay vì synchronized? Vì sao vẫn cần Transaction và Idempotency?

`synchronized` chỉ điều phối thread dùng cùng monitor trong JVM. Distributed Lock (khóa phân tán) điều phối nhiều instance qua một hệ thống khóa chung, ví dụ Redis. Database row lock điều phối các transaction cạnh tranh dữ liệu trong cùng DB. Có thể chọn DB lock/conditional update thay cho distributed lock tùy bài toán.

```text
Redis lock theo business key
    -> đọc/kiểm tra trạng thái
    -> DB transaction cập nhật dữ liệu
    -> commit
    -> nhả lock
```

Giả định transaction commit trước unlock và mọi đường ghi liên quan tuân thủ quy tắc bảo vệ; cần kiểm tra ranh giới transaction thực tế. Lock chỉ bảo vệ trong thời gian có hiệu lực, có thể hết lease hoặc gặp sự cố. Transaction bảo vệ nhóm thao tác DB, không rollback được external payment. Idempotency bảo vệ nghiệp vụ khi message được xử lý lại sau khi lock đã nhả; state check cần được thực hiện an toàn trước cạnh tranh.

**Trả lời mẫu:** synchronized chỉ có tác dụng trong JVM, nên khi nhiều instance cùng xử lý một order thì cần cơ chế phối hợp chung như Redis lock hoặc DB lock. Nhưng Redis lock có thể hết lease và message có thể quay lại sau khi lock đã được giải phóng. Transaction giúp đảm bảo các thao tác DB nhất quán, còn idempotency và state check giúp xử lý lại không tạo tác động nghiệp vụ trùng. Ba cơ chế giải quyết ba vấn đề khác nhau.

---
## 8. Các ví dụ thực tế iOptima

### 8.1. Notification bằng @Async

**Vị trí:** Maserati, `NotifyTeamsService.java`, method `sendNotifyTeamsWithTitleAndContent`.

```java
@Async
public void sendNotifyTeamsWithTitleAndContent(String title, String content) {
    sendNotifyTeamsWithConfigChannel(title, content, Strings.EMPTY);
}
```

Notification thường là tác vụ phụ của payment, maturity hoặc hedging. Nếu luồng nghiệp vụ phải chờ Teams, độ trễ external service sẽ ảnh hưởng caller. Chuyển notification sang executor giúp caller tiếp tục, nhưng worker vẫn có thể block khi gọi Teams. Cần theo dõi exception của void method và xử lý timeout; nếu thông báo bắt buộc phải gửi, cần cơ chế durable hoặc retry phù hợp.

**Điểm chưa xác minh:** Executor mặc định thực tế, giới hạn thread và queue, cấu hình production. Không khẳng định đang dùng một pool cụ thể. Cũng cần kiểm tra lời gọi đi qua proxy hay không.

**Trả lời mẫu:** Trong Maserati, em thấy @Async được dùng cho notification để không bắt nghiệp vụ chính chờ external service. Đây là xử lý bất đồng bộ trong cùng process, không phải cơ chế lưu công việc bền vững như message broker. Nếu notification quan trọng thì vẫn cần theo dõi lỗi và cơ chế phục hồi phù hợp.

### 8.2. RabbitMQ chia workflow đặt lệnh thành nhiều pha

```text
HTTP Create Order
  -> Validate, tạo entity, Hold Limit (trong giờ), DB commit
  -> Publish Snapshot qua RabbitMQ, trả HTTP response

Snapshot -> Re-pricing -> ký hợp đồng
  -> RabbitMQ Payment -> H2H Payment
  -> RabbitMQ Initial Hedging -> Pulse
  -> Kafka kết quả Hedging -> cập nhật tài sản, trạng thái cuối
```

HTTP 200 chỉ xác nhận pha tạo lệnh ban đầu, không phải toàn bộ nghiệp vụ hoàn tất. Với lệnh ngoài giờ, trạng thái có thể là WAIT_TO_TRADING_SESSION và chưa thanh toán ngay. Các pha có trạng thái trung gian, kiểm tra trạng thái và cơ chế bù trừ khi lỗi. Ví dụ payment timeout có thể cần inquiry; payment thành công nhưng hedging lỗi có thể chuyển sang hủy và hoàn tiền.

Cấu hình khảo sát: `prefetch-count: 100`; YAML payment queue có `concurrency: "2"`. Factory có setPrefetchCount và setGlobalQos, nhưng chưa xác minh đầy đủ listener thực tế có sử dụng giá trị concurrency hay không. Prefetch là giới hạn delivery chưa ACK theo QoS và phạm vi áp dụng, không phải số thread. Concurrency là số consumer/worker chạy đồng thời. Một số listener bắt exception rồi log, nên cần kiểm tra ACK mode và retry policy trước khi kết luận broker tự giao lại message.

**Điểm cần lưu ý:** Publish snapshot ở controller sau DB transaction có rủi ro dual write: DB đã commit nhưng publish thất bại, order còn CREATED và limit vẫn hold. Transactional Outbox là đề xuất cải thiện, không phải implementation đã xác nhận.

**Trả lời mẫu:** Em thấy iOptima dùng RabbitMQ để chia workflow đặt lệnh thành các pha dài như snapshot, payment và hedging. Khác với việc chỉ tạo thread, message broker có thể lưu và giao lại công việc tùy cấu hình, đồng thời giúp scale consumer giữa nhiều instance. Đổi lại hệ thống phải quản lý trạng thái trung gian, timeout, retry và idempotency. Không thể xem HTTP 200 là trạng thái cuối của order.

### 8.3. Redis Lock trong Hedging Consumer

**Vị trí:** Maserati, HedgingConsumer; wrapper Redis Lock sử dụng Redisson Fair Lock theo khảo sát.

```java
redisLockClient.rLock(
    UtilsClass.genLockKeyHedgingMessage(message.getTpOrderId()),
    () -> hedgingHandler.processHedgingMessage(
        message, hedgingInfo, rabbitMessages)
);
```

Lock theo order ID giúp hạn chế việc nhiều instance cùng xử lý một order, trong khi các order khác vẫn có thể xử lý đồng thời. Không nên lock global vì làm giảm concurrency không cần thiết. Redis lock được kết hợp với kiểm tra trạng thái và thao tác DB; không tự đảm bảo idempotency hoặc exactly-once.

Lease khoảng 120 giây theo code khảo sát; nếu xử lý lâu hơn lease, instance khác có thể lấy lock trước khi task cũ kết thúc. Fixed lease không tự được gia hạn như watchdog trong các chế độ phù hợp của Redisson. Khi unlock cần kiểm tra đúng chủ sở hữu (`isHeldByCurrentThread()` trong trường hợp RLock tương ứng), không chỉ `isLocked()`. Cần xem timeout, thời điểm DB commit và external side effect.

**Trả lời mẫu:** Hedging có thể nhận lại event hoặc cạnh tranh cập nhật cùng order, nên Maserati dùng Redis lock theo order ID để phối hợp giữa nhiều JVM. Em hiểu lock chỉ giảm xử lý đồng thời, không bảo đảm nghiệp vụ chỉ xảy ra một lần. Nếu message được giao lại sau khi lock nhả, vẫn cần kiểm tra trạng thái và idempotency. Lease hết hạn cũng là rủi ro cần tính tới.

### 8.4. parallelStream và ConcurrentHashMap trong Maturity

**Vị trí:** `PaymentMaturityContractService.java`. Code khảo sát rút gọn:

```java
subList.parallelStream().forEach(ids -> {
    assetRepository.findAllByProductIdIn(ids)
        .forEach(a -> assetEntityMap.put(a.getProductId(), a));
    // Tương tự với note order và product info
});
```

Các nhóm product được lấy dữ liệu đồng thời; ConcurrentHashMap bảo vệ các thao tác put/get trên map. `parallelStream()` thường sử dụng ForkJoinPool chung trong cách gọi thông thường; hành vi cụ thể có thể phụ thuộc context executor. Dùng parallelStream không có nghĩa mỗi phần tử có một thread mới. Transaction gắn với thread không tự truyền sang worker; không chia sẻ EntityManager hoặc entity mutable không an toàn giữa thread.

Rủi ro: mỗi worker truy vấn repository, có thể tăng số query đồng thời và làm cạn connection pool. Nếu product trùng key thì kết quả overwrite còn phụ thuộc nghiệp vụ; ConcurrentHashMap không quyết định giá trị nào đúng. Khi cần giới hạn rõ theo nghiệp vụ, cân nhắc executor riêng với bounded concurrency hoặc cải thiện bulk query trước khi tăng song song.

**Trả lời mẫu:** Job maturity chia danh sách product thành các nhóm để lấy dữ liệu đồng thời và gom kết quả vào ConcurrentHashMap. Điều này giúp tận dụng thời gian chờ DB, nhưng em không mặc định parallelStream luôn nhanh hơn. Nếu query nhiều, DB pool có thể là bottleneck và việc tăng parallelism chỉ làm tăng contention. Em sẽ xem số query, pool capacity và đo thời gian xử lý trước khi tối ưu.

---

## 9. Các ví dụ thực tế TCEX

### 9.1. Thread Pool riêng cho Kafka callback – Trading Orchestrator

**Vị trí:** `genesis/trading/trading-orchestrator`, luồng publish order sang Matching Engine và cập nhật sequence sau khi producer hoàn thành.

```java
messageProducer.publishWithHeaderAsync(...)
    .whenCompleteAsync((result, error) -> {
        if (error != null) {
            errHandler.accept(error);
        } else {
            OrdersEntity order = defaultOrderService
                .updateSequenceNum(ordersEntity, result);
            successHandler.accept(result, order);
        }
    }, customThreadPool);
```

```yaml
update-sequence-order:
  core-pool-size: 20
  max-pool-size: 50
  queue-capacity: 500
  rejection-policy: CALLER_RUNS
```

**Vấn đề:** Callback có DB operation. Nếu callback chạy trên thread hoàn thành Kafka send (có thể là producer I/O thread), việc chờ DB có thể cản trở gửi message khác. `whenCompleteAsync` với executor riêng tách workload này khỏi thread hoàn thành trong điều kiện pool bình thường.

**Trade-off:** 20 core worker; sau khi đạt core, task vào queue; nếu queue đầy thì tăng tới max 50; sau đó CallerRuns có thể khiến thread submit tự chạy callback. Khi pool đầy, sự cô lập không còn tuyệt đối. CallerRuns có thể tạo backpressure nhưng không đảm bảo durability, và khi shutdown có thể bỏ task. Kafka broker ACK cũng không đồng nghĩa Matching Engine đã xử lý order.

**Điểm sáng:** Pool có comment liên hệ giới hạn DB pool trong khảo sát. Điều này thể hiện cần thiết kế concurrency theo downstream capacity, không chỉ số worker. Cần kiểm tra thực tế connection pool và tải đồng thời từ các nghiệp vụ khác.

**Trả lời mẫu:** Khi TCEX gửi order sang Kafka, callback sau kết quả gửi cần cập nhật sequence trong database. Hệ thống dùng whenCompleteAsync với thread pool riêng để tránh thực hiện DB I/O trên producer thread trong điều kiện bình thường. Pool có queue giới hạn và CallerRuns để tạo áp lực ngược khi quá tải. Em thấy đây là sự đánh đổi giữa throughput, latency và khả năng bảo vệ downstream; nếu DB chậm hoặc pool đầy thì caller vẫn có thể bị block.

### 9.2. Future và Batch Transfer – Asset Orchestrator

**Vị trí:** `AssetServiceImpl.java`.

```java
for (TxAssetDto tx : txs) {
    futures.add(Pair.of(
        tx.getTxHistory().getExternalTransactionId(),
        poolBrokerTransfer.submit(() -> {
            transferAssetNewTx(tx);
            return tx;
        })
    ));
}
// Sau đó lấy kết quả từng Future và xử lý lỗi theo transaction.
```

Executor theo khảo sát:

```java
new ThreadPoolExecutor(coreSize, maxSize,
    60L, TimeUnit.MILLISECONDS,
    new LinkedBlockingQueue<>());
// Mặc định core = 200, max = 1000
```

Các transaction có thể chạy đồng thời nếu độc lập; nếu dùng chung account hoặc dữ liệu nghiệp vụ thì vẫn phải đảm bảo concurrency control ở tầng xử lý. Future.get khi chưa hoàn thành sẽ block thread tổng hợp. Duyệt Future theo thứ tự submit có thể khiến kết quả của task đã xong phía sau phải đợi task chậm phía trước; nếu cần xử lý theo thứ tự hoàn thành có thể cân nhắc CompletionService.

**Điểm sáng:** Queue gần như không giới hạn khiến maxPoolSize 1000 ít được dùng, backlog có thể tăng nếu tốc độ đến lớn hơn tốc độ phục vụ. KeepAliveTime trong trích đoạn là 60 milliseconds, không phải 60 seconds. Cần xác minh cấu hình đầy đủ và mục đích thiết kế trước khi thay đổi. Tên `transferAssetNewTx` không đủ để kết luận propagation transaction; phải đọc implementation và proxy call.

**Trả lời mẫu:** Asset Orchestrator submit từng transfer vào ExecutorService rồi dùng Future để gom kết quả theo transaction. Điều này phù hợp khi các transaction độc lập. Khi xem cách ThreadPoolExecutor hoạt động, em nhận thấy unbounded queue có thể làm max size không phát huy vì task được enqueue ngay sau khi đạt core. Nếu tải kéo dài, queue tăng và latency có thể xấu đi. Đây là rủi ro từ thiết kế, chưa phải kết quả đo production.

### 9.3. CompletableFuture upload S3 – Business Management

**Vị trí:** `TaxConfigServiceImpl.java`. Code rút gọn theo khảo sát:

```java
var futures = attachments.stream()
    .map(att -> CompletableFuture
        .runAsync(() -> s3Caller.uploadBytesFile(att))
        .thenApply(v -> new UploadResult(att, null))
        .exceptionally(ex -> new UploadResult(att, ex)))
    .toList();
CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
```

Mỗi file upload tương đối độc lập; gom kết quả thành công/thất bại riêng. Nếu upload tuần tự 2s, 3s, 1s thì tổng khoảng 6s; nếu đủ capacity và không tranh chấp, upload đồng thời có thể gần 3s. Đây là ví dụ lý tưởng, không phải benchmark. `allOf` không tự trả danh sách kết quả; cần đọc từng Future sau khi hoàn tất. Exceptionally giúp giữ lỗi ở từng file, nhưng không tự rollback file đã upload nếu nghiệp vụ tổng thể cần hủy.

**Trade-off:** runAsync không truyền executor riêng trong đoạn đã khảo sát. Common pool có thể bị chiếm bởi blocking I/O; cần giới hạn input, concurrency, timeout và xem chi phí bộ nhớ của file. Nếu S3 call chậm, caller chờ allOf vẫn có thể chậm.

**Trả lời mẫu:** Business Management dùng CompletableFuture để upload nhiều file độc lập lên S3 đồng thời. allOf().join() đợi các upload hoàn tất, exceptionally chuyển lỗi thành kết quả từng file. Em hiểu Async giúp tận dụng thời gian chờ I/O chứ không làm từng upload tự nhanh hơn. Với nhiều file, em cần giới hạn số task và kiểm soát executor, vì S3 và HTTP connection pool vẫn có giới hạn.

### 9.4. Virtual Thread và Semaphore – Retry OLAP

**Vị trí:** Trading Data Hub, `RetryJobListener.java`.

Theo khảo sát: chunkSize = 200, gom các record theo order ID bằng groupingByConcurrent, dùng `Executors.newVirtualThreadPerTaskExecutor()` để thực thi task theo nhóm và Semaphore(10) để giới hạn vùng xử lý. Cần đối chiếu vị trí acquire/release thực tế để xác định giới hạn chính xác.

```text
Record lỗi -> chia chunk 200 -> nhóm theo order ID
           -> virtual thread cho từng nhóm
           -> Semaphore: tối đa 10 permit trong vùng bảo vệ
           -> xử lý downstream -> tổng hợp kết quả lỗi
```

Code minh họa mẫu acquire/release an toàn (không phải trích nguyên implementation):

```java
Semaphore permits = new Semaphore(10);
void process() throws InterruptedException {
    permits.acquire();
    try {
        callDownstream();
    } finally {
        permits.release();
    }
}
```

Nếu acquire bị interrupt thì không đi vào try/finally, tránh release khi chưa có permit. Giới hạn 10 áp dụng cho các task dùng chung semaphore, không phải giới hạn toàn cluster. Virtual thread không loại bỏ nhu cầu timeout và giới hạn backlog; nên quản lý executor lifecycle. Nhóm theo order có thể giúp tổ chức xử lý các record cùng order, nhưng không tự đảm bảo thứ tự nếu nội bộ nhóm hoặc nguồn input sai thứ tự.

**Trả lời mẫu:** Retry OLAP dùng virtual thread cho nhiều task chờ I/O, đồng thời semaphore giới hạn concurrency. Em thấy hai cơ chế giải quyết hai bài toán khác nhau: virtual thread giảm chi phí thực thi task, semaphore bảo vệ capacity của tài nguyên. Nếu chỉ tạo virtual thread mà không giới hạn DB call thì hệ thống vẫn có thể quá tải.

### 9.5. Matching Engine – BTree, RWMutex và price-time priority

**Vị trí:** `engine.go`. Một engine theo trading pair theo khảo sát.

```go
type MatchingEngine struct {
    BidQueue  *btree.BTree
    AskQueue  *btree.BTree
    OrderData sync.Map
    BidLock   sync.RWMutex
    AskLock   sync.RWMutex
}
```

Matching Engine lưu price level bằng BTree, các order trong cùng level theo cấu trúc linked list để duy trì time priority, sync.Map hỗ trợ tra cứu order. Buy order cần match phía ask, sell order cần match phía bid. Code khóa phía đối diện trong đoạn match; nếu còn quantity thì tiếp tục xử lý add limit order.

```text
Buy  -> khóa Ask -> match -> nhả khóa -> nếu còn dư, add Bid
Sell -> khóa Bid -> match -> nhả khóa -> nếu còn dư, add Ask
```

**Tại sao khóa theo side?** BTree và linked list không mặc định thread-safe. Khóa riêng có thể giảm tranh chấp so với global lock nếu thao tác độc lập. RWMutex cho phép nhiều reader với RLock hoặc một writer với Lock; không đồng nghĩa mọi read đều thực tế dùng RLock. Tách lock làm reasoning phức tạp hơn: cần kiểm tra invariant hai phía, phạm vi match/add, cancel, thứ tự lấy lock và cách engine serialize input. `sync.Map.Load` rồi `Store` không tự thành một thao tác check-and-insert nguyên tử. Không kết luận buy và sell chắc chắn được xử lý song song chỉ từ cấu trúc khóa.

**Trả lời mẫu:** Matching Engine sử dụng BTree để quản lý price level và linked list để giữ time priority trong cùng mức giá. Vì các cấu trúc có thể được truy cập đồng thời, engine có RWMutex riêng cho bid và ask, giúp giới hạn phạm vi tranh chấp. Tuy nhiên, tách lock phải đi kèm kiểm soát thứ tự và invariant, vì bước match và add có thể liên quan cả hai phía. Em không đánh đổi tính đúng đắn của price-time priority chỉ để tăng concurrency.

### 9.6. Goroutine, Channel, WaitGroup – tải snapshot nhiều page

**Vị trí:** `tradingorchestrator.go`. Page đầu trả thông tin tổng số page; các page sau được fetch đồng thời.

```go
for page := 2; page <= totalPages; page++ {
    wg.Add(1)
    go fetchPageWork(page, ctx, resultChannel, &wg)
}
go func() {
    wg.Wait()
    close(resultChannel)
}()
for result := range resultChannel {
    collect(result)
}
```

Đây là code minh họa đã rút gọn. Worker phải gọi `defer wg.Done()`; cần truyền context cho I/O và xử lý cancellation. Channel truyền kết quả; WaitGroup đợi toàn bộ producer hoàn thành rồi đóng channel; context cancel báo các goroutine dừng khi có lỗi, nhưng tác vụ cần chủ động tôn trọng context. Không được đóng channel khi vẫn còn sender đang gửi.

**Trade-off:** Goroutine nhẹ nhưng HTTP connection, bộ nhớ và service downstream có giới hạn. Tạo một goroutine mỗi page có thể quá nhiều khi số page lớn. Kết quả theo thứ tự hoàn thành, không tự theo page number. Nếu snapshot cần nhất quán giữa các page thì còn phải xem version/snapshot token hoặc cơ chế phía API; fetch song song không tự đảm bảo snapshot nhất quán.

**Trả lời mẫu:** Matching Engine fetch snapshot nhiều page bằng goroutine, dùng channel để gom kết quả và WaitGroup để biết khi nào tất cả worker hoàn thành. Context cancellation giúp phối hợp dừng khi có lỗi. Em thấy đây là cách tận dụng concurrency cho các request I/O độc lập, nhưng cần giới hạn số request đồng thời và bảo đảm snapshot nhất quán nếu dữ liệu đang thay đổi.

### 9.7. Kafka Partition Worker và Batch Processor – Market Data

**Phạm vi:** Market Data Service (Go). Worker theo partition, channel buffer 1000; batch size 50, linger 10 ms theo cấu hình khảo sát.

```go
// Rút gọn behavior khảo sát
for message := range claim.Messages() {
    c.partitionProcessors[partition] <- message
    session.MarkMessage(message, "")
}
```

```text
Kafka partition -> buffered channel -> worker
   -> batch processor (ngưỡng size hoặc timer)
   -> PostgreSQL transaction: event log, upsert, history, tracker
   -> commit
   -> Redis pipeline cập nhật cache
   -> publish dữ liệu cho adapter
```

Worker theo partition giúp giữ thứ tự ở phạm vi worker nếu không tiếp tục fan-out làm đảo thứ tự. Các partition có thể xử lý độc lập. Kafka bảo đảm thứ tự record trong một partition, không đảm bảo toàn topic hoặc thứ tự hoàn thành của handler async. Việc dùng trading pair làm key hỗ trợ routing cùng pair vào một partition với partitioner và cấu hình phù hợp.

Batch giảm overhead transaction/Redis round-trip; đổi lại event phải chờ gom nhóm. Linger 10ms là ngưỡng timer cấu hình, không phải giới hạn end-to-end latency vì còn queue, DB và scheduling. Một batch chạy chậm có thể làm channel đầy và consumer bị block khi enqueue. Pipeline giảm RTT, không đảm bảo atomicity.

**Rủi ro MarkMessage:** Source khảo sát đánh dấu message ngay sau enqueue, trước khi worker xử lý hoàn tất. Mark không đồng nghĩa offset đã lập tức được commit lên broker; cần kiểm tra Sarama commit config và rebalance. Nếu offset đã commit mà process crash trước DB commit, event có thể bị bỏ qua khi restart. Để hướng tới at-least-once nghiệp vụ, thường chỉ mark offset khi xử lý thành công và bảo đảm commit theo tiến độ liên tục của partition; nếu xử lý song song không được commit vượt qua record chưa xong. Consumer vẫn cần idempotency vì crash sau DB commit trước offset commit có thể gây redelivery.

**Rủi ro Redis:** DB commit trước cache; Redis update lỗi có thể để cache stale hoặc thiếu một phần. Code khảo sát chỉ log lỗi, chưa thấy retry/reconciliation đầy đủ. Cache được rebuild khi startup. Đường ghi Redis đã thấy, đường đọc thực tế chưa xác nhận; không khẳng định API đang đọc Redis hoặc hiệu năng đã cải thiện bao nhiêu.

**Trả lời mẫu:** Market Data nhận Kafka message vào channel theo partition rồi worker xử lý và gom batch, giảm số transaction và network round-trip. Em chú ý cách hệ thống giữ thứ tự và tạo backpressure khi channel đầy. Một điểm em muốn kiểm tra thêm là MarkMessage xảy ra ngay sau enqueue; nếu offset được commit trước khi DB xử lý xong thì crash có thể làm bỏ qua event. Đây là rủi ro từ source, cần xác nhận cấu hình production trước khi kết luận. Với phần cache, DB commit trước Redis giúp tránh cache dữ liệu rollback nhưng vẫn cần tính tới Redis failure.

---

## 10. Tư duy kỹ thuật khi phỏng vấn CTO

### 10.1. Các điểm sáng nên ưu tiên

| Phát hiện hoặc quyết định | Năng lực thể hiện | Câu hỏi gợi mở |
|---|---|---|
| Kafka callback dùng pool riêng | Cô lập blocking I/O khỏi producer | whenCompleteAsync, executor |
| Unbounded queue khiến max size ít tác dụng | Hiểu implementation thay vì chỉ nhìn config | ThreadPoolExecutor, rejection |
| CallerRuns làm chậm caller | Tư duy quá tải và trade-off | Backpressure, latency |
| Virtual thread vẫn cần semaphore | Phân biệt chi phí thread và resource capacity | CPU/IO, connection pool |
| allOf().join() vẫn chờ | Phân biệt async, parallelism, blocking | Future, callback |
| Redis lock theo order/account | Giới hạn contention theo business key | Race, transaction, idempotency |
| MarkMessage trước xử lý | Quan tâm reliability thay vì chỉ throughput | Offset, crash, replay |
| Batch size và linger | Hiểu throughput/latency trade-off | Batching, ordering |
| Đối chiếu source/config với runtime | Kiểm chứng, không suy diễn benchmark | Monitoring, production config |

### 10.2. Cách kể về một ví dụ kỹ thuật

Công thức: Bài toán -> Vấn đề của cách đơn giản -> Giải pháp đang dùng -> Cơ chế -> Trade-off -> Điều đã học/đề xuất. Khi được hỏi về đóng góp cá nhân, nói rõ phần trực tiếp làm và phần tìm hiểu sau đó. Không kể tất cả 11 ví dụ trong câu mở đầu.

**Câu hỏi: Em học được gì khi tìm hiểu xử lý đa luồng trong dự án?**

**Trả lời mẫu:** Khi khảo sát lại TCEX, em thấy một ví dụ khá rõ là callback sau khi publish Kafka order cần cập nhật sequence trong database. Nếu xử lý DB I/O ngay trên producer thread thì có thể ảnh hưởng khả năng gửi các message tiếp theo, nên hệ thống chuyển callback sang thread pool riêng. Em tìm hiểu thêm về cơ chế core size, max size và queue, rồi nhận ra việc tăng thread không có nghĩa throughput sẽ tăng nếu DB connection pool là bottleneck. Khi quá tải, CallerRuns tạo backpressure nhưng có thể làm caller chậm đi. Qua ví dụ này em hiểu rằng concurrency phải được thiết kế theo khả năng xử lý của cả pipeline, không phải chỉ tối ưu riêng một component.

### 10.3. Cách liên hệ công việc trực tiếp – Take Profit và Order Book Cache

**Take Profit:** Em trực tiếp triển khai logic background job chốt lời tự động. Job kiểm tra điều kiện, tạo Early Exit order và cập nhật trạng thái cấu hình trong transaction, sau đó publish snapshot để chuyển sang bước xử lý tiếp. Đây là ví dụ về việc tách các pha nghiệp vụ và quản lý trạng thái; không nên nói em tự xây RabbitMQ infrastructure hoặc mọi executor. Nếu được hỏi retry/duplicate, giải thích state check, transaction, rủi ro publish sau commit và hướng Outbox như đề xuất nếu chưa triển khai.

**Order Book Cache:** Em tham gia chỉnh sửa cơ chế cache hiện có. Market Data xử lý event theo batch; sau DB commit, Redis được cập nhật bằng các command gom nhóm và pipeline. Em có thể liên hệ thread/goroutine nhận việc, batch xử lý, ordering và backpressure, nhưng không nhận mình xây dựng toàn bộ consumer worker hoặc Matching Engine. Phân biệt Batching (gom dữ liệu), Pipeline (giảm thời gian chờ mạng), Parallelism (thực thi song song) và Asynchronous (cách tổ chức chờ kết quả).

### 10.4. Nếu được hỏi debug hệ thống chậm hoặc quá tải

1. Xác định triệu chứng: latency tăng, throughput giảm, timeout, Kafka lag, memory tăng hay lỗi nghiệp vụ.
2. Theo dõi luồng từ request/broker qua queue/worker đến DB/external service; dùng trace ID, order ID hoặc transaction ID để liên kết log.
3. Xem CPU, active thread, queue depth, queue wait, rejection, GC, DB connection usage và query latency. Thread dump có thể giúp phân biệt worker đang RUNNABLE, BLOCKED hoặc WAITING; không chỉ nhìn tổng thread count.
4. Xác định bottleneck trước khi tăng worker; nếu DB đã quá tải, cần giảm concurrency hoặc tối ưu query. Nếu queue không giới hạn, cân nhắc bounded queue và admission control.
5. Kiểm tra kết quả bằng load test, quan sát p95/p99 latency, throughput và correctness. Không nêu con số cải thiện nếu chưa đo.

**Trả lời mẫu:** Em sẽ không tăng thread ngay. Trước tiên em xem queue có đang tích tụ không, worker đang chờ gì và downstream có đủ capacity không. Ví dụ nếu active thread cao nhưng DB pool đã hết connection thì tăng thread sẽ chỉ làm nhiều task chờ hơn. Sau khi xác định bottleneck, em thay đổi cấu hình hoặc tối ưu bước xử lý tương ứng rồi đo lại latency, throughput và tỷ lệ lỗi.

---

## 11. Câu hỏi đào sâu

Các câu này bổ sung cho 20 câu chính, ưu tiên sau khi đã nắm nền tảng.

### 11.1. AtomicInteger hoạt động thế nào? CAS là gì?

CAS (Compare-And-Set) so sánh giá trị hiện tại với giá trị kỳ vọng, chỉ cập nhật nếu còn khớp. Nếu có thread khác thay đổi trước, thao tác có thể thất bại và thử lại. Đây là nền tảng của nhiều atomic operation. Implementation cụ thể có thể dùng intrinsic/hardware atomic operation, không nhất thiết mọi phép tăng đều là vòng CAS giống nhau. Atomic một biến không bảo vệ invariant nhiều biến.

**Trả lời mẫu:** CAS cho phép cập nhật có điều kiện dựa trên giá trị kỳ vọng, nên nhiều thread có thể cạnh tranh cập nhật mà không cần dùng monitor lock cho từng thao tác. AtomicInteger phù hợp bộ đếm; nếu nghiệp vụ gồm nhiều field phụ thuộc nhau thì em cần cơ chế bảo vệ rộng hơn.

### 11.2. synchronized và ReentrantLock khác nhau thế nào?

Cả hai có mutual exclusion và memory visibility khi dùng đúng. synchronized tự giải phóng khi thoát block, đơn giản; ReentrantLock hỗ trợ tryLock, timeout, lockInterruptibly và fairness tùy cấu hình. Phải unlock trong finally sau khi đã lấy khóa. Fair lock có thể giảm starvation trong một số điều kiện nhưng đổi lại throughput.

**Trả lời mẫu:** Em ưu tiên synchronized nếu chỉ cần bảo vệ một vùng code đơn giản. ReentrantLock phù hợp nếu cần timeout, khả năng interrupt hoặc kiểm soát cách lấy lock. Không có lựa chọn luôn nhanh hơn; quan trọng là đúng phạm vi lock và không giữ lâu không cần thiết.

### 11.3. Thread Pool có thay thế DB Connection Pool không?

Không. Thread pool giới hạn/tổ chức thực thi công việc; DB connection pool quản lý số kết nối database được tái sử dụng. Một worker có thể không cần DB, cần một connection trong một phần task, hoặc phải chờ lấy connection. Cần chia capacity cho nhiều workload cùng dùng DB.

**Trả lời mẫu:** Hai pool quản lý hai loại tài nguyên khác nhau. Nếu có 100 worker đều cần DB nhưng chỉ còn 20 connection, số worker còn lại phải chờ. Em cần cân bằng thread pool với DB capacity và theo dõi thời gian chờ lấy connection.

### 11.4. Khi nào dùng Semaphore, khi nào dùng Lock?

Lock thường bảo vệ một vùng chỉ cho một bên thực thi. Semaphore quản lý số permit, cho tối đa N task cùng đi vào vùng bảo vệ. Semaphore(1) có thể tạo loại trừ nhưng semantics sở hữu khác Lock. Permit không tự bảo đảm thread-safe cho dữ liệu mutable dùng chung nếu nhiều task vẫn cùng truy cập.

**Trả lời mẫu:** Em dùng lock khi cần serialize truy cập một đối tượng, ví dụ update cùng balance. Semaphore phù hợp khi tài nguyên phục vụ được một số task đồng thời, ví dụ cho phép tối đa 10 request downstream. Semaphore giúp giới hạn capacity chứ không tự bảo vệ mọi invariant nghiệp vụ.

### 11.5. parallelStream có phù hợp cho truy vấn DB không?

Có thể mang lại lợi ích nếu các task độc lập và DB đủ capacity, nhưng blocking I/O trong common pool có thể ảnh hưởng tác vụ khác. Ưu tiên xem có thể bulk query để giảm số query không. Nếu cần parallel I/O, cân nhắc executor riêng/bounded concurrency và transaction context phù hợp.

**Trả lời mẫu:** Không mặc định parallelStream là tối ưu cho DB. Trong maturity job, các nhóm product được xử lý đồng thời nhưng query cùng lúc có thể gây áp lực connection pool. Em sẽ xem query batching, workload và đo tải DB trước khi tăng parallelism.

### 11.6. Prefetch và Consumer Concurrency khác nhau thế nào?

Prefetch giới hạn số delivery chưa ACK mà broker có thể giao trước theo QoS; concurrency nói về số consumer/worker xử lý đồng thời. Prefetch lớn có thể tăng throughput nhưng làm một consumer giữ nhiều message hơn và tăng số message in-flight. Tăng consumer cũng phải xét DB capacity và ordering. Không dùng `prefetch × concurrency` như giới hạn chính xác nếu chưa biết global/per-consumer QoS và topology.

**Trả lời mẫu:** Prefetch là số message chưa ACK được giao trước trong phạm vi QoS, không phải số thread. Concurrency là số consumer xử lý song song. Em cân bằng hai tham số dựa trên thời gian xử lý, resource và yêu cầu ordering; cấu hình concurrency payment trong YAML Maserati vẫn cần xác minh listener thực tế.

### 11.7. Kafka commit offset lúc nào? Async consumer ảnh hưởng gì?

Thông thường để hướng tới at-least-once, xử lý thành công trước khi commit tiến độ. Nếu commit trước khi xử lý, crash có thể bỏ qua công việc; nếu xử lý trước commit, crash có thể giao lại message. Với worker song song, chỉ commit tới offset liên tục đã hoàn thành, không vượt record chưa xong. Kafka transaction không tự bao phủ side effect external DB.

**Trả lời mẫu:** Em muốn offset phản ánh tiến độ nghiệp vụ đã hoàn thành. Với Market Data, source đánh dấu message sau enqueue, nên cần kiểm tra thời điểm commit thực tế và rủi ro crash. Nếu chuyển mark về sau xử lý thì vẫn phải đảm bảo idempotency vì message có thể được giao lại.

### 11.8. Khi nào xử lý tuần tự, khi nào song song?

Task độc lập và không phụ thuộc thứ tự có thể chạy đồng thời. Nếu cùng cập nhật một business key, có invariant hoặc yêu cầu ordering, có thể serialize theo key/partition và song song giữa các key. Việc group theo key không tự đảm bảo đúng thứ tự; cần giữ sequence và xử lý gap/duplicate theo semantics event. Ordered retry có thể giữ thứ tự nhưng gây head-of-line blocking (event lỗi chặn event sau).

**Trả lời mẫu:** Em không cố chạy song song tất cả. Với upload nhiều file độc lập, concurrency phù hợp. Với order book cùng trading pair, thứ tự event quan trọng nên em ưu tiên serialize hoặc kiểm soát sequence, rồi tăng concurrency giữa các trading pair độc lập. Như vậy vừa bảo vệ tính đúng đắn vừa khai thác parallelism nơi an toàn.

### 11.9. Transaction có tự truyền sang thread khác không?

Trong Spring imperative transaction thường được bind với thread hiện tại. Một task @Async, CompletableFuture hay parallelStream không tự kế thừa transaction. Worker có thể mở transaction riêng nếu gọi method transactional qua proxy đúng cách. Nếu task đọc dữ liệu caller vừa ghi mà caller chưa commit, kết quả có thể chưa thấy dữ liệu mới. Cần xác định transaction boundary; after-commit event hoặc outbox là lựa chọn tùy yêu cầu durability.

**Trả lời mẫu:** Transaction của Spring thường gắn với thread, nên khi chuyển task sang executor em không giả định nó nằm trong cùng transaction. Với tác vụ cần đọc dữ liệu vừa ghi, em phải đảm bảo commit đúng thời điểm. Nếu nghiệp vụ cần phục hồi sau lỗi publish thì outbox là một hướng cải thiện.

### 11.10. Làm sao kiểm thử code xử lý đồng thời và async?

Unit test kiểm tra logic; component test kiểm tra DB, message và side effect thực tế trong phạm vi component; concurrency test kiểm tra nhiều task cùng truy cập. Có thể dùng CountDownLatch/barrier để tạo điều kiện cạnh tranh thay vì chỉ sleep ngẫu nhiên. Với async, poll trạng thái có timeout; kiểm tra kết quả nghiệp vụ, không chỉ HTTP 200 hoặc task submit thành công. Test failure: timeout, duplicate, out-of-order, queue saturation, lock expiry, restart, lỗi downstream. Với Go có thể dùng race detector để phát hiện data race trong các đường test chạy qua (không chứng minh không còn race).

**Trả lời mẫu:** Với workflow đặt lệnh iOptima, em kiểm tra DB, note_order status, lịch sử và message tiếp theo sau khi consumer xử lý. Với race condition, em có thể chủ động cho hai task cùng bắt đầu và kiểm tra invariant cuối, chẳng hạn không hold vượt balance. Em cũng cần test timeout, duplicate và quá tải thay vì chỉ happy path.

---

## 12. Mental Model và checklist

### 12.1. Chọn cơ chế theo vấn đề

```text
Cần thực thi công việc?             -> Thread / Goroutine
Nhiều công việc cùng tiến triển?    -> Concurrency
Cần tính toán thực sự song song?    -> Parallelism
Caller không cần chờ ngay?          -> Async
Cần quản lý worker và queue?        -> Executor / Thread Pool
Cần chạy nhiều blocking I/O nhẹ?   -> Virtual Thread
Cần giới hạn downstream?            -> Semaphore / Bounded Queue / Backpressure
Dữ liệu mutable dùng chung JVM?     -> Local lock / Atomic / Concurrent Collection
Nhiều instance cạnh tranh?          -> DB lock / Distributed Lock
Workflow dài, cần giao việc bền?    -> Message Queue + cấu hình durability
Thao tác DB phải nhất quán?         -> Transaction
Xử lý lại không được gây trùng?     -> Idempotency / State check
```

Không cơ chế nào một mình đảm bảo toàn workflow exactly-once. Mỗi cơ chế giải quyết một phạm vi. Việc tối ưu performance không thay thế correctness và reliability.

### 12.2. Bảng ôn nhanh 20 câu

| # | Câu hỏi | Điểm neo |
|---:|---|---|
| 1 | Process vs Thread | Address space riêng; heap chia sẻ, stack riêng |
| 2 | Concurrency vs Parallelism | Cùng tiến triển vs cùng thực thi |
| 3 | Sync vs Async | Caller có phải chờ kết quả ngay |
| 4 | Async vs multithreading/non-blocking | Ba phạm vi khác nhau |
| 5 | Thread-safe | Shared mutable state; atomic/lock/immutable |
| 6 | Race Condition | Kết quả phụ thuộc interleaving |
| 7 | Deadlock | Vòng chờ; lock ordering |
| 8 | synchronized | Cùng monitor; mutual exclusion + visibility |
| 9 | volatile | Visibility/ordering; count++ không atomic |
| 10 | CPU/IO-bound | Compute vs wait; downstream capacity |
| 11 | Thread Pool | Worker, queue, lifecycle |
| 12 | Core/Max/Queue | Core -> queue -> max -> reject |
| 13 | Chọn số thread | Workload + đo tải + capacity |
| 14 | Future/CompletableFuture | Kết quả, composition, get/join block |
| 15 | @Async | Proxy, executor, exception, transaction context |
| 16 | Virtual Thread | Thread nhẹ, I/O; không tăng DB capacity |
| 17 | Backpressure | Giới hạn tốc độ nhận việc |
| 18 | Dự án | JVM, Go, distributed workflow |
| 19 | Pool vs MQ | Thực thi local vs giao việc qua broker |
| 20 | Distributed Lock | Phạm vi nhiều JVM; transaction/idempotency |

### 12.3. Checklist tự kiểm tra

- [ ] Giải thích 10 câu nền tảng không nhìn tài liệu.
- [ ] Vẽ lại sơ đồ core -> queue -> max -> rejection; giải thích unbounded queue.
- [ ] Giải thích một ví dụ @Async và một ví dụ RabbitMQ, phân biệt phạm vi.
- [ ] Giải thích Future, CompletableFuture và tại sao join vẫn block.
- [ ] Kể ví dụ Kafka callback cùng CallerRuns và DB capacity.
- [ ] Giải thích virtual thread và semaphore bằng ví dụ retry OLAP.
- [ ] Giải thích Redis lock không thay thế transaction và idempotency.
- [ ] Trình bày workflow đặt lệnh và vì sao HTTP 200 chưa là hoàn tất.
- [ ] Trình bày Market Data batch, ordering, offset và rủi ro cache failure.
- [ ] Phân biệt phần đã trực tiếp làm, phần đã khảo sát và đề xuất cải tiến.

**Cách học:** Ôn 10 câu nền tảng trước, tự trả lời bằng lời trong 30–60 giây/câu; tiếp tục câu 11–17; cuối cùng luyện câu 18–20 và sáu ví dụ ưu tiên: Kafka callback, batch transfer, upload S3, retry OLAP, notification, hedging/background job. Quay lại câu chưa nhớ thay vì đọc lại toàn bộ tài liệu. Các câu Go và phần đào sâu học sau khi nắm Java cơ bản.

### 12.4. Những điều chưa xác minh từ khảo sát

- Executor thực tế của @Async trong Maserati, cách cấu hình listener sử dụng concurrency YAML, ACK/retry policy production.
- Thread pool, queue, DB connection pool và tải thực tế; chưa có benchmark hoặc số liệu cải thiện.
- Phạm vi acquire/release semaphore đầy đủ, thứ tự lấy MultiLock nhiều account, mọi transaction boundary.
- Cấu hình Sarama commit/rebalance và tiến độ offset thực tế; tính đúng đắn của mọi nhánh ordering trong engine.
- Service đọc Redis Order Book Cache trong version đang triển khai; đường ghi đã thấy nhưng không mặc định đường đọc đã dùng.

Các đề xuất như bounded executor, timeout, outbox, reconciliation, giới hạn goroutine và kiểm tra lease là hướng cải tiến cần đánh giá; không mô tả chúng như tính năng đã triển khai nếu chưa xác nhận. Tài liệu không chứa kết quả thực nghiệm tự tạo.

**Kết luận:** Multithreading giúp tổ chức thực thi nhiều công việc; Async giúp tách việc chờ và nhận kết quả; concurrency control bảo vệ tính đúng đắn; resource management bảo vệ hệ thống khỏi quá tải. Tư duy phỏng vấn quan trọng nhất là biết vì sao chọn một cơ chế, nó giải quyết vấn đề nào, không giải quyết được vấn đề nào, và sẽ kiểm chứng hiệu quả ra sao.
