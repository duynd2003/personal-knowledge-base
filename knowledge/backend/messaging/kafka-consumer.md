---
title: Kafka Consumer
category: backend/messaging
tags: [kafka, messaging, distributed-systems, java]
created: 2026-12-10
updated: 2026-12-10
status: learning
related: []
---

# Kafka Consumer

## 1. Khái niệm

Kafka consumer là client đọc các record từ partition của topic. Các consumer có cùng `group.id` tạo thành một consumer group: tại một thời điểm, mỗi partition được giao cho tối đa một consumer đang hoạt động trong group đó. Các group khác nhau có thể đọc cùng record một cách độc lập.

## 2. Vấn đề

Consumer giúp các dịch vụ phía sau xử lý luồng record và chia tải giữa nhiều instance. Partition cho phép xử lý song song, đồng thời giữ thứ tự record trong từng partition. Consumer group theo dõi tiến độ để tiếp tục công việc sau khi khởi động lại.

## 3. Mô hình tư duy

Hãy hình dung mỗi partition là một làn dữ liệu có thứ tự, chỉ được nối thêm vào cuối. Mỗi consumer group là một đội chia nhau đọc các làn. Tại một thời điểm, một làn được giao cho một thành viên trong đội. Offset đã commit là dấu trang lưu tiến độ của group trên từng làn.

## 4. Cách hoạt động

1. Client kết nối tới Kafka broker, đăng ký topic và tham gia group bằng group ID.
2. Cơ chế điều phối group phân partition cho các thành viên đang hoạt động. Khi thành viên hoặc đăng ký topic thay đổi, group có thể rebalance và phân lại partition.
3. Consumer gọi `poll` để nhận record. Vị trí trong bộ nhớ tiến lên khi record được trả về; vị trí này khác với vị trí đã commit dùng để phục hồi sau khi khởi động lại.
4. Ứng dụng xử lý record và commit offset tự động hoặc chủ động. Commit quá sớm có thể bỏ sót công việc sau sự cố; commit sau xử lý có thể khiến record được xử lý lại nếu tiến trình dừng trước khi commit.
5. Kafka lưu offset của group trong topic nội bộ `__consumer_offsets`. Group coordinator xử lý yêu cầu commit và đọc offset.

```mermaid
flowchart LR
  P0[Partition 0] --> C1[Consumer A]
  P1[Partition 1] --> C2[Consumer B]
  C1 --> G[Consumer group: orders-worker]
  C2 --> G
  G --> O[Offset đã commit]
```

Group chia partition cho các consumer và lưu tiến độ theo từng partition. Khi số consumer nhiều hơn số partition được giao, một số consumer sẽ nhàn rỗi. Trong consumer group thông thường, thêm partition có thể tăng khả năng xử lý song song, nhưng một partition không được nhiều thành viên cùng group xử lý đồng thời.

## 5. Ví dụ thực tế

Dịch vụ đơn hàng phát sự kiện `OrderCreated` vào topic `orders`. Group thanh toán đọc từng sự kiện và ghi nhận công việc thanh toán. Một group phân tích độc lập đọc cùng topic để tính số liệu. Nếu trình xử lý thanh toán cập nhật cơ sở dữ liệu, nó có thể commit Kafka offset sau khi giao dịch cơ sở dữ liệu thành công. Nếu tiến trình dừng giữa hai bước, sự kiện có thể được đọc lại; vì vậy trình xử lý cần có tính idempotent (xử lý lặp không làm thay đổi kết quả ngoài ý muốn) hoặc dùng thiết kế giao dịch phù hợp.

## 6. Khi nào sử dụng

Dùng consumer group khi nhiều instance cần chia tải và phục hồi sau khi khởi động lại. Dùng các group ID riêng khi mỗi ứng dụng độc lập cần đọc toàn bộ luồng. Chọn số partition và key cẩn thận khi vừa cần thứ tự vừa cần thông lượng.

## 7. Đánh đổi

- Nhiều partition có thể tăng khả năng xử lý song song nhưng cũng tăng chi phí vận hành và tải cho broker.
- Commit tự động đơn giản, nhưng tùy cách poll và xử lý, tiến độ có thể được commit trước khi xử lý nghiệp vụ hoàn tất an toàn.
- Commit thủ công cho phép kiểm soát tốt hơn, nhưng chọn sai thời điểm có thể gây mất công việc hoặc xử lý trùng.
- Xử lý ít nhất một lần thường gặp và yêu cầu xử lý an toàn khi gặp bản sao. Bảo đảm đúng một lần cần xác định rõ phạm vi luồng Kafka và cấu hình giao dịch phù hợp; nó không tự động bảo đảm các tác động lên hệ thống bên ngoài chỉ xảy ra một lần.

## 8. Sai lầm thường gặp

- Cho rằng offset là toàn cục; offset thuộc phạm vi từng partition.
- Coi vị trí hiện tại của consumer và vị trí đã commit là một.
- Cho rằng Kafka tự bảo đảm tác động đúng một lần trong cơ sở dữ liệu bên ngoài mà không cần phối hợp.
- Kỳ vọng thêm consumer vượt quá số partition sẽ tăng mức xử lý song song.
- Xử lý quá lâu trên luồng poll mà không tính đến khoảng thời gian poll, heartbeat và rebalance.
- Bỏ qua lag, record lỗi, cách thử lại và thông điệp liên tục gây lỗi.

## 9. Câu hỏi phỏng vấn

1. Consumer group phân phối partition như thế nào?
2. Vị trí hiện tại của consumer khác vị trí đã commit như thế nào?
3. Khoảng thời gian xảy ra lỗi nào có thể gây xử lý trùng khi commit thủ công?
4. Vì sao một group có thể có consumer nhàn rỗi?
5. Làm thế nào để consumer ghi vào cơ sở dữ liệu vẫn an toàn khi xử lý lại?

## 10. Kiến thức liên quan

- [Mục System Design trong bản đồ kiến thức](../../../INDEX.md#system-design)
- Có thể bổ sung các ghi chú về idempotency, partitioning và bảo đảm chuyển giao sau này.

## 11. Tài liệu tham khảo

- [Tài liệu API KafkaConsumer](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) — vị trí, offset đã commit, consumer group và cách poll hoạt động (tài liệu API Kafka 4.4).
- [Thiết kế phân phối Kafka: Theo dõi offset của consumer](https://kafka.apache.org/40/implementation/distribution/) — group coordinator và `__consumer_offsets` (tài liệu Kafka 4.0).
