---
title: Steering, Spec, Skill và công cụ của AI Agent
category: ai-engineering
tags: [ai-agent, kiro, steering, spec, skill, mcp]
created: 2026-12-10
updated: 2026-12-10
status: learning
related: []
---

# Steering, Spec, Skill và công cụ của AI Agent

## 1. Vấn đề và mô hình tư duy

Một agent có thể sinh code đúng cú pháp nhưng hiểu sai nghiệp vụ, bỏ qua quy ước dự án hoặc không có cách kiểm tra kết quả. Để giao việc hiệu quả, developer cần làm rõ thông tin, phương pháp, công cụ và quyền hạn cho agent.

| Thành phần | Câu hỏi trả lời | Ví dụ |
| --- | --- | --- |
| Prompt | Lần này cần làm gì? | Phân tích lỗi cập nhật cache |
| Steering | Những quy tắc và bối cảnh chung nào cần áp dụng? | Quy ước API và cấu trúc dự án |
| Spec | Tính năng cụ thể cần đạt gì và dự kiến triển khai ra sao? | Đặc tả tính giá khớp trung bình |
| Skill | Thực hiện một loại công việc theo phương pháp nào? | Quy trình review Kafka consumer |
| Tool | Agent thực hiện được thao tác gì? | Đọc file, chạy test |
| MCP | Ứng dụng AI kết nối khả năng bên ngoài theo chuẩn nào? | Kết nối server cung cấp công cụ |
| Hook | Khi sự kiện nào xảy ra thì kích hoạt hành động? | Sau khi agent sửa file, chạy kiểm tra phù hợp |
| Workflow | Các bước được phối hợp theo trình tự nào? | Phân tích → triển khai → kiểm chứng |
| Harness | Môi trường nào giúp agent thực hiện và được kiểm soát? | Sandbox, quyền, dữ liệu test và feedback |

Các thuật ngữ này mô tả vai trò; cách một sản phẩm triển khai và ưu tiên chỉ dẫn có thể khác nhau.

## 2. Steering: bối cảnh và quy tắc dùng lâu dài

**Steering** cung cấp thông tin để agent làm việc phù hợp với dự án qua nhiều nhiệm vụ, chẳng hạn mục đích sản phẩm, cấu trúc code, công nghệ, quy ước và ràng buộc. Trong Kiro, tài liệu steering của dự án nằm tại `.kiro/steering/`. Quy tắc được đưa vào ngữ cảnh theo cấu hình và khả năng của phiên bản đang dùng; không nên giả định mọi file luôn được nạp.

Ví dụ nội dung hữu ích:

```markdown
# Quy ước API
- Giữ tương thích với contract hiện tại trừ khi yêu cầu nói rõ.
- Các lỗi nghiệp vụ dùng định dạng lỗi chung của dự án.
- Khi thay đổi API, xác định các client và test liên quan.
```

Một task thay đổi API có thể dùng steering này cùng yêu cầu cụ thể. Steering không thay thế việc đọc code thực tế: quy ước có thể cũ hoặc có ngoại lệ. Viết quy tắc ngắn, có phạm vi rõ; tránh đưa log tạm thời hoặc bí mật vào tài liệu dùng chung. Quy tắc bằng văn bản cũng không tự cấp quyền hay ngăn hành động: quyền cần được hệ thống thực thi.

**Phân biệt với `AGENTS.md`:** cả hai có thể chứa hướng dẫn dự án, nhưng mỗi công cụ có cơ chế khám phá và áp dụng riêng. Không mặc định một công cụ sẽ đọc hoặc ưu tiên chúng giống công cụ khác; kiểm tra tài liệu và ngữ cảnh thực tế của phiên làm việc.

## 3. Spec: đặc tả một thay đổi cụ thể

**Spec-driven development** làm rõ yêu cầu và thiết kế trước khi triển khai. Trong quy trình spec của Kiro, tài liệu thường chia thành:

- `requirements.md`: hệ thống cần làm gì và tiêu chí nghiệm thu.
- `design.md`: phương án kỹ thuật, thành phần bị ảnh hưởng và lựa chọn thiết kế.
- `tasks.md`: các bước triển khai và kiểm chứng, có thể theo dõi tiến độ.

### Ví dụ: giá khớp trung bình

Một lệnh có hai lần khớp: 10 đơn vị ở giá 100 và 30 đơn vị ở giá 200. Giá trung bình gia quyền là `(100 × 10 + 200 × 30) / 40 = 175`, không phải trung bình cộng 150.

Spec cần làm rõ: dữ liệu nào được tính, độ chính xác và quy tắc làm tròn, kết quả khi chưa có giao dịch, ảnh hưởng tới API và xử lý dữ liệu lịch sử. Những quy tắc chưa được xác nhận phải được hỏi hoặc đánh dấu là giả định, không tự suy đoán.

**Tiêu chí nghiệm thu ví dụ:** với hai lần khớp trên và quy ước số học được xác nhận, API trả giá trung bình 175. Ngoài ra cần có trường hợp không khớp, một lần khớp, nhiều lần khớp và làm tròn. Expected result phải xuất phát từ quy tắc nghiệp vụ, không chỉ sao chép từ implementation.

Spec đầy đủ hữu ích khi yêu cầu phức tạp, nhiều phụ thuộc hoặc chi phí sai cao. Với sửa đổi nhỏ, một mô tả ngắn và tiêu chí kiểm chứng có thể đủ. Spec cũng có thể sai hoặc lỗi thời: cần review và cập nhật khi quyết định thay đổi.

## 4. Skill: phương pháp có thể tái sử dụng

Skill đóng gói hướng dẫn cho một loại nhiệm vụ, giúp agent biết cần kiểm tra gì, theo trình tự nào và báo cáo ra sao. Một skill có thể tham chiếu tài liệu hoặc script đi kèm; khả năng nạp và chạy phụ thuộc ứng dụng. Theo đặc tả Agent Skills, `SKILL.md` chứa metadata và hướng dẫn; không nên mặc định mọi sản phẩm có cùng phạm vi hỗ trợ.

Ví dụ một skill review Kafka consumer có thể hướng dẫn:

1. Tìm cách phân partition và cấu hình consumer group.
2. Xác định lúc xử lý nghiệp vụ và lúc commit offset.
3. Phân tích sự cố sau khi ghi database nhưng trước khi commit offset.
4. Kiểm tra idempotency, retry và xử lý record lỗi.
5. Báo cáo bằng chứng, rủi ro và các giả định chưa xác minh.

Skill mô tả **phương pháp**; nó không tự có quyền truy cập log hay database. Agent vẫn cần tool và quyền phù hợp. Một checklist tổng quát không thay thế việc hiểu hệ thống cụ thể. Xem thêm [Kafka Consumer](../backend/messaging/kafka-consumer.md).

## 5. Tool, function calling và MCP

Tool là khả năng do ứng dụng cung cấp, ví dụ đọc file hoặc truy vấn trạng thái đơn hàng. Trong function calling, model có thể đề xuất tên tool và tham số; ứng dụng chịu trách nhiệm kiểm tra, quyết định có thực thi hay không, rồi trả kết quả về cho model. Chuỗi này không đồng nghĩa model trực tiếp có quyền vào database.

MCP là giao thức cho phép ứng dụng AI kết nối với server cung cấp khả năng như **tools**, **resources** và **prompts**. Nó chuẩn hóa cách tích hợp, không tự đảm bảo quyền truy cập hoặc chất lượng dữ liệu. Nếu terminal và script sẵn có đã đáp ứng nhu cầu, không nhất thiết thêm MCP server.

Ví dụ: một server cung cấp tool đọc trạng thái đơn hàng. Ứng dụng cần xác thực, phân quyền, kiểm tra tham số và giới hạn dữ liệu trả về. Nội dung từ tool là dữ liệu cần đánh giá, không tự trở thành chỉ dẫn có quyền cao hơn yêu cầu hợp lệ của người dùng.

## 6. Hook, workflow và harness

- **Hook:** hành động kích hoạt bởi sự kiện. Ví dụ agent lưu file Java rồi hệ thống chạy kiểm tra phù hợp. Phải cân nhắc chi phí, vòng lặp kích hoạt và tác động phụ; không mặc định hook đã chạy thành công.
- **Workflow:** trình tự tổ chức các bước, ví dụ đọc yêu cầu → phân tích ảnh hưởng → đề xuất → triển khai → kiểm chứng. Các bước có thể cần quyết định hoặc phê duyệt tùy mức rủi ro.
- **Harness:** cách gọi lớp môi trường bao quanh agent: công cụ, cấu hình, quyền, sandbox, dữ liệu test, log và cơ chế đánh giá. Đây là khái niệm rộng, không phải một sản phẩm hay cấu hình chuẩn duy nhất.

Ví dụ kiểm thử API: chuẩn bị service và database test cô lập, fixture, lệnh chạy test và log. Agent có thể thực thi và nhận feedback nếu được cấp quyền. Developer vẫn đối chiếu kết quả với nghiệp vụ và quyết định việc bàn giao.

## 7. Phân biệt nhanh qua một task

Khi sửa cache sổ lệnh, prompt nêu mục tiêu và phạm vi; steering cung cấp quy ước chung; spec nêu hành vi dữ liệu cũ, lỗi cập nhật và tiêu chí nghiệm thu; skill hướng dẫn phân tích consistency; tool giúp đọc code và chạy test; hook có thể kích hoạt kiểm tra; workflow sắp xếp các bước; harness cung cấp môi trường và quyền cần thiết. MCP chỉ cần khi một tích hợp sử dụng giao thức đó có ích.

## 8. Câu hỏi tự kiểm tra

1. Vì sao không nên đưa toàn bộ yêu cầu của một task ngắn vào steering dùng chung?
2. Spec và skill khác nhau như thế nào? Khi nào chúng được dùng cùng nhau?
3. Nếu model yêu cầu gọi tool, thành phần nào quyết định thực thi và kiểm tra quyền?
4. Test do AI viết đều pass thì đã chứng minh đúng nghiệp vụ chưa? Làm sao xây dựng expected result độc lập?
5. Hook, workflow và harness khác nhau ở phạm vi nào?
6. Với task đơn giản, khi nào một spec đầy đủ có thể tạo thêm chi phí không cần thiết?

## 9. Kiến thức liên quan

- [Tổng quan ứng dụng AI trong phát triển phần mềm](ung-dung-ai-trong-phat-trien-phan-mem.md)
- [Câu hỏi phỏng vấn và tình huống](../../interview/ai-trong-software-engineering.md)

## 10. Tài liệu tham khảo

- [Kiro: dự án đầu tiên](https://kiro.dev/docs/getting-started/first-project/) — steering, spec và hook.
- [Kiro: phạm vi cấu hình](https://kiro.dev/docs/cli/chat/configuration/) — vị trí cấu hình và phạm vi; kiểm tra phiên bản khi áp dụng.
- [Đặc tả Agent Skills](https://agentskills.io/specification) — cấu trúc và metadata của skill.
- [Kiến trúc MCP](https://modelcontextprotocol.io/docs/learn/architecture) — host, client, server và các khả năng của giao thức.
