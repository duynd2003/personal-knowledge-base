# iOptima / Maserati – Luồng đặt lệnh mua sản phẩm đầu tư

> Tài liệu ôn phỏng vấn Backend Developer. Nguồn: kết quả khảo sát source/config/test do người dùng cung cấp. Các ví dụ minh họa và đề xuất cải tiến được phân biệt với implementation đã khảo sát. Chưa kiểm chứng lại repository hoặc cấu hình production.

## Mục lục

- [1. Tổng quan nghiệp vụ](#1-tong-quan)
- [2. Phạm vi service và endpoint](#2-endpoint)
- [3. Luồng tổng thể](#3-flow)
- [4. Pha tạo lệnh và hold limit](#4-create)
- [5. Snapshot, pricing và ký hợp đồng](#5-snapshot)
- [6. Payment](#6-payment)
- [7. Initial Hedging](#7-hedging)
- [8. Consume kết quả hedging](#8-result)
- [9. Trạng thái và nhánh lỗi](#9-status)
- [10. Các quyết định kỹ thuật](#10-design)
- [11. Component Test](#11-test)
- [12. Debug và xử lý sự cố](#12-debug)
- [13. Câu hỏi và trả lời phỏng vấn](#13-interview)
- [14. Kết luận và mental model](#14-summary)

<a id="1-tong-quan"></a>
## 1. Tổng quan nghiệp vụ

Khách hàng đặt lệnh mua sản phẩm đầu tư trên iOptima. Khác với mua cổ phiếu trực tiếp, luồng này cần kiểm tra điều kiện sản phẩm, hạn mức, pricing (điều khoản giá/lợi suất), ký hợp đồng, thanh toán và hedging (phòng ngừa rủi ro).

Maserati tổ chức workflow thành nhiều pha bất đồng bộ. HTTP 200 chỉ xác nhận pha tạo lệnh ban đầu, không xác nhận đã ký hợp đồng, thanh toán hoặc hoàn tất hedging. `note_order.id` là định danh trung tâm để theo dõi các bước nghiệp vụ.

<a id="2-endpoint"></a>
## 2. Phạm vi service và endpoint

| Repository | Vai trò |
|---|---|
| `d:\TCBS\ioptima\maserati` | Luồng create order chính |
| `ioptima-hub` | Theo khảo sát, có API search order cho RM; chưa thấy là entry point đặt lệnh |
| `maserati-component-test` | Kiểm thử các pha của luồng đặt lệnh |
| `ioptima-hub-component-test` | Kiểm thử API hub |

| Product | Controller | POST endpoint |
|---|---|---|
| ELN | ElnOrderController | `/e/v1/order/eln/create` |
| SD | SdOrderController | `/e/v1/order/structured-deposit/create` |
| SD2/SDM | SdmOrderController | `/e/v1/order/sd2/create` |
| OPS | OpsOrderController | `/e/v1/order/ops/create` |
| PS | PsOrderController | `/e/v1/order/protection/create` |
| BS | BsOrderController | `/e/v1/order/balance/create` |
| DC | DcOrderController | `/e/v1/order/dc/create` |
| STD | StdOrderController | `/e/v1/order/std/create` |

Các controller đều gọi `OrderProductMngService#createOrder(...)`. Handler tương ứng product type xử lý các khác biệt về validation và pricing.

<a id="3-flow"></a>
## 3. Luồng tổng thể

```text
Khách hàng gửi HTTP request
    |
    v
Validate -> Create entities -> Hold limit (trong giờ) -> DB commit
    |
    +--> Publish Snapshot message (RabbitMQ) -> HTTP 200
    |
    v
Snapshot consumer -> Profile -> Calculus re-pricing -> Ký hợp đồng
    |
    +--> Ngoài giờ: WAIT_TO_TRADING_SESSION
    |
    v
Payment consumer -> H2H contractPayment
    |
    v
Initial Hedging -> Pulse
    |
    v
Kafka hedging result -> Cập nhật matched value, asset, trạng thái
    |
    v
COMPLETED hoặc CANCEL (qua các trạng thái trung gian)
```

```mermaid
flowchart TD
    A[HTTP create order] --> B[Validate, create entities, hold limit nếu trong giờ]
    B --> C[DB commit]
    C --> D[Publish snapshot RabbitMQ]
    D --> E[HTTP 200]
    D --> F[Snapshot, profile, re-pricing, ký hợp đồng]
    F -->|Ngoài giờ| G[WAIT_TO_TRADING_SESSION]
    F -->|Trong giờ| H[Payment qua H2H]
    H --> I[Initial hedging qua Pulse]
    I --> J[Kafka hedging result]
    J --> K[COMPLETED hoặc CANCEL]
```

Sơ đồ thể hiện luồng thành công tổng quát, không phải mọi product đều nhất thiết có toàn bộ nhánh giống nhau. HTTP response và consumer có thể tiến triển độc lập sau khi publish.

<a id="4-create"></a>
## 4. Pha tạo lệnh và hold limit

### 4.1. Entry point và validation

Ví dụ ELN:

```text
ElnOrderController#createOrder
 -> OrderProductMngService#createOrder
 -> CreateOrderService#getHandler(productType)
 -> CreateOrderService#validateOrderCreation
```

`validateOrderRequest` xác định FlowType: `IN_TIME`, `OUT_TIME`, `TRIGGER_OUT_TIME`, `NOTIFY_RECURRING`. Sau đó tạo ValidationContext và chạy `ValidationPipelineFactory#buildOrderPipeline(...)`.

Các dữ liệu kiểm tra gồm product type, ticker, tenor, order placed value, start date, price type/value, referral, cost rate, campaign, odd lot, payment method và field riêng của từng sản phẩm.

Các hook theo product: `additionalValidation`, `enrichOrderProductContext`, `enrichReferralPricing`, `pricingAndEnrichData`.

### 4.2. Tạo entity gốc

`OrderService#createOrderBaseEntities` tạo `product`, `product_history`, `note_order`, `note_order_history`, `*_order_info`, `*_product_info`.

| Field | Giá trị ban đầu |
|---|---|
| product.status | CREATED |
| note_order.status | CREATED |
| note_order.transaction_type | BUY |
| note_order_history.status | CREATED |
| note_order_history.description | Initialize order! |

### 4.3. Hold limit

Lệnh trong giờ gọi `LimitExecutionService#holdLimit` trước khi trả response. `limit_usage_tracking.current_usage` tăng, `remaining_limit` giảm, history ghi `HOLD`. Nếu vượt hạn mức: HTTP 400, `ORDER_EXCEED_LIMIT`. Transaction tạo entity và hold limit rollback khi lỗi theo khảo sát.

Lệnh ngoài giờ (`orderInfo.isOutTimeOrder() == true`) chưa hold limit ở pha HTTP.

```java
// Pseudocode minh họa, không phải source nguyên văn.
@Transactional
public SnapshotOrderMessage createOrder(...) {
    validateOrder(...);
    createOrderEntities(...);
    if (!orderInfo.isOutTimeOrder()) {
        holdLimit(...);
    }
    return snapshotMessage;
}
```

### 4.4. Publish snapshot

Controller nhận `SnapshotOrderMessage` từ service sau transaction rồi gọi:

```java
rabbitMQService.publishInternalRabbitMQ(
    msg,
    applicationConfiguration.getInternalSnapshotRoutingKey()
);
```

Queue: `rabbitmq.internal.queues.internal-snapshot`. Response: `SuccessResponse.init()`.

**Rủi ro:** DB commit thành công nhưng publish thất bại có thể làm lệnh kẹt ở CREATED và limit vẫn bị hold.

<a id="5-snapshot"></a>
## 5. Snapshot, pricing và ký hợp đồng

### 5.1. Consumer và kiểm tra trạng thái

`SnapshotOrderListener#processCreateOrder` gọi `SnapshotOrderService#snapshotOrder`; riêng `EARLY_ROLL` có nhánh `processEarlyRollOrder`.

Order phải ở `CREATED`, nếu không sẽ ném `INVALID_NOTE_ORDER_STATUS`. Đây là state check giúp ngăn xử lý lại snapshot đã hoàn thành, không tự đảm bảo chống hai consumer đồng thời đọc cùng trạng thái.

### 5.2. Profile và dựng lại OrderInfo

Lấy wnId, tên khách hàng, tài khoản và thông tin ký hợp đồng từ profile service. Handler dùng `CreateOrderService#generateOrderInfo` dựng lại OrderInfo từ DB, bổ sung startDate, endDate, productType, orderPlacedValue, referral, outTimeOrder, autoRenew, payment method và recurring information.

### 5.3. Re-pricing

`SnapshotOrderService#rePricingOrder` gọi Calculus; `validatePricingConsistency` so sánh pricing mới và pricing đã lưu đối với lệnh thông thường.

| Product | Field pricing tiêu biểu |
|---|---|
| ELN | couponRate |
| SD/SD2 | participationRate |
| SD2 | maxRate |
| PS | premiumRate, stopLoss, maxLoss |
| OPS | overRate, maxRate |
| BS | maxRate, maxLoss |
| DC | premiumRate |
| STD | growthShareRatio, defensiveShareRatio |

Nếu pricing không khớp: `INVALID_PRICING_INFO`, `note_order.status = UNRECORDED`, unhold limit nếu đã hold. Recurring order có thể sử dụng pricing mới để cập nhật product info.

Ví dụ minh họa: coupon lúc đặt lệnh 10%, khi snapshot là 9,5%; hệ thống kiểm tra lại để tránh tạo hợp đồng với điều khoản không còn nhất quán.

### 5.4. Ký hợp đồng và chuyển payment

`CreateOrderService#signContractAndOrderProcess` thực hiện convert NoteOrderDto, dựng sign parameters, tạo snapshot contract, contract, file_management, SignedContractFile và payment order; gửi message sync file và payment nếu trong giờ.

Trạng thái: `DIGITAL_SIGN_SUCCESS`, product và contract `ACTIVE`. Với lệnh ngoài giờ: `WAIT_TO_TRADING_SESSION`, chưa gửi payment ngay.

<a id="6-payment"></a>
## 6. Payment

```text
internal-payment -> Payment listener -> Payment service -> H2H contractPayment
```

| Kết quả | Xử lý |
|---|---|
| Thành công | PAYMENT_SUCCESS, publish initial hedging |
| Thất bại | PAYMENT_FAIL, unhold limit, notify/email theo nhánh nghiệp vụ |
| Timeout/chưa rõ | Có thể PAYMENT_WAITING, inquiry hoặc monitor job |

Timeout không đồng nghĩa giao dịch thất bại. H2H có thể đã trừ tiền nhưng response không đến. Không retry mù quáng; cần xác minh kết quả trước, sử dụng mã giao dịch duy nhất/idempotency nếu được hỗ trợ.

<a id="7-hedging"></a>
## 7. Initial Hedging

`InitialHedgingHandler#initialHedgingProcess` gọi Pulse để tạo lệnh hedging. Entity liên quan: `hedging_order`, `stock_order`, `stock_order_history`, `eln_pricing_info`.

- Thành công: PAYMENT_SUCCESS -> INIT_HEDGING_SUCCESS.
- Thất bại: INIT_HEDGING_FAIL -> CANCEL_REQUEST -> CANCEL_WAITING, đi vào nhánh hủy và hoàn tiền.

Hedging là hoạt động phòng ngừa rủi ro cho vị thế đầu tư, không phải bản thân lệnh mua sản phẩm của khách hàng.

<a id="8-result"></a>
## 8. Consume kết quả hedging

Kết quả Pulse/market được đưa về qua Kafka. Consumer cập nhật matched value, stock order, hedging order, asset, referral transaction và note order.

Có thể đi qua `PARTIAL_MATCHING`, `COMPLETED_WAITING`, `CANCEL_WAITING`, sau đó `COMPLETED` hoặc `CANCEL` tùy kết quả và xử lý refund.

Theo khảo sát Redis trước đó, xử lý hedging dùng distributed lock theo `tpOrderId` kết hợp state check. Lock chỉ hạn chế xử lý đồng thời, không thay thế transaction hoặc idempotency.

<a id="9-status"></a>
## 9. Trạng thái và nhánh lỗi

```text
CREATED
  -> DIGITAL_SIGN_SUCCESS
  -> PAYMENT_SUCCESS
  -> INIT_HEDGING_SUCCESS
  -> PARTIAL_MATCHING / COMPLETED_WAITING / CANCEL_WAITING
  -> COMPLETED hoặc CANCEL

Nhánh ngoài giờ: WAIT_TO_TRADING_SESSION
```

| Pha lỗi | Hậu quả / xử lý theo khảo sát |
|---|---|
| Validate | HTTP 400, không tạo order hợp lệ |
| Hold limit | HTTP 400, transaction rollback |
| Publish snapshot | Có thể kẹt CREATED, limit vẫn hold |
| Snapshot/pricing/ký | UNRECORDED và unhold theo nhánh |
| Payment thất bại | PAYMENT_FAIL và unhold |
| Payment timeout | PAYMENT_WAITING, inquiry/monitor |
| Initial hedging | INIT_HEDGING_FAIL -> CANCEL_REQUEST -> CANCEL_WAITING |
| Kafka hedging thiếu/lỗi | Có thể kẹt INIT_HEDGING_SUCCESS hoặc trạng thái xử lý |

Không xem danh sách này là state machine đầy đủ của mọi product/biến thể lệnh.

<a id="10-design"></a>
## 10. Các quyết định kỹ thuật

### 10.1. Tại sao chia workflow bất đồng bộ?

Workflow phụ thuộc Profile, Calculus, hệ thống ký, H2H và Pulse. Nếu chạy đồng bộ từ đầu đến cuối, HTTP request phải chờ toàn bộ, dễ timeout. RabbitMQ tách các pha xử lý; Kafka nhận kết quả hedging. Đổi lại phải quản lý trạng thái trung gian, lỗi, retry và eventual consistency (nhất quán cuối cùng). Message Queue không tự bảo đảm exactly-once hoặc phục hồi nếu thiếu cấu hình và logic phù hợp.

### 10.2. Transaction và hạn mức

Tạo lệnh và hold limit phải nhất quán: không tạo lệnh hợp lệ nếu giữ hạn mức thất bại, không giữ hạn mức cho lệnh không tồn tại. Transaction bảo đảm atomicity trong phạm vi DB, không tự loại bỏ mọi race condition. Cần xác minh cơ chế khóa/conditional update cụ thể của limit nếu bị hỏi sâu.

### 10.3. Dual Write Problem

DB commit và publish RabbitMQ không cùng một transaction DB. Nếu publish thất bại, lệnh có thể kẹt CREATED. Hướng cải tiến: Transactional Outbox — ghi order và event record cùng transaction, tiến trình riêng publish/retry. Outbox vẫn có thể publish trùng nên consumer cần idempotency. Đây là đề xuất, chưa xác nhận đã triển khai.

### 10.4. State check và idempotency

```java
// Minh họa điều kiện trạng thái, không phải source nguyên văn.
if (order.getStatus() != OrderStatus.CREATED) {
    throw new InvalidOrderStatusException();
}
```

Nếu order đã chuyển DIGITAL_SIGN_SUCCESS thì snapshot cũ không nên tạo lại hợp đồng. Tuy nhiên, hai consumer có thể cùng đọc CREATED. Cần lock, conditional state transition hoặc cơ chế nguyên tử phù hợp. State check cũng không tự bảo vệ side effect bên ngoài nếu crash trước khi lưu trạng thái.

### 10.5. Bù trừ nghiệp vụ

Nếu H2H đã trừ tiền nhưng hedging thất bại, rollback DB không thể tự hoàn tiền ở H2H. Phải thực hiện compensating action (nghiệp vụ bù trừ): hủy lệnh, hoàn tiền, giải phóng tài nguyên theo quy tắc nghiệp vụ. Tương đồng với tư duy Saga Pattern, không khẳng định dự án triển khai Saga hoàn chỉnh.

### 10.6. Handler và Validation Pipeline

Nhiều product có chung quy trình đặt lệnh nhưng khác điều kiện validation/pricing. Handler theo product và pipeline giúp chia trách nhiệm, tái sử dụng luồng chung, hạn chế các nhánh if/else lớn. Có thể liên hệ Strategy Pattern và SOLID; cần xem implementation đầy đủ trước khi khẳng định tên pattern chính thức.

<a id="11-test"></a>
## 11. Component Test

### 11.1. Nguyên tắc kiểm thử

HTTP 200 chưa đủ. Cần chuẩn bị fixture DB đúng trạng thái, mock/stub external dependency phù hợp, kích hoạt API hoặc message, chờ xử lý bất đồng bộ và assert trạng thái, entity, history, message tiếp theo. Dùng polling có timeout thay vì sleep cố định nếu framework hỗ trợ (đề xuất).

| Pha | Assert chính |
|---|---|
| Create | HTTP, product, note_order, histories, limit tracking, snapshot message |
| Snapshot | Pricing, contract, file, payment order, status, message payment |
| Payment | note_order/history, payment_order/history, contract, product/history, product info, initial hedging và notify message |
| Initial hedging | note_order/history, hedging_order, stock_order/history, eln_pricing_info, payment/notification nếu có |
| Hedging consume | Matched value, asset, referral, status cuối, refund/hủy nếu có |

### 11.2. Test file được khảo sát

Gốc: `maserati-component-test/src/test/java/com/tcbs/maserati/queue/`

- `creation_payment/CreationPaymentTest.java`: gửi message vào payment routing key và kiểm tra DB cùng message tiếp theo.
- `initial_hedging/QueueInitialHedgingTest.java`: gửi message vào `maserati.i.r.initial-hedging`, kiểm tra entity và side effect.
- `hedging_consume/HedgingConsumeTest.java`: xử lý kết quả hedging.
- Các biến thể được nhắc tới: `DailyHedgingTest.java`, `EarlyExitHedgingConsumeTest.java`, `EarlyRollHedgingConsumeTest.java`, `HedgingConsumeManualTest.java`.

### 11.3. Test scenario nên chuẩn bị

| Scenario | Kỳ vọng cần xác minh |
|---|---|
| Happy path trong giờ | Tạo lệnh, hold limit, ký, payment, hedging, hoàn tất |
| Ngoài giờ | Chưa hold limit ở create, WAIT_TO_TRADING_SESSION, chưa payment ngay |
| Vượt limit | HTTP 400, rollback |
| Pricing thay đổi | UNRECORDED, unhold |
| Payment fail | PAYMENT_FAIL, unhold |
| Payment timeout | Không trừ tiền lại mù quáng; inquiry/monitor |
| Initial hedging fail | Nhánh cancel/refund |
| Duplicate message | Không tạo side effect trùng |
| DB commit nhưng publish fail | Phát hiện order kẹt, kiểm tra cơ chế khôi phục |

Đây là danh sách scenario đề xuất để ôn/verify, không khẳng định tất cả đã có test. Component test từng pha không đồng nghĩa một test E2E đã chạy toàn bộ workflow.

<a id="12-debug"></a>
## 12. Debug và xử lý sự cố

Khi một lệnh không hoàn thành, bắt đầu từ `note_order.id`, status hiện tại và `note_order_history` để xác định pha cuối thành công. Sau đó kiểm tra entity, log và message của pha tương ứng.

| Trạng thái | Nơi cần kiểm tra |
|---|---|
| CREATED | Snapshot publish, routing key, queue, listener log, limit hold |
| UNRECORDED | Calculus pricing, validation, ký hợp đồng, unhold |
| DIGITAL_SIGN_SUCCESS | Payment message, payment_order, consumer |
| PAYMENT_WAITING | H2H inquiry, monitor job, transaction reference |
| PAYMENT_SUCCESS | Initial hedging message, Pulse request |
| INIT_HEDGING_SUCCESS | Kafka result, consumer log/lag, stock_order, hedging_order |
| CANCEL_WAITING | Refund/payment liên quan, trạng thái hủy |

Theo khảo sát, SnapshotOrderListener catch exception và log không ném lại. Do đó chưa thể giả định RabbitMQ tự retry; cần kiểm tra ACK mode, error handler và cơ chế phục hồi thực tế. Không chỉ nhìn HTTP response hoặc queue depth để kết luận nghiệp vụ thành công.

<a id="13-interview"></a>
## 13. Câu hỏi và trả lời phỏng vấn

### 13.1. Em hãy mô tả luồng đặt lệnh trong iOptima.

> Trong iOptima, khách hàng đặt lệnh mua sản phẩm đầu tư có cấu trúc. Luồng được chia thành nhiều pha, phần lớn xử lý bất đồng bộ. Đầu tiên Maserati validate thông tin sản phẩm, điều kiện đặt lệnh và hạn mức, tạo entity nghiệp vụ và hold limit nếu là lệnh trong giờ. Các thao tác này nằm trong DB transaction. Sau đó controller publish snapshot message qua RabbitMQ và trả HTTP response.
>
> Snapshot consumer lấy thông tin khách hàng, gọi Calculus kiểm tra lại pricing rồi tạo và ký hợp đồng. Sau khi ký thành công, hệ thống chuyển sang thanh toán qua H2H. Payment thành công thì gửi yêu cầu hedging sang Pulse. Kết quả hedging được nhận qua Kafka để cập nhật thông tin khớp, tài sản và trạng thái lệnh, cuối cùng hoàn tất hoặc chuyển sang nhánh hủy.
>
> Điểm quan trọng là HTTP 200 chỉ xác nhận bước tạo lệnh ban đầu, không phải toàn bộ workflow. Vì vậy hệ thống phải quản lý trạng thái qua từng pha, xử lý timeout, message trùng và nghiệp vụ bù trừ nếu một bước thất bại.

### 13.2. Tại sao không xử lý toàn bộ bằng REST đồng bộ?

> Vì workflow dài và phụ thuộc nhiều hệ thống bên ngoài, nếu xử lý đồng bộ thì request phải chờ tất cả các bước, dễ timeout. Message Queue cho phép tách thành các pha bất đồng bộ. Đổi lại cần quản lý trạng thái trung gian và cơ chế xử lý lỗi.

### 13.3. HTTP 200 có nghĩa đặt lệnh hoàn tất chưa?

> Chưa. Nó chỉ xác nhận pha tạo lệnh ban đầu theo luồng HTTP. Các bước snapshot, payment, hedging vẫn cần được xử lý tiếp. Em phải theo dõi note_order và các trạng thái liên quan để biết kết quả cuối.

### 13.4. Tại sao mỗi product có handler riêng?

> Các sản phẩm có chung quy trình đặt lệnh nhưng khác điều kiện validation và pricing. Handler theo product giúp tái sử dụng luồng chung và tách logic đặc thù, giảm việc phải sửa nhiều nhánh điều kiện khi thêm sản phẩm.

### 13.5. Tại sao cần re-pricing?

> Vì dữ liệu thị trường có thể thay đổi giữa thời điểm đặt lệnh và snapshot. Hệ thống gọi Calculus để so sánh pricing mới với pricing đã lưu. Nếu lệnh thông thường không còn nhất quán thì dừng xử lý và giải phóng hạn mức đã giữ.

### 13.6. Tại sao tạo lệnh và hold limit cùng transaction?

> Hai thao tác có quan hệ nghiệp vụ chặt chẽ. Nếu một bước thất bại thì bước còn lại cần rollback để không có lệnh thiếu hạn mức hoặc hạn mức bị giữ cho lệnh không tồn tại. Transaction giải quyết atomicity, còn concurrency cần cơ chế kiểm soát riêng.

### 13.7. DB commit thành công nhưng RabbitMQ publish lỗi thì sao?

> Order có thể kẹt CREATED và limit vẫn hold vì DB transaction và publish là hai thao tác riêng. Một hướng cải thiện là Transactional Outbox để lưu event cùng transaction với order, sau đó publish và retry từ bản ghi đã lưu. Đây là đề xuất của em, chưa xác nhận hệ thống hiện tại có triển khai.

### 13.8. Consumer nhận message trùng thì sao?

> Snapshot service kiểm tra order phải ở CREATED. Nếu order đã chuyển trạng thái thì không nên chạy lại snapshot. Tuy nhiên nếu hai consumer cùng đọc CREATED thì state check riêng lẻ chưa đủ. Cần kết hợp lock hoặc cập nhật trạng thái nguyên tử, đồng thời đảm bảo idempotency cho các side effect.

### 13.9. Payment timeout có retry ngay không?

> Không nên mặc định timeout là thất bại vì H2H có thể đã trừ tiền nhưng response không đến. Cần inquiry trạng thái giao dịch trước khi quyết định retry, kết hợp transaction reference và idempotency nếu được hỗ trợ.

### 13.10. Payment thành công nhưng hedging thất bại thì sao?

> Không thể rollback một DB transaction để tự hoàn tiền ở hệ thống khác. Hệ thống chuyển sang nhánh hủy và hoàn tiền. Về mặt thiết kế đây là nghiệp vụ bù trừ, tương đồng với Compensating Transaction trong Saga Pattern.

### 13.11. Lệnh ngoài giờ khác trong giờ thế nào?

> Lệnh ngoài giờ chưa hold limit tại pha HTTP và sau ký hợp đồng có thể ở WAIT_TO_TRADING_SESSION, chưa gửi payment ngay. Khi đến phiên giao dịch sẽ có luồng xử lý tiếp; chi tiết trigger và validation của pha đó cần khảo sát thêm.

### 13.12. Order kẹt CREATED thì debug thế nào?

> Em kiểm tra note_order và history để xác định create đã commit chưa, limit có bị hold không. Sau đó kiểm tra log publish snapshot, routing key, queue và listener. Nếu DB thành công nhưng message không được gửi hoặc listener lỗi thì cần xác định cơ chế retry hoặc phục hồi phù hợp trước khi kích hoạt lại, tránh tạo side effect trùng.

### 13.13. Em kiểm thử luồng bất đồng bộ thế nào?

> Em không chỉ kiểm tra HTTP response. Với từng pha component test, em chuẩn bị dữ liệu và trạng thái đầu vào, mock external dependency, kích hoạt API hoặc message rồi chờ consumer xử lý. Sau đó kiểm tra note_order, entity liên quan, history và message cho bước kế tiếp. Ngoài happy path cần kiểm tra các nhánh lỗi như vượt limit, pricing sai, payment timeout, hedging thất bại và duplicate message.

### 13.14. Những điểm thể hiện tư duy và khả năng tìm tòi

> Khi khảo sát lại luồng, em nhận thấy asynchronous không chỉ giúp giảm thời gian chờ HTTP mà còn tạo ra khoảng cách giữa các pha, khiến dữ liệu như pricing cần được kiểm tra lại. Em cũng quan tâm trường hợp DB commit nhưng publish thất bại, hoặc payment timeout mà bên nhận đã trừ tiền. Qua đó em hiểu rằng trong hệ thống tài chính, việc quản lý trạng thái, idempotency và khả năng phục hồi quan trọng không kém hiệu năng.

Chỉ nói những phần mình thực sự thực hiện. Không nhận toàn bộ workflow, handler hoặc cơ chế bù trừ là đóng góp cá nhân. Các phát hiện khi khảo sát lại nên được giới thiệu đúng là kiến thức tìm hiểu sau task.

<a id="14-summary"></a>
## 14. Kết luận và mental model

**Năm điểm neo:** Create -> Snapshot/Ký hợp đồng -> Payment -> Hedging -> Complete.

| Tầng ghi nhớ | Nội dung |
|---|---|
| Nghiệp vụ | Mua sản phẩm đầu tư có cấu trúc |
| Luồng chính | Tạo lệnh, ký, thanh toán, hedging, hoàn tất |
| Công nghệ | DB transaction, RabbitMQ, Kafka, external API |
| Tính đúng đắn | State check, lock, idempotency, inquiry, compensation |
| Kiểm thử | API/message -> chờ xử lý -> DB, history, message tiếp theo |

Điểm cốt lõi khi phỏng vấn: **HTTP 200 không phải trạng thái cuối. Transaction DB không bao phủ toàn bộ workflow phân tán. Async cần state management, kiểm tra lại điều kiện nghiệp vụ và cơ chế phục hồi.**

Các giới hạn cần nhớ: chưa xác minh production ACK/retry, cơ chế xử lý lệnh ngoài giờ đầy đủ, lock cụ thể của limit và toàn bộ state machine theo product. Outbox, Saga và các test scenario bổ sung là phân tích/đề xuất, không phải implementation đã được xác nhận.
