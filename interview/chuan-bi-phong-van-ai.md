# Chuẩn bị phỏng vấn AI: câu chuyện và ôn tập

Thông tin dưới đây được rút từ tài liệu người dùng cung cấp. Tên dự án đã được thay bằng mô tả chung; chỉ kể những việc và kết quả thực sự có thể xác nhận. Không đưa thông tin nội bộ vào câu trả lời phỏng vấn.

## PHẦN V. STORY BANK — NHỮNG TRẢI NGHIỆM NÊN CHUẨN BỊ

Thay vì học thuộc hàng chục ví dụ độc lập, bạn nên chuẩn bị một số câu chuyện thật từ công việc và khai thác chúng dưới nhiều góc độ.

### 1. Dự án giao dịch — Chỉnh sửa công thức tính giá và khối lượng khớp lệnh

Đóng góp thực tế: Bạn chỉnh sửa công thức tính avgMatchedPrice và matchedQty có sẵn trong API.

Không nên trình bày rằng bạn tự xây dựng toàn bộ logic khớp lệnh.

Các hướng có thể khai thác là khả năng đọc hiểu codebase, hiểu business rule, phân tích dữ liệu đầu vào, tác động của thay đổi và kiểm chứng expected result.

Có thể sử dụng ví dụ này để trả lời các câu hỏi về Specification Engineering, Acceptance Criteria, Code Review và Evaluation.

### 2. Dự án giao dịch — Chỉnh sửa cơ chế Redis Cache sổ lệnh

Đóng góp thực tế: Bạn sửa đổi cơ chế cache đã tồn tại, không xây dựng toàn bộ hệ thống cache từ đầu.

Đây là ví dụ phù hợp để nói về Brownfield Development, Impact Analysis, Cache Consistency, Performance và Trade-off.

Nếu muốn liên hệ AI, có thể trình bày cách dùng AI để truy vết nơi đọc/ghi cache, tìm dependency và đề xuất các trường hợp kiểm thử. Chỉ khẳng định đã thực hiện những bước này nếu đúng với trải nghiệm thật.

### 3. Dự án đầu tư — Background Job chốt lời tự động

Đóng góp thực tế: Bạn trực tiếp triển khai business logic của background job chốt lời tự động.

Đây là câu chuyện phù hợp để thể hiện Ownership, Problem Solving, Business Understanding và khả năng triển khai một chức năng nghiệp vụ.

Bạn nên chuẩn bị để giải thích điều kiện kích hoạt job, dữ liệu đầu vào, luồng xử lý, những failure scenario và cách kiểm thử thực tế.

Có thể sử dụng task này để minh họa cách áp dụng Spec-driven Development, Task Decomposition và Harness Engineering trong tương lai.

### 4. Dự án đầu tư — Liquibase Changeset

Đóng góp thực tế: Bạn tự tạo Liquibase changeset.

Có thể khai thác để nói về Database Migration, quản lý phiên bản schema, quy trình triển khai và trách nhiệm khi thay đổi database.

### 5. Kinh nghiệm sử dụng Kiro

Đây là câu chuyện nên chuẩn bị kỹ nhất cho nhóm câu hỏi về AI.

Bối cảnh của bạn là đã sử dụng AI coding trong công việc nhưng từng gặp tình trạng phải chat và yêu cầu chỉnh sửa nhiều lần, chưa hình dung rõ cách giải quyết task ngay từ đầu.

Từ vấn đề này, bạn nhận ra cần cải thiện khả năng hiểu codebase, làm rõ yêu cầu, cung cấp context, lập kế hoạch và kiểm chứng kết quả.

Bạn đang tìm hiểu Spec-driven Development, Steering, Skill, MCP, Workflow và Harness để cải thiện phương pháp làm việc.

Điểm có giá trị ở đây là khả năng nhận diện vấn đề của bản thân và chủ động tìm cách cải tiến, không phải cố thể hiện rằng đã thành thạo mọi công nghệ AI.

## PHẦN VI. PHƯƠNG PHÁP TRẢ LỜI PHỎNG VẤN

### 1. Phân biệt mục tiêu của các vòng phỏng vấn

| Vòng phỏng vấn | Trọng tâm thường gặp |
| --- | --- |
| Lead Developer | Khả năng thực hiện công việc, kiến thức kỹ thuật |
| Engineering Director | Khả năng làm chủ, phối hợp và bàn giao công việc |
| CTO | Tư duy kỹ thuật, khả năng thích nghi, năng suất và tiềm năng phát triển |

Các vai trò có thể chồng lấn. CTO vẫn hoàn toàn có thể hỏi sâu Java, database, concurrency hoặc kiến trúc hệ thống.

### 2. Cấu trúc trả lời câu hỏi kỹ thuật

1. **What:** Khái niệm là gì?
2. **Why:** Tại sao cần nó?
3. **How:** Áp dụng bằng cách nào?
4. **Example:** Ví dụ dễ hiểu từ công việc.
5. **Trade-off:** Giới hạn và đánh đổi.

Ví dụ khi được hỏi MCP là gì:

MCP là giao thức chuẩn giúp ứng dụng AI kết nối với những công cụ và nguồn dữ liệu bên ngoài. Nó giúp giảm việc phải xây dựng tích hợp riêng cho từng ứng dụng AI. Ví dụ, em có thể sử dụng MCP để agent truy cập tài liệu hoặc gọi công cụ chuẩn bị dữ liệu test. Tuy nhiên, không phải thao tác nào cũng cần MCP; nếu terminal và script đã đáp ứng được yêu cầu thì em ưu tiên giải pháp đơn giản hơn.

Câu trả lời này có định nghĩa, mục đích, ví dụ và khả năng cân nhắc đánh đổi.

### 3. Điều hướng cuộc phỏng vấn

Không nên đưa toàn bộ kiến thức mình biết vào một câu trả lời. Hãy trả lời trực tiếp rồi nhắc đến một hoặc hai chủ đề mình có thể giải thích sâu.

Ví dụ, nếu bạn tự tin nhất về Context Engineering và Specification Engineering, hãy nhấn mạnh hai chủ đề này khi giải thích cách sử dụng Kiro. Interviewer có thể tiếp tục hỏi về chúng.

Đây là cách tạo điểm gợi mở tự nhiên, không phải né tránh những câu hỏi khó.

### 4. Behavioral Questions — Câu hỏi hành vi

Sử dụng phương pháp STAR-L.

| Thành phần | Nội dung |
| --- | --- |
| Situation | Bối cảnh |
| Task | Nhiệm vụ |
| Action | Em đã thực hiện những gì? |
| Result | Kết quả |
| Learning | Bài học và cải tiến |

Ví dụ, khi được hỏi về một điểm yếu hoặc thất bại trong việc sử dụng AI:

Trước đây, khi sử dụng AI coding, em thường tập trung vào việc hoàn thành implementation nhanh. Với một số task, em chưa phân tích đủ codebase và yêu cầu ngay từ đầu nên phải trao đổi nhiều lần để AI chỉnh sửa.

Em nhận ra mình cần cải thiện khả năng phân tích và giao việc thay vì chỉ tiếp tục điều chỉnh prompt. Vì vậy, em đang tìm hiểu và hướng tới sử dụng Context Engineering, Spec-driven Development và Acceptance Criteria để phát hiện sự hiểu sai sớm hơn.

Bài học của em là AI có thể tăng tốc thực hiện công việc, nhưng developer vẫn phải làm chủ vấn đề trước khi giao việc.

Không cần tự tạo ra kết quả hoặc số liệu chưa đo lường. Khi chưa áp dụng xong một phương pháp, hãy nói rõ đó là hướng đang cải thiện.

## PHẦN VII. TỜ GHI NHỚ TRƯỚC PHỎNG VẤN

### 1. Mental model tổng hợp

| Kiến thức | Một câu ghi nhớ |
| --- | --- |
| LLM | Sinh kết quả dựa trên kiến thức đã học và context |
| Hallucination | Kết quả thuyết phục chưa chắc đúng |
| Token | Đơn vị dữ liệu và một yếu tố ảnh hưởng chi phí |
| Context Window | Giới hạn thông tin model có thể xử lý |
| Model Selection | Chọn năng lực phù hợp bài toán |
| Prompt Engineering | Giao việc rõ ràng |
| Context Engineering | Cung cấp đúng kiến thức |
| Specification Engineering | Xác định chính xác kết quả cần xây dựng |
| Task Decomposition | Chia nhỏ công việc |
| Steering | Quy tắc và kiến thức chung của dự án |
| Skill | Phương pháp làm việc có thể tái sử dụng |
| MCP | Chuẩn kết nối với công cụ và dữ liệu |
| Tool | Khả năng thực hiện hành động |
| Agent | Model kết hợp context, công cụ và vòng lặp thực thi |
| Sub-agent | Agent thực hiện nhiệm vụ chuyên biệt |
| Hook | Hành động tự động kích hoạt theo sự kiện |
| Workflow | Trình tự thực hiện công việc |
| Orchestration | Điều phối nhiệm vụ và agent |
| Harness | Toàn bộ môi trường hỗ trợ và kiểm soát agent |
| Feedback Loop | Đưa kết quả thực thi trở lại cho agent |
| Evaluation | Kiểm chứng chất lượng |
| Human-in-the-loop | Con người kiểm soát quyết định quan trọng |
| Sandbox | Cô lập môi trường thực thi |
| Least Privilege | Cấp quyền tối thiểu |
| Productivity | Tối ưu tổng công sức hoàn thành task |
| Ownership | Developer chịu trách nhiệm cuối cùng |

### 2. Mười câu hỏi và những từ khóa cần nhớ

Đánh dấu từng câu sau khi bạn có thể tự trả lời:

- [ ] Em đang sử dụng AI trong công việc thế nào?

- [ ] Workflow khi nhận task mới?

- [ ] Làm sao giảm việc AI sửa đi sửa lại?

- [ ] Em hiểu hệ sinh thái AI Agent thế nào?

- [ ] Tổ chức project phù hợp AI thế nào?

- [ ] Đảm bảo chất lượng và an toàn thế nào?

- [ ] Chọn model và tối ưu chi phí thế nào?

- [ ] Em và team đang ở cấp độ AI nào?

- [ ] Bản chất và giới hạn AI?

- [ ] Giá trị Developer và tránh phụ thuộc AI?

Thử tự trả lời, sau đó mở gợi ý. Đánh dấu khi đã giải thích được bằng lời của mình.

### 3. Phân bổ thời gian ôn tập

Nếu thời gian hạn chế, không cần dành thời gian ngang nhau cho mọi kiến thức.

| Chủ đề | Tỷ lệ gợi ý |
| --- | --- |
| Kiro, Workflow, Context, Spec | 30% |
| Agent, Skill, MCP, Harness và tổ chức project | 25% |
| Testing, Evaluation và Security | 20% |
| Chi phí, hiệu quả và AI Maturity | 10% |
| Tư duy, Ownership và trải nghiệm thực tế | 10% |
| Kiến thức LLM nền tảng | 5% |

Phân bổ thời gian đề xuất theo mục tiêu phỏng vấn của bạn, không phải xác suất xuất hiện câu hỏi.

### 4. Năm điểm sáng quan trọng nhất cần thể hiện trước CTO

- **Ownership:** Em giao implementation cho AI nhưng vẫn làm chủ nghiệp vụ, kiến trúc và chịu trách nhiệm về kết quả.
- **System Thinking:** Em không xem vấn đề AI làm sai chỉ là vấn đề prompt hoặc model. Em phân tích cả requirement, context, công cụ, môi trường thực thi và cơ chế kiểm chứng.
- **Engineering Trade-off:** Em không mặc định model mạnh hơn, nhiều agent hơn hoặc tự động hóa nhiều hơn sẽ tốt hơn. Em cân nhắc lợi ích, chi phí, độ phức tạp và rủi ro.
- **Continuous Improvement:** Em nhận diện được những hạn chế trong phương pháp sử dụng AI hiện tại và chủ động tìm cách cải thiện thông qua Spec, Context, Skill, Harness và Feedback Loop.
- **Team Productivity:** Em không chỉ quan tâm hoàn thành task cá nhân nhanh hơn mà còn quan tâm khả năng chuẩn hóa kiến thức, công cụ và workflow để nhiều developer có thể tái sử dụng.

#### TƯ TƯỞNG CUỐI CÙNG CẦN GHI NHỚ

Nếu phải tổng hợp toàn bộ tài liệu thành một câu trả lời thể hiện định hướng của bạn trước CTO, hãy sử dụng nội dung sau:

Em muốn trở thành một Software Engineer có khả năng tận dụng AI để mở rộng năng lực giải quyết vấn đề của mình.

Em không chỉ sử dụng AI để viết code nhanh hơn mà đang tìm hiểu cách cung cấp context, đặc tả yêu cầu, tổ chức workflow và xây dựng môi trường để AI có thể tự thực hiện và kiểm chứng công việc.

Em quan tâm đến việc tối ưu toàn bộ quy trình phát triển phần mềm, bao gồm chất lượng, chi phí, thời gian review, rework và khả năng tái sử dụng trong team.

Tuy nhiên, em hiểu rằng muốn giao việc hiệu quả cho AI thì bản thân phải có nền tảng kỹ thuật tốt, hiểu nghiệp vụ, biết phân tích vấn đề và đánh giá được những giải pháp AI đưa ra.

Mục tiêu của em không phải phụ thuộc vào AI để hoàn thành công việc mà là làm chủ AI như một công cụ khuếch đại năng lực Software Engineering của mình.

Lưu ý về tài liệu: File Markdown trước đó mới chứa phần kiến thức nền tảng và năm câu trả lời đầu tiên. Bản trình bày tại đây đã bổ sung đủ 10 câu trả lời, các tình huống vận dụng, kiến thức backend liên quan và phương pháp phỏng vấn. Những workflow nâng cao được trình bày dưới dạng kiến thức và hướng cải thiện, không mặc định là những gì bạn đã triển khai thành công trong công việc.

## Liên kết

- [Câu hỏi phỏng vấn và tình huống](ai-trong-software-engineering.md)
- [Kiến thức nền về ứng dụng AI](../knowledge/ai-engineering/ung-dung-ai-trong-phat-trien-phan-mem.md)

Nguồn: tài liệu do người dùng cung cấp trong cuộc trò chuyện.
