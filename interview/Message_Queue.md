# Message Queue, Kafka và RabbitMQ – Tài liệu ôn phỏng vấn Backend

**Mục tiêu:** Hiểu bản chất, cơ chế hoạt động, lý do lựa chọn, ví dụ thực tế và trade-off (sự đánh đổi). Câu trả lời phỏng vấn mẫu dùng văn nói, đủ kiến thức nhưng tránh diễn đạt trùng lặp. Không cần học thuộc từng câu chữ.

Bối cảnh liên hệ: TCEX (hệ thống giao dịch tài sản số) và iOptima/Maserati (hệ thống quản lý giải pháp đầu tư). Các tình huống và phương án cải tiến dưới đây là ví dụ minh họa, không mặc định là implementation thực tế hoặc công việc đã trực tiếp triển khai.

## Mục lục

- [1. Message Queue và giao tiếp bất đồng bộ](#1-message-queue-và-giao-tiếp-bất-đồng-bộ)
- [2. Kafka – Cơ chế hoạt động](#2-kafka--cơ-chế-hoạt-động)
- [3. RabbitMQ – Cơ chế hoạt động](#3-rabbitmq--cơ-chế-hoạt-động)
- [4. So sánh và lựa chọn công nghệ](#4-so-sánh-và-lựa-chọn-công-nghệ)
- [5. Thứ tự sự kiện, Version và Sequence Number](#5-thứ-tự-sự-kiện-version-và-sequence-number)
- [6. Consumer crash, Idempotency và Delivery Semantics](#6-consumer-crash-idempotency-và-delivery-semantics)
- [7. Đảm bảo message không bị mất](#7-đảm-bảo-message-không-bị-mất)
- [8. Dual Write và Transactional Outbox](#8-dual-write-và-transactional-outbox)
- [9. Retry, Dead Letter Queue và xử lý lỗi](#9-retry-dead-letter-queue-và-xử-lý-lỗi)
- [10. Consumer Lag và hiệu năng](#10-consumer-lag-và-hiệu-năng)
- [11. Liên hệ hai dự án để luyện phỏng vấn](#11-liên-hệ-hai-dự-án-để-luyện-phỏng-vấn)
- [12. Checklist tự kiểm tra](#12-checklist-tự-kiểm-tra)
- [13. Kết luận – Những điểm cần nhớ khi phỏng vấn](#13-kết-luận--những-điểm-cần-nhớ-khi-phỏng-vấn)
- [14. Cách sử dụng tài liệu để ôn lại](#14-cách-sử-dụng-tài-liệu-để-ôn-lại)

> Mục lục sử dụng liên kết tiêu đề Markdown theo quy tắc GitHub; nếu trình đọc không hỗ trợ, dùng Outline hoặc tìm theo số chương.

---

## 1. Message Queue và giao tiếp bất đồng bộ

### 1.1. Message Queue là gì? Tại sao cần sử dụng?

**Bản chất:** Message Queue (hàng đợi thông điệp) là cơ chế trung gian giúp các thành phần trao đổi thông điệp và xử lý công việc bất đồng bộ. Producer là bên gửi, Broker là bên trung gian, Consumer là bên nhận và xử lý.

```text
Producer ──publish──> Message Broker ──deliver/poll──> Consumer
                          │
                    Lưu thông điệp
```

Khi gọi REST đồng bộ, bên gửi thường phải chờ phản hồi nên nếu bên nhận chậm hoặc gặp lỗi thì bên gửi cũng bị ảnh hưởng. Message Broker giúp giảm sự phụ thuộc về thời gian và cho phép tích lũy công việc khi bên nhận bận hoặc tạm thời ngừng hoạt động, trong giới hạn lưu trữ và cấu hình của broker.

Lợi ích:

- Decoupling: giảm phụ thuộc trực tiếp giữa các thành phần.
- Asynchronous processing: không cần chờ toàn bộ nghiệp vụ hoàn tất.
- Load leveling: hấp thụ tải tăng đột biến và xử lý dần.
- Scalability: có thể mở rộng bên gửi và bên xử lý tương đối độc lập.
- Reliability: hỗ trợ lưu trữ, xác nhận và xử lý lại tùy cấu hình.

Đánh đổi: tăng độ phức tạp về trạng thái, lỗi, xử lý trùng, thứ tự và eventual consistency (nhất quán cuối cùng). Broker không thay thế năng lực xử lý của downstream; backlog tăng mãi vẫn là vấn đề.

**Câu trả lời phỏng vấn mẫu**

> Message Queue là cơ chế trung gian giúp các thành phần trong hệ thống trao đổi thông điệp và xử lý công việc bất đồng bộ.
>
> Khi hai service giao tiếp đồng bộ qua REST, service gửi phải chờ phản hồi nên nếu service nhận xử lý chậm hoặc gặp sự cố thì service gửi cũng bị ảnh hưởng.
>
> Message Queue giải quyết vấn đề này bằng cách tách bên gửi và bên xử lý. Producer gửi message đến Broker, Broker lưu giữ message để Consumer tiếp nhận và xử lý theo khả năng của mình. Nhờ đó, các service không cần hoạt động cùng thời điểm và hệ thống có thể xử lý dần khi lượng yêu cầu tăng đột biến.
>
> Ví dụ trong Maserati, khi khách hàng đặt lệnh đầu tư, hệ thống có thể tạo order và publish message để tiếp tục xử lý hợp đồng, thanh toán và hedging mà không bắt khách hàng chờ toàn bộ nghiệp vụ hoàn thành.
>
> Tuy nhiên, Message Queue làm tăng độ phức tạp trong việc quản lý trạng thái và đảm bảo tính nhất quán dữ liệu. Ví dụ, Consumer cập nhật database thành công nhưng crash trước khi xác nhận message thì message có thể được xử lý lại. Vì vậy, cần kết hợp Transaction, Idempotency và Retry phù hợp.
>
> Theo em, Message Queue phù hợp với nghiệp vụ không cần kết quả ngay hoặc cần giảm sự phụ thuộc giữa các service. Nếu bên gọi cần kết quả ngay để xử lý tiếp thì giao tiếp đồng bộ có thể đơn giản hơn.

**Từ khóa ghi nhớ:** Trung gian → Không phải chờ → Producer/Broker/Consumer → Đặt lệnh → Chống mất/trùng/sai thứ tự.

### 1.2. Producer, Broker và Consumer hoạt động như thế nào?

Producer tạo và gửi message; Broker tiếp nhận, lưu hoặc định tuyến; Consumer nhận và xử lý. Ví dụ Order Service gửi yêu cầu thanh toán, Broker giữ công việc, Payment Consumer xử lý khi có khả năng. Xác nhận gửi và xác nhận xử lý là hai việc khác nhau.

**Câu trả lời phỏng vấn mẫu**

> Producer là bên gửi message, Broker là bên trung gian và Consumer là bên xử lý. Broker giúp tách hai bên về thời gian, nên khi Consumer tạm thời bận thì message có thể chờ trong giới hạn lưu trữ. Gửi thành công không đồng nghĩa nghiệp vụ đã hoàn thành.

### 1.3. Khi nào nên dùng Message Queue thay vì REST đồng bộ?

REST đồng bộ phù hợp khi bên gọi cần kết quả ngay để quyết định bước tiếp theo. Message Queue phù hợp khi có thể tiếp nhận yêu cầu trước và hoàn thành nghiệp vụ sau, hoặc cần hấp thụ tải đột biến. Ví dụ: kiểm tra điều kiện đặt lệnh có thể cần kết quả ngay; gửi thông báo hoặc xử lý nghiệp vụ nền có thể thực hiện sau. Không nên dùng queue chỉ vì muốn hệ thống trông hiện đại.

**Câu trả lời phỏng vấn mẫu**

> Em chọn REST đồng bộ nếu bên gọi cần kết quả ngay, còn Message Queue phù hợp với công việc có thể xử lý sau hoặc cần giảm sự phụ thuộc giữa các service. Queue giúp điều hòa tải nhưng làm phức tạp việc theo dõi trạng thái và xử lý lỗi, nên em lựa chọn theo yêu cầu nghiệp vụ.

## 2. Kafka – Cơ chế hoạt động

### 2.1. Kafka hoạt động như thế nào?

Kafka là Distributed Event Streaming Platform (nền tảng luồng sự kiện phân tán). Mental model: một cuốn sổ ghi sự kiện, Producer ghi nối tiếp vào cuối sổ, Consumer đọc và ghi nhớ vị trí đã đọc. Đọc xong không làm bản ghi bị xóa ngay.

```text
Producer
   │
   ▼
Topic: order-events
  Partition 0: [E0][E1][E2] ... → Consumer A (Group 1)
  Partition 1: [E0][E1][E2] ... → Consumer B (Group 1)
  Partition 2: [E0][E1][E2] ... → Consumer C (Group 1)
   │
   └── Group 2 có thể đọc cùng dữ liệu với tiến độ riêng
```

Producer gửi bản ghi vào Topic; chiến lược partitioning xác định Partition. Broker lưu bản ghi vào log, Consumer chủ động poll dữ liệu và commit offset để ghi nhận vị trí đọc tiếp. Dữ liệu tồn tại theo chính sách retention hoặc compaction, không phụ thuộc vào việc một Consumer đã đọc xong.

**Câu trả lời phỏng vấn mẫu**

> Kafka là hệ thống truyền tải sự kiện phân tán, có bản chất là append-only log. Producer gửi sự kiện vào Topic, Topic được chia thành các Partition để phân phối dữ liệu và xử lý song song. Consumer đọc dữ liệu và commit offset để ghi nhận tiến độ. Điểm đặc biệt là dữ liệu vẫn được lưu sau khi Consumer đọc xong nên nhiều nhóm Consumer có thể đọc độc lập hoặc đọc lại sự kiện khi cần. Ví dụ trong TCEX, các sự kiện khớp lệnh có thể phục vụ xử lý trạng thái lệnh, dữ liệu thị trường và lịch sử giao dịch. Đổi lại, hệ thống cần quản lý thứ tự sự kiện, Consumer Lag và xử lý trùng.

### 2.2. Topic và Partition là gì?

| Thành phần | Ý nghĩa |
|---|---|
| Topic | Nhóm các sự kiện cùng chủ đề |
| Partition | Phân vùng của Topic, chứa log có thứ tự |
| Offset | Vị trí bản ghi trong từng Partition |
| Consumer Group | Nhóm Consumer phối hợp đọc các Partition |
| Broker | Máy chủ Kafka lưu trữ và phục vụ bản ghi |
| Replica | Bản sao Partition để tăng khả năng chịu lỗi |
| Retention | Chính sách lưu giữ dữ liệu |

Ví dụ: đã xử lý offset 0, 1, 2 thì commit offset 3 để ghi nhận vị trí đọc tiếp. Offset chỉ có ý nghĩa trong Partition tương ứng; commit không xóa message và không tự chứng minh nghiệp vụ đã thành công.

**Câu trả lời phỏng vấn mẫu**

> Topic là nhóm sự kiện cùng chủ đề, ví dụ order-events. Mỗi Topic được chia thành các Partition, mỗi Partition là một log có thứ tự riêng. Việc phân vùng giúp Kafka phân phối dữ liệu và mở rộng khả năng xử lý song song.

### 2.3. Offset và Commit Offset là gì?

Offset là vị trí của bản ghi trong một Partition. Sau khi xử lý offset 0, 1, 2, Consumer có thể commit offset 3 để ghi nhận vị trí đọc tiếp. Commit không xóa bản ghi khỏi Kafka; bản ghi vẫn tồn tại theo chính sách lưu giữ. Nếu Consumer crash trước commit, nó có thể đọc lại dữ liệu.

**Câu trả lời phỏng vấn mẫu**

> Offset là vị trí của message trong Partition, còn commit offset là lưu tiến độ đọc của Consumer Group. Ví dụ, xử lý xong offset 10 thì commit offset 11 để lần sau đọc tiếp từ đó. Em chỉ commit sau khi nghiệp vụ thành công để tránh bỏ sót, đồng thời cần chống xử lý trùng nếu message được đọc lại.

### 2.4. Consumer Group hoạt động như thế nào?

Partition giúp phân phối lưu trữ lên nhiều Broker, tăng khả năng xử lý song song và duy trì thứ tự trong từng phân vùng. Trong mô hình Consumer Group Kafka truyền thống, mỗi Partition được giao cho tối đa một Consumer trong cùng Group tại một thời điểm; một Consumer có thể đọc nhiều Partition.

| Số Partition | Số Consumer cùng Group | Phân bổ minh họa |
|---:|---:|---|
| 3 | 1 | Một Consumer đọc cả 3 Partition |
| 3 | 2 | Một Consumer đọc 2, một Consumer đọc 1 |
| 3 | 3 | Mỗi Consumer đọc 1 |
| 3 | 5 | 3 Consumer có Partition, 2 không được phân công |

Rebalance là quá trình phân bổ lại Partition, chẳng hạn khi Consumer gia nhập/rời Group. Cách phân bổ phụ thuộc assignor và cấu hình.

**Câu trả lời phỏng vấn mẫu**

> Partition giúp Kafka mở rộng lưu trữ và xử lý song song. Trong một Consumer Group thông thường, mỗi Partition chỉ được phân công cho tối đa một Consumer tại một thời điểm. Vì vậy, nếu có 3 Partition và 5 Consumer thì chỉ tối đa 3 Consumer được phân công. Khi thành viên Group thay đổi, Kafka có thể rebalance để phân bổ lại Partition.

### 2.5. Rebalance là gì? Có ảnh hưởng gì đến Consumer?

Rebalance là quá trình phân công lại Partition khi thành viên Group hoặc tập Partition thay đổi. Consumer có thể phải tạm dừng xử lý các Partition bị thu hồi, sau đó tiếp tục theo tiến độ đã commit. Rebalance thường xuyên có thể làm giảm throughput hoặc gây đọc lại dữ liệu chưa commit.

**Câu trả lời phỏng vấn mẫu**

> Rebalance là việc Kafka phân bổ lại Partition cho các Consumer trong Group, ví dụ khi một Consumer mới tham gia hoặc một Consumer bị crash. Trong quá trình đó một số Consumer có thể tạm dừng xử lý, nên em cần quản lý offset đúng và tránh để Consumer xử lý quá lâu gây gián đoạn không cần thiết.

### 2.6. Kafka giữ message trong bao lâu? Có đọc lại được không?

Retention là chính sách lưu giữ theo thời gian hoặc dung lượng; một số Topic dùng log compaction để giữ trạng thái theo key. Consumer đọc xong không đồng nghĩa message bị xóa. Có thể replay bằng cách đặt lại vị trí đọc hoặc dùng Group mới, miễn dữ liệu còn tồn tại. Ví dụ: phục hồi dữ liệu Market Data từ các sự kiện còn lưu.

**Câu trả lời phỏng vấn mẫu**

> Kafka lưu dữ liệu theo chính sách retention hoặc compaction, không xóa ngay khi Consumer đọc xong. Nhờ vậy, em có thể đọc lại dữ liệu bằng offset để phục hồi hoặc xử lý lại. Tuy nhiên, chỉ replay được dữ liệu còn lưu và cần tránh tạo hiệu ứng nghiệp vụ trùng.

### 2.7. Tại sao Kafka lưu trên ổ đĩa mà vẫn nhanh?

- Sequential I/O: ghi nối tiếp thay vì thường xuyên truy cập ngẫu nhiên.
- OS Page Cache: tận dụng cache của hệ điều hành.
- Batching: gom bản ghi để giảm chi phí request.
- Compression: giảm lượng dữ liệu truyền và lưu trữ.
- Zero-copy: hạn chế sao chép dữ liệu trong những luồng truyền phù hợp.
- Partition: phân phối tải và cho phép xử lý song song.

**Câu trả lời phỏng vấn mẫu**

> Kafka nhanh không phải vì mọi dữ liệu đều nằm trong RAM mà vì được tối ưu cho việc đọc ghi luồng sự kiện liên tục. Kafka ghi nối tiếp, tận dụng Page Cache, gom message thành batch và phân vùng dữ liệu để xử lý song song. Nhờ đó Kafka có throughput cao, nhưng không có nghĩa latency luôn thấp hơn RabbitMQ trong mọi trường hợp.

## 3. RabbitMQ – Cơ chế hoạt động

### 3.1. RabbitMQ là gì?

RabbitMQ là Message Broker (trình trung gian thông điệp), tập trung vào tiếp nhận, định tuyến và phân phối công việc. Mental model: trung tâm giao việc; việc được đưa vào hàng đợi, giao cho người xử lý và xác nhận khi hoàn thành.

```text
Producer → Exchange ──binding/routing key──> Queue → Consumer
                                             │         │
                                             └── ACK ──┘
```

| Thành phần | Ý nghĩa |
|---|---|
| Exchange | Tiếp nhận và định tuyến message |
| Queue | Lưu message chờ xử lý |
| Binding | Liên kết Exchange với Queue và quy tắc định tuyến |
| Routing Key | Thông tin dùng để định tuyến |
| ACK | Xác nhận Consumer xử lý thành công |
| NACK | Báo không xử lý thành công, có thể requeue hoặc dead-letter |

Các Exchange phổ biến: Direct (khớp chính xác routing key), Fanout (gửi tới mọi Queue được liên kết), Topic (khớp theo mẫu), Headers (dựa trên header).

**Câu trả lời phỏng vấn mẫu**

> RabbitMQ là Message Broker hỗ trợ giao tiếp bất đồng bộ. Producer gửi message tới Exchange, Exchange dựa vào Binding và Routing Key để định tuyến vào Queue phù hợp. Consumer nhận message, xử lý và gửi ACK khi thành công. Nếu xử lý thất bại, message có thể được giao lại hoặc chuyển vào Dead Letter Queue tùy cấu hình. RabbitMQ phù hợp với các bài toán phân phối công việc và định tuyến linh hoạt, ví dụ các tác vụ nghiệp vụ nền trong Maserati.

### 3.2. Exchange, Queue, Binding và Routing Key có vai trò gì?

Producer gửi message vào Exchange; Exchange định tuyến message đến Queue dựa trên Binding và Routing Key. Queue giữ message để Consumer xử lý. Ví dụ direct exchange: routing key payment khớp binding payment thì message vào Payment Queue. Fanout gửi tới mọi Queue liên kết; topic định tuyến theo mẫu.

**Câu trả lời phỏng vấn mẫu**

> Exchange là nơi nhận và định tuyến message, Queue là nơi lưu công việc chờ xử lý, Binding là quy tắc liên kết hai thành phần và Routing Key là thông tin dùng để chọn đường đi. Nhờ cơ chế này Producer không cần biết cụ thể Consumer nào sẽ xử lý công việc.

### 3.3. ACK và NACK hoạt động thế nào?

Với manual acknowledgment (xác nhận thủ công):

```text
RabbitMQ giao message → Consumer xử lý → DB commit thành công → ACK
```

Message đã giao nhưng chưa ACK ở trạng thái unacked. Nếu Consumer mất kết nối, message chưa ACK có thể được giao lại. NACK với requeue=true có thể đưa message trở lại Queue; requeue=false có thể dead-letter nếu có cấu hình, nếu không message có thể bị loại bỏ.

Phân biệt:

- RabbitMQ Consumer ACK: xác nhận xử lý để broker loại bỏ message khỏi Queue thông thường.
- RabbitMQ Publisher Confirms: xác nhận từ broker cho Producer, không phải xác nhận nghiệp vụ đã hoàn tất. Cần xử lý message không định tuyến được (ví dụ mandatory và returned message) khi cần.
- Kafka Consumer Offset Commit: lưu tiến độ đọc, không xóa bản ghi.
- Kafka Producer acks: mức xác nhận ghi dữ liệu từ broker.

**Câu trả lời phỏng vấn mẫu**

> ACK là xác nhận từ Consumer rằng message đã được xử lý, còn NACK báo xử lý thất bại. Em sẽ xác nhận sau khi nghiệp vụ và database transaction thành công. Nếu Consumer crash trước ACK, RabbitMQ có thể giao lại message nên Consumer vẫn cần Idempotency. Khác với RabbitMQ Queue thông thường, Kafka commit offset chỉ đánh dấu tiến độ đọc chứ không xóa message.

### 3.4. ACK của RabbitMQ khác Commit Offset của Kafka thế nào?

ACK xác nhận một lần giao message trong Queue thông thường, cho phép broker loại bỏ message đã xác nhận. Kafka commit offset chỉ lưu vị trí đọc tiếp của Group, không xóa bản ghi. Cả hai đều cần được thực hiện đúng thời điểm sau nghiệp vụ thành công nếu muốn tránh bỏ sót.

**Câu trả lời phỏng vấn mẫu**

> RabbitMQ ACK xác nhận message đã được xử lý để broker có thể loại bỏ nó khỏi Queue. Kafka commit offset chỉ đánh dấu tiến độ của Consumer Group nên dữ liệu vẫn có thể được đọc lại. Nếu xác nhận sau khi ghi DB thì cả hai đều có khả năng giao hoặc đọc lại khi Consumer crash, vì vậy vẫn cần Idempotency.

### 3.5. Prefetch trong RabbitMQ là gì?

Prefetch giới hạn số message được giao nhưng chưa ACK trong phạm vi QoS. Khi đạt giới hạn, broker chờ xác nhận trước khi giao thêm. Prefetch nhỏ có thể làm worker thiếu việc; quá lớn làm tăng bộ nhớ và lượng công việc cần giao lại.

**Câu trả lời phỏng vấn mẫu**

> Prefetch giúp kiểm soát lượng message RabbitMQ giao trước cho Consumer. Ví dụ prefetch bằng 10 thì trong phạm vi cấu hình đó broker chỉ cho phép tối đa 10 message chưa ACK. Em chọn giá trị phù hợp với tốc độ xử lý và tài nguyên để tránh Consumer nhận quá nhiều việc.

### 3.6. Prefetch 100 có nghĩa Consumer chạy 100 Thread không?

Không. Prefetch giới hạn số message chưa ACK được giao trước trong phạm vi QoS cấu hình; Concurrency là số tác vụ có thể xử lý đồng thời.

```text
Prefetch = 100, một thread xử lý tuần tự
[M1 đang xử lý] [M2 chờ] [M3 chờ] ... [M100 chờ]
```

Prefetch quá thấp có thể tăng thời gian chờ nhận việc; quá cao có thể tốn bộ nhớ, phân phối tải mất cân bằng và tăng lượng message cần giao lại nếu Consumer lỗi.

**Câu trả lời phỏng vấn mẫu**

> Không, Prefetch chỉ giới hạn số message chưa ACK mà RabbitMQ có thể giao trước cho Consumer, còn Concurrency quyết định số tác vụ xử lý đồng thời. Một Consumer có Prefetch 100 nhưng chỉ có một thread xử lý tuần tự thì vẫn xử lý từng message một. Prefetch giúp giảm thời gian chờ nhận message nhưng nếu quá cao có thể làm tăng lượng công việc tồn đọng phía Consumer.

## 4. So sánh và lựa chọn công nghệ

### 4.1. Kafka và RabbitMQ khác nhau như thế nào?

| Tiêu chí | Kafka | RabbitMQ Queue thông thường |
|---|---|---|
| Bản chất | Distributed event log | Message broker, phân phối công việc |
| Tổ chức dữ liệu | Topic, Partition | Exchange, Queue, Binding |
| Nhận dữ liệu | Consumer poll | Thường broker push |
| Sau xử lý | Lưu theo retention/compaction | Thường loại bỏ sau ACK |
| Tiến độ | Offset commit | ACK/NACK |
| Replay | Đọc lại qua offset trong dữ liệu còn lưu | Không replay message đã ACK theo mô hình Queue thông thường |
| Định tuyến | Topic, Partition | Exchange linh hoạt |
| Mở rộng | Partition, Consumer Group | Queue, Consumer |
| Thế mạnh | Event streaming, throughput, replay | Task processing, routing |

RabbitMQ Streams cũng hỗ trợ lưu giữ và replay; bảng này không áp dụng cho mọi loại Queue/Stream hay mọi cấu hình Kafka.

**Câu trả lời phỏng vấn mẫu**

> Kafka và RabbitMQ đều hỗ trợ giao tiếp bất đồng bộ nhưng khác nhau về mô hình lưu trữ và xử lý. Kafka thiên về distributed event log, lưu bản ghi trong Partition và quản lý tiến độ bằng Offset. Dữ liệu vẫn có thể được lưu sau khi Consumer xử lý để phục vụ nhiều Group hoặc replay. RabbitMQ thiên về phân phối công việc, định tuyến qua Exchange và thường loại bỏ message sau khi Consumer ACK. Em sẽ chọn dựa trên nhu cầu replay, throughput, routing và cách xử lý lỗi thay vì mặc định công nghệ nào tốt hơn.

### 4.2. Khi nào nên chọn Kafka, khi nào chọn RabbitMQ?

Kafka phù hợp với luồng sự kiện liên tục, nhiều nhóm đọc độc lập, lưu giữ và replay. RabbitMQ Queue thông thường phù hợp với phân phối tác vụ, routing linh hoạt và xác nhận từng công việc. Cả hai có thể dùng cho xử lý bất đồng bộ; cần cân nhắc độ trễ, throughput, vận hành và yêu cầu phục hồi.

**Câu trả lời phỏng vấn mẫu**

> Em chọn Kafka khi cần lưu và đọc lại luồng sự kiện, hoặc nhiều hệ thống cần xử lý cùng dữ liệu độc lập. Em chọn RabbitMQ khi bài toán thiên về phân phối công việc và định tuyến message tới các Queue. Em không mặc định Kafka luôn nhanh hơn hoặc RabbitMQ chỉ dùng cho hệ thống nhỏ, mà dựa trên yêu cầu thực tế.

### 4.3. Tại sao TCEX sử dụng Kafka còn Maserati sử dụng nhiều RabbitMQ?

**Câu trả lời phỏng vấn mẫu**

> Theo hiểu biết của em, TCEX có luồng sự kiện giao dịch phát sinh liên tục như đặt lệnh, khớp lệnh và cập nhật Order Book. Kafka phù hợp vì hỗ trợ throughput cao, lưu trữ và đọc lại sự kiện, đồng thời cho phép nhiều Consumer Group xử lý cùng một luồng dữ liệu.
>
> Maserati có nhiều luồng nghiệp vụ cần kích hoạt công việc tiếp theo như tạo hợp đồng, thanh toán và background job. RabbitMQ phù hợp với phân phối công việc, định tuyến message và kiểm soát quá trình xử lý qua ACK/NACK.
>
> Maserati cũng sử dụng Kafka để nhận kết quả từ các hệ thống tích hợp như Hedging, Cash và BatchStatus. Vì vậy, em cho rằng lựa chọn công nghệ phụ thuộc từng luồng nghiệp vụ, không phải toàn bộ dự án.

Lưu ý: Đây là phân tích tính phù hợp từ bối cảnh dự án đã thảo luận, không phải lý do chính thức của người thiết kế. Không khẳng định các service TCEX cùng subscribe một Topic nếu chưa kiểm tra code.

## 5. Thứ tự sự kiện, Version và Sequence Number

### 5.1. Làm sao Kafka đảm bảo thứ tự message?

Kafka đảm bảo thứ tự bản ghi trong từng Partition, không đảm bảo thứ tự toàn Topic. Có thể dùng cùng message key (ví dụ orderId) để đưa các sự kiện liên quan vào cùng Partition nếu chiến lược phân vùng ổn định. Tuy nhiên, Consumer vẫn cần giữ thứ tự xử lý nếu nghiệp vụ yêu cầu; xử lý đa luồng, retry topic, nhiều Producer hoặc thay đổi phân vùng có thể làm thứ tự nghiệp vụ bị đảo.

**Câu trả lời phỏng vấn mẫu**

> Kafka đảm bảo thứ tự trong từng Partition. Nếu cần giữ thứ tự các sự kiện của cùng một lệnh, em có thể sử dụng orderId làm key để đưa chúng vào cùng Partition và xử lý tuần tự trong phạm vi đó. Ngoài ra, em có thể dùng Version hoặc Sequence Number để phát hiện sự kiện cũ, trùng hoặc thiếu. Điều này đặc biệt hữu ích khi hệ thống xử lý song song hoặc có retry.

### 5.2. Version giúp tránh dữ liệu cũ ghi đè dữ liệu mới thế nào?

Version là số thứ tự mỗi lần cập nhật dữ liệu, giúp xác định dữ liệu nào mới hơn. Ví dụ cùng một mức giá trong Order Book:

| Message đến | Quantity tuyệt đối | Không kiểm tra version | Có kiểm tra version |
|---|---:|---:|---:|
| V101 | 50 | 50 | 50 |
| V103 | 80 | 80 | 80 |
| V102 | 60 | 60 (sai) | 80 (bỏ qua V102) |

Redis lưu cả quantity và version của cùng phạm vi dữ liệu. Version lớn hơn: xem xét cập nhật; bằng nhau: bỏ qua nếu là sự kiện trùng; nhỏ hơn: bỏ qua nếu dữ liệu cũ đã được thay thế đầy đủ. Chỉ kết luận thiếu version nếu dãy số được thiết kế tăng liên tiếp trong cùng luồng.

**Absolute Value và Delta:**

- Absolute Value (giá trị tuyệt đối): V101 = 50, V102 = 60, V103 = 80. Nếu V103 chứa đầy đủ giá trị mới nhất của đúng mức giá đó, có thể bỏ qua V102 đến sau.
- Delta (phần thay đổi): ban đầu 40, V101 +10, V102 +10, V103 +20. Bỏ V102 sẽ ra 70 thay vì 80. Cần chờ/buffer, replay hoặc rebuild từ snapshot hợp lệ.

Nếu một version chỉ cập nhật một phần của toàn Order Book, không được dùng version toàn cục để bỏ qua tùy tiện các cập nhật cho mức giá khác. Phạm vi version phải phù hợp với phạm vi dữ liệu; việc so sánh và cập nhật cần nguyên tử, ví dụ Redis Lua Script, để tránh race condition (điều kiện tranh chấp).

**Câu trả lời phỏng vấn mẫu**

> Em có thể gắn version tăng dần cho các lần cập nhật. Ví dụ Redis đang lưu version 103 nhưng nhận version 102 thì em biết dữ liệu đó cũ hơn và có thể bỏ qua nếu trạng thái mới đã thay thế đầy đủ trạng thái cũ. Tuy nhiên, nếu message chỉ chứa phần thay đổi thì bỏ sót một version có thể khiến kết quả sai, khi đó cần replay hoặc khôi phục từ snapshot. Việc kiểm tra version và cập nhật dữ liệu cũng cần thực hiện nguyên tử để tránh Race Condition.

**Từ khóa ghi nhớ:** Version giống số phiên bản tài liệu; không lấy bản cũ ghi đè bản mới. Snapshot đầy đủ có thể thay thế, Delta cần đầy đủ thay đổi.

### 5.3. Nếu thiếu một event thì có thể bỏ qua không?

Tùy nội dung event. Giá trị tuyệt đối mới nhất của cùng một đối tượng có thể thay thế giá trị cũ; delta chỉ mô tả phần thay đổi nên không thể bỏ sót. Ví dụ ban đầu 40, V101 +10, V102 +10, V103 +20: thiếu V102 sẽ ra 70 thay vì 80. Nếu sequence tăng liên tiếp trong cùng phạm vi, có thể phát hiện khoảng trống và chờ, replay hoặc rebuild từ snapshot.

**Câu trả lời phỏng vấn mẫu**

> Nếu message chứa đầy đủ giá trị mới nhất của đúng đối tượng thì em có thể bỏ qua phiên bản cũ. Nhưng nếu message chứa delta, việc thiếu một sự kiện có thể khiến kết quả sai. Khi đó em cần phát hiện khoảng trống trong sequence và đọc lại sự kiện hoặc khôi phục từ snapshot hợp lệ.

## 6. Consumer crash, Idempotency và Delivery Semantics

### 6.1. Consumer ghi database thành công nhưng crash trước khi commit offset thì sao?

```text
Số dư ban đầu: 500.000
Nhận TX001 (+100.000)
DB commit → 600.000
CRASH trước commit offset
Consumer đọc lại TX001
Nếu không chống trùng → 700.000 (sai)
```

Kafka có thể đọc lại bản ghi vì tiến độ chưa được commit. RabbitMQ có tình huống tương tự nếu crash trước ACK. Đây là đặc điểm của At-least-once processing khi được triển khai theo hướng xử lý trước, xác nhận sau.

**Câu trả lời phỏng vấn mẫu**

> Nếu Consumer cập nhật database thành công nhưng crash trước khi commit offset, message có thể được đọc lại và gây xử lý trùng. Với nghiệp vụ tài chính, em sẽ thiết kế Consumer có tính Idempotent, nghĩa là dù nhận cùng message nhiều lần thì kết quả nghiệp vụ vẫn chỉ thay đổi một lần. Ví dụ em sử dụng transactionId duy nhất và ghi nhận giao dịch đã xử lý trong cùng transaction với việc cập nhật số dư.

### 6.2. Làm sao đảm bảo không xử lý giao dịch hai lần?

Idempotency (tính lũy đẳng) là việc thực hiện lại cùng một thao tác không gây thêm hiệu ứng nghiệp vụ. Một cách phổ biến là lưu transactionId ổn định với UNIQUE CONSTRAINT (ràng buộc duy nhất).

Giả sử có hai bảng:

```text
accounts: account_id, balance
processed_transactions: transaction_id (UNIQUE NOT NULL), account_id, amount
```

Khi Consumer nhận TX001:

1. Bắt đầu Database Transaction.
2. Insert transactionId vào bảng chống trùng.
3. Nếu thêm mới thành công, cập nhật số dư; nếu đã tồn tại thì bỏ qua.
4. Commit DB.
5. Commit Kafka Offset hoặc ACK RabbitMQ sau DB commit.

SQL minh họa PostgreSQL, dùng CTE để UPDATE chỉ khi INSERT thêm bản ghi:

```sql
BEGIN;
WITH inserted AS (
    INSERT INTO processed_transactions(transaction_id, account_id, amount)
    VALUES ('TX001', 'ACC001', 100000)
    ON CONFLICT (transaction_id) DO NOTHING
    RETURNING account_id, amount
)
UPDATE accounts AS a
SET balance = a.balance + i.amount
FROM inserted AS i
WHERE a.account_id = i.account_id;
-- Ứng dụng phải kiểm tra kết quả nghiệp vụ, rollback nếu tài khoản không hợp lệ.
COMMIT;
```

Ví dụ Java Spring Boot (mã minh họa, giả định repository insertIfNotExists trả số dòng thêm và increaseBalance trả số dòng cập nhật):

```java
@Transactional
public void processPayment(PaymentEvent event) {
    int inserted = transactionRepository.insertIfNotExists(
        event.getTransactionId(), event.getAccountId(), event.getAmount());
    if (inserted == 0) {
        return; // Đã xử lý cùng giao dịch hợp lệ
    }
    int updated = accountRepository.increaseBalance(
        event.getAccountId(), event.getAmount());
    if (updated != 1) {
        throw new IllegalStateException("Account update failed");
    }
}
```

Listener cần gọi qua transaction proxy đúng cách và chỉ xác nhận sau khi DB commit; không mặc định annotation tự quản lý Kafka offset. ID phải được giữ nguyên khi retry, không sinh ID mới. Trong hệ thống thực tế cần chọn khóa đúng phạm vi nghiệp vụ (ví dụ consumer + eventId hoặc transactionId + operationType) và kiểm tra trường hợp cùng ID nhưng payload khác nhau.

**Tại sao không chỉ SELECT để kiểm tra?** Hai thread có thể cùng SELECT và cùng thấy TX001 chưa tồn tại, sau đó đều xử lý. UNIQUE CONSTRAINT giúp database kiểm soát tranh chấp ngay khi insert. Với PostgreSQL, ON CONFLICT DO NOTHING giúp xử lý trường hợp trùng mà không làm transaction bị lỗi do vi phạm unique constraint.

**Tại sao phải cùng Transaction?**

| Nếu tách hai transaction | Rủi ro khi crash giữa chừng |
|---|---|
| Lưu ID trước, cộng tiền sau | Chưa cộng tiền nhưng bị đánh dấu đã xử lý |
| Cộng tiền trước, lưu ID sau | Đã cộng tiền nhưng có thể bị cộng lại |

| Thời điểm crash | Kết quả |
|---|---|
| Trước DB commit | Rollback những thay đổi chưa commit; có thể xử lý lại |
| Sau DB commit, trước offset/ACK | Nhận lại nhưng bị cơ chế chống trùng ngăn hiệu ứng lặp |
| Sau offset/ACK | Nghiệp vụ đã hoàn thành nếu xác nhận đúng thời điểm |

**Câu trả lời phỏng vấn mẫu**

> Em sử dụng transactionId duy nhất cho mỗi giao dịch và lưu vào database với Unique Constraint. Khi Consumer nhận message, em insert transactionId và cập nhật số dư trong cùng một Database Transaction. Nếu ID đã tồn tại thì bỏ qua cập nhật. Nhờ đó, nếu Consumer crash sau khi commit database nhưng trước khi commit offset, message có thể được đọc lại nhưng không gây cộng hoặc trừ tiền lần thứ hai. Unique Constraint cũng giúp tránh Race Condition khi nhiều Consumer xử lý cùng một giao dịch.

Cách này gọi là Idempotent Consumer Pattern; dùng bảng ghi nhận message đã xử lý trong cùng transaction thường được gọi là Transactional Inbox Pattern. Nếu hiệu ứng nằm ở API bên ngoài, cần idempotency ở API đó hoặc cơ chế đối soát phù hợp, không chỉ dựa vào transaction nội bộ.

### 6.3. Tại sao dùng Unique Constraint thay vì chỉ SELECT kiểm tra trùng?

Hai Consumer có thể đồng thời SELECT và cùng thấy TX001 chưa tồn tại. Unique Constraint buộc database kiểm soát trùng ngay khi insert; chỉ transaction thắng được tiếp tục cập nhật nghiệp vụ. Với PostgreSQL có thể dùng INSERT ... ON CONFLICT DO NOTHING và kiểm tra số dòng insert.

**Câu trả lời phỏng vấn mẫu**

> Nếu chỉ SELECT rồi xử lý thì hai Consumer có thể cùng thấy giao dịch chưa tồn tại và cùng thực hiện. Em dùng Unique Constraint để database kiểm soát tranh chấp ở thao tác insert, sau đó chỉ thực hiện nghiệp vụ nếu insert thành công. Nhờ vậy tránh race condition khi xử lý cùng giao dịch.

### 6.4. Tại sao phải lưu transactionId và cập nhật số dư trong cùng Transaction?

Nếu lưu ID trước rồi crash trước khi cộng tiền, lần xử lý lại sẽ bỏ qua giao dịch chưa hoàn tất. Nếu cộng tiền trước rồi crash trước khi lưu ID, có thể cộng lần thứ hai. Một DB Transaction giúp cả hai thao tác cùng commit hoặc cùng rollback.

**Câu trả lời phỏng vấn mẫu**

> Em cần đặt hai thao tác trong cùng Transaction để tránh trạng thái nửa chừng. Nếu đã lưu ID nhưng chưa cập nhật số dư thì hệ thống có thể bỏ sót giao dịch; nếu cập nhật số dư nhưng chưa lưu ID thì có thể xử lý trùng. Atomicity giúp hai thao tác cùng thành công hoặc cùng thất bại.

### 6.5. At-most-once, At-least-once và Exactly-once là gì?

| Mô hình | Ý nghĩa | Cách tiếp cận điển hình phía Consumer |
|---|---|---|
| At-most-once | Tối đa một lần, có thể bỏ sót | Xác nhận trước khi xử lý |
| At-least-once | Ít nhất một lần trong điều kiện đảm bảo giao nhận, có thể trùng | Xử lý rồi xác nhận |
| Exactly-once | Hiệu ứng đúng một lần trong phạm vi được đảm bảo | Giao dịch hoặc chống trùng thích hợp |

**Câu trả lời phỏng vấn mẫu**

> At-most-once chấp nhận khả năng bỏ sót để tránh xử lý lặp. At-least-once ưu tiên không bỏ sót nên message có thể được giao lại, ví dụ Consumer xử lý thành công nhưng crash trước khi commit offset. Exactly-once hướng tới hiệu ứng đúng một lần trong phạm vi được đảm bảo. Với nghiệp vụ tài chính, em thường thiết kế theo hướng At-least-once kết hợp Idempotency để việc giao lại message không làm thay đổi kết quả nghiệp vụ nhiều lần.

### 6.6. Kafka Exactly-once có đảm bảo không trừ tiền hai lần trong database bên ngoài không?

Không tự động. Kafka Transactions có thể kết hợp việc ghi output record và commit input offset trong các luồng Kafka-to-Kafka phù hợp (với cấu hình transactional producer, consumer đọc dữ liệu committed phù hợp). Kafka không kiểm soát transaction PostgreSQL hay API thanh toán bên ngoài.

**Câu trả lời phỏng vấn mẫu**

> Không, vì Kafka và database là hai hệ thống độc lập. Exactly-once của Kafka có thể đảm bảo việc đọc, xử lý và ghi kết quả trở lại Kafka trong phạm vi Kafka Transaction, nhưng không tự động đảm bảo các thao tác trên database bên ngoài. Vì vậy, với nghiệp vụ cộng trừ tiền, em vẫn cần Idempotency và Database Transaction để tránh xử lý trùng.

## 7. Đảm bảo message không bị mất

### 7.1. Làm sao đảm bảo message không bị mất?

Phân tích ba vị trí lỗi: Producer → Broker → Consumer.

| Vị trí | Kafka | RabbitMQ |
|---|---|---|
| Producer | Kiểm tra kết quả gửi, retry, idempotent producer | Publisher Confirms, kiểm tra unroutable message, retry |
| Broker | Replication, acks=all, min.insync.replicas, retention phù hợp | Durable Queue, persistent message, quorum queue khi phù hợp |
| Consumer | Commit offset sau xử lý thành công | ACK sau xử lý thành công |

Kafka Producer acks:

- acks=0: không chờ broker xác nhận.
- acks=1: leader xác nhận ghi, vẫn có rủi ro mất nếu leader lỗi trước khi replica bắt kịp.
- acks=all: xác nhận theo các replica đang đồng bộ (ISR). Kết hợp min.insync.replicas để đặt mức tối thiểu chấp nhận ghi.

Replication Factor là số bản sao Partition (bao gồm leader); ISR là tập replica đang đồng bộ theo tiêu chí Kafka. Ví dụ RF=3, min.insync.replicas=2, acks=all: khi chỉ còn một replica đồng bộ thì ghi sẽ bị từ chối thay vì giảm mức an toàn. Đây là sự đánh đổi giữa độ bền dữ liệu và khả năng ghi khi có lỗi.

Idempotent Producer hạn chế bản ghi trùng do retry ở phía gửi trong phạm vi cơ chế Kafka; không thay thế Idempotent Consumer hoặc chống trùng nghiệp vụ.

**Câu trả lời phỏng vấn mẫu**

> Em sẽ đảm bảo độ tin cậy ở cả ba phía. Producer cần kiểm tra xác nhận gửi và retry phù hợp. Broker cần cấu hình lưu trữ và replication để giảm rủi ro mất dữ liệu. Consumer chỉ commit offset hoặc ACK sau khi nghiệp vụ thành công. Với Kafka có thể dùng acks=all kết hợp replication và min.insync.replicas; với RabbitMQ có thể dùng durable queue, persistent message và publisher confirms. Tuy nhiên, retry có thể gây trùng nên phía Consumer vẫn cần Idempotency. Không có một cấu hình đơn lẻ đảm bảo tuyệt đối không mất message trong mọi tình huống.

### 7.2. Kafka Producer acks và replication giúp tránh mất message thế nào?

acks=0 không đợi xác nhận; acks=1 đợi leader; acks=all đợi các replica trong ISR xác nhận theo cơ chế Kafka. Replication tạo bản sao Partition; min.insync.replicas đặt số replica đồng bộ tối thiểu khi ghi với acks=all. Ví dụ RF=3, min ISR=2: chỉ còn một replica đồng bộ thì ghi bị từ chối.

**Câu trả lời phỏng vấn mẫu**

> Em có thể dùng acks=all kết hợp replication và min.insync.replicas để giảm rủi ro mất dữ liệu khi Broker lỗi. Đổi lại, nếu không đủ replica đồng bộ thì hệ thống có thể từ chối ghi. Producer vẫn phải kiểm tra kết quả gửi và retry phù hợp.

### 7.3. RabbitMQ cần cấu hình gì để giảm rủi ro mất message?

Durable Queue giúp cấu hình hàng đợi tồn tại sau restart; persistent message giúp lưu message bền vững theo cơ chế Queue; publisher confirms giúp Producer biết kết quả gửi; quorum queue hỗ trợ sao chép. Cần kiểm tra message không định tuyến được và ACK sau khi xử lý.

**Câu trả lời phỏng vấn mẫu**

> Em kết hợp durable queue, persistent message và publisher confirms để giảm nguy cơ mất message, cân nhắc quorum queue nếu cần chịu lỗi nhiều node. Consumer chỉ ACK sau khi nghiệp vụ thành công. Không có một tùy chọn đơn lẻ nào đảm bảo tuyệt đối không mất message trong mọi tình huống.

## 8. Dual Write và Transactional Outbox

### 8.1. Database commit thành công nhưng publish message thất bại thì sao?

Dual Write là bài toán ghi vào hai hệ thống độc lập mà không có tính nguyên tử chung.

Ví dụ minh họa từ Take Profit:

```text
Tạo Early Exit Order → Cập nhật trạng thái → DB commit OK
                                           ↓
                                      Publish lỗi
                                           ↓
                             Order có thể không được xử lý tiếp
```

@Transactional không tự rollback database khi publish bên ngoài transaction thất bại sau commit. Nếu chỉ retry ngay trong memory, server crash có thể làm mất thông tin cần gửi.

Giải pháp Transactional Outbox:

```text
       Cùng Database Transaction
       ┌────────────────────────────┐
       │ Order Table: dữ liệu order │
       │ Outbox Table: event cần gửi│
       └─────────────┬──────────────┘
                     │ DB commit
                     ▼
           Relay / Background Worker
                     │ publish + xác nhận
                     ▼
               Kafka / RabbitMQ
```

Order và Outbox Event cùng thành công hoặc cùng rollback. Relay đọc event đã commit (polling hoặc CDC – thu thập thay đổi dữ liệu), gửi Broker và ghi nhận đã gửi sau khi có xác nhận thích hợp. Nếu publish thất bại, event còn để retry. Nếu publish thành công nhưng crash trước khi đánh dấu đã gửi, có thể gửi trùng; Consumer vẫn cần Idempotency.

**Câu trả lời phỏng vấn mẫu**

> Em có thể sử dụng Transactional Outbox. Thay vì ghi database rồi publish message trực tiếp, em lưu dữ liệu nghiệp vụ và message cần gửi vào cùng một Database Transaction. Một tiến trình riêng sẽ đọc Outbox và gửi message đến Broker. Nếu publish thất bại thì vẫn có dữ liệu để retry. Tuy nhiên, nếu gửi thành công nhưng chưa kịp đánh dấu đã gửi thì message vẫn có thể được gửi lại, nên Consumer cần Idempotency.

Đây là phương án cải tiến có thể đề xuất cho Maserati, chưa xác nhận hệ thống đã dùng Outbox.

### 8.2. Transactional Outbox có loại bỏ hoàn toàn message trùng không?

Không. Relay có thể publish thành công rồi crash trước khi đánh dấu event đã gửi. Khi khởi động lại, Relay gửi lại event còn tồn tại trong Outbox. Vì vậy Outbox giải quyết rủi ro mất event do dual write, nhưng vẫn cần Consumer idempotent.

**Câu trả lời phỏng vấn mẫu**

> Không. Nếu Relay gửi message thành công nhưng crash trước khi cập nhật trạng thái Outbox, message có thể được gửi lại. Vì vậy em dùng Outbox để đảm bảo có dữ liệu phục hồi việc gửi, còn Idempotency để tránh hiệu ứng nghiệp vụ trùng ở Consumer.

## 9. Retry, Dead Letter Queue và xử lý lỗi

### 9.1. Consumer xử lý message thất bại thì sao?

| Loại lỗi | Ví dụ | Xử lý |
|---|---|---|
| Transient Error (tạm thời) | Mất kết nối, DB timeout | Retry giới hạn, backoff |
| Permanent Error (khó phục hồi) | Sai định dạng, thiếu field bắt buộc | DLQ/DLT, cảnh báo |
| Business Error (nghiệp vụ) | Không đủ số dư | Ghi nhận kết quả từ chối theo nghiệp vụ |
| Unknown Error | Exception chưa rõ | Log, retry giới hạn, điều tra |

Retry là thử lại; Exponential Backoff là tăng dần thời gian chờ (ví dụ 1s, 2s, 4s, 8s), Jitter là thêm độ trễ ngẫu nhiên để tránh các Consumer retry cùng lúc gây Retry Storm.

**Câu trả lời phỏng vấn mẫu**

> Em sẽ phân loại nguyên nhân trước khi retry. Nếu là lỗi tạm thời như mất kết nối database, em retry có giới hạn và tăng thời gian chờ giữa các lần thử. Nếu message sai dữ liệu hoặc đã hết số lần retry, em có thể chuyển vào DLQ hoặc DLT để kiểm tra sau. Nếu là lỗi nghiệp vụ như không đủ số dư thì xử lý theo trạng thái nghiệp vụ. Em không retry vô hạn vì có thể gây quá tải và ảnh hưởng các message khác.

### 9.2. Tại sao không retry vô hạn? Backoff là gì?

Retry vô hạn có thể làm nghẽn luồng và gây quá tải dịch vụ đang lỗi. Backoff là chờ lâu hơn giữa các lần thử; exponential backoff có thể chờ 1, 2, 4, 8 giây. Jitter thêm độ trễ ngẫu nhiên để tránh nhiều Consumer retry cùng lúc. Giới hạn số lần và theo dõi lỗi.

**Câu trả lời phỏng vấn mẫu**

> Em chỉ retry lỗi có khả năng phục hồi và giới hạn số lần thử. Backoff giúp giảm áp lực lên hệ thống đang gặp sự cố bằng cách tăng thời gian chờ giữa các lần retry. Nếu vẫn thất bại, em đưa message vào DLQ hoặc xử lý theo chính sách nghiệp vụ thay vì retry vô hạn.

### 9.3. Dead Letter Queue là gì?

DLQ là hàng đợi chứa message không xử lý được để cô lập, điều tra và phục hồi. Kafka thường triển khai Dead Letter Topic qua framework hoặc ứng dụng; RabbitMQ hỗ trợ Dead Letter Exchange để định tuyến message bị dead-letter vào Queue khác. DLQ không tự sửa lỗi; cần monitoring, cảnh báo và quy trình replay sau khi khắc phục.

**Câu trả lời phỏng vấn mẫu**

> Dead Letter Queue là nơi lưu các message không thể xử lý thành công, ví dụ message sai định dạng hoặc đã hết số lần retry. Nó giúp cô lập message lỗi để không làm ảnh hưởng toàn bộ luồng xử lý, đồng thời cho phép team kiểm tra và xử lý lại sau khi sửa nguyên nhân. Tuy nhiên, nếu chuyển message lỗi ra hàng đợi riêng thì các message sau có thể được xử lý trước, nên cần xem xét yêu cầu thứ tự nghiệp vụ.

## 10. Consumer Lag và hiệu năng

### 10.1. Nếu Consumer xử lý chậm hơn Producer thì sao?

Consumer Lag là độ chênh giữa tiến độ cuối log và offset đã commit của Consumer Group, thường được dùng để theo dõi backlog. Lag không nhất thiết bằng chính xác số nghiệp vụ chưa hoàn tất (ví dụ có batch commit hoặc offset không liên tục).

Ví dụ đơn giản:

```text
Producer: 1.000 message/giây
Consumer:   600 message/giây
Tồn đọng:   400 message/giây
Sau 60 giây: 24.000 message (giả sử ban đầu bằng 0)
```

Cách xử lý: đo bottleneck (điểm nghẽn) ở CPU, DB, network, external API; tối ưu logic và truy vấn, batch processing, giảm round-trip; tăng Consumer nếu còn Partition; đánh giá tăng Partition nếu cần; kiểm soát tốc độ gửi hoặc backpressure để bảo vệ downstream. Theo dõi lag, latency, throughput, error rate và retention.

**Câu trả lời phỏng vấn mẫu**

> Consumer Lag tăng liên tục nghĩa là tiến độ Consumer không theo kịp tốc độ Producer gửi dữ liệu. Em sẽ kiểm tra điểm nghẽn nằm ở logic xử lý, database, network hay external service trước khi chọn giải pháp. Nếu cần, em có thể tối ưu truy vấn, xử lý theo batch hoặc tăng số Consumer và Partition. Tuy nhiên, nếu database đang quá tải thì tăng Consumer có thể khiến vấn đề nghiêm trọng hơn. Sau khi thay đổi, em sẽ đo lại lag, latency và throughput để kiểm chứng.

### 10.2. Consumer Lag là gì? Đo như thế nào?

Lag thường được tính bằng chênh lệch giữa offset cuối log và offset đã commit của Consumer Group trên từng Partition. Ví dụ log end offset 1.000, committed offset 600 thì lag là 400 vị trí offset. Đây là chỉ số tiến độ, không luôn bằng chính xác số nghiệp vụ chưa hoàn thành.

**Câu trả lời phỏng vấn mẫu**

> Consumer Lag là độ chênh giữa vị trí cuối log và vị trí Consumer Group đã commit. Nếu lag tăng liên tục, Consumer có thể đang không theo kịp dữ liệu đầu vào. Em theo dõi lag theo Partition cùng throughput, thời gian xử lý và tỷ lệ lỗi để xác định nguyên nhân.

### 10.3. Tăng Consumer có luôn giúp tăng tốc độ xử lý không?

**Câu trả lời phỏng vấn mẫu**

> Không. Trong Consumer Group Kafka thông thường, số Consumer được phân công bị giới hạn bởi số Partition. Ví dụ 3 Partition và 5 Consumer thì tối đa 3 Consumer có Partition để đọc. Ngoài ra, nếu điểm nghẽn nằm ở database hoặc external API, tăng Consumer có thể làm downstream quá tải. Em sẽ xác định bottleneck trước, sau đó mới cân nhắc scale và kiểm chứng hiệu quả bằng số liệu.

## 11. Liên hệ hai dự án để luyện phỏng vấn

### 11.1. TCEX – Redis Order Book Cache và sự kiện giao dịch

- Matching Engine phát sinh sự kiện giao dịch, Market Data xử lý cập nhật Order Book; Kafka phù hợp với dữ liệu liên tục và nhiều nhóm xử lý độc lập.
- Redis Pipeline giảm network round-trip, không đảm bảo atomicity. Batching là gom dữ liệu vào ít thao tác hơn; pipelining là gửi nhiều command mà không chờ từng phản hồi.
- Nếu DB commit nhưng Redis update lỗi: cache có thể lệch, cân nhắc reconciliation (đối soát) hoặc rebuild từ snapshot.
- Nếu event trùng, cũ hoặc thiếu: kiểm tra event ID, version, phạm vi dữ liệu, snapshot/delta; thao tác kiểm tra và cập nhật phải nguyên tử nếu có nhiều writer.
- Nếu Market Data chậm: đo lag, DB latency, Redis latency, kích thước batch, số Partition và tài nguyên downstream.

Phần đóng góp cá nhân đã xác nhận là chỉnh sửa cơ chế cache Order Book có sẵn, không phải tự xây Matching Engine hay toàn bộ cache từ đầu. Không tự tạo số liệu benchmark hoặc khẳng định cơ chế version/replay cụ thể đã tồn tại nếu chưa kiểm tra.

### 11.2. Maserati – Take Profit Background Job

- Khách hàng thiết lập điều kiện chốt lời; background job kiểm tra và kích hoạt Early Exit khi đạt điều kiện.
- Tạo Early Exit Order và đánh dấu đã tạo lệnh trong transaction; publish snapshot để tiếp tục luồng có sẵn.
- Nếu job chạy nhiều lần hoặc nhiều instance cùng chạy: cần chống tạo trùng bằng kiểm tra trạng thái, ràng buộc hoặc lock phù hợp.
- Nếu server crash sau DB commit nhưng trước publish: cân nhắc Outbox hoặc cơ chế phục hồi/đối soát.
- Nếu listener thất bại: ACK/NACK, retry, DLQ và idempotency.
- Prefetch kiểm soát message đã giao nhưng chưa ACK, không phải số thread.

Đóng góp cá nhân đã xác nhận: trực tiếp triển khai logic nghiệp vụ background job chốt lời và Liquibase changesets. Không khẳng định đã triển khai Outbox hoặc toàn bộ hệ thống thanh toán, hedging.

## 12. Checklist tự kiểm tra

Đánh dấu khi có thể tự trả lời không nhìn tài liệu. Mỗi câu tương ứng trực tiếp với mục kiến thức và câu trả lời mẫu.

### 12.1. Message Queue và giao tiếp bất đồng bộ

- [ ] 1.1. Message Queue là gì? Tại sao cần sử dụng?
- [ ] 1.2. Producer, Broker và Consumer hoạt động như thế nào?
- [ ] 1.3. Khi nào nên dùng Message Queue thay vì REST đồng bộ?

### 12.2. Kafka – Cơ chế hoạt động

- [ ] 2.1. Kafka hoạt động như thế nào?
- [ ] 2.2. Topic và Partition là gì?
- [ ] 2.3. Offset và Commit Offset là gì?
- [ ] 2.4. Consumer Group hoạt động như thế nào?
- [ ] 2.5. Rebalance là gì? Có ảnh hưởng gì đến Consumer?
- [ ] 2.6. Kafka giữ message trong bao lâu? Có đọc lại được không?
- [ ] 2.7. Tại sao Kafka lưu trên ổ đĩa mà vẫn nhanh?

### 12.3. RabbitMQ – Cơ chế hoạt động

- [ ] 3.1. RabbitMQ là gì?
- [ ] 3.2. Exchange, Queue, Binding và Routing Key có vai trò gì?
- [ ] 3.3. ACK và NACK hoạt động thế nào?
- [ ] 3.4. ACK của RabbitMQ khác Commit Offset của Kafka thế nào?
- [ ] 3.5. Prefetch trong RabbitMQ là gì?
- [ ] 3.6. Prefetch 100 có nghĩa Consumer chạy 100 Thread không?

### 12.4. So sánh và lựa chọn công nghệ

- [ ] 4.1. Kafka và RabbitMQ khác nhau như thế nào?
- [ ] 4.2. Khi nào nên chọn Kafka, khi nào chọn RabbitMQ?
- [ ] 4.3. Tại sao TCEX sử dụng Kafka còn Maserati sử dụng nhiều RabbitMQ?

### 12.5. Thứ tự sự kiện, Version và Sequence Number

- [ ] 5.1. Làm sao Kafka đảm bảo thứ tự message?
- [ ] 5.2. Version giúp tránh dữ liệu cũ ghi đè dữ liệu mới thế nào?
- [ ] 5.3. Nếu thiếu một event thì có thể bỏ qua không?

### 12.6. Consumer crash, Idempotency và Delivery Semantics

- [ ] 6.1. Consumer ghi database thành công nhưng crash trước khi commit offset thì sao?
- [ ] 6.2. Làm sao đảm bảo không xử lý giao dịch hai lần?
- [ ] 6.3. Tại sao dùng Unique Constraint thay vì chỉ SELECT kiểm tra trùng?
- [ ] 6.4. Tại sao phải lưu transactionId và cập nhật số dư trong cùng Transaction?
- [ ] 6.5. At-most-once, At-least-once và Exactly-once là gì?
- [ ] 6.6. Kafka Exactly-once có đảm bảo không trừ tiền hai lần trong database bên ngoài không?

### 12.7. Đảm bảo message không bị mất

- [ ] 7.1. Làm sao đảm bảo message không bị mất?
- [ ] 7.2. Kafka Producer acks và replication giúp tránh mất message thế nào?
- [ ] 7.3. RabbitMQ cần cấu hình gì để giảm rủi ro mất message?

### 12.8. Dual Write và Transactional Outbox

- [ ] 8.1. Database commit thành công nhưng publish message thất bại thì sao?
- [ ] 8.2. Transactional Outbox có loại bỏ hoàn toàn message trùng không?

### 12.9. Retry, Dead Letter Queue và xử lý lỗi

- [ ] 9.1. Consumer xử lý message thất bại thì sao?
- [ ] 9.2. Tại sao không retry vô hạn? Backoff là gì?
- [ ] 9.3. Dead Letter Queue là gì?

### 12.10. Consumer Lag và hiệu năng

- [ ] 10.1. Nếu Consumer xử lý chậm hơn Producer thì sao?
- [ ] 10.2. Consumer Lag là gì? Đo như thế nào?
- [ ] 10.3. Tăng Consumer có luôn giúp tăng tốc độ xử lý không?

## 13. Kết luận – Những điểm cần nhớ khi phỏng vấn

| Từ khóa | Điểm neo để tự xây dựng câu trả lời |
|---|---|
| Message Queue | Tách bên gửi và xử lý, không cần chờ toàn bộ nghiệp vụ |
| Kafka | Nhật ký sự kiện phân tán, lưu giữ và replay |
| RabbitMQ | Định tuyến, phân phối công việc, ACK |
| Partition | Phân vùng, mở rộng và thứ tự trong phạm vi Partition |
| Consumer Group | Chia Partition, tiến độ đọc độc lập giữa các Group |
| Offset | Vị trí trong Partition; commit ghi nhận vị trí đọc tiếp |
| Prefetch | Message đã giao nhưng chưa ACK, không phải thread |
| At-least-once | Có thể giao lại và xử lý trùng |
| Idempotency | Nhiều lần nhận nhưng hiệu ứng nghiệp vụ không lặp |
| Unique Constraint | Chống trùng ở tầng DB kể cả khi đồng thời |
| Transaction | Ghi nhận ID và cập nhật nghiệp vụ cùng thành công/thất bại |
| Exactly-once | Có phạm vi đảm bảo, không tự bao gồm hệ thống ngoài |
| Outbox | Lưu nghiệp vụ và event cùng transaction, gửi sau |
| DLQ/DLT | Cô lập message lỗi, cần quy trình phục hồi |
| Version | Phát hiện cũ/trùng/thiếu tùy cách đánh số và phạm vi |
| Consumer Lag | Tiến độ Consumer không theo kịp log |

Mạch tư duy:

```text
Không muốn chờ nhau → Message Broker
Cần lưu và đọc lại sự kiện → Kafka
Cần phân phối và định tuyến công việc → RabbitMQ
Xử lý rồi xác nhận → At-least-once → Có thể trùng
Chống trùng → Idempotency + Unique Constraint + Transaction
DB commit nhưng publish lỗi → Dual Write → Outbox
Sự kiện sai thứ tự → Partition Key + Version + chính sách phục hồi
Consumer không theo kịp → Đo bottleneck → Tối ưu / Scale
```

Ba nguyên tắc:

1. Gửi message thành công không có nghĩa nghiệp vụ thành công.
2. Không mất message không đồng nghĩa không xử lý trùng.
3. Broker không tự đảm bảo tính toàn vẹn nghiệp vụ tài chính; ứng dụng phải thiết kế cơ chế xử lý lỗi và phục hồi.

## 14. Cách sử dụng tài liệu để ôn lại

- Lần đầu: đọc phần bản chất và ví dụ, sau đó đóng file và tự giải thích.
- Tại công ty: tự nhẩm câu trả lời hoàn chỉnh trong đầu hoặc gõ lại không nhìn đáp án.
- Khi rảnh: dùng checklist, chỉ mở đáp án sau khi đã cố tự nhớ.
- Ở nhà: luyện nói thành tiếng 15–20 phút, ưu tiên các câu chưa trả lời được.
- Ôn ngắt quãng: cuối ngày, hôm sau, sau 3 ngày và sau 7 ngày; điều chỉnh theo lịch phỏng vấn.
- Format trả lời: What → Why → How → Example → Trade-off. Với tình huống: Vấn đề → Nguyên nhân → Giải pháp → Đánh đổi → Kiểm chứng.

Không học thuộc văn mẫu. Hãy nhớ các điểm neo và tự xây dựng câu trả lời bằng ngôn ngữ của mình.

---

Ghi chú biên soạn: tài liệu độc lập, tổng hợp kiến thức và ví dụ ôn phỏng vấn theo chủ đề. Các tình huống liên hệ dự án và phương án cải tiến không phải tài liệu xác minh implementation production của TCEX hoặc Maserati.
