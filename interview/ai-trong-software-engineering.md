# Ôn phỏng vấn CTO: Ứng dụng AI trong phát triển phần mềm

Dành cho Java Backend Developer ứng tuyển Junior và phát triển năng lực hướng Middle. Các câu trả lời là gợi ý để tự diễn đạt; chỉ nhận là kinh nghiệm thực tế khi bạn thực sự đã làm. Kiến thức nền nằm tại [Ứng dụng AI trong phát triển phần mềm](../knowledge/ai-engineering/ung-dung-ai-trong-phat-trien-phan-mem.md).

## PHẦN II. 10 CÂU HỎI PHỎNG VẤN CTO VÀ CÂU TRẢ LỜI MẪU

Đây là phần quan trọng nhất. Mười câu hỏi được thiết kế đủ rộng để bao phủ phần lớn kiến thức AI coding, đồng thời giúp bạn chủ động mở ra những chủ đề sở trường.

Các câu trả lời mẫu có nhiều ý để bạn học và lựa chọn. Khi phỏng vấn thật, nên trả lời khoảng 60–90 giây trước, sau đó mở rộng nếu CTO hỏi sâu.

### Câu 1. Em đang sử dụng AI trong công việc như thế nào?

#### Câu trả lời mẫu

Hiện tại, em chủ yếu sử dụng Kiro IDE để hỗ trợ thực hiện các task phát triển phần mềm và ChatGPT để học kiến thức, phân tích vấn đề và tham khảo các giải pháp kỹ thuật.

Trong Kiro, em sử dụng AI không chỉ để sinh code mà còn để tìm hiểu codebase, truy vết luồng xử lý, xác định các service, class và method liên quan, phân tích ảnh hưởng của task, debug và hỗ trợ testing.

Với các task nhỏ, em thường trao đổi trực tiếp với agent để phân tích và triển khai. Với những task phức tạp hơn, em đang hướng tới sử dụng Plan Mode và Spec-driven Development để tách quá trình làm rõ yêu cầu, thiết kế giải pháp và lập kế hoạch khỏi quá trình implementation.

Sau khi có phương án, em muốn agent thực hiện trong phạm vi đã thống nhất, sau đó kiểm tra Git Diff, chạy test và đối chiếu kết quả với yêu cầu nghiệp vụ. Em không muốn AI tự động merge code khi chưa được review.

Trong quá trình sử dụng AI, em nhận thấy một hạn chế của bản thân là trước đây thường phải trao đổi nhiều lần để yêu cầu AI chỉnh sửa. Em nhận ra vấn đề không chỉ nằm ở model mà còn do cách em truyền đạt yêu cầu, quản lý context và kiểm soát những quyết định mà AI tự đưa ra.

Vì vậy, em đang tìm hiểu Context Engineering, Spec-driven Development, Steering và Skill để chuẩn hóa cách giao việc. Em cũng quan tâm đến MCP, Hook và Harness để giúp agent có đủ công cụ, môi trường thực thi và khả năng tự kiểm chứng.

Mục tiêu của em là chuyển từ việc hướng dẫn AI từng thao tác sang giao những nhiệm vụ hoàn chỉnh, có phạm vi và điều kiện nghiệm thu rõ ràng. Qua đó, em có thể giảm thời gian implementation và rework nhưng vẫn làm chủ được nghiệp vụ và chất lượng công việc.

#### Điểm sáng cần thể hiện

Bạn không chỉ sử dụng AI mà còn biết tự đánh giá và cải thiện phương pháp sử dụng. Bạn hiểu rằng tăng năng suất không đồng nghĩa với sinh nhiều code hơn.

Đặc biệt, việc nhắc đến những hạn chế từng gặp và phương pháp cải thiện cho thấy Self-awareness (khả năng tự nhận thức) và Growth Mindset (tư duy phát triển).

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Tại sao em chọn Kiro? | Khả năng làm việc trực tiếp với codebase, hỗ trợ Spec, Steering và quy trình agent. Tuy nhiên, phương pháp quan trọng hơn công cụ. |
| Vibe Coding có nhược điểm gì? | Dễ bỏ qua yêu cầu, mất kiểm soát thay đổi và tăng rework nếu không hiểu hoặc kiểm chứng code. |
| AI có thể thay thế developer trong những việc nào? | Có thể đảm nhiệm nhiều phần implementation, nhưng developer vẫn chịu trách nhiệm về nghiệp vụ, quyết định và chất lượng. |
| Em đã áp dụng đầy đủ Spec, MCP và Skill chưa? | Phân biệt rõ những gì đã sử dụng và những gì đang nghiên cứu để cải thiện workflow. |

Từ khóa ghi nhớ: Kiro → Codebase → Plan → Spec → Implementation → Verification → Ownership.

### Câu 2. Khi nhận một task mới, workflow làm việc với AI của em là gì?

#### Câu trả lời mẫu

Em chia quy trình thành ba giai đoạn chính: hiểu bài toán, thực hiện giải pháp và kiểm chứng kết quả.

Khi nhận task, trước tiên em cần hiểu vấn đề nghiệp vụ, kết quả mong muốn và những phần của hệ thống đang chịu trách nhiệm xử lý. Em sử dụng Kiro để hỗ trợ khám phá codebase, truy vết từ entry point như API, Kafka Consumer hoặc background job đến các service, repository và dependency liên quan.

Sau đó, em thực hiện Impact Analysis, tức là phân tích phạm vi ảnh hưởng của thay đổi. Với một hệ thống đang hoạt động, sửa một method dùng chung có thể ảnh hưởng nhiều chức năng khác. Nếu còn điểm chưa rõ về nghiệp vụ, em sẽ làm rõ với người giao task hoặc bộ phận nghiệp vụ thay vì để AI tự suy đoán.

Khi đã hiểu vấn đề, em yêu cầu AI đề xuất giải pháp, phân tích các trường hợp đặc biệt và lập kế hoạch. Với task lớn, em có thể sử dụng Spec để thống nhất Requirements, Design và Tasks. Em review kế hoạch trước khi cho AI triển khai.

Trong quá trình implementation, em ưu tiên thay đổi nhỏ, đúng scope và tái sử dụng những pattern hiện có của dự án. Sau khi hoàn thành, em kiểm tra Git Diff, chạy unit test, integration test hoặc manual test tùy theo task, rồi đối chiếu với Acceptance Criteria.

Nếu có lỗi, em cung cấp log và kết quả test để AI xác định nguyên nhân thay vì chỉ yêu cầu sửa lại. Cuối cùng, em review và bàn giao theo quy trình của team.

#### Workflow cần ghi nhớ

1. **Understand:** Hiểu nghiệp vụ và luồng code hiện tại.
2. **Specify:** Xác định yêu cầu và tiêu chí nghiệm thu.
3. **Design:** Lựa chọn giải pháp và phân tích ảnh hưởng.
4. **Decompose:** Chia task và xác định dependency.
5. **Implement:** Giao agent triển khai.
6. **Verify:** Build, test và kiểm chứng nghiệp vụ.
7. **Review:** Kiểm tra Git Diff, chất lượng và phạm vi.
8. **Deliver:** Tạo PR và bàn giao.

#### Ví dụ áp dụng vào dự án giao dịch

Giả sử nhận task chỉnh sửa Redis cache sổ lệnh.

Trước khi code, cần xác định cache được đọc và ghi ở đâu, nguồn dữ liệu chuẩn là gì, key được tạo như thế nào, khi nào cache được cập nhật hoặc invalidated và những chức năng nào đang sử dụng cache.

Sau đó mới xác định nguyên nhân vấn đề, phạm vi sửa đổi và cách kiểm chứng.

Đây là phương pháp minh họa có thể áp dụng cho task bạn từng thực hiện, không phải khẳng định toàn bộ quy trình này đã được áp dụng trong dự án giao dịch.

#### Điểm sáng cần thể hiện

Hiểu sự khác biệt giữa:

| Greenfield Development | Brownfield Development |
| --- | --- |
| Xây dựng hệ thống mới | Thay đổi hệ thống hiện có |
| Tự quyết định kiến trúc | Tuân thủ kiến trúc và quy tắc hiện tại |
| Ít dependency cũ | Nhiều dependency |
| Tập trung xây dựng tính năng | Vừa phát triển vừa tránh regression |

Trong doanh nghiệp, AI không chỉ cần tạo ra code mới mà còn cần hiểu và bảo toàn những hành vi đang tồn tại.

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Impact Analysis là gì? | Xác định caller, dependency, API, database, event và test có thể bị ảnh hưởng. |
| Nếu nhận task nhưng chưa biết phải làm gì? | Dùng AI khám phá codebase, làm rõ câu hỏi còn thiếu và xác nhận yêu cầu trước khi code. |
| Task nào cũng cần Spec không? | Không. Quy trình phải tương xứng với độ khó, rủi ro và phạm vi ảnh hưởng. |

Tư tưởng: Understand before implementation — hiểu trước khi triển khai.

### Câu 3. Làm sao để AI hiểu đúng yêu cầu, hiểu codebase và hạn chế phải sửa đi sửa lại?

#### Câu trả lời mẫu

Theo em, việc AI phải sửa nhiều lần thường là vấn đề của cả quy trình chứ không chỉ là năng lực của model.

Có thể requirement chưa đủ rõ, context chưa đầy đủ, task quá lớn hoặc chưa có tiêu chí để kiểm chứng kết quả. Nếu không xác định đúng nguyên nhân, việc thay đổi prompt liên tục hoặc sử dụng model mạnh hơn chưa chắc giải quyết được vấn đề.

Về yêu cầu, em sử dụng Prompt Engineering để truyền đạt mục tiêu, phạm vi và ràng buộc. Với task phức tạp, em sử dụng hoặc hướng tới Specification Engineering để thống nhất hành vi hệ thống, phương án kỹ thuật và Acceptance Criteria trước khi implementation.

Về context, em chia thành thông tin lâu dài và thông tin theo task. Những kiến thức như kiến trúc, công nghệ, coding convention và business rule nên được lưu trong Steering, AGENTS.md hoặc tài liệu dự án. Còn những file liên quan, log và dữ liệu mẫu sẽ được cung cấp theo từng task.

Em không nghĩ cần đưa toàn bộ repository vào context. Thay vào đó, em để agent truy xuất những thông tin liên quan và nạp chi tiết khi cần.

Nếu AI vẫn làm sai, em muốn xác định sự hiểu sai bắt đầu từ đâu, giả thuyết nào chưa có bằng chứng và tiêu chí nào chưa được kiểm chứng. Sau đó mới quyết định bổ sung context, sửa Spec, chia nhỏ task hay nâng cấp model.

Mục tiêu là giảm rework bằng cách phát hiện sự hiểu sai trước khi implementation, thay vì phát hiện sau khi AI đã tạo ra rất nhiều code.

Bảng phân tích nguyên nhân

| Vấn đề | Giải pháp ưu tiên |
| --- | --- |
| AI hiểu sai mục tiêu | Prompt |
| AI không hiểu dự án | Context, Steering |
| AI hiểu sai nghiệp vụ | Specification |
| AI sửa ngoài phạm vi | Constraints, Out of Scope |
| Task quá lớn | Task Decomposition |
| AI không biết phương pháp | Skill |
| AI thiếu công cụ | Tool, MCP |
| AI không thể tự test | Harness |
| Không biết kết quả đúng hay sai | Evaluation |
| Suy luận sai dù đủ thông tin | Model mạnh hơn |

**Ví dụ**

Yêu cầu AI sửa công thức tính avgMatchedPrice.

Nếu chỉ yêu cầu “sửa giá trung bình”, AI có thể sử dụng trung bình cộng. Nếu cung cấp công thức trung bình gia quyền, dữ liệu mẫu, kết quả mong muốn và quy tắc làm tròn được nghiệp vụ xác nhận, khả năng hiểu sai sẽ giảm đáng kể.

#### Điểm sáng cần thể hiện

Bạn có khả năng Root Cause Analysis (phân tích nguyên nhân gốc) đối với chính quá trình sử dụng AI. Không chỉ biết AI làm sai mà còn biết phân loại lỗi và lựa chọn phương pháp phù hợp để giải quyết.

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Prompt Engineering khác Context Engineering? | Prompt tối ưu chỉ dẫn; Context tối ưu thông tin AI cần biết. |
| Spec khác Prompt thế nào? | Prompt là chỉ dẫn; Spec là đặc tả có cấu trúc về hành vi và kết quả cần đạt. |
| Tại sao không cho AI đọc toàn bộ codebase? | Giới hạn context, tăng chi phí, thông tin không liên quan gây nhiễu. |
| Nếu AI quên thông tin giữa các session? | Lưu requirement, quyết định kỹ thuật, tiến độ và test result ra tài liệu rồi nạp lại khi cần. |

Tư tưởng: Sửa sự hiểu sai trước khi sửa code.

### Câu 4. Em hiểu và sử dụng hệ sinh thái AI Agent như thế nào?

#### Câu trả lời mẫu

Em hiểu LLM là model đảm nhiệm việc suy luận và sinh đầu ra, còn AI Agent là hệ thống sử dụng model kết hợp với context, công cụ và vòng lặp thực thi để hoàn thành mục tiêu.

Ví dụ, coding agent không chỉ đưa ra một đoạn code mà còn có thể đọc repository, sửa file, chạy terminal, thực hiện test và quan sát kết quả để tiếp tục điều chỉnh.

Trong hệ sinh thái agent, em phân biệt Steering là kiến thức và quy tắc dự án, Skill là hướng dẫn chuyên môn có thể tái sử dụng, Tool là khả năng thực hiện hành động cụ thể và MCP là giao thức chuẩn để kết nối với nguồn dữ liệu hoặc công cụ bên ngoài.

Workflow giúp chuẩn hóa trình tự thực hiện công việc. Hook giúp kích hoạt một hành động theo sự kiện, chẳng hạn chạy test liên quan sau khi agent chỉnh sửa code.

Với những task phức tạp, Agent Orchestration có thể phân công nhiệm vụ cho các sub-agent chuyên biệt. Tuy nhiên, em chỉ muốn sử dụng nhiều agent khi có lợi ích thực sự, bởi nhiều agent cũng làm tăng chi phí điều phối và nguy cơ xung đột code.

Ngoài ra, em quan tâm đến Harness Engineering vì agent muốn hoạt động hiệu quả không chỉ cần model mạnh mà còn cần môi trường thực thi, công cụ, quyền hạn và cơ chế feedback phù hợp.

Theo em, mục tiêu cuối cùng là giúp agent có thể tự thực hiện nhiệm vụ trong phạm vi được kiểm soát, nhận biết lỗi và dừng đúng lúc.

Ví dụ: xây dựng Skill review Kafka Consumer

| Thành phần | Cách áp dụng |
| --- | --- |
| Steering | Dự án dùng Java, Spring Boot và convention xử lý lỗi |
| Skill | Hướng dẫn review offset commit, retry, duplicate và idempotency |
| Tool | Đọc source code và chạy test |
| MCP | Kết nối tài liệu kỹ thuật hoặc hệ thống log được phép |
| Workflow | Đọc luồng → Kiểm tra failure scenario → Báo cáo |
| Harness | Test broker, database test, quyền hạn và feedback |
| Developer | Review phát hiện và quyết định sửa đổi |

Đây là ví dụ về cách thiết kế hệ thống AI hỗ trợ review, không phải một tính năng bạn đã xác nhận triển khai trong team.

#### Điểm sáng cần thể hiện

Bạn hiểu mối quan hệ giữa các công nghệ thay vì chỉ biết tên của chúng. Bạn cũng có tư duy lựa chọn giải pháp đơn giản nhất đáp ứng yêu cầu.

Không cần tạo MCP nếu terminal hoặc script đã đủ. Không cần Multi-agent nếu một agent hoàn thành tốt task.

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Skill khác MCP như thế nào? | Skill hướng dẫn cách làm, MCP chuẩn hóa kết nối công cụ và dữ liệu. |
| Agent khác Workflow? | Workflow tổ chức các bước, agent có thể tự quyết định hành động trong phạm vi được cấp. |
| Khi nào cần Sub-agent? | Khi cần tách context, chuyên môn hóa hoặc thực hiện các nhiệm vụ độc lập. |
| Làm sao tránh nhiều agent sửa đè code? | Quản lý dependency, phạm vi file, thực hiện tuần tự hoặc sử dụng Git Worktree. |
| Agent có tự truy cập database không? | Chỉ khi ứng dụng cung cấp tool và cấp quyền phù hợp. |

Tư tưởng: Nâng cao năng lực của toàn bộ hệ thống bao quanh model, không chỉ nâng cấp model.

### Câu 5. Làm sao tổ chức project và môi trường phát triển phù hợp với AI?

#### Câu trả lời mẫu

Theo em, một project phù hợp với AI cần có ba đặc tính: dễ hiểu, dễ thực thi và dễ kiểm chứng. Đây cũng là những đặc tính của một codebase tốt đối với developer.

Về khả năng hiểu, project cần có cấu trúc module rõ ràng, tài liệu kiến trúc, business rule và coding convention. Các thông tin được sử dụng nhiều lần nên lưu trong Steering, AGENTS.md hoặc tài liệu để AI có thể tái sử dụng, thay vì developer phải giải thích lại mỗi lần.

Về khả năng thực thi, em muốn project có các command chuẩn để build, chạy service, thiết lập dependency và tạo dữ liệu test. Ví dụ, có thể sử dụng Docker Compose để khởi chạy PostgreSQL, Redis và Kafka trong môi trường local, sử dụng seed script hoặc fixture để chuẩn bị dữ liệu và Testcontainers để hỗ trợ integration test khi phù hợp.

Về khả năng kiểm chứng, project cần có automated test, logging, API Contract và expected result rõ ràng. Khi AI thay đổi code, nó có thể tự chạy test, đọc lỗi và nhận phản hồi thay vì developer liên tục phải thao tác thủ công.

Nếu sử dụng nhiều agent, em sẽ quản lý dependency giữa các task, cô lập workspace khi cần và tránh để nhiều agent đồng thời sửa cùng một file. Những thay đổi cuối cùng vẫn cần được review trước khi merge.

Nếu áp dụng cho cả team, em muốn bắt đầu từ một service hoặc một nhóm task lặp lại, xây dựng workflow và môi trường test chuẩn rồi đo lường hiệu quả trước khi mở rộng. Em không nghĩ cần tái cấu trúc toàn bộ hệ thống chỉ để phục vụ AI.

**Cấu trúc project tham khảo**

```text
backend-service/
├── README.md
├── AGENTS.md
├── docs/
│   ├── architecture.md
│   ├── business-rules.md
│   └── data-flow.md
├── .kiro/
│   ├── steering/
│   │   ├── product.md
│   │   ├── tech.md
│   │   ├── structure.md
│   │   └── testing-standards.md
│   ├── specs/
│   │   └── feature-a/
│   │       ├── requirements.md
│   │       ├── design.md
│   │       └── tasks.md
│   ├── skills/
│   └── hooks/
├── src/
│   ├── main/
│   └── test/
├── scripts/
│   ├── build.sh
│   ├── run-local.sh
│   ├── test.sh
│   ├── seed-data.sh
│   └── reset-test-data.sh
├── docker-compose.yml
└── pom.xml
```

Đây là cấu trúc minh họa, không phải cấu trúc bắt buộc. Cần điều chỉnh theo công cụ và kiến trúc hiện tại của project.

**Ví dụ: AI tự kiểm thử API**

1. Khởi động service và dependency local.
2. Tạo dữ liệu test bằng seed script.
3. Gọi API bằng curl hoặc test tool.
4. Kiểm tra HTTP response và database state.
5. Đọc log nếu xảy ra lỗi.
6. Chạy regression test.
7. Báo cáo kết quả cho developer.

Nếu AI có thể thực hiện đầy đủ những bước này thì developer không cần liên tục đóng vai trò trung gian giữa AI và môi trường chạy phần mềm.

#### Điểm sáng cần thể hiện

Tư duy vượt ra ngoài prompt engineering. Bạn biết rằng cải thiện môi trường phát triển và khả năng kiểm thử có thể mang lại lợi ích cho cả AI lẫn developer.

Đây cũng là một hình thức đầu tư vào Developer Experience (trải nghiệm phát triển phần mềm) và Developer Productivity (năng suất phát triển).

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Harness khác Context Engineering? | Context giúp hiểu; Harness giúp hiểu, thực thi, kiểm chứng và kiểm soát. |
| Tạo dữ liệu test cho AI như thế nào? | Fixture, seed script, dữ liệu giả lập, xác định precondition và expected result. |
| Git Worktree là gì? | Tạo nhiều thư mục làm việc riêng từ cùng repository, giúp cô lập các thay đổi. |
| Có nên chạy toàn bộ test sau mỗi thay đổi? | Chạy test liên quan trong vòng lặp nhỏ; full suite tại các mốc hoặc CI phù hợp với rủi ro. |

Tư tưởng: Make the codebase easy to understand, execute and verify — dễ hiểu, dễ chạy, dễ kiểm chứng.

### Câu 6. Làm sao đảm bảo chất lượng và an toàn của code do AI tạo ra?

#### Câu trả lời mẫu

Theo em, một trong những vấn đề lớn nhất khi sử dụng AI coding là tốc độ sinh code có thể vượt quá khả năng đọc hiểu và kiểm chứng của developer.

Vì vậy, em không đánh giá kết quả dựa trên việc AI thông báo đã hoàn thành hay code compile thành công. Em cần kiểm chứng ở nhiều mức độ, bao gồm tính đúng đắn của nghiệp vụ, khả năng tích hợp, chất lượng implementation và ảnh hưởng đến những chức năng hiện tại.

Trước khi implementation, em muốn xác định Acceptance Criteria và những test case quan trọng. Khi phù hợp, em có thể áp dụng Test-driven Development để xây dựng test dựa trên yêu cầu nghiệp vụ trước, sau đó giao AI triển khai.

Trong quá trình thực hiện, em muốn thiết lập Feedback Loop để agent có thể tự chạy compiler, test, đọc log và điều chỉnh implementation. Tuy nhiên, vòng lặp này cần có giới hạn số lần thử, không được để AI sửa test hoặc mở rộng phạm vi chỉ để làm cho kết quả pass.

Sau khi AI hoàn thành, em review Git Diff, kiểm tra những quyết định kỹ thuật quan trọng, các edge case và những vấn đề như transaction, concurrency, security hoặc performance nếu có liên quan.

Về bảo mật, em cho rằng cần áp dụng Least Privilege và Sandbox. AI chỉ được cấp quyền cần thiết để thực hiện task. Các hành động có rủi ro cao như thay đổi database production, merge hoặc deploy vẫn phải tuân theo cơ chế phê duyệt của team.

Em muốn tận dụng khả năng tự động hóa của AI nhưng không đánh đổi chất lượng và sự an toàn của hệ thống.

**Ví dụ: AI viết cả implementation và test sai**

Giả sử nghiệp vụ yêu cầu tính tổng giá trị đơn hàng:

```java
total = price * quantity;
```

Nhưng AI triển khai:

```java
total = price + quantity;
```

Sau đó AI tự viết test:

```java
assertEquals(110, calculateTotal(100, 10));
```

Test có thể pass, nhưng kết quả đúng theo nghiệp vụ phải là 1.000.

Điều này cho thấy test phải được thiết kế dựa trên business rule và expected result, không chỉ dựa trên code mà AI vừa viết.

**TDD — Test-driven Development**

1. **Red:** Viết test chưa pass.
2. **Green:** Triển khai để test pass.
3. **Refactor:** Cải thiện code.

TDD giúp AI có một mục tiêu cụ thể và có thể kiểm chứng. Tuy nhiên, test vẫn phải được review để đảm bảo phản ánh đúng yêu cầu.

**Ví dụ từ khóa học Kiro**

Trong khóa học xây dựng ứng dụng AWS, toàn bộ 110 test đều pass nhưng API cập nhật trạng thái vẫn lỗi khi triển khai thực tế.

Nguyên nhân là trường status được sử dụng trực tiếp trong biểu thức cập nhật DynamoDB, trong khi đây là một từ khóa được dành riêng. Fake Database trong môi trường test không phát hiện được lỗi này.

Ban đầu, AI đưa ra một giả thuyết sai. Khi có error message thực tế từ DynamoDB, AI mới xác định đúng nguyên nhân và sửa lỗi.

Bài học:

- Unit test không thể thay thế hoàn toàn integration test.
- Fake hoặc Mock không nhất thiết phản ánh toàn bộ hành vi của hệ thống thực.
- Debugging phải dựa trên bằng chứng.
- Sau khi sửa lỗi nên bổ sung regression test.

#### Điểm sáng cần thể hiện

Bạn hiểu rằng AI là công cụ có tính xác suất, trong khi chất lượng phần mềm cần được bảo đảm bằng các cơ chế kiểm chứng có tính xác định.

Đây là tư duy quan trọng khi phát triển các hệ thống tài chính.

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Test pass có nghĩa là task đã hoàn thành không? | Không. Cần kiểm tra độ đầy đủ của test, nghiệp vụ và môi trường tích hợp. |
| Nếu AI viết cả code và test? | Expected result phải dựa trên requirement độc lập, tránh test tự xác nhận implementation sai. |
| Khi nào sử dụng Mock? | Khi muốn cô lập logic hoặc dependency. Vẫn cần integration test cho những hành vi phụ thuộc hệ thống thực. |
| Có nên để AI tự sửa đến khi test pass? | Có thể, trong phạm vi và giới hạn retry, nhưng không cho phép làm yếu test để che giấu lỗi. |
| Làm sao bảo mật AI Agent? | Sandbox, Least Privilege, Authorization, bảo vệ secret và phê duyệt hành động quan trọng. |

Tư tưởng: Trust evidence, not confidence — tin vào bằng chứng, không phải sự tự tin của AI.

### Câu 7. Em lựa chọn model và tối ưu hiệu quả, chi phí sử dụng AI như thế nào?

#### Câu trả lời mẫu

Theo em, việc chọn model cần dựa trên độ phức tạp, mức độ rủi ro và khả năng kiểm chứng của task, thay vì mặc định sử dụng model mạnh nhất.

Với những công việc đơn giản như giải thích code, viết documentation, tìm kiếm file hoặc chỉnh sửa có phạm vi rõ ràng, em có thể sử dụng model nhẹ để giảm latency và chi phí.

Với những task yêu cầu nhiều reasoning như thiết kế kiến trúc, phân tích business logic phức tạp, transaction, concurrency hoặc debugging khó, em ưu tiên model mạnh hơn.

Một chiến lược em quan tâm là sử dụng model mạnh để phân tích và lập kế hoạch, sau đó sử dụng model tiết kiệm hơn để thực thi các task đã được đặc tả rõ. Khi requirements và design đã thống nhất, model thực thi không cần tự đưa ra quá nhiều quyết định.

Tuy nhiên, em không đánh giá chi phí chỉ dựa trên credit hoặc token. Em quan tâm tổng chi phí để hoàn thành một task, bao gồm chi phí AI, thời gian developer chờ đợi, review, testing và rework.

Model rẻ nhưng phải yêu cầu sửa mười lần có thể kém hiệu quả hơn model mạnh hoàn thành đúng trong ít lượt. Ngược lại, sử dụng model mạnh cho những tác vụ đã có script hoặc không cần suy luận cũng là lãng phí.

Nếu áp dụng cho team, em muốn xây dựng một nhóm task đại diện để so sánh model và workflow dựa trên thời gian hoàn thành, chất lượng đầu ra và chi phí thực tế, thay vì chỉ dựa vào benchmark chung.

Các yếu tố ảnh hưởng chi phí

| Yếu tố | Cách tối ưu |
| --- | --- |
| Model | Chọn năng lực phù hợp |
| Input Token | Giảm context dư thừa |
| Output Token | Không yêu cầu báo cáo dài không cần thiết |
| Reasoning Effort | Điều chỉnh mức suy luận phù hợp |
| Tool Calls | Tránh gọi công cụ hoặc chạy test lặp lại vô ích |
| Rework | Đặc tả rõ trước khi code |
| Latency | Dùng model nhanh cho task đơn giản |
| Human Intervention | Chuẩn hóa context, skill, workflow và feedback |

Ví dụ sử dụng model theo từng giai đoạn

| Giai đoạn | Lựa chọn tham khảo |
| --- | --- |
| Khám phá repository | Model nhanh hoặc trung bình |
| Phân tích nghiệp vụ khó | Model mạnh |
| Thiết kế giải pháp | Model mạnh |
| Implementation có Spec rõ | Model trung bình hoặc nhẹ |
| Viết documentation | Model nhẹ |
| Review logic quan trọng | Model đủ mạnh, kết hợp test |

Đây là nguyên tắc lựa chọn, không phải bảng xếp hạng cố định. Năng lực model, giá và tính năng hỗ trợ có thể thay đổi theo thời gian.

**Ví dụ giả định về thời gian**

| Công việc | Thời gian |
| --- | --- |
| Làm thủ công | 120 phút |
| Sử dụng AI | 25 phút |
| Review và test | 20 phút |
| Sửa lại | 15 phút |

Tổng thời gian có AI là 60 phút, tiết kiệm 50% so với 120 phút thủ công trong ví dụ này. Số liệu giả định với chất lượng đầu ra tương đương, không phải số liệu thực tế của bạn.

#### Điểm sáng cần thể hiện

Thể hiện Cost Awareness (nhận thức về chi phí) và Engineering Trade-off (khả năng cân nhắc đánh đổi).

Không nên chỉ nói rằng AI giúp code nhanh gấp nhiều lần nếu chưa có số liệu thực tế.

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Benchmark model có đáng tin không? | Hữu ích để tham khảo, nhưng không thay thế đánh giá trên task thực tế của team. |
| Model rẻ nhưng làm sai nhiều thì sao? | Đánh giá tổng chi phí gồm rework, thời gian và review. |
| Làm sao giảm token? | Context Retrieval, Compaction, tái sử dụng tài liệu, giảm output và log dư thừa. |
| Công việc nào không cần AI? | Format code, kiểm tra schema, tính toán cố định, build, chạy test — sử dụng script hoặc công cụ xác định. |

Tư tưởng: Optimize cost per successful task — tối ưu chi phí trên mỗi task hoàn thành đúng.

### Câu 8. Em và team đang ở cấp độ ứng dụng AI nào? Làm sao nâng cao cấp độ?

**Kiến thức về AI Maturity**

AI Maturity (mức độ trưởng thành trong ứng dụng AI) có thể được đánh giá thông qua mức độ giao việc, chuẩn hóa, tự động hóa và khả năng kiểm soát chất lượng.

| Cấp độ tham khảo | Mô tả |
| --- | --- |
| Level 5 — Controlled Automation | Tự động hóa nhiều công đoạn với cơ chế kiểm soát và kiểm chứng. |
| Level 4 — Standardized Workflow | Chuẩn hóa Spec, Context, Skill và Workflow trên toàn team. |
| Level 3 — Agent Delegation | Giao nhiệm vụ có phạm vi và mục tiêu rõ cho agent. |
| Level 2 — AI Pair Programming | Developer và AI phối hợp, vẫn cần hướng dẫn từng bước. |
| Level 1 — AI Assistance | Autocomplete, hỏi đáp, giải thích code. |

Khung phân loại tham khảo, không phải tiêu chuẩn chính thức của TCBS hoặc toàn ngành.

#### Câu trả lời mẫu

Theo em, có thể chia mức độ ứng dụng AI thành nhiều cấp độ, từ việc hỗ trợ từng thao tác nhỏ đến giao task hoàn chỉnh, chuẩn hóa quy trình và cuối cùng là tự động hóa có kiểm soát.

Với bản thân, em đã sử dụng AI để hỗ trợ phân tích và triển khai công việc thực tế. Tuy nhiên, em vẫn gặp những task phải hướng dẫn hoặc điều chỉnh AI nhiều lần. Vì vậy, theo cách phân loại này, em có thể đang ở khoảng Level 2 và hướng tới Level 3.

Để nâng cấp độ, em đang tìm hiểu cách sử dụng Spec-driven Development, Context Engineering, Steering và Skill để AI có thể hiểu nhiệm vụ ngay từ đầu. Bên cạnh đó, em quan tâm đến Harness và Feedback Loop để agent có thể tự thực thi, kiểm thử và nhận phản hồi thay vì cần em can thiệp liên tục.

Nếu muốn nâng cao mức độ ứng dụng AI của team, em nghĩ không nên bắt đầu bằng việc yêu cầu tất cả developer sử dụng nhiều agent hoặc model đắt hơn. Thay vào đó, nên xác định những công việc lặp lại, có rủi ro thấp và dễ kiểm chứng để chuẩn hóa trước.

Ví dụ, team có thể xây dựng Steering chung, Skill review code, hướng dẫn viết test, môi trường local có dữ liệu mẫu và workflow kiểm tra trước khi tạo PR.

Sau đó, em sẽ đo lường hiệu quả trên những task đại diện, dựa vào Lead Time, Rework Rate, Defect Rate và công sức review. Khi một workflow đã chứng minh hiệu quả, team mới mở rộng sang những task phức tạp hơn.

Theo em, mức độ ứng dụng AI cao không có nghĩa là loại bỏ con người. Nó có nghĩa là tăng khả năng giao việc cho AI một cách đáng tin cậy.

Ví dụ: nâng cấp workflow của một team backend

| Giai đoạn | Cải tiến |
| --- | --- |
| Bước 1 | Thống nhất công cụ được phép sử dụng và quy định bảo mật |
| Bước 2 | Tạo Steering, AGENTS.md, tài liệu kiến trúc và convention |
| Bước 3 | Chuẩn hóa những Skill có thể tái sử dụng |
| Bước 4 | Xây dựng script, test environment và test data |
| Bước 5 | Chuẩn hóa workflow implement, test, review |
| Bước 6 | Đo lường hiệu quả và phân tích những task AI làm chưa tốt |
| Bước 7 | Mở rộng mức tự động hóa khi đủ khả năng kiểm soát |

#### Điểm sáng cần thể hiện

Đây là câu hỏi cho phép bạn thể hiện tư duy ở phạm vi team, không chỉ phạm vi một cá nhân.

Một developer có khả năng nhận diện công việc lặp lại, chuẩn hóa thành quy trình dùng chung và đo lường hiệu quả có thể tạo ra giá trị vượt ra ngoài những task trực tiếp được giao.

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Tại sao không tự động hóa toàn bộ ngay? | Cần kiểm soát chất lượng, chi phí, bảo mật và khả năng hoàn tác trước khi mở rộng. |
| Nếu mỗi developer sử dụng AI theo một cách? | Chia sẻ quy tắc, Skill, template và workflow chung nhưng vẫn cho phép linh hoạt theo task. |
| Làm sao đánh giá team đang ở level nào? | Dựa trên mức tự động hóa, quy trình chuẩn, tỷ lệ phải can thiệp và khả năng kiểm chứng. |
| Nên bắt đầu cải tiến từ đâu? | Những task lặp lại, có expected result rõ và rủi ro thấp. |

Bạn chưa có đủ thông tin để khẳng định toàn bộ team đang ở một cấp độ cụ thể. Mức tự đánh giá Level 2–3 cũng cần điều chỉnh theo trải nghiệm thực tế.

Tư tưởng: Start small, standardize, measure, scale — bắt đầu nhỏ, chuẩn hóa, đo lường rồi mở rộng.

### Câu 9. Em hiểu bản chất và giới hạn của AI như thế nào?

#### Câu trả lời mẫu

Theo em, LLM là mô hình được huấn luyện trên lượng lớn dữ liệu để học các quy luật và mối liên hệ. Trong quá trình inference, model sử dụng những kiến thức đã học kết hợp với context hiện tại để sinh token và giải quyết yêu cầu.

Tuy nhiên, khả năng sinh ra một câu trả lời hợp lý không đồng nghĩa với việc câu trả lời đó chính xác. AI có thể Hallucination, tạo ra những API hoặc method không tồn tại, hoặc đưa ra giải pháp sai nghiệp vụ.

Bên cạnh đó, model có Context Window giới hạn. Khi làm việc với codebase lớn hoặc task kéo dài, việc cung cấp quá nhiều thông tin không liên quan có thể gây nhiễu và tăng chi phí. Nếu context bị rút gọn, AI cũng có thể bỏ sót những quyết định trước đó.

Em phân biệt context và memory với training. Khi cung cấp source code hoặc tài liệu cho AI, thông thường model đang sử dụng chúng làm thông tin đầu vào, chứ không phải tự huấn luyện lại để ghi nhớ toàn bộ dự án.

Ngoài ra, kết quả AI có thể khác nhau giữa những lần chạy. Vì vậy, em muốn kết hợp AI với những công cụ có tính xác định hơn như compiler, test, static analysis và script.

Em cho rằng hiểu các giới hạn này giúp developer biết cách giao việc phù hợp. Những công việc cần suy luận có thể giao AI, còn những công việc cần kết quả chính xác và có quy tắc rõ nên được kiểm tra hoặc thực hiện bằng hệ thống xác định.

Đó là lý do em quan tâm đến Context Engineering, Tool Calling, Evaluation và Feedback Loop khi sử dụng AI trong phát triển phần mềm.

Mental model cần nhớ

| Model | Hệ thống hỗ trợ model |
| --- | --- |
| Có khả năng suy luận | Có công cụ để tìm thông tin |
| Sinh kết quả có tính xác suất | Có test để kiểm chứng |
| Context giới hạn | Có tài liệu và memory để duy trì trạng thái |
| Có thể mắc lỗi | Có feedback để điều chỉnh |
| Không mặc định có quyền | Có cơ chế authorization để kiểm soát |

#### Điểm sáng cần thể hiện

Bạn không cần giải thích công thức Attention hoặc kiến trúc Neural Network. Giá trị nằm ở khả năng liên hệ những đặc tính của LLM với vấn đề thực tế khi sử dụng AI coding.

Ví dụ, bạn hiểu vì sao cần lưu Spec vào file, vì sao không nên nhồi toàn bộ repository vào context và vì sao AI cần truy cập compiler hoặc test.

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Tại sao AI Hallucination? | Quá trình sinh kết quả không mặc định có cơ chế đảm bảo mọi thông tin đúng. Thiếu context hoặc nguồn đáng tin cũng làm tăng nguy cơ. |
| AI có học từ cuộc chat không? | Thông thường chat chỉ bổ sung context, không trực tiếp cập nhật trọng số model. |
| Token là gì? | Đơn vị dữ liệu model xử lý; có thể là từ, một phần từ hoặc ký hiệu. |
| Reasoning Model là gì? | Model được tối ưu cho việc giải quyết các bài toán cần suy luận nhiều bước. |
| RAG khác Fine-tuning? | RAG truy xuất kiến thức lúc xử lý; Fine-tuning điều chỉnh model hoặc adapter. |
| Tại sao cùng prompt có thể ra code khác nhau? | Quá trình sinh và lựa chọn token có thể mang tính ngẫu nhiên, ngoài ra context và môi trường thực thi cũng có thể thay đổi. |

Tư tưởng: AI có năng lực suy luận, nhưng độ tin cậy phải đến từ cơ chế kiểm chứng.

### Câu 10. Khi AI ngày càng giỏi viết code, giá trị của Software Engineer nằm ở đâu? Làm sao để không bị phụ thuộc vào AI?

#### Câu trả lời mẫu

Theo em, giá trị của Software Engineer không chỉ nằm ở việc viết code mà nằm ở khả năng giải quyết vấn đề bằng phần mềm.

Khi AI ngày càng giỏi implementation, chi phí để tạo ra code có thể giảm, nhưng những công việc như hiểu nghiệp vụ, xác định yêu cầu, thiết kế kiến trúc, đánh giá trade-off, quản lý rủi ro và chịu trách nhiệm về hệ thống vẫn rất quan trọng.

Em nghĩ vai trò của developer sẽ dịch chuyển theo hướng sử dụng AI như một nguồn lực thực thi. Developer cần biết phân tích bài toán, giao việc, cung cấp context, thiết kế workflow và kiểm chứng kết quả.

Tuy nhiên, để làm được điều đó, developer vẫn phải có nền tảng kỹ thuật tốt. Nếu không hiểu transaction, database, concurrency, networking hay distributed systems thì sẽ rất khó đánh giá những giải pháp AI đưa ra.

Bản thân em cũng từng gặp tình trạng sử dụng AI nhiều nhưng chưa thực sự hình dung được toàn bộ cách giải quyết task. Điều này khiến em nhận ra rằng tốc độ hoàn thành implementation không đồng nghĩa với việc năng lực của mình đang tăng tương ứng.

Vì vậy, khi sử dụng AI, em muốn duy trì khả năng tự giải thích luồng xử lý, lý do lựa chọn thiết kế, những failure scenario và cách kiểm chứng kết quả. Nếu AI đề xuất một giải pháp mà em chưa hiểu, em cần tìm hiểu trước khi chấp nhận những thay đổi quan trọng.

Em không đặt mục tiêu tự viết từng dòng code mà đặt mục tiêu làm chủ những phần hệ thống mình chịu trách nhiệm. Em có thể giao implementation cho AI, nhưng không giao toàn bộ tư duy, quyết định kỹ thuật và trách nhiệm cho AI.

Về lâu dài, em muốn trở thành một Software Engineer vừa có nền tảng backend vững, vừa biết tận dụng AI để tăng phạm vi và tốc độ giải quyết vấn đề, đồng thời có khả năng cải thiện phương pháp làm việc cho bản thân và team.

**Năm mức độ đọc hiểu code**

| Mức độ | Khả năng |
| --- | --- |
| Level 1 — Syntax Understanding | Hiểu từng dòng code làm gì. |
| Level 2 — Function Understanding | Hiểu trách nhiệm, input và output của method. |
| Level 3 — Flow Understanding | Hiểu toàn bộ luồng nghiệp vụ. |
| Level 4 — System Understanding | Hiểu dependency, transaction, concurrency và failure scenario. |
| Level 5 — Critical Understanding | Phản biện, đánh giá trade-off và thay đổi thiết kế. |

Khung tự đánh giá tham khảo, không phải tiêu chuẩn phân cấp developer.

Không cần ghi nhớ từng dòng code trong toàn bộ repository. Nhưng đối với những luồng mình chịu trách nhiệm, nên hướng tới khả năng hiểu cấp hệ thống và có thể phản biện.

#### Điểm sáng cần thể hiện

Thể hiện Ownership (tinh thần làm chủ), Critical Thinking (tư duy phản biện), Adaptability (khả năng thích nghi) và Continuous Learning (khả năng học hỏi liên tục).

Đây là những năng lực có giá trị lâu dài dù công cụ AI thay đổi.

#### Các hướng hỏi sâu

| CTO hỏi tiếp | Hướng trả lời |
| --- | --- |
| Không có AI thì em có làm được việc không? | Trình bày trung thực năng lực hiện tại. AI giúp tăng tốc, nhưng em vẫn cần tự đọc code, debug và hiểu nền tảng. |
| Developer còn cần học Java Core không? | Có. Kiến thức nền tảng giúp hiểu, đánh giá và kiểm chứng giải pháp AI đưa ra. |
| Làm sao học khi AI đã có thể trả lời mọi thứ? | Dùng AI để giải thích, tạo ví dụ, đặt câu hỏi và phản biện; sau đó tự áp dụng và kiểm tra khả năng hiểu. |
| AI có thay thế hoàn toàn developer không? | Khả năng tự động hóa sẽ tăng, nhưng phạm vi thay thế phụ thuộc công việc, hệ thống, độ tin cậy và trách nhiệm cần thiết. |

Tư tưởng: AI should amplify your capability, not replace your understanding — AI nên khuếch đại năng lực chứ không thay thế sự hiểu biết của developer.

## PHẦN III. TƯ DUY VÀ KHẢ NĂNG VẬN DỤNG THỰC TẾ

### 1. Phân biệt tư duy sử dụng AI của Junior và Middle

Middle không nhất thiết phải biết nhiều công cụ hay thuật ngữ AI hơn Junior. Điểm khác biệt quan trọng nằm ở khả năng tự chủ, phân tích vấn đề, đưa ra quyết định và chịu trách nhiệm về kết quả.

| Năng lực | Tư duy Junior | Tư duy Middle |
| --- | --- | --- |
| Nhận task | Tìm cách implementation | Hiểu vấn đề và phân tích ảnh hưởng |
| Giao việc | Viết prompt rõ ràng | Đặc tả mục tiêu, ràng buộc và tiêu chí nghiệm thu |
| Context | Cung cấp file liên quan | Quản lý context có hệ thống và khả năng tái sử dụng |
| Model | Biết chọn model | Cân nhắc năng lực, chi phí, rủi ro |
| Debug | Yêu cầu AI sửa lỗi | Phân tích root cause dựa trên bằng chứng |
| Testing | Biết chạy test | Biết thiết kế chiến lược kiểm chứng |
| Agent | Biết sử dụng agent | Biết giao việc, phân quyền và điều phối |
| Workflow | Sử dụng workflow | Có khả năng cải tiến workflow |
| Productivity | Hoàn thành task nhanh | Tối ưu tổng thời gian và chất lượng |
| Ownership | Hoàn thành công việc được giao | Làm chủ kết quả và chủ động cải tiến |
| Team | Tối ưu năng suất cá nhân | Có khả năng tạo giá trị tái sử dụng cho team |

Đây là cách phân biệt tham khảo. Việc biết các kỹ thuật AI nâng cao không tự động chứng minh năng lực Middle nếu chưa thể áp dụng chúng vào công việc.

### 2. Tình huống: AI liên tục sửa code không đúng ý

CTO: Giả sử em giao một task cho AI nhưng sau năm lần chỉnh sửa nó vẫn không làm đúng. Em sẽ làm gì?

#### Trả lời mẫu

Em sẽ dừng vòng lặp sửa code và quay lại xác định nguyên nhân. Em cần kiểm tra AI có hiểu đúng requirement không, context có đầy đủ không, thiết kế đã được thống nhất chưa và có expected result rõ ràng để kiểm chứng hay không.

Nếu requirement sai thì em sửa Spec. Nếu thiếu context thì bổ sung thông tin. Nếu task quá phức tạp thì chia nhỏ. Nếu model không đủ khả năng suy luận dù thông tin đã đầy đủ thì mới cân nhắc đổi model.

Em không muốn tiếp tục tiêu tốn token và thời gian cho một phương pháp không có tiến triển.

Điểm sáng: Biết debug cả quy trình sử dụng AI, thay vì chỉ biết debug phần mềm.

### 3. Tình huống: Được giao một codebase lớn chưa từng tiếp xúc

CTO: Nếu được giao một dự án có hàng chục microservice, em sẽ sử dụng AI để tiếp cận như thế nào?

#### Trả lời mẫu

Em sẽ không yêu cầu AI đọc toàn bộ repository ngay từ đầu vì rất khó quản lý context và xác định thông tin quan trọng.

Trước tiên, em muốn hiểu hệ thống giải quyết bài toán nghiệp vụ gì, các service chính có trách nhiệm gì và chúng giao tiếp với nhau như thế nào. Em sử dụng README, architecture documentation, API Contract và cấu hình để xây dựng bức tranh tổng quan.

Sau đó, với từng task, em dùng AI truy vết luồng từ entry point đến những service, database hoặc message queue liên quan. Em yêu cầu AI chỉ ra source code làm căn cứ thay vì chỉ đưa ra mô tả chung.

Những kiến thức có thể tái sử dụng sẽ được lưu lại trong tài liệu hoặc Steering. Những thông tin chuyên biệt chỉ được nạp khi thực hiện task tương ứng.

Mục tiêu của em không phải hiểu mọi dòng code, mà hiểu kiến trúc tổng thể và đủ sâu những luồng nghiệp vụ mình chịu trách nhiệm.

Điểm sáng: Có phương pháp onboarding codebase, biết xây dựng kiến thức từ tổng quan đến chi tiết.

### 4. Tình huống: Muốn AI tự kiểm thử một luồng backend

CTO: Nếu muốn AI tự thực hiện manual test hoặc integration test một chức năng backend, em cần chuẩn bị những gì?

#### Trả lời mẫu

Em cần cung cấp cho agent khả năng chạy môi trường, chuẩn bị dữ liệu test, gọi API và kiểm chứng kết quả.

Ví dụ, có thể sử dụng Docker Compose để khởi chạy database, Kafka và Redis. Sau đó sử dụng seed script hoặc fixture để tạo dữ liệu phù hợp với từng test case.

Agent có thể dùng terminal hoặc tool để gọi API, kiểm tra HTTP response, truy vấn database test và đọc log.

Điều quan trọng là em phải xác định precondition, tức trạng thái dữ liệu trước khi test, và expected result sau khi thực hiện hành động. Nếu không có hai thông tin đó, AI khó xác định luồng nghiệp vụ có thực sự đúng không.

Nếu đây là công việc lặp lại thường xuyên, em sẽ chuẩn hóa thành script, Skill hoặc Workflow để tái sử dụng. Em chỉ xây dựng MCP khi cần cung cấp một giao diện công cụ chuẩn mà những công cụ sẵn có chưa đáp ứng tốt.

Ví dụ: Kiểm thử background job chốt lời

| Test case | Điều kiện | Kết quả mong muốn |
| --- | --- | --- |
| Đủ điều kiện | Giá đạt ngưỡng chốt lời | Thực hiện xử lý chốt lời |
| Chưa đủ điều kiện | Giá chưa đạt ngưỡng | Không thực hiện |
| Xử lý trùng | Job nhận lại cùng đối tượng | Không tạo tác dụng phụ trùng lặp |
| Lỗi dependency | Service bên ngoài thất bại | Xử lý theo chính sách lỗi |
| Trạng thái không hợp lệ | Sản phẩm không còn đủ điều kiện | Bỏ qua hoặc xử lý theo quy định |

Đây là test scenario minh họa. Điều kiện chính xác của job đầu tư cần dựa trên business rule và implementation thực tế.

Điểm sáng: Hiểu rằng khả năng tự động kiểm thử của AI phụ thuộc vào Testability (khả năng kiểm thử) của hệ thống.

### 5. Tình huống: Sử dụng nhiều agent để tăng tốc độ

CTO: Nếu được sử dụng năm agent cùng lúc, em sẽ tổ chức như thế nào?

#### Trả lời mẫu

Trước tiên, em cần phân tích dependency giữa các task để xác định công việc nào có thể thực hiện song song.

Ví dụ, trong giai đoạn phân tích, có thể giao một agent tìm hiểu luồng nghiệp vụ, một agent tìm hiểu database và một agent review ảnh hưởng đến các API hiện tại. Các công việc đọc và phân tích này có thể độc lập tương đối với nhau.

Tuy nhiên, ở giai đoạn implementation, em không muốn nhiều agent đồng thời sửa cùng một file. Em sẽ xác định phạm vi của từng agent, sử dụng Git Worktree hoặc workspace riêng khi phù hợp và thực hiện tuần tự những task có dependency.

Sau khi các agent hoàn thành, cần tích hợp kết quả, chạy integration test và review trước khi merge.

Em chỉ sử dụng nhiều agent nếu lợi ích về thời gian và chuyên môn hóa lớn hơn chi phí điều phối, context và review.

**Trình tự điều phối:**

1. Orchestrator phân công phân tích nghiệp vụ, database và API.
2. Tổng hợp kết quả và thống nhất design.
3. Triển khai theo dependency.
4. Thực hiện integration test và human review.

Điểm sáng: Hiểu concurrency, dependency, isolation và coordination cost trong việc điều phối agent.

### 6. Tình huống: AI coding nhanh nhưng developer mất nhiều thời gian review

CTO: AI viết code trong 10 phút nhưng developer mất hai tiếng để review, em có nghĩ AI đã giúp tăng năng suất không?

#### Trả lời mẫu

Em chưa thể kết luận nếu chưa biết thời gian hoàn thành task tương đương khi không sử dụng AI.

Theo em, cần đo toàn bộ Lead Time, bao gồm phân tích, implementation, review, testing và rework, đồng thời so sánh chất lượng đầu ra.

Nếu AI sinh quá nhiều code hoặc thực hiện những thay đổi ngoài phạm vi, việc review sẽ trở thành bottleneck, tức điểm nghẽn của quy trình.

Để cải thiện, em có thể giới hạn scope, chia task nhỏ hơn, thống nhất design trước khi code và tăng khả năng kiểm chứng tự động. Em cũng muốn agent báo cáo rõ những file đã thay đổi, lý do thay đổi và kết quả test để developer dễ review hơn.

Mục tiêu không phải tối ưu riêng tốc độ implementation mà tối ưu hiệu quả toàn bộ quy trình.

Điểm sáng: Có tư duy System Thinking (tư duy hệ thống), nhận ra rằng tối ưu một công đoạn chưa chắc tối ưu toàn bộ hệ thống.

### 7. Tình huống: AI tạo ra một giải pháp mình chưa hiểu

CTO: Nếu AI đưa ra một giải pháp mà em chưa hiểu nhưng toàn bộ test đều pass, em có chấp nhận không?

#### Trả lời mẫu

Em sẽ chưa chấp nhận ngay, đặc biệt nếu đó là logic quan trọng.

Em cần hiểu giải pháp đang xử lý vấn đề gì, vì sao lựa chọn phương án đó, có những giả định nào và sẽ hoạt động thế nào trong các failure scenario.

Ví dụ, nếu AI sử dụng Redis distributed lock để xử lý một background job, em cần hiểu lý do cần lock, TTL, cách giải phóng lock, chuyện gì xảy ra khi process crash và liệu vẫn có nguy cơ xử lý trùng hay không.

Nếu chưa hiểu, em sẽ dùng AI để giải thích, tìm hiểu tài liệu hoặc kiểm tra bằng những test case bổ sung. Em không muốn chấp nhận code chỉ vì AI nói đó là best practice.

Với em, developer không nhất thiết phải tự viết mọi dòng code, nhưng phải đủ khả năng hiểu và kiểm soát những quyết định quan trọng trong phần hệ thống mình chịu trách nhiệm.

Điểm sáng: Không bị đánh lừa bởi cảm giác code đã chạy được. Biết liên hệ AI với kiến thức backend nền tảng.

## PHẦN IV. LIÊN HỆ KIẾN THỨC AI VỚI BACKEND ENGINEERING

CTO có thể bắt đầu từ câu hỏi AI rồi chuyển sang kiểm tra kiến thức backend của bạn. Do đó, nên sử dụng những ví dụ mà bạn có nền tảng kỹ thuật để giải thích tiếp.

### 1. Những chủ đề backend nên dùng làm điểm gợi mở

| Chủ đề | Kiến thức cần nắm | Liên hệ AI coding |
| --- | --- | --- |
| Kafka | Consumer Group, Partition, Offset, Commit, Retry | Review khả năng mất hoặc xử lý trùng message |
| RabbitMQ | Exchange, Queue, Ack, Nack, DLX | Kiểm tra failure scenario |
| Redis | Cache, TTL, Lock, cấu trúc dữ liệu | Phân tích tính nhất quán và concurrency |
| Transaction | ACID, Rollback, Isolation | Kiểm chứng logic cập nhật dữ liệu |
| REST/gRPC | API Contract, JSON, Protobuf | Kiểm tra khả năng tương thích |
| Concurrency | Race Condition, Thread Safety, Deadlock | Review code xử lý đồng thời |
| Spring Boot | DI, IoC, Transaction Proxy, Async | Kiểm tra implementation theo framework |
| Database | Index, Schema, Migration | Review SQL, hiệu năng và migration |
| Testing | Unit, Integration, Regression | Xây dựng feedback loop cho AI |
| Git | Diff, Branch, Worktree, Revert | Kiểm soát thay đổi và nhiều agent |

### 2. Ví dụ kiến thức nền tảng giúp kiểm chứng AI

#### Kafka Consumer và Idempotency

Giả sử consumer nhận message yêu cầu cập nhật database:

1. Consumer xử lý nghiệp vụ và commit database thành công.
2. Consumer gặp sự cố trước khi commit offset.
3. Sau khi khởi động lại, consumer có thể nhận lại message.

Nếu AI chỉ triển khai database update và commit offset mà không xem xét trường hợp crash giữa hai thao tác thì consumer có thể tạo tác dụng phụ trùng lặp.

Developer cần hiểu At-least-once Delivery (có thể giao message nhiều lần), Idempotency (thực hiện lặp lại không tạo tác dụng phụ ngoài mong muốn), transaction và failure scenario để đánh giá implementation.

Đây là một ví dụ rất tốt để giải thích tại sao kiến thức backend vẫn quan trọng trong thời đại AI.
#### Redis Cache

AI đề xuất sử dụng Redis để tăng hiệu năng API.

Developer cần đặt ra các câu hỏi: Nguồn dữ liệu chuẩn nằm ở đâu? Cache được cập nhật khi nào? TTL bao nhiêu là phù hợp? Chuyện gì xảy ra nếu database cập nhật thành công nhưng cache update thất bại? Có nguy cơ đọc dữ liệu cũ không?

AI có thể đề xuất cache rất nhanh. Nhưng lựa chọn chiến lược cache phải dựa trên yêu cầu về consistency (tính nhất quán), latency (độ trễ) và nghiệp vụ.
#### Transaction

AI bổ sung @Transactional vào một method Spring Boot.

Developer vẫn cần hiểu transaction boundary, Spring Proxy, rollback behavior, exception và trường hợp gọi method nội bộ trong cùng class.

Không nên kết luận transaction hoạt động đúng chỉ vì annotation đã xuất hiện trong code.

#### Bài học chung

Kiến thức nền tảng không chỉ phục vụ việc viết code. Nó còn phục vụ việc đánh giá những giải pháp mà AI tạo ra.

## Tài liệu liên quan

- [Kafka Consumer](../knowledge/backend/messaging/kafka-consumer.md)
- [Cách chuẩn bị câu chuyện và ôn tập](chuan-bi-phong-van-ai.md)

Nguồn: tài liệu do người dùng cung cấp trong cuộc trò chuyện.
