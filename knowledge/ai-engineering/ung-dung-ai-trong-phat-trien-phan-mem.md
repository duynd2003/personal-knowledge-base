---
title: Ứng dụng AI trong phát triển phần mềm
category: ai-engineering
tags: [ai, llm, agent, software-engineering]
created: 2026-12-10
updated: 2026-12-10
status: learning
related: []
---

# Ứng dụng AI trong phát triển phần mềm

Nội dung do người dùng cung cấp để ôn phỏng vấn, được tổ chức lại theo chủ đề. Các ví dụ và số liệu giả định chỉ dùng minh họa. Khả năng và cách triển khai của từng công cụ có thể thay đổi theo phiên bản.

## 1. Tư tưởng nền tảng về ứng dụng AI

Để sử dụng AI hiệu quả, không thể chỉ tập trung vào việc viết prompt hay lựa chọn model mạnh. Cần xem AI như một thành phần trong toàn bộ hệ thống phát triển phần mềm.

| Thành phần | Vai trò |
| --- | --- |
| Software Engineer | Hiểu vấn đề, quyết định và chịu trách nhiệm |
| Context | Thông tin AI cần biết |
| Specification | Điều AI cần xây dựng |
| Skill & Tools | Phương pháp và công cụ thực hiện |
| Model | Năng lực xử lý nhiệm vụ |
| AI Agent | Phân tích, suy luận và thực thi |
| Harness & Workflow | Môi trường, quy trình, công cụ và quyền hạn |
| Evaluation & Review | Kiểm chứng kết quả trước khi bàn giao |

Một model mạnh nhưng thiếu yêu cầu, thiếu context và không có khả năng kiểm thử vẫn có thể tạo ra kết quả kém.

Ngược lại, một model trung bình được giao task rõ ràng, có đầy đủ kiến thức và môi trường kiểm chứng có thể làm việc rất hiệu quả.

Tư tưởng xuyên suốt: Delegate execution, retain ownership — giao quyền thực thi nhưng giữ trách nhiệm làm chủ công việc.

## 2. Kiến thức AI nền tảng vừa đủ

### 2.1. LLM hoạt động như thế nào?

LLM (Large Language Model – mô hình ngôn ngữ lớn) được huấn luyện trên dữ liệu để học các quy luật và mối liên hệ. Phần lớn LLM sinh văn bản bằng cách dự đoán token tiếp theo dựa trên context và những gì đã học.

Ví dụ minh họa giả định: với đầu vào “Spring Boot sử dụng Dependency ...”, model có thể gán xác suất cho các khả năng tiếp theo như sau:

| Khả năng minh họa | Xác suất giả định |
| --- | --- |
| Injection | 80% |
| Management | 15% |
| Khác | 5% |

Số liệu chỉ dùng để minh họa. Token được sinh ra tiếp tục trở thành một phần ngữ cảnh cho bước sinh tiếp theo.

Cơ chế này giúp AI có khả năng sinh nội dung và thực hiện suy luận phức tạp, nhưng không tự động đảm bảo kết quả đúng.

Ví dụ, AI có thể sinh một đoạn Java compile thành công nhưng công thức tính toán bên trong sai nghiệp vụ.

Đây là lý do developer phải có khả năng kiểm chứng kết quả.

### 2.2. Các thuật ngữ quan trọng

| Khái niệm | Hiểu đơn giản | Liên hệ công việc |
| --- | --- | --- |
| Training | Quá trình huấn luyện model | Tạo ra năng lực đã học của model |
| Inference | Sử dụng model đã huấn luyện | Mỗi lần yêu cầu AI xử lý task |
| Token | Đơn vị dữ liệu model xử lý | Ảnh hưởng context và chi phí |
| Context | Thông tin model được cung cấp | Code, prompt, log, tài liệu |
| Context Window | Giới hạn dung lượng ngữ cảnh | AI không thể mặc định nhớ toàn bộ project |
| Context Compaction | Rút gọn ngữ cảnh | Task dài có thể mất chi tiết |
| Memory | Thông tin được ứng dụng lưu và đưa lại khi cần | Duy trì kiến thức giữa các phiên |
| Hallucination | Sinh thông tin sai hoặc thiếu căn cứ | Bịa method, API, dependency |
| Reasoning | Khả năng suy luận | Debug, thiết kế, phân tích tác động |
| Non-determinism | Kết quả có thể khác nhau giữa các lần chạy | Cùng prompt có thể sinh code khác nhau |
| Grounding | Gắn kết luận với nguồn và bằng chứng | Yêu cầu AI chỉ ra file, code, log |
| Benchmark | Bộ bài kiểm tra năng lực | Tham khảo khi chọn model |
| Function Calling | Model đề xuất gọi công cụ với tham số | Đọc file, chạy test, gọi API |
| Structured Output | Đầu ra theo cấu trúc xác định | JSON, schema |
| Prompt Caching | Tái sử dụng phần xử lý đầu vào trên hệ thống hỗ trợ | Có thể giảm chi phí và độ trễ |

### 2.3. AI có học thêm khi mình chat với nó không?

Thông thường, việc cung cấp tài liệu và trao đổi với AI trong một cuộc hội thoại không đồng nghĩa với việc trọng số model được huấn luyện lại.

AI đang sử dụng kiến thức đã học kết hợp với context được cung cấp. Một số ứng dụng còn có Memory để lưu thông tin và sử dụng lại trong tương lai.

Cần phân biệt:

| Phương pháp | Thay đổi điều gì? |
| --- | --- |
| Prompt | Chỉ dẫn cho nhiệm vụ hiện tại |
| Context | Thông tin model được cung cấp |
| Memory | Thông tin được lưu giữa các phiên |
| RAG | Truy xuất thông tin bên ngoài để bổ sung context |
| Fine-tuning | Điều chỉnh tham số hoặc adapter của model |

Nếu muốn AI hiểu codebase và nghiệp vụ công ty, thông thường nên bắt đầu bằng Context Engineering, tài liệu và công cụ truy xuất thông tin, không cần huấn luyện lại model.

### 2.4. Context Window lớn có luôn tốt hơn không?

Không. Context lớn cho phép xử lý nhiều thông tin hơn, nhưng không đảm bảo model sử dụng tất cả thông tin một cách hiệu quả.

Nếu đưa toàn bộ repository, lịch sử chat và log không liên quan vào context, AI có thể gặp khó khăn trong việc xác định thông tin quan trọng, đồng thời tăng thời gian và chi phí.

Context tốt cần ba yếu tố: đúng, đủ và liên quan.

Ví dụ, sửa một công thức trong Order Service thì AI cần đọc method liên quan, dữ liệu đầu vào, business rule và nơi sử dụng kết quả. Không nhất thiết phải đọc toàn bộ hàng trăm microservice.

## 3. Hiểu hệ sinh thái AI Agent

### 3.1. Phân biệt các thành phần

Hãy tưởng tượng bạn đang quản lý một nhân viên mới.

| Thành phần | Mental model | Ví dụ |
| --- | --- | --- |
| Model | Bộ não | Claude, GPT |
| Agent | Nhân viên thực hiện nhiệm vụ | Kiro Coding Agent |
| Sub-agent | Nhân viên chuyên trách | Review Agent, Test Agent |
| Prompt | Chỉ dẫn giao việc | Sửa API theo yêu cầu |
| Context | Thông tin được cung cấp | Source code, log |
| Steering | Nội quy và kiến thức công ty | Coding convention |
| Spec | Bản đặc tả công việc | Requirements, Design |
| Skill | Hướng dẫn chuyên môn | Quy trình review Kafka |
| Tool | Công cụ làm việc | Terminal, test runner |
| MCP | Chuẩn kết nối công cụ bên ngoài | Jira, database |
| Hook | Hành động kích hoạt bởi sự kiện | Sửa code thì chạy test |
| Workflow | Quy trình thực hiện | Plan → Code → Test |
| Orchestrator | Người điều phối | Phân công agent con |
| Harness | Môi trường và cơ chế kiểm soát | Sandbox, test, permission |
| Evaluation | Cơ chế đánh giá kết quả | Test, acceptance criteria |

### 3.2. Agent khác LLM như thế nào?

LLM là thành phần suy luận và sinh đầu ra. Agent là hệ thống kết hợp LLM với context, công cụ, vòng lặp thực thi và trạng thái để hoàn thành mục tiêu.

Ví dụ: một coding agent đọc source code, phát hiện lỗi, chỉnh sửa implementation, chạy test, đọc stack trace và tiếp tục điều chỉnh.

Đây là Agent Loop (vòng lặp của agent). Vòng lặp cần có điều kiện dừng, giới hạn retry, chi phí và phạm vi thay đổi.

### 3.3. Skill, MCP và Tool khác nhau thế nào?

Giả sử muốn AI review Kafka Consumer.

| Thành phần | Vai trò |
| --- | --- |
| Skill | Hướng dẫn kiểm tra offset commit, retry, duplicate và idempotency |
| Tool | Thực hiện một thao tác như đọc log hoặc chạy test |
| MCP | Chuẩn kết nối ứng dụng AI với server cung cấp công cụ và dữ liệu |
| Workflow | Quy định thứ tự kiểm tra |
| Hook | Tự động kích hoạt kiểm tra khi có sự kiện |

Skill cung cấp phương pháp. Tool cung cấp khả năng hành động. MCP cung cấp chuẩn kết nối.

Không phải công việc nào cũng cần MCP. Nếu agent đã có terminal thì có thể trực tiếp chạy Maven test, không cần tạo MCP riêng chỉ để chạy một command.

### 3.4. Function Calling hoạt động như thế nào?

Khi người dùng yêu cầu kiểm tra trạng thái lệnh, model có thể sinh một yêu cầu gọi công cụ:

```json
{
  "name": "get_order_status",
  "arguments": {
    "orderId": "12345"
  }
}
```

Ứng dụng AI tiếp nhận yêu cầu này, kiểm tra tham số, kiểm tra quyền và thực thi công cụ. Kết quả được trả lại cho model để tiếp tục xử lý.

Model không tự có quyền truy cập database chỉ vì nó sinh ra được một đoạn JSON.

Đây là nguyên lý quan trọng để hiểu AI Agent, MCP và vấn đề bảo mật.

## 4. Prompt Engineering — Kỹ thuật truyền đạt yêu cầu

Một prompt tốt không nhất thiết dài, nhưng cần giúp AI không phải tự suy đoán những quyết định quan trọng.

| Thành phần | Nội dung |
| --- | --- |
| Goal | Mục tiêu |
| Context | Thông tin liên quan |
| Constraints | Ràng buộc |
| Expected Output | Đầu ra mong muốn |
| Acceptance Criteria | Tiêu chí nghiệm thu |

Prompt chưa tốt: “Sửa logic Redis cache cho tôi.”

Prompt tốt hơn:

> Phân tích cơ chế cập nhật Redis cache sổ lệnh hiện tại. Xác định những nơi đọc và ghi cache, nguyên nhân có thể gây dữ liệu không nhất quán. Chưa chỉnh sửa code. Đề xuất giải pháp, phạm vi thay đổi và cách kiểm chứng. Giữ nguyên API Contract và không refactor các module không liên quan.

Điểm khác biệt là prompt thứ hai giúp AI hiểu cả mục tiêu, phạm vi và phương pháp kiểm soát công việc.

## 5. Context Engineering — Kỹ thuật cung cấp ngữ cảnh

Prompt Engineering tập trung vào cách giao việc. Context Engineering tập trung vào những thông tin AI cần biết để làm việc.

Nên chia context thành hai nhóm:

| Persistent Context — Dùng lâu dài | Task-specific Context — Theo task |
| --- | --- |
| Kiến trúc hệ thống | Requirement hiện tại |
| Technology stack | File và method liên quan |
| Coding convention | Error log |
| Business rules | Git Diff |
| Quy tắc testing | Dữ liệu mẫu |
| Các ràng buộc bảo mật | Acceptance Criteria |

Persistent Context có thể lưu trong Steering, AGENTS.md hoặc tài liệu dự án. Task-specific Context được thu thập khi bắt đầu task.

### Các kỹ thuật quản lý context

| Kỹ thuật | Ý nghĩa |
| --- | --- |
| Context Retrieval | Tìm và nạp thông tin liên quan |
| Context Isolation | Tách context của các task hoặc agent |
| Context Compaction | Rút gọn thông tin khi context dài |
| Context Handoff | Chuyển giao trạng thái sang session hoặc agent khác |
| Progressive Disclosure | Chỉ nạp thông tin chi tiết khi cần |

Ví dụ, task kéo dài qua nhiều session thì nên lưu lại yêu cầu, các quyết định kỹ thuật, tiến độ và kết quả test. Không nên phụ thuộc hoàn toàn vào khả năng ghi nhớ lịch sử chat.

## 6. Spec-driven Development — Phát triển dựa trên đặc tả

Spec-driven Development giúp thống nhất yêu cầu và giải pháp trước khi implementation.

Trong Kiro, thường được thể hiện qua ba file:

| File | Trách nhiệm |
| --- | --- |
| requirements.md | WHAT — Hệ thống cần làm gì? |
| design.md | HOW — Giải pháp kỹ thuật như thế nào? |
| tasks.md | EXECUTION — Triển khai theo những bước nào? |

**Ví dụ: sửa công thức giá khớp trung bình**

Hai lần khớp lệnh:

| Giá | Số lượng |
| --- | --- |
| 100 | 10 |
| 200 | 30 |

Nếu chỉ nói tính trung bình giá, AI có thể sử dụng trung bình cộng: `(100 + 200) / 2 = 150`.

Trong ví dụ này, trung bình gia quyền theo số lượng là: `(100 × 10 + 200 × 30) / 40 = 175`.

Một Spec tốt cần xác định công thức, dữ liệu đầu vào, quy tắc làm tròn, hành vi khi chưa có khớp lệnh và phạm vi ảnh hưởng.

### Acceptance Criteria — Tiêu chí nghiệm thu

Là những điều kiện có thể kiểm chứng để xác định task đã đáp ứng yêu cầu hay chưa.

Ví dụ:

- Khi lệnh được khớp nhiều lần, giá trung bình phải được tính theo khối lượng.
- Khi chưa khớp lệnh, kết quả phải tuân theo quy ước hiện tại của API.
- Không thay đổi API Contract.
- Các chức năng hiện tại không bị ảnh hưởng.

Có thể sử dụng Spec đầy đủ cho task phức tạp và một kế hoạch ngắn cho task đơn giản.

Tư tưởng: Chi phí sửa yêu cầu trước khi code thường thấp hơn chi phí sửa lại implementation.

## 7. Task Decomposition và Agent Orchestration

Task Decomposition là phân rã một bài toán lớn thành các nhiệm vụ nhỏ, có phạm vi và kết quả rõ ràng.

Agent Orchestration là điều phối việc thực hiện các nhiệm vụ đó, quản lý dependency và tổng hợp kết quả.

Chỉ thực hiện song song những phần không có dependency chưa được giải quyết.

**Các pattern phổ biến cần biết**

| Pattern | Ý nghĩa |
| --- | --- |
| Prompt Chaining | Thực hiện từng bước nối tiếp |
| Routing | Chọn model hoặc agent phù hợp với task |
| Parallelization | Thực hiện song song các task độc lập |
| Planner–Executor | Tách lập kế hoạch và thực thi |
| Orchestrator–Workers | Agent chính phân công cho agent con |
| Evaluator–Optimizer | Tạo kết quả, đánh giá rồi cải thiện |

Multi-agent không mặc định tốt hơn Single-agent. Sử dụng nhiều agent làm tăng chi phí điều phối, context handoff và nguy cơ xung đột.

Ví dụ, nếu hai agent cùng cần chỉnh sửa một Service class thì không nên để cả hai đồng thời sửa file đó trong cùng workspace. Có thể thực hiện tuần tự hoặc cô lập bằng Git Worktree và review trước khi tích hợp.

## 8. Harness Engineering — Thiết kế môi trường cho AI

Harness Engineering là việc xây dựng toàn bộ hệ thống bao quanh agent để nó có thể hiểu, thực thi, kiểm chứng và hoạt động trong phạm vi cho phép.

Ví dụ bạn muốn AI tự test API, nhưng AI không thể khởi động service, không có database test và không biết cách tạo dữ liệu. Khi đó bạn vẫn phải thao tác thủ công cho AI.

| Thành phần | Ví dụ |
| --- | --- |
| Context | Source code, tài liệu |
| Runtime | Docker, database test |
| Tools | Terminal, API, MCP |
| Test Data | Fixture, seed data |
| Permissions | Sandbox, phân quyền |
| Feedback | Test, log, compiler |
| State | Tiến độ, checkpoint |
| Evaluation | Tiêu chí đánh giá |

Các thành phần này hỗ trợ agent thực hiện và kiểm chứng task trong phạm vi được cấp quyền.

Context Engineering là một phần của bài toán rộng hơn. Context giúp AI biết thông tin, Harness giúp AI có điều kiện thực hiện và kiểm tra công việc.

Một điểm quan trọng là nhiều cải tiến Harness thực chất đến từ những kỹ thuật Software Engineering truyền thống: Docker, Git, testing, logging, CI/CD, script và phân quyền.

## 9. Evaluation Engineering và Feedback Loop

Evaluation Engineering là thiết kế cách đánh giá kết quả AI hoặc hiệu quả của cả quy trình AI.

Feedback Loop là vòng lặp đưa kết quả thực thi trở lại cho agent để agent có thể điều chỉnh.

### Các lớp kiểm chứng

| Lớp | Mục đích |
| --- | --- |
| Compilation | Code biên dịch được không? |
| Static Analysis | Có lỗi tiềm ẩn hoặc vi phạm quy tắc không? |
| Unit Test | Logic riêng lẻ có đúng không? |
| Integration Test | Các thành phần tích hợp có đúng không? |
| Regression Test | Chức năng cũ có bị phá vỡ không? |
| Acceptance Test | Có đúng yêu cầu nghiệp vụ không? |
| Code Review | Có vấn đề về thiết kế, bảo mật, hiệu năng không? |

Test pass chỉ chứng minh những gì test đã kiểm tra. Nếu AI viết sai implementation và viết test dựa trên chính implementation sai đó, test vẫn có thể pass.

Vì vậy, expected result phải xuất phát từ business rule độc lập.

### Evidence-driven Debugging

Khi AI gặp bug, không nên để nó liên tục đoán nguyên nhân và sửa code ngẫu nhiên.

Quy trình tốt hơn:

Reproduce → Collect Evidence → Root Cause → Fix → Regression Test.

Tức là tái hiện lỗi, thu thập bằng chứng, xác định nguyên nhân gốc, sửa và bổ sung test để tránh lỗi quay trở lại.

## 10. Model Selection và Cost Optimization

Chọn model dựa trên bốn tiêu chí: độ phức tạp, rủi ro, khả năng kiểm chứng và tổng chi phí hoàn thành task.

| Nhóm model | Công việc |
| --- | --- |
| Model nhẹ | Tóm tắt, documentation, tìm kiếm và chỉnh sửa đơn giản |
| Model trung bình | Coding, testing, review thông thường |
| Model mạnh | Thiết kế, debug phức tạp, phân tích concurrency và transaction |

Reasoning Effort (mức độ suy luận) có thể được điều chỉnh trên một số model. Không phải tác vụ nào cũng cần mức suy luận cao nhất.

Một chiến lược hữu ích là Strong Planner – Cheap Executor: sử dụng model mạnh để lập kế hoạch, model tiết kiệm để triển khai những task đã rõ ràng.

### Đo hiệu quả thực tế

| Metric | Ý nghĩa |
| --- | --- |
| Lead Time | Tổng thời gian hoàn thành task |
| Review Time | Thời gian kiểm tra kết quả |
| Rework Rate | Tỷ lệ phải sửa lại |
| Defect Rate | Tỷ lệ lỗi phát sinh |
| First-pass Success Rate | Tỷ lệ đạt yêu cầu ngay lần đầu |
| Human Intervention | Số lần developer phải can thiệp |
| Cost per Task | Chi phí trên mỗi task hoàn thành |

Ví dụ giả định với chất lượng đầu ra tương đương:

| Cách thực hiện | Tổng thời gian |
| --- | --- |
| Làm thủ công | 120 phút |
| AI viết nhanh nhưng cần sửa nhiều | 140 phút |
| AI có Spec và kiểm chứng tốt | 60 phút |

Tư tưởng: Tối ưu chi phí trên mỗi task hoàn thành đúng, không chỉ tối ưu giá token hay tốc độ sinh code.

## 11. AI Security và Human-in-the-loop

Trong môi trường doanh nghiệp, đặc biệt là ngân hàng và chứng khoán, AI cần hoạt động trong phạm vi quyền hạn rõ ràng.

| Khái niệm | Ý nghĩa |
| --- | --- |
| Prompt Injection | Đầu vào độc hại nhằm thao túng hành vi AI |
| Indirect Prompt Injection | Chỉ dẫn độc hại nằm trong tài liệu, website, ảnh hoặc kết quả tool |
| Data Leakage | Rò rỉ source code, secret, dữ liệu nội bộ |
| Sandbox | Cô lập môi trường thực thi |
| Least Privilege | Chỉ cấp quyền tối thiểu cần thiết |
| Authorization | Kiểm tra quyền thực hiện hành động |
| Human-in-the-loop | Con người tham gia kiểm soát những quyết định quan trọng |

Ví dụ, AI đọc một tài liệu có nội dung yêu cầu gửi API key ra bên ngoài. Chỉ dẫn trong tài liệu không có quyền tương đương với yêu cầu của người dùng.

Quyền thực thi phải được kiểm soát bằng hệ thống, không chỉ bằng prompt.

AI có thể được phép đọc code, chạy test, tạo dữ liệu mẫu trên môi trường cô lập. Nhưng việc thay đổi database production, merge hoặc deploy phải tuân thủ quy trình của công ty.

## Kiến thức liên quan

- [Tìm hiểu sâu: Steering, Spec, Skill và công cụ của AI Agent](steering-spec-skill-va-agent.md)

- [Kafka Consumer](../backend/messaging/kafka-consumer.md)
- [Câu hỏi phỏng vấn và tình huống](../../interview/ai-trong-software-engineering.md)

## Tài liệu tham khảo

- Tài liệu ôn phỏng vấn do người dùng cung cấp trong cuộc trò chuyện; các ví dụ không mặc định là trải nghiệm đã thực hiện.
- [MCP: kiến trúc](https://modelcontextprotocol.io/docs/learn/architecture)
- [KafkaConsumer API](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

