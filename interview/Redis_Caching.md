# Redis và Caching – Tài liệu ôn phỏng vấn Backend

**Mục tiêu:** Nắm kiến thức nền tảng, giải thích được cơ chế và trade-off (sự đánh đổi), liên hệ TCEX và iOptima/Maserati, chuẩn bị câu trả lời phỏng vấn tự nhiên. Tài liệu độc lập, không phụ thuộc danh sách câu hỏi của cuộc trò chuyện.

**Phạm vi và cách đọc:** Kiến thức chung được trình bày theo mức cơ bản đến nâng cao. Phần dự án dựa trên mô tả và đoạn code khảo sát đã cung cấp, chưa kiểm chứng trực tiếp repo hay production. Code ngắn được rút gọn để minh họa; không phải bản triển khai hoàn chỉnh. Phân biệt thiết kế hiện có, đóng góp cá nhân, giả định và đề xuất cải tiến.

## Mục lục

- [1. Tổng quan Redis](#1-tổng-quan-redis)
- [2. Cấu trúc dữ liệu](#2-cấu-trúc-dữ-liệu)
- [3. Cache và vòng đời dữ liệu](#3-cache-và-vòng-đời-dữ-liệu)
- [4. Persistence và Redis Cluster](#4-persistence-và-redis-cluster)
- [5. Pipeline và hiệu năng](#5-pipeline-và-hiệu-năng)
- [6. Distributed Lock và PubSub](#6-distributed-lock-và-pubsub)
- [7. Tình huống lỗi cache](#7-tình-huống-lỗi-cache)
- [8. Redis trong iOptima và TCEX](#8-redis-trong-ioptima-và-tcex)
- [9. Thiết kế Order Book Cache TCEX](#9-thiết-kế-order-book-cache-tcex)
- [10. Cách kể task khi phỏng vấn CTO](#10-cách-kể-task-khi-phỏng-vấn-cto)
- [11. Tổng kết và checklist ôn tập](#11-tổng-kết-và-checklist-ôn-tập)

> Nếu trình đọc Markdown không hỗ trợ liên kết heading kiểu GitHub hoặc Mermaid, dùng Outline hoặc tìm theo số chương; luồng chính có bản text.

---

## 1. Tổng quan Redis

### 1.1. Redis là gì và dùng để làm gì?
Redis là In-memory Data Store (hệ thống lưu trữ chủ yếu trong RAM), tổ chức theo key và hỗ trợ nhiều kiểu value. Không chỉ là cache, Redis còn dùng làm bộ đếm, lưu trạng thái tạm, phối hợp khóa phân tán và truyền thông báo. Redis có thể lưu bền vững tùy cấu hình; không mặc định là nguồn dữ liệu tài chính chính.

**Trả lời mẫu:** Em hiểu Redis là hệ thống lưu trữ dữ liệu theo key, chủ yếu trong RAM, hỗ trợ nhiều cấu trúc dữ liệu. Em chọn Redis khi cần truy cập nhanh, xử lý bộ đếm nguyên tử hoặc phối hợp giữa các instance. Trong hai dự án em tham gia, database vẫn là nơi lưu dữ liệu nghiệp vụ chính, Redis hỗ trợ hiệu năng và kiểm soát đồng thời.

### 1.2. Tại sao Redis nhanh?
RAM giúp truy cập dữ liệu nhanh; cấu trúc dữ liệu tối ưu cho từng thao tác; truy cập theo key giảm chi phí xử lý truy vấn; I/O Multiplexing (ghép kênh I/O) quản lý nhiều kết nối; phần lớn command thông thường chạy tuần tự trên luồng chính, giảm tranh chấp khóa. Database quan hệ cũng có buffer trong RAM; không phải mọi truy vấn DB đều đọc đĩa hoặc Redis luôn nhanh hơn DB. Network, kích thước dữ liệu và command nặng vẫn ảnh hưởng latency.

**Trả lời mẫu:** Redis nhanh nhờ dữ liệu chủ yếu nằm trong RAM, cấu trúc dữ liệu tối ưu và cơ chế xử lý command đơn giản. Redis quản lý nhiều kết nối bằng I/O Multiplexing và phần lớn command chạy tuần tự, giảm chi phí đồng bộ. Tuy nhiên, hiệu năng thực tế vẫn phụ thuộc vào network và loại command.

### 1.3. Redis có phải single-threaded không?
Phần lớn command thông thường chạy trên luồng chính; Redis vẫn có thể dùng thread hoặc tiến trình phụ cho network I/O, persistence và công việc nền. Concurrency (đồng thời) giữa nhiều kết nối không nhất thiết là parallelism (song song) khi thực thi command. Command nặng có thể làm các request khác chờ; tránh `KEYS *` trên tập dữ liệu lớn, dùng `SCAN` theo nhu cầu.

**Trả lời mẫu:** Redis không hoàn toàn single-threaded. Phần lớn command được thực thi tuần tự trên luồng chính, trong khi I/O và các tác vụ nền có thể dùng luồng hoặc tiến trình khác. Cách này giúp command như INCR có tính nguyên tử, nhưng command chạy lâu có thể làm tăng độ trễ của những request phía sau.

### 1.4. Atomic operation là gì?
Atomicity (tính nguyên tử) nghĩa là một thao tác không bị xen giữa bởi thao tác cạnh tranh theo phạm vi đảm bảo của nó. Hai client cùng `INCR counter` sẽ nhận hai giá trị tăng khác nhau nếu key không bị reset hoặc mất dữ liệu. Nhưng `GET` rồi tự tăng rồi `SET` có thể làm mất cập nhật. Một chuỗi nhiều command không tự trở thành atomic.

**Trả lời mẫu:** Em ưu tiên command atomic như INCR thay vì đọc, tính toán rồi ghi lại vì hai instance có thể đọc cùng giá trị cũ. Tuy nhiên, nếu nghiệp vụ gồm nhiều thao tác Redis hoặc cả DB thì phải xem xét tính nguyên tử của toàn bộ luồng, không chỉ từng command.

---

## 2. Cấu trúc dữ liệu

### 2.1. Redis hỗ trợ những cấu trúc dữ liệu phổ biến nào?
| Kiểu | Bản chất | Ví dụ |
|---|---|---|
| String | Giá trị đơn hoặc dữ liệu nhị phân | JSON cache, counter |
| Hash | Field–value trong một key | Quantity theo giá |
| List | Danh sách theo thứ tự, cho phép trùng | Queue đơn giản |
| Set | Tập hợp không trùng, không đảm bảo thứ tự | Order đã thông báo |
| Sorted Set | Member duy nhất, sắp xếp theo score | Order Book, bảng xếp hạng |

Ngoài ra có Streams, Bitmap, HyperLogLog và các kiểu khác; vòng cơ bản chưa cần đào sâu.

**Trả lời mẫu:** Em lựa chọn theo access pattern (cách truy cập dữ liệu): String cho giá trị đơn, Hash cho từng thuộc tính, List cho danh sách theo thứ tự, Set cho kiểm tra tồn tại và Sorted Set cho truy vấn theo score.

### 2.2. String phù hợp khi nào?
String có thể chứa text, số, JSON đã serialize (tuần tự hóa) hoặc bytes. INCR hỗ trợ bộ đếm số nguyên. Với JSON thông thường, thay đổi một thuộc tính thường phải đọc và ghi lại giá trị hoặc xây dựng cơ chế khác.

```redis
SET market:price 100
GET market:price
INCR contract:seq
```

**Trả lời mẫu:** Em dùng String khi cần lưu một giá trị hoặc một đối tượng được truy xuất nguyên khối. Ví dụ bộ đếm hợp đồng có thể dùng INCR để nhiều instance cùng lấy số mà không cần tự triển khai thao tác đọc rồi ghi.

### 2.3. Hash phù hợp khi nào?
Hash giống một map gồm nhiều field–value. Có thể đọc hoặc sửa riêng từng field. Hash không duy trì thứ tự giá.

```redis
HSET account:101 name Nam status ACTIVE
HGET account:101 status
```

**Trả lời mẫu:** Hash phù hợp khi dữ liệu có nhiều thuộc tính cần truy cập riêng. Trong Order Book TCEX, quantity được lưu trong Hash để tra cứu trực tiếp theo mức giá thay vì phải đọc toàn bộ sổ lệnh.

### 2.4. List phù hợp khi nào?
List duy trì thứ tự theo vị trí, cho phép phần tử trùng; thêm và lấy ở hai đầu bằng LPUSH/RPUSH và LPOP/RPOP. Queue đơn giản có thể dùng List, nhưng pop không tự cung cấp đầy đủ ACK, retry hay replay như một hệ thống messaging chuyên dụng.

**Trả lời mẫu:** List phù hợp cho danh sách có thứ tự hoặc hàng đợi đơn giản. Nếu nghiệp vụ cần bảo đảm giao nhận phức tạp thì em cân nhắc Kafka, RabbitMQ hoặc Redis Streams thay vì mặc định dùng List.

### 2.5. Set phù hợp khi nào?
Set lưu member duy nhất, hỗ trợ kiểm tra tồn tại và phép toán tập hợp. SADD trả số member mới thêm; không có thứ tự ổn định.

```redis
SADD notified:20261215 order-101 order-102
SISMEMBER notified:20261215 order-101
```

**Trả lời mẫu:** Set phù hợp khi cần biết một giá trị đã tồn tại chưa và không cần thứ tự. Maserati dùng Set đánh dấu những order đã gửi notification trong ngày. Nhưng Set không tự đảm bảo toàn bộ quy trình gửi thông báo chỉ diễn ra một lần.

### 2.6. Sorted Set phù hợp khi nào?
Sorted Set (ZSET) lưu member duy nhất cùng score dạng số thực double. Member cũ được ZADD lại sẽ cập nhật score. Các member có cùng score được phân thứ tự theo member. Phù hợp cho Top K, ranking và range query (truy vấn theo khoảng).

```redis
ZADD bids 100 "100" 99 "99" 98 "98"
ZRANGE bids 0 1 REV WITHSCORES
```

**Trả lời mẫu:** Sorted Set phù hợp khi dữ liệu phải duy trì thứ tự trong lúc thường xuyên cập nhật. Ví dụ Order Book cần lấy giá mua cao nhất và giá bán thấp nhất, nên dùng score là giá để truy vấn trực tiếp Top N mà không phải lấy hết về application rồi sort.

---

## 3. Cache và vòng đời dữ liệu

### 3.1. Cache là gì? Khi nào nên sử dụng?
Cache lưu bản sao hoặc kết quả tính toán để lần truy cập sau nhanh hơn. Phù hợp dữ liệu đọc nhiều, truy xuất tốn kém hoặc có thể chấp nhận độ trễ cập nhật. Đổi lại cần thêm bộ nhớ, quản lý invalidation (vô hiệu hóa), lỗi và dữ liệu cũ. Không dùng cache cũ làm căn cứ duy nhất để quyết định số dư hay giao dịch tài chính nếu yêu cầu nhất quán mạnh.

**Trả lời mẫu:** Cache giúp giảm latency và tải DB bằng cách tái sử dụng dữ liệu đã đọc hoặc tính toán. Em xem xét tần suất đọc, ghi, độ mới cần thiết và khả năng phục hồi khi chọn cache, chứ không cache mọi dữ liệu.

### 3.2. Cache Hit và Cache Miss là gì?
Hit là tìm thấy dữ liệu có thể dùng; miss là không tìm thấy dữ liệu phù hợp. Hit rate = số hit / tổng lượt tra cache. Ví dụ 900 hit trên 1.000 lượt là 90%; nếu mỗi miss cần một truy vấn DB thì còn 100 lượt truy vấn. Đây là mô hình minh họa, chưa tính request ghi hay truy vấn phụ.

**Trả lời mẫu:** Cache Hit là lấy được dữ liệu từ cache, Cache Miss là phải truy xuất nguồn khác. Hit rate giúp đánh giá hiệu quả cache nhưng cần theo dõi thêm latency, tải DB và độ mới của dữ liệu.

### 3.3. Cache Aside hoạt động thế nào?
Application chủ động kiểm tra cache; miss thì đọc DB, ghi cache với TTL và trả kết quả. Khi ghi, thường commit DB rồi invalidate cache để lần đọc sau nạp lại. Nếu cache lỗi, có thể fallback DB nếu nghiệp vụ và tải cho phép. Cơ chế này vẫn có race condition khi một request đọc dữ liệu cũ rồi ghi cache sau khi request khác đã invalidate.

```text
GET cache ── hit ──> trả kết quả
    └── miss ──> đọc DB ──> SET cache + TTL ──> trả kết quả
Ghi: DB commit ──> invalidate cache
```

```java
// Pseudocode minh họa, không phải API thư viện cụ thể.
Account cached = cache.get(id);
if (cached != null) return cached;
Account account = repository.find(id);
if (account != null) cache.set(id, account, ttl);
return account;
```

**Trả lời mẫu:** Cache Aside là mô hình application đọc cache trước, nếu miss thì đọc DB và lưu kết quả lại. Khi cập nhật, em thường commit DB rồi xóa cache để lần đọc tiếp theo lấy dữ liệu mới. Mô hình đơn giản nhưng cần xử lý cache stale và lỗi invalidate.

### 3.4. TTL là gì?
TTL (Time To Live) là thời gian sống của key. Hết TTL, key không còn được trả về như dữ liệu hợp lệ. TTL dài tăng khả năng hit nhưng có thể giữ dữ liệu cũ lâu; TTL ngắn tăng tải nguồn gốc. TTL không phải cơ chế đồng bộ tức thì với DB.

```redis
SET account:101 "data" EX 300
TTL account:101
```

**Trả lời mẫu:** TTL giới hạn thời gian sống của dữ liệu cache. Em chọn TTL theo tần suất thay đổi, mức chấp nhận dữ liệu cũ và chi phí đọc lại. Ví dụ PDF ít thay đổi có thể cache lâu hơn dữ liệu giá thị trường.

### 3.5. Eviction Policy khác TTL thế nào?
Eviction (loại bỏ key) xảy ra khi Redis đạt maxmemory theo chính sách cấu hình. LRU ưu tiên key lâu không được truy cập, LFU ưu tiên key ít truy cập, Random chọn ngẫu nhiên; các chính sách Redis này có thể dùng thuật toán xấp xỉ. `allkeys` áp dụng mọi key đủ điều kiện, `volatile` chỉ key có expiration. `noeviction` từ chối lệnh cần thêm bộ nhớ thay vì chủ động loại key. Key chưa hết TTL vẫn có thể bị eviction.

**Trả lời mẫu:** TTL quản lý thời gian sống của key, còn eviction quản lý áp lực bộ nhớ. Một key TTL năm phút vẫn có thể bị loại trước hạn nếu Redis thiếu bộ nhớ và dùng policy phù hợp. Với lock hoặc counter quan trọng phải đặc biệt chú ý việc eviction.

### 3.6. Local Cache và Distributed Cache khác nhau thế nào?
Local Cache nằm trong RAM của từng instance: không cần network nhưng mỗi instance có bản riêng. Distributed Cache như Redis được nhiều instance truy cập chung, dễ chia sẻ hơn nhưng có network và phụ thuộc hệ thống bên ngoài. Có thể kết hợp cả hai. TCEX theo khảo sát sử dụng local cache cấu hình, Redis Pub/Sub báo reload.

**Trả lời mẫu:** Local Cache nhanh vì nằm trong process, nhưng khi cấu hình đổi phải đồng bộ nhiều bản sao. Redis là cache dùng chung nên chia sẻ thuận tiện hơn nhưng phát sinh network. Em chọn theo nhu cầu đọc và độ nhất quán, có thể dùng Redis chỉ để phát tín hiệu reload local cache.

---

## 4. Persistence và Redis Cluster

### 4.1. Redis có lưu xuống ổ đĩa không?
Có, thông qua RDB (snapshot) và AOF (nhật ký thay đổi). Có thể kết hợp hoặc tắt persistence khi dữ liệu hoàn toàn tái tạo được. Persistence không đảm bảo không mất dữ liệu trong mọi sự cố và không thay thế backup.

**Trả lời mẫu:** Redis chủ yếu phục vụ truy cập RAM nhưng có thể lưu bền vững để khôi phục sau restart. Nếu dữ liệu chỉ là cache có thể dựng lại từ DB thì có thể chọn cấu hình khác với dữ liệu counter quan trọng.

### 4.2. RDB và AOF khác nhau thế nào?
| | RDB | AOF |
|---|---|---|
| Cơ chế | Snapshot tại thời điểm | Ghi nhật ký thay đổi, có rewrite |
| Rủi ro mất | Sau snapshot gần nhất | Tùy fsync và tình huống lỗi |
| Chi phí | Snapshot và tài nguyên khi tạo | Ghi log và rewrite |

AOF với fsync everysec thường giảm cửa sổ mất dữ liệu so với snapshot thưa, nhưng không bảo đảm cứng trong mọi sự cố. Việc phục hồi nhanh hay chậm phụ thuộc kích thước và cấu hình.

**Trả lời mẫu:** RDB lưu trạng thái theo từng snapshot, AOF ghi lại thay đổi để phục hồi. Em lựa chọn dựa trên mức mất dữ liệu chấp nhận được và chi phí I/O; không mặc định bật persistence là đủ an toàn.

### 4.3. Replication, Sentinel và Cluster khác nhau thế nào?
Replication (sao chép) tạo replica từ primary, thường bất đồng bộ. Sentinel giám sát và hỗ trợ failover trong mô hình primary–replica, không chia shard dữ liệu. Cluster chia key thành 16.384 hash slot trên các primary, có thể có replica và failover. Failover vẫn có nguy cơ mất ghi chưa được sao chép.

**Trả lời mẫu:** Sentinel chủ yếu giải quyết high availability (tính sẵn sàng cao) cho mô hình primary–replica; Cluster bổ sung khả năng phân mảnh và mở rộng dung lượng, throughput bằng nhiều primary. Cả hai vẫn cần đánh giá replication lag và hành vi failover.

### 4.4. Hash Slot và Hash Tag là gì?
Hash Slot xác định nơi lưu key trong Cluster. Hash Tag là phần trong cặp ngoặc nhọn hợp lệ của key, Redis dùng nó thay vì toàn bộ key để tính slot. Các key `{BTC-VND}:bids` và `{BTC-VND}:qty` cùng slot. Điều này cho phép các thao tác multi-key tương thích cùng slot như DEL; không đồng nghĩa mọi pipeline đa node chỉ có một round-trip. Một pair lớn có thể tạo hot slot.

**Trả lời mẫu:** Hash Tag giúp các key liên quan cùng trading pair được đưa về cùng slot, thuận tiện cho multi-key command và phối hợp cập nhật. Trade-off là tải của pair đó tập trung vào một slot.

---

## 5. Pipeline và hiệu năng

### 5.1. Pipeline là gì và tại sao nhanh?
RTT (Round Trip Time) là thời gian request đi và response về. Gửi tuần tự N command phải chờ N lượt phản hồi; pipeline gửi nhiều command trước khi nhận các response, giảm thời gian chờ mạng. Không làm mất chi phí thực thi từng command. Client Cluster có thể chia pipeline theo node.

```text
Tuần tự: gửi A → chờ A → gửi B → chờ B
Pipeline: gửi A, B, C → nhận kết quả A, B, C
```

**Trả lời mẫu:** Pipeline tối ưu network I/O bằng cách gửi một nhóm command mà không chờ từng response. Redis vẫn phải xử lý tất cả command nên hiệu quả phụ thuộc RTT, kích thước batch và tải server.

### 5.2. Batching khác Pipeline thế nào?
Batching gom nhiều phần tử vào một command; pipeline gom nhiều command trong một nhóm gửi. Hai kỹ thuật bổ sung nhau.

```redis
ZADD bids 100 "100" 99 "99" 98 "98"
HSET qty BID:100 3 BID:99 8 BID:98 5
```

Hai command trên đều chứa nhiều phần tử (batching), có thể đưa cả hai vào pipeline.

**Trả lời mẫu:** Batching giảm số command, Pipeline giảm số lượt chờ mạng. TCEX kết hợp cả hai để cập nhật nhiều mức giá Order Book hiệu quả hơn. Em không suy ra tốc độ tăng tương ứng với số command giảm vì dữ liệu vẫn phải truyền và xử lý.

### 5.3. Pipeline có đảm bảo atomicity không?
Không. Command trong pipeline có thể thành công một phần hoặc client khác quan sát trạng thái trung gian. Ví dụ ZADD thành công nhưng HSET lỗi thì giá tồn tại mà quantity thiếu. Cần kiểm tra kết quả, cơ chế phục hồi hoặc giải pháp phối hợp nguyên tử nếu nghiệp vụ yêu cầu.

**Trả lời mẫu:** Pipeline chỉ là tối ưu giao tiếp, không phải transaction. Nếu cần duy trì invariant (điều kiện luôn đúng) giữa nhiều key, em phải cân nhắc transaction hoặc script và cả cơ chế khôi phục lỗi.

### 5.4. Redis Transaction và Lua Script khác Pipeline thế nào?
MULTI/EXEC thực thi nhóm command không bị command client khác xen vào; WATCH hỗ trợ optimistic concurrency. Lua Script thực thi logic trên server không bị command khác xen vào trong phạm vi thực thi thông thường, có thể kiểm tra điều kiện rồi ghi. Cả hai không có rollback tự động như transaction DB khi lỗi runtime xảy ra sau khi đã ghi. Cluster yêu cầu key liên quan phù hợp cùng slot; script quá lâu có thể chặn command khác.

**Trả lời mẫu:** Pipeline dành cho hiệu năng, MULTI/EXEC dành cho thực thi nhóm command không bị xen ngang, còn Lua phù hợp với logic kiểm tra và cập nhật nguyên tử. Em cần kiểm tra trước điều kiện và lỗi vì Redis không tự rollback toàn bộ khi một thao tác runtime thất bại.

### 5.5. Làm sao đo hiệu năng Redis?
Theo dõi latency p50/p95/p99, throughput, RTT, số command, kích thước batch, CPU, memory, lỗi và tải DB. Dùng workload tương đương để so sánh trước/sau; đo cả thời gian end-to-end thay vì chỉ thời gian Exec. Batch quá lớn có thể tăng tail latency và bộ nhớ.

**Trả lời mẫu:** Em sẽ thiết kế benchmark cùng dữ liệu và tải, so sánh command count, latency và throughput trước/sau. Số command giảm chỉ là dấu hiệu về thiết kế, chưa phải bằng chứng tốc độ thực tế.

---

## 6. Distributed Lock và PubSub

### 6.1. Distributed Lock là gì?
Khóa phân tán giúp nhiều instance phối hợp truy cập cùng tài nguyên bằng lock key chung trong thời gian khóa còn hiệu lực. Ví dụ hai yêu cầu hold 70 triệu trên số dư 100 triệu: nếu cùng đọc 100 rồi kiểm tra, cả hai có thể được chấp nhận sai; nếu khóa đúng phạm vi và commit trước unlock, bên sau đọc 30 và bị từ chối. DB atomic update hoặc DB lock cũng có thể bảo vệ invariant, tùy bài toán.

**Trả lời mẫu:** Distributed Lock hạn chế nhiều instance đồng thời xử lý cùng đối tượng. Trong TCEX, khóa theo tài khoản con và loại tiền bảo vệ bước kiểm tra và cập nhật số dư. Lock chỉ hỗ trợ phối hợp; transaction DB và các ràng buộc nghiệp vụ vẫn cần thiết.

### 6.2. Tại sao không dùng synchronized?
Java synchronized chỉ phối hợp thread cùng monitor trong một JVM. Hai instance có bộ nhớ riêng không chia sẻ monitor. Distributed Lock dùng hệ thống chung để phối hợp các process.

**Trả lời mẫu:** synchronized phù hợp khi các thread nằm trong cùng JVM. Khi scale nhiều instance, mỗi instance có lock riêng nên không ngăn được xử lý đồng thời giữa chúng. Redis Lock dùng chung một key để phối hợp.

### 6.3. Redis Lock hoạt động cơ bản thế nào?
Một mô hình đơn giản dùng SET NX PX: chỉ tạo key nếu chưa tồn tại và có lease (thời hạn giữ khóa). Token nhận diện chủ sở hữu; lúc unlock phải so sánh token và xóa nguyên tử, không dùng GET rồi DEL rời rạc. Redisson có triển khai riêng hỗ trợ reentrancy, fair lock và quản lý lease; ví dụ sau chỉ minh họa nguyên lý khóa đơn giản, không phải nội bộ Redisson.

```redis
SET lock:order-123 unique-token NX PX 30000
```

**Trả lời mẫu:** Các instance cạnh tranh tạo cùng lock key. Bên lấy được lock xử lý rồi giải phóng nếu vẫn là chủ sở hữu. TTL giúp tránh khóa tồn tại mãi khi process chết, nhưng cũng tạo rủi ro hết hạn giữa lúc xử lý.

### 6.4. Lock hết hạn khi đang xử lý thì sao?
Instance A có thể còn chạy nhưng lease hết hạn; B lấy lock và xử lý cùng lúc. Watchdog (cơ chế gia hạn) của Redisson có thể hỗ trợ khi sử dụng chế độ phù hợp, không bảo đảm loại bỏ mọi sự cố. Lease cố định không tự gia hạn theo cơ chế watchdog thông thường. Với tác vụ quan trọng cần DB condition, unique constraint, idempotency hoặc fencing token (token tăng dần để nguồn đích từ chối bên sở hữu cũ, nếu hỗ trợ).

**Trả lời mẫu:** Khi lock hết hạn, quyền độc quyền của instance cũ không còn được bảo đảm. Em cần giới hạn thời gian xử lý, dùng cơ chế gia hạn phù hợp và bảo vệ tính đúng đắn ở DB. Không chỉ tăng lease rồi coi vấn đề đã được giải quyết.

### 6.5. Distributed Lock có thay thế idempotency và transaction không?
Không. Lock hạn chế cạnh tranh trong một thời điểm; idempotency đảm bảo xử lý lặp không tạo thêm hiệu ứng nghiệp vụ; transaction đảm bảo nhóm thay đổi DB theo ACID. A xử lý xong nhả lock, B nhận message trùng vẫn có thể xử lý lại nếu không kiểm tra trạng thái.

**Trả lời mẫu:** Em kết hợp lock với kiểm tra trạng thái hoặc event ID trong DB. Lock ngăn xử lý đồng thời nhưng không ngăn xử lý lại tuần tự. Transaction giúp việc đánh dấu đã xử lý và cập nhật nghiệp vụ thành công hoặc rollback cùng nhau.

### 6.6. Redis Pub/Sub là gì?
Publisher gửi message vào channel, subscriber đang kết nối và đăng ký nhận thông báo. Pub/Sub không lưu backlog, không có ACK xử lý hay replay. Phù hợp tín hiệu reload cache, không nên là cơ chế duy nhất cho nghiệp vụ tài chính cần giao nhận tin cậy.

```redis
# Hai kết nối riêng
SUBSCRIBE cache-reload
PUBLISH cache-reload "TRADING_FEE"
```

**Trả lời mẫu:** Redis Pub/Sub phát thông báo tức thời đến các subscriber. TCEX dùng để báo các instance reload cấu hình local. Nếu instance mất kết nối lúc phát thì có thể bỏ lỡ message, cần cơ chế reload hoặc đối soát bổ sung.

### 6.7. Pub/Sub khác Kafka và RabbitMQ thế nào?
Kafka lưu event theo retention và cho phép đọc lại nếu dữ liệu còn. RabbitMQ queue hỗ trợ ACK, requeue và lưu trữ theo cấu hình. Redis Pub/Sub không lưu message để đọc lại. Redis Streams là cơ chế khác Pub/Sub, có log và consumer group.

**Trả lời mẫu:** Em chọn Pub/Sub cho tín hiệu nhẹ có thể khôi phục từ nguồn chính, Kafka hoặc RabbitMQ khi cần lưu event, xử lý lại hay xác nhận theo yêu cầu nghiệp vụ. Không đánh đồng Redis Pub/Sub với một durable message queue.

---

## 7. Tình huống lỗi cache

### 7.1. Làm sao đảm bảo cache nhất quán với DB?
Xác định source of truth (nguồn dữ liệu có thẩm quyền), mức độ stale chấp nhận được và quy trình đọc/ghi. Có thể dùng cache aside + invalidation sau commit, event-driven update, TTL và đối soát. Không có cách đơn giản nào biến hai hệ thống độc lập thành một transaction ACID chỉ bằng thứ tự ghi.

**Trả lời mẫu:** Em coi DB là nguồn chính, chỉ cập nhật hoặc invalidate cache sau commit. Với dữ liệu nhạy cảm, em cân nhắc version, retry, reconciliation và fallback; không dựa vào TTL để đảm bảo nhất quán tuyệt đối.

### 7.2. DB commit thành công nhưng Redis lỗi thì sao?
DB đã có trạng thái mới, Redis có thể cũ hoặc ghi dở. Không rollback DB một cách tùy tiện vì commit đã thành công. Tùy nghiệp vụ có thể bỏ qua cache, invalidate, retry có kiểm soát, rebuild hoặc lưu event bền vững để phục hồi. Retry phải tránh ghi event cũ đè mới. Với TCEX chưa thấy retry trong đường ghi Order Book khảo sát.

**Trả lời mẫu:** Em tách lỗi cache khỏi tính đúng đắn DB. Nếu cache không phải nguồn chính, có thể fallback hoặc đánh dấu cache không hợp lệ, sau đó khôi phục bằng retry hoặc rebuild. Em cũng xem xét ordering khi retry để không làm dữ liệu quay về trạng thái cũ.

### 7.3. Cache Penetration, Breakdown và Avalanche là gì?
| Vấn đề | Biểu hiện | Hướng xử lý |
|---|---|---|
| Penetration | Tra dữ liệu không tồn tại liên tục, đều miss | Validate, negative cache TTL ngắn, Bloom Filter khi phù hợp |
| Breakdown / stampede | Hot key hết hạn, nhiều request cùng đọc DB | Single-flight, lock có giới hạn, refresh trước hạn |
| Avalanche | Nhiều key hết hạn cùng lúc hoặc Redis ngừng hoạt động | TTL jitter, giới hạn tải, circuit breaker, dự phòng |

**Trả lời mẫu:** Ba tình huống đều có thể làm DB quá tải nhưng nguyên nhân khác nhau. Em xử lý dữ liệu không tồn tại bằng kiểm tra đầu vào hoặc negative cache, hot key bằng gom yêu cầu, còn hết hạn hàng loạt bằng phân tán TTL và bảo vệ downstream.

### 7.4. Redis mất toàn bộ dữ liệu thì sao?
Phân loại dữ liệu: cache dựng lại từ DB; notification marker có thể gây gửi lại; counter có thể cấp lại số; lock mất có thể tạo xử lý đồng thời. Không mặc định mọi key đều bỏ được. Với cache lớn cần warm-up (nạp trước) có giới hạn, tránh DB quá tải; với nghiệp vụ quan trọng cần nguồn chính và ràng buộc bảo vệ.

**Trả lời mẫu:** Em đánh giá theo vai trò từng key. Cache có thể rebuild, nhưng mất lock hoặc counter có hậu quả khác nên cần cơ chế DB bảo vệ. Fallback cũng cần rate limit hoặc giới hạn concurrency để không dồn toàn bộ tải sang DB.

### 7.5. Khi nào không nên sử dụng Redis?
Khi truy vấn ít, DB đã đáp ứng tốt, dữ liệu thay đổi quá thường xuyên so với nhu cầu đọc, hoặc chi phí đồng bộ và vận hành lớn hơn lợi ích. Với truy vấn cần join, transaction phức tạp, DB quan hệ thường phù hợp hơn. Redis có thể là datastore chính trong thiết kế khác nếu yêu cầu phù hợp, không phải mặc định chỉ là cache.

**Trả lời mẫu:** Em không thêm Redis chỉ vì muốn hệ thống có cache. Em đo nhu cầu, xác định bottleneck và đánh giá trade-off giữa latency, độ mới dữ liệu, bộ nhớ và vận hành trước khi lựa chọn.

---

## 8. Redis trong iOptima và TCEX

### 8.1. Redis được dùng làm gì ở hai dự án?
| Vai trò | iOptima / Maserati | TCEX |
|---|---|---|
| Distributed Lock | Hedging, thanh toán, job | Lệnh, số dư, rút tiền, tạo account |
| Cache | PDF snapshot | Account, giá mới nhất, Order Book |
| Counter | Sequence hợp đồng theo ngày và sản phẩm | Chưa thấy trong khảo sát |
| Set | Đánh dấu đã thông báo | Chưa thấy trong khảo sát |
| Pub/Sub | Chưa thấy trong khảo sát | Báo các instance reload local cache |

**Trả lời mẫu:** Trong iOptima, Redis chủ yếu hỗ trợ distributed lock, sinh sequence hợp đồng, đánh dấu notification và cache PDF. Trong TCEX, Redis hỗ trợ bảo vệ các thao tác cạnh tranh, cache dữ liệu account và market data, cùng Pub/Sub để reload cấu hình. Phần em trực tiếp tham gia là chỉnh sửa cơ chế Order Book Cache hiện có của TCEX.

### 8.2. Maserati dùng Distributed Lock cho hedging như thế nào?
Khóa theo tpOrderId để các instance xử lý cùng lệnh phải cạnh tranh cùng key. Sau khi lấy lock vẫn kiểm tra trạng thái DB. Đoạn code rút gọn từ phần khảo sát:

```java
redisLockClient.rLock(
    UtilsClass.genLockKeyHedgingMessage(tpOrderId),
    () -> hedgingService.processHedgingMessage(
        message, hedgingInfo, rabbitMessages)
);
```

Theo khảo sát, wrapper dùng Redisson fair lock (khóa có cơ chế xếp hàng), lease cố định 120 giây và không giới hạn thời gian chờ lấy khóa. `isLocked()` chỉ cho biết lock đang được giữ, không phải thread hiện tại sở hữu. Nếu lease hết hạn rồi B lấy lock thì A gọi unlock có thể phát sinh lỗi. Một hướng sửa (không phải code đã triển khai):

```java
try {
    lock.lock(leaseTime, TimeUnit.SECONDS);
    return action.get();
} finally {
    if (lock.isHeldByCurrentThread()) lock.unlock();
}
```

Cách kiểm tra quyền sở hữu giúp tránh unlock nhầm nhưng không loại bỏ rủi ro lease hết hạn trong lúc xử lý. Vẫn cần kiểm tra trạng thái/transaction DB và xem xét failover.

**Trả lời mẫu:** Maserati khóa theo ID lệnh hedging để hạn chế hai instance cùng xử lý một lệnh. Bên đến sau lấy lock rồi kiểm tra trạng thái DB để tránh xử lý trùng. Em nhận thấy lease cố định có thể hết hạn trước khi công việc hoàn tất, nên lock chỉ là một lớp bảo vệ chứ không thay thế idempotency.

### 8.3. Maserati sinh sequence hợp đồng như thế nào?
Key riêng theo ngày và productId, sử dụng Redisson RAtomicLong. Code rút gọn từ khảo sát:

```java
RAtomicLong seq = redissonClient.getAtomicLong(dataKey);
seq.compareAndSet(0, 1);
long next = seq.incrementAndGet();
seq.expire(Duration.ofSeconds(ttl));
return next;
```

Mỗi lệnh tăng là atomic, nhưng cả chuỗi không atomic. Key mới trả 2 ở lần tăng đầu tiên trong trường hợp thực thi tuần tự; chưa xác nhận bước format mã hợp đồng sau đó có điều chỉnh hay không. Nếu process chết trước expire, key mới có thể không có TTL. Key mất hoặc hết hạn giữa các lần cấp có thể làm số lặp; nếu mã hợp đồng bắt buộc duy nhất thì cần DB unique constraint hoặc cơ chế cấp số bền vững và xử lý xung đột.

**Trả lời mẫu:** Redis giúp nhiều instance cấp số tăng dần theo ngày và sản phẩm mà không cần tự khóa bảng để tăng counter. Tuy nhiên, atomic increment không đảm bảo mã hợp đồng luôn duy nhất nếu key bị mất; em vẫn cần cơ chế bảo vệ ở DB.

### 8.4. Maserati đánh dấu notification và cache PDF ra sao?
Set chứa order ID đã gửi theo ngày, TTL khoảng một ngày. PDF snapshot cache khoảng hai giờ; theo khảo sát, lỗi cache PDF được log và tải lại từ nguồn. Mất marker có thể gây gửi trùng. Nếu kiểm tra Set rồi gửi rồi thêm Set, hai instance vẫn có thể cùng gửi; nếu đánh dấu trước khi gửi lại có nguy cơ bỏ sót khi gửi lỗi. Đoạn khảo sát chưa đủ xác nhận lỗi này xảy ra thực tế.

**Trả lời mẫu:** Đây là các trường hợp Redis lưu dữ liệu tạm. Notification marker giảm gửi lặp, PDF cache tránh tải lại file. Nếu mất marker thì có thể gửi lại thông báo; nếu cache PDF lỗi thì tải lại. Mức độ chấp nhận lỗi khác với dữ liệu tài chính.

### 8.5. TCEX dùng lock bảo vệ số dư như thế nào?
Khóa theo subAccountNo và currencyUnit; các thao tác hold/unhold/settle cần cùng tuân thủ phạm vi khóa, kiểm tra và cập nhật số dư. Khi liên quan nhiều tài khoản, code khảo sát sử dụng Redisson MultiLock. Điều kiện nghiệp vụ như total = available + hold + floating cần được bảo vệ bởi DB và logic nghiệp vụ; lock không tự bảo đảm phương trình này. Cần kiểm tra transaction commit trước unlock, thời hạn khóa, chỉ unlock khi đã lấy được khóa và xử lý lỗi giải phóng khóa. Code khảo sát gọi unlockAsync trong finally; đây là điểm cần rà soát chứ chưa xác nhận bug production.

**Trả lời mẫu:** TCEX khóa theo tài khoản con và loại tiền để hạn chế hai request cùng đọc và cập nhật số dư. Với nhiều tài khoản có thể lấy nhóm lock. Em vẫn cần transaction và kiểm tra số dư ở DB, vì lock có thể hết hạn hoặc hệ thống gặp failover.

### 8.6. TCEX reload cấu hình bằng Redis Pub/Sub thế nào?
```text
Admin đổi cấu hình → Business Management publish
                      ↓ Redis channel
             A reload   B reload   C reload
                      ↓
                Local cache mỗi instance
```

Phí, cặp giao dịch, hạn mức được đọc nhiều và ít đổi. Theo khảo sát, mỗi instance lưu local cache; nhận event thì nạp lại dữ liệu, nếu reload lỗi/rỗng thì giữ cache cũ, có API reload thủ công. Pub/Sub không lưu tin nên instance disconnect có thể bỏ lỡ; giữ bản cũ tăng availability nhưng giảm freshness. Có thể đề xuất version hoặc refresh định kỳ.

**Trả lời mẫu:** Redis ở đây chủ yếu truyền tín hiệu reload, không phải nơi lưu phí làm nguồn chính. Local cache tránh network ở đường đọc thường xuyên. Trade-off là instance có thể bỏ lỡ event và dùng cấu hình cũ, nên cần đường reload bổ sung.

### 8.7. TCEX cache account và giá gần nhất như thế nào?
Account được tra cứu thường xuyên theo mã hoặc login; khảo sát ghi nhận cache có giới hạn kích thước và thời gian sống, lỗi thì đọc DB. Market Data lưu giá khớp gần nhất theo pair và có giá khởi tạo khi chưa có; ghi theo chu kỳ cấu hình nên có thể trễ. Không suy ra cache này được dùng trực tiếp để quyết định khớp lệnh.

**Trả lời mẫu:** Account cache giảm truy vấn lặp và market price cache giúp các service lấy giá nhanh. Em cần hiểu độ mới yêu cầu của từng nghiệp vụ vì giá cache có thể trễ so với giá mới nhất.

---

## 9. Thiết kế Order Book Cache TCEX

### 9.1. Order Book là gì và cache đang lưu gì?
Order Book (sổ lệnh) có bid (mua, giá cao ưu tiên) và ask (bán, giá thấp ưu tiên). Cache Market Data lưu price level tổng hợp: mỗi giá có tổng quantity chờ khớp, không phải từng order riêng. Matching Engine duy trì sổ lệnh trong RAM để khớp lệnh, cache này là bản sao phục vụ nhu cầu đọc market data.

| Bid price | Qty | Ask price | Qty |
|---:|---:|---:|---:|
| 100 | 3 | 101 | 6 |
| 99 | 8 | 102 | 4 |
| 98 | 5 | 103 | 7 |

Best Bid = 100, Best Ask = 101, Spread = 1 (đơn vị giá minh họa).

**Trả lời mẫu:** Order Book thể hiện mức giá và khối lượng đang chờ khớp. Cache của Market Data lưu các mức giá tổng hợp để phục vụ lấy Top N nhanh; không trực tiếp tham gia thuật toán khớp lệnh.

### 9.2. Luồng kiến trúc Order Book Cache hoạt động ra sao?
```mermaid
flowchart TD
    A[Matching Engine] -->|ORDER_BOOK_UPDATED| B[Kafka]
    B --> C[Market Data - batch]
    C --> D[PostgreSQL transaction]
    D -->|Commit thanh cong| E[Redis pipeline]
    E --> F[Publish cho adapter]
    G[Khoi dong Market Data] --> H[Doc Order Book tu DB]
    H --> I[SetFullBook]
    I --> E
```

Luồng text nếu trình đọc không render Mermaid:

```text
Matching Engine → Kafka → Market Data batch
  → DB transaction → Commit → Redis update → Publish adapter
Startup → LoadData → initOrderBookCache → Đọc DB → SetFullBook
```

Theo khảo sát, đường ghi được xác định; tài liệu mô tả đường đọc cache và fallback DB nhưng chưa tìm thấy consumer đọc cache này trong repo khảo sát. PostgreSQL là nguồn dữ liệu bền vững của Market Data, Matching Engine giữ trạng thái phục vụ khớp lệnh. Không khẳng định cache đã được dùng để phục vụ toàn bộ request production.

**Trả lời mẫu:** Market Data nhận event từ Matching Engine qua Kafka, gom batch và cập nhật DB. Sau commit thành công mới ghi Redis rồi publish cho adapter. Khi khởi động, service nạp toàn bộ sổ từ DB để xây dựng cache. Mục đích thiết kế là phục vụ truy vấn nhanh, còn đường đọc thực tế em chưa xác nhận đầy đủ.

### 9.3. Tại sao chọn Sorted Set kết hợp Hash?
Access pattern: cần lấy Top N theo giá, đọc quantity theo giá đã biết, cập nhật từng mức giá thường xuyên. So sánh:

| Phương án | Ưu điểm | Hạn chế |
|---|---|---|
| String JSON | Đơn giản, đọc snapshot nguyên khối | Cập nhật một giá có thể ghi lại cả sổ |
| Hash | Tra cứu field nhanh | Không duy trì thứ tự, lấy Top N thường phải xử lý thêm |
| Sorted Set | Sắp xếp theo score | Chỉ có member và score, không có quantity riêng |
| Sorted Set + Hash | Tách thứ tự giá và tra cứu quantity | Thêm bộ nhớ, phải đồng bộ hai cấu trúc |

Member = chuỗi giá, score = giá dạng số. Quantity lưu Hash theo field BID:/ASK: + price. Nếu nhét quantity vào member, quantity thay đổi có thể làm thay đổi định danh và cần biết member cũ để xóa.

**Trả lời mẫu:** Em tìm hiểu thiết kế theo nhu cầu truy vấn. Hash phù hợp khi biết giá nhưng không giữ thứ tự; Sorted Set lấy Top N trực tiếp nhưng không có field quantity. Kết hợp hai cấu trúc giúp mỗi phần đảm nhiệm đúng thế mạnh, đổi lại cần đồng bộ dữ liệu giữa các key.

### 9.4. Thiết kế bốn key và luồng đọc như thế nào?
```text
MARKET-DATA:ORDER_BOOK:{BTC-VND}:bids  ZSET  100:"100", 99:"99"
MARKET-DATA:ORDER_BOOK:{BTC-VND}:asks  ZSET  101:"101", 102:"102"
MARKET-DATA:ORDER_BOOK:{BTC-VND}:qty   HASH  BID:100→3, BID:99→8,
                                           ASK:101→6, ASK:102→4
MARKET-DATA:ORDER_BOOK:{BTC-VND}:meta  HASH  _timeExchange→time
```

Hai ZSET riêng để truy vấn từng phía, Hash chung có prefix phân biệt, meta chứa thời gian sự kiện. Ví dụ lệnh đọc minh họa với tên key rút gọn (không phải đường đọc đã xác nhận):

```redis
ZRANGE bids 0 1 REV
HMGET qty BID:100 BID:99
ZRANGE asks 0 1
HMGET qty ASK:101 ASK:102
```

Giá mua lấy giảm dần, giá bán tăng dần. Hai bước đọc có thể quan sát hai phiên bản khác nhau nếu cache đang được cập nhật; phải cân nhắc snapshot/version hoặc đọc nguyên tử nếu yêu cầu.

**Trả lời mẫu:** Mỗi pair có bids, asks, qty và meta. Em lấy Top N giá ở ZSET rồi HMGET quantity tương ứng. Việc tách hai phía giúp truy vấn đơn giản hơn, nhưng cần chú ý dữ liệu có thể đổi giữa hai bước đọc.

### 9.5. Sorted Set hoạt động bên dưới thế nào?
Với tập dữ liệu lớn theo triển khai Redis phổ biến, ZSET kết hợp dictionary (bảng băm) tra cứu member và Skip List (danh sách liên kết nhiều tầng) giữ thứ tự score. Tập nhỏ có thể dùng encoding gọn như listpack; không khẳng định tất cả ZSET đều dùng Skip List.

```text
Tầng cao:  97 ----------------------> 103
Tầng giữa: 97 ------> 99 ------> 102 -> 103
Tầng đáy:  97 -> 98 -> 99 -> 100 -> 102 -> 103
```

Skip List cho phép bỏ qua nhiều node khi tìm kiếm, thời gian kỳ vọng O(log N). Tầng được chọn theo cơ chế ngẫu nhiên, không phải mỗi node đều có mọi tầng.

**Trả lời mẫu:** Với ZSET lớn, Redis thường kết hợp dictionary để tra cứu member và Skip List để duy trì thứ tự. Em tìm hiểu nguyên lý này để hiểu tại sao Sorted Set phù hợp dữ liệu liên tục thay đổi nhưng vẫn cần truy vấn theo thứ tự.

### 9.6. Độ phức tạp của thiết kế là bao nhiêu?
| Thao tác | Độ phức tạp điển hình |
|---|---|
| ZADD một member | O(log N) |
| ZREM một member | O(log N) |
| ZRANGE lấy K member theo rank | O(log N + K) |
| HGET một field | O(1) |
| HMGET K field | O(K) |

N là số mức giá trong ZSET. Hash-only đọc toàn bộ và sort thường O(N log N), truyền N phần tử thay vì K; có thể dùng heap/selection để giảm chi phí sắp xếp nhưng vẫn phải xem toàn bộ dữ liệu nếu không có chỉ mục thứ tự. Không nói mọi truy vấn DB đều phải full sort vì có thể dùng index.

**Trả lời mẫu:** ZSET duy trì thứ tự lúc ghi với chi phí O(log N), đổi lại lấy Top K có chi phí O(log N + K). Hash lấy quantity theo field nhanh. Đây là đánh đổi chi phí ghi và bộ nhớ để tối ưu đường đọc theo access pattern.

### 9.7. Tại sao dùng Hash Tag?
Bốn key của một pair dùng cùng `{BTC-VND}` để cùng slot trong Redis Cluster. Hỗ trợ DEL nhiều key và các thao tác cùng slot; client có thể gom command theo node. Không bảo đảm nhiều pair khác nhau nằm trên node khác nhau và không loại bỏ hot slot. Xem mục 4.4.

**Trả lời mẫu:** Em hiểu Hash Tag là cách tổ chức dữ liệu phù hợp môi trường Cluster. Các key của một Order Book có quan hệ chặt nên đặt cùng slot để tránh CROSSSLOT cho multi-key command. Nếu pair rất lớn, phải đánh giá tải tập trung ở slot đó.

### 9.8. Full Snapshot hoạt động như thế nào?
Khi startup, `LoadData` gọi `initOrderBookCache`, đọc DB rồi `SetFullBook` cho từng pair. Code rút gọn từ khảo sát, bỏ chi tiết parse và error handling:

```go
pipe := redisClient.Pipeline()
pipe.Del(ctx, bidsKey, asksKey, qtyKey, metaKey)
pipe.ZAdd(ctx, bidsKey, bidMembers...)
pipe.HSet(ctx, qtyKey, bidFields)
pipe.ZAdd(ctx, asksKey, askMembers...)
pipe.HSet(ctx, qtyKey, askFields)
pipe.HSet(ctx, metaKey, "_timeExchange", timeExchange)
_, err := pipe.Exec(ctx)
```

Khi hai phía đều có dữ liệu, ví dụ này có sáu command. Trong code thực tế cần xử lý collection rỗng và lỗi Exec. Xóa trước rồi ghi có thể tạo khoảng trống cache. Một hướng cải tiến là build key theo generation rồi chuyển active generation có kiểm soát, dọn generation cũ và phối hợp với event update; chưa triển khai theo khảo sát.

**Trả lời mẫu:** Full Snapshot dựng lại toàn bộ cache từ DB khi khởi động. Nó giúp khôi phục bản sao nhưng việc DEL trước khi ghi có thể làm người đọc thấy cache rỗng. Nếu cần nâng độ nhất quán, em cân nhắc dựng bản mới trước rồi chuyển sang bản mới khi đã hoàn tất.

### 9.9. Incremental Update hoạt động ra sao?
Event chứa quantity mới theo price level, không phải lượng cộng thêm. Quantity bằng 0 thì xóa, khác 0 thì upsert (thêm hoặc cập nhật) theo code khảo sát.

| Price | Qty cũ | Qty event | Kết quả |
|---:|---:|---:|---|
| 99 | 8 | 12 | Cập nhật thành 12 |
| 98 | 5 | 0 | Xóa |
| 97 | Không có | 6 | Thêm |

```redis
ZADD bids 99 "99" 97 "97"
ZREM bids "98"
HSET qty BID:99 12 BID:97 6
HDEL qty BID:98
```

**Trả lời mẫu:** Thay vì ghi lại toàn bộ sổ mỗi lần có event, hệ thống chỉ cập nhật mức giá thay đổi. Member là giá nên upsert/xóa trực tiếp được. Quantity là giá trị mới tuyệt đối nên không cộng vào số cũ; cách này giảm dữ liệu truyền và chi phí ghi.

### 9.10. Batching và Pipeline tối ưu Order Book thế nào?
Giả định 75.000 price level mỗi phía, mỗi level ghi ZADD và HSET riêng thì 300.000 command ghi dữ liệu; gom mỗi phía vào ZADD + HSET, cộng DEL và meta thành sáu command trong ví dụ full snapshot. Đây là phép tính từ thiết kế, không phải benchmark, hai cách đếm có khác về DEL/meta. Redis vẫn phải xử lý 150.000 mức giá; batch lớn có thể gây latency và memory cao. Với incremental update, mỗi event có tối đa bảy command theo nhóm thêm/xóa hai phía, HSET/HDEL qty và HSET meta, các event gom vào pipeline.

**Trả lời mẫu:** Em học được rằng bottleneck không chỉ ở thuật toán mà còn ở network. Batching giảm command count, Pipeline giảm thời gian chờ RTT. Ví dụ số command giảm mạnh theo phép tính thiết kế, nhưng em không khẳng định hiệu năng tăng tương ứng nếu chưa đo benchmark.

### 9.11. Tại sao DB commit trước Redis?
```go
if err := tx.Commit(); err != nil {
    return err
}
s.orderBookCache.UpdateBatchCacheOrderBook(transaction, updateEvents)
s.publishOrderBookMessages(transaction, meEvents, sequenceMap)
```

Nếu Redis ghi trước mà DB rollback, cache chứa dữ liệu chưa commit. DB trước loại bỏ trường hợp này nhưng vẫn có khoảng không nhất quán nếu Redis lỗi. Theo khảo sát, lỗi Exec chỉ log và full snapshot chỉ chạy startup; chưa thấy retry hay job đối soát. Redis ghi đồng bộ trước publish nên Redis chậm có thể kéo chậm bước publish (suy luận từ thứ tự code).

**Trả lời mẫu:** DB là nguồn dữ liệu bền vững của Market Data nên cache được cập nhật sau commit để tránh đưa dữ liệu rollback vào cache. Tuy nhiên, DB-first không giải quyết hết consistency, vì Redis vẫn có thể lỗi sau commit. Em cân nhắc retry có kiểm soát, rebuild và theo dõi độ lệch cache.

### 9.12. Nếu Pipeline ghi thành công một phần thì sao?
ZADD có thể thành công nhưng HSET thất bại, làm price tồn tại mà quantity thiếu. Pipeline không đảm bảo các command cùng thành công; client đọc giữa các command cũng có thể thấy trạng thái trung gian. Transaction hoặc Lua có thể tránh xen ngang trong cùng slot, nhưng không rollback runtime error tự động; vẫn cần validation và phục hồi. Đường đọc hai bước cũng cần phối hợp nếu muốn nhất quán.

**Trả lời mẫu:** Em phân biệt performance và correctness. Pipeline tối ưu network nhưng không đảm bảo invariant giữa ZSET và Hash. Nếu cần nhất quán hơn, em sẽ đánh giá transaction hoặc script và cơ chế repair thay vì coi pipeline là transaction.

### 9.13. Nếu event đến sai thứ tự hoặc bị thiếu thì sao?
Cùng một mức giá: event 101 đặt qty 10; 103 đặt 20; 102 đến sau đặt 15. Nếu áp dụng theo thứ tự đến thì kết quả sai. Có thể dùng sequence/version trong cùng stream hoặc per-level, kiểm tra và cập nhật nguyên tử. Nếu sequence toàn pair bị thiếu, không thể đơn giản bỏ qua event cũ khi nó chứa thay đổi ở mức giá khác; cần buffer, replay hoặc snapshot đồng bộ. Kafka ordering theo partition không tự bảo đảm mọi bước xử lý downstream tuần tự.

Tài liệu thiết kế có `_sequence`, nhưng code cache khảo sát chỉ thấy `_timeExchange`; định dạng thời gian cũng khác giữa load từ DB và update Kafka theo khảo sát. Không khẳng định đã có cơ chế chống out-of-order đầy đủ.

**Trả lời mẫu:** Em sẽ xác định phạm vi sequence và semantics của event trước. Version giúp tránh ghi đè mới bằng cũ, nhưng nếu thiếu event ở một mức giá khác thì cần phục hồi bằng replay hoặc snapshot. Đây là hướng cải thiện em tìm hiểu khi khảo sát lại code, không phải tính năng đã trực tiếp triển khai.

### 9.14. Score dạng Float64 có vấn đề gì?
Redis ZSET dùng double cho score; số nguyên trong khoảng ±2^53 biểu diễn chính xác, số thập phân bất kỳ không phải lúc nào cũng chính xác. Hai giá decimal khác nhau có thể bị làm tròn thành cùng score; khi đó thứ tự theo member có thể không tương ứng thứ tự số. Chuỗi giá giúp giữ định danh chính xác nhưng không sửa lỗi thứ tự score. Cần khảo sát tick size, precision và phạm vi giá; có thể cân nhắc số nguyên scale theo tick nếu nằm trong miền biểu diễn chính xác.

**Trả lời mẫu:** Trong hệ thống tài chính em chú ý precision. Score dùng float64 có thể mất độ phân giải với giá quá nhiều chữ số. Em sẽ kiểm tra tick size và miền giá trước khi quyết định dùng score hiện tại hay biểu diễn bằng đơn vị tick. Chưa có bằng chứng lỗi thực tế với các pair hiện hành.

### 9.15. Kiểm thử Order Book Cache thế nào?
Theo khảo sát có miniredis và test ghi field, thay dữ liệu cũ, rỗng/nil, nhiều pair, upsert/xóa, nhiều event, init cache và cập nhật sau commit. Chưa thấy test lỗi Redis hay benchmark trong danh sách khảo sát. Miniredis phù hợp kiểm tra logic nhưng không thay thế test với Redis Cluster thật.

Đề xuất bổ sung: rollback DB không ghi cache; Exec lỗi/ghi dở; event trùng/sai thứ tự/thiếu; giá biên và precision; nhiều pair cùng lúc; rebuild trong khi event đến; kiểm tra hot slot, batch size, latency và memory trên Redis thật.

**Trả lời mẫu:** Em sẽ kiểm thử theo invariant: mỗi price level tồn tại phải có quantity tương ứng, quantity 0 bị xóa và các pair độc lập. Ngoài happy path, em cần test lỗi Redis, rollback DB, ordering và benchmark thực tế. Những test bổ sung là đề xuất, chưa khẳng định đã có.

### 9.16. Nếu được cải thiện thiết kế, em ưu tiên gì?
Ưu tiên xác minh đường đọc và SLA (mức dịch vụ yêu cầu), đo lỗi/độ lệch và latency, sau đó chọn giải pháp theo mức rủi ro. Nếu cache phục vụ dữ liệu quan trọng, bổ sung phục hồi sau lỗi, version/sequence theo đúng semantics, nhất quán giữa key và rebuild an toàn. Nếu chỉ là cache best-effort có fallback đáng tin cậy, tránh overengineering (thiết kế quá mức). Cần đánh giá chi phí tăng thêm và tác động đường publish.

**Trả lời mẫu:** Em sẽ không thêm nhiều cơ chế ngay lập tức. Trước hết em xác minh ai đọc cache, yêu cầu độ mới và lỗi thực tế. Sau đó ưu tiên khả năng phục hồi sau lỗi ghi, theo dõi cache lag và kiểm tra ordering. Nếu yêu cầu nhất quán cao mới cân nhắc atomic update hoặc đổi cơ chế snapshot.

---

## 10. Cách kể task khi phỏng vấn CTO

### 10.1. Mạch kể chuyện thể hiện tư duy
Kể theo thứ tự: Bối cảnh nghiệp vụ → phần em trực tiếp làm → lý do thiết kế → điều em tìm hiểu → hạn chế và hướng kiểm chứng. Không biến hiểu biết có được sau khi khảo sát lại thành thành tích đã triển khai. Không tự nhận xây toàn bộ cache từ đầu. Không bịa benchmark hoặc kết quả production.

| Chi tiết đáng kể | Tư duy thể hiện | Câu hỏi gợi mở |
|---|---|---|
| Sorted Set + Hash | Chọn cấu trúc theo access pattern | Big O, Skip List |
| Batching + Pipeline | Hiểu bottleneck ở network | RTT, benchmark |
| Snapshot + Incremental | Tối ưu theo dữ liệu thay đổi | Recovery, replay |
| Hash Tag | Hiểu môi trường phân tán | Cluster, hot slot |
| DB-first | Quan tâm correctness | Transaction, dual write |
| Pipeline không atomic | Phân biệt nhanh và đúng | Lua, transaction |
| So sánh tài liệu, code, test | Chủ động tìm tòi và kiểm chứng | Sequence, đường đọc, test lỗi |

### 10.2. Câu hỏi: Em đã trực tiếp làm gì trong task này?
**Trả lời mẫu:** Em tham gia chỉnh sửa cơ chế cache Order Book hiện có của TCEX. Đây là một phần của Market Data, có nhiệm vụ duy trì bản sao các mức giá và quantity trong Redis. Khi tìm hiểu lại luồng này, em phân tích cách hệ thống tổ chức Sorted Set và Hash, cách batch/pipeline được dùng để ghi nhiều thay đổi, cũng như lý do cache chỉ cập nhật sau khi DB commit. Em phân biệt phần mình sửa với thiết kế chung của hệ thống.

Ghi chú cá nhân cần bổ sung trước phỏng vấn: chính xác file/hàm đã sửa, thay đổi trước–sau, lý do nhận task, test đã trực tiếp chạy, kết quả có bằng chứng. Những thông tin này chưa đủ trong phần khảo sát để tự điền.

### 10.3. Câu hỏi: Kể một task giúp em học được nhiều kiến thức kỹ thuật
**Trả lời mẫu (khoảng 1–2 phút):**

> Một task giúp em học được khá nhiều là chỉnh sửa cơ chế Redis Cache cho Order Book trong TCEX. Khi tìm hiểu bài toán, em nhận thấy Order Book không chỉ cần đọc nhanh mà còn phải lấy Top N mức giá tốt nhất và cập nhật từng mức giá thường xuyên.
>
> Em tìm hiểu lý do hệ thống dùng Sorted Set kết hợp Hash. Sorted Set duy trì thứ tự giá, còn Hash lưu quantity tương ứng. Qua đó em hiểu rằng lựa chọn cấu trúc dữ liệu phải dựa trên access pattern thay vì chỉ dựa vào công nghệ quen thuộc.
>
> Một điểm khác em học được là chi phí network. Redis xử lý command nhanh nhưng gửi từng command vẫn phải chờ phản hồi. Thiết kế sử dụng Batching để gom nhiều mức giá vào một command và Pipeline để giảm round-trip.
>
> Khi khảo sát lại code, em cũng tìm hiểu về tính nhất quán: DB commit trước Redis giúp tránh cache dữ liệu rollback, nhưng nếu Redis lỗi thì cache vẫn có thể stale. Pipeline cũng không đảm bảo atomicity. Em nhận ra rằng giải pháp tốt không chỉ chạy nhanh mà còn cần tính đến cách phục hồi khi lỗi và cách kiểm chứng hiệu năng.

### 10.4. Câu hỏi: Em đã đo hiệu năng thế nào?
**Trả lời mẫu:** Hiện em có thể giải thích lợi ích dựa trên số command và network round-trip trong tài liệu thiết kế, nhưng chưa có benchmark thực tế để khẳng định con số tăng tốc. Nếu đo, em sẽ chạy cùng workload trước và sau, theo dõi p95/p99 latency, throughput, CPU, memory và số command. Em cũng đo end-to-end vì Redis update nằm trước bước publish cho adapter.

### 10.5. Câu hỏi: Em phát hiện gì khi khảo sát lại dự án?
**Trả lời mẫu:** Em đối chiếu tài liệu với code và test. Ví dụ tài liệu có sequence và đường đọc cache, nhưng trong phạm vi code khảo sát em chỉ thấy metadata thời gian và đường ghi. Em cũng chưa thấy retry hay đối soát sau lỗi ghi. Điều đó giúp em hiểu rằng cần xác minh implementation và khả năng phục hồi thay vì mặc định thiết kế đã được triển khai đầy đủ.

Chỉ sử dụng cách kể này nếu đã tự đọc và hiểu các phát hiện. Nếu interviewer hỏi sâu, mô tả phạm vi đã kiểm tra và giới hạn kết luận.

---

## 11. Tổng kết và checklist ôn tập

### 11.1. Mental model Redis
| Nhu cầu | Cơ chế | Từ khóa |
|---|---|---|
| Đọc nhanh | Cache Aside | Hit, miss, TTL |
| Tổ chức dữ liệu | String, Hash, Set, List, ZSET | Access pattern |
| Kiểm soát đồng thời | Lock, INCR | Ownership, lease, idempotency |
| Giao tiếp | Pub/Sub | Không lưu, có thể bỏ lỡ |
| Tối ưu ghi | Batching, Pipeline | Command count, RTT |
| Phân tán | Cluster, Hash Tag | Slot, hot slot |
| Khôi phục | RDB/AOF, rebuild | Source of truth |

### 11.2. Checklist vòng 1 – nền tảng
- [ ] Redis là gì, tại sao nhanh, single-threaded nghĩa là gì?
- [ ] Phân biệt String, Hash, List, Set, Sorted Set; đưa ví dụ từng kiểu.
- [ ] Cache Hit/Miss, Cache Aside, TTL và Eviction.
- [ ] Redis có persistence không? RDB và AOF ở mức khái niệm.
- [ ] Batching và Pipeline khác nhau thế nào?
- [ ] Distributed Lock là gì? Vì sao synchronized không đủ?
- [ ] Pub/Sub là gì và có lưu message không?
- [ ] Redis dùng vào việc gì trong hai dự án?

### 11.3. Checklist vòng 2 – tình huống và trade-off
- [ ] Cache stale khi DB commit nhưng Redis lỗi.
- [ ] Cache stampede, penetration, avalanche.
- [ ] Local Cache so với Distributed Cache.
- [ ] Lock hết hạn, ownership, idempotency và transaction.
- [ ] Pipeline, MULTI/EXEC, Lua và giới hạn rollback.
- [ ] Sentinel, Cluster, Hash Tag, persistence và failover.
- [ ] Redis mất dữ liệu: phân biệt cache, counter, marker và lock.

### 11.4. Checklist task Order Book – ưu tiên trước phỏng vấn
- [ ] Nói rõ nghiệp vụ và luồng ghi từ Kafka đến DB, Redis, adapter.
- [ ] Giải thích bốn key, ZSET + Hash, Top N và Big O.
- [ ] Full Snapshot và Incremental Update, quantity tuyệt đối và xóa khi 0.
- [ ] Batching + Pipeline; phân biệt phép tính command và benchmark.
- [ ] DB-first, stale cache, ghi dở, event ordering, precision.
- [ ] Phân biệt phần trực tiếp sửa với thiết kế chung, đề xuất và phát hiện khi khảo sát lại.

### 11.5. Cách ôn tập
Vòng 1: ưu tiên mục 1–3, 4.1, 5.1–5.3, 6.1–6.2, 6.6 và 8.1. Học rộng trước, không cần đọc toàn bộ chi tiết nâng cao ngay. Riêng task Order Book nên nắm mục 9 sớm vì liên quan trực tiếp đến kinh nghiệm.

Vòng 2: quay lại các mục còn lại, tự trả lời các tình huống lỗi. Vòng 3: luyện nói theo mạch ở mục 10. Ở công ty có thể tự nhẩm trong đầu, đóng tài liệu rồi kiểm tra lại. Ôn xen kẽ sau 30 phút, cuối ngày và ngày hôm sau theo thời gian thực tế.

**Điểm cốt lõi:** Chọn cấu trúc dữ liệu theo cách truy cập. Tối ưu network dựa trên workload. Phân biệt hiệu năng với tính đúng đắn. Biết hệ thống sẽ làm gì khi Redis lỗi. Không học thuộc câu chữ; tự tái tạo câu trả lời từ các từ khóa.
