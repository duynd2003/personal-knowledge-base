# Hướng dẫn cho Agent

## Mục đích

Duy trì repository này như một kho kiến thức cá nhân lâu dài, ưu tiên Markdown, dành cho Backend Developer đang học Backend Engineering, System Design, AI Engineering và Software Engineering. Repository là nguồn kiến thức chính, độc lập với lịch sử trò chuyện.

## Trước khi chỉnh sửa file

- Kiểm tra cấu trúc hiện có và tìm các ghi chú liên quan trước khi tạo ghi chú mới.
- Đọc tài liệu nguồn liên quan, phân biệt thông tin đã xác minh, ví dụ minh họa và trải nghiệm thực tế của người dùng.
- Ưu tiên cập nhật ghi chú hiện có, tập trung vào một chủ đề, thay vì tạo nội dung trùng lặp. Giữ nguyên ý nghĩa của các ghi chú gốc.
- Chỉ chỉnh sửa những file liên quan đến yêu cầu hiện tại.

## Quy trình tiếp nhận kiến thức

1. Đọc tài liệu hoặc các file được cung cấp trong `inbox/` và xác định chủ đề.
2. Tìm trong repository các nội dung liên quan, trùng lặp hoặc mâu thuẫn.
3. Quyết định nên cập nhật ghi chú hiện có nào và chỉ tạo ghi chú mới cho chủ đề thực sự mới.
4. Chuẩn hóa nội dung theo `templates/knowledge-note.md` khi phù hợp; bỏ những mục không liên quan với chủ đề đơn giản.
5. Thêm liên kết tương đối đến các ghi chú liên quan và cập nhật `INDEX.md` khi cần để dễ tìm kiếm hơn.
6. Kiểm tra liên kết, metadata, tính nhất quán và nguồn trích dẫn.
7. Giữ nguyên tài liệu gốc trong inbox, trừ khi người dùng cho phép xóa.
8. Báo cáo ngắn gọn các file đã thay đổi và những quyết định thiết kế đáng chú ý.

## Tiêu chuẩn biên soạn

- Ưu tiên dùng tiếng Việt trong nội dung và trao đổi; giữ nguyên tên thư mục, tên file và các thuật ngữ chuyên ngành cần thiết.

- Giải thích vấn đề trước, sau đó trình bày mô hình tư duy, cơ chế hoạt động và ứng dụng thực tế.
- Ưu tiên giải thích rõ ràng, súc tích, có ví dụ về backend; giải thích thuật ngữ chuyên ngành tiếng Anh bằng tiếng Việt khi hữu ích.
- Chỉ dùng Mermaid khi sơ đồ giúp người đọc hiểu rõ hơn và luôn giải thích sơ đồ.
- Không bịa đặt tài liệu tham khảo hoặc trải nghiệm của người dùng. Đánh dấu thông tin chưa được xác minh hoặc phụ thuộc phiên bản.
- Ưu tiên tài liệu chính thức khi có thể và thêm liên kết trực tiếp.
- Dùng tên file viết thường, các từ phân tách bằng dấu gạch ngang (`kebab-case`) và liên kết Markdown tương đối.
- Chỉ sử dụng các trạng thái học tập sau: `unexplored`, `learning`, `understood`, `practiced`, `mastered`. Chỉ thay đổi trạng thái dựa trên thông tin người dùng cung cấp hoặc kết quả đánh giá thực tế. Không khẳng định người dùng đã thành thạo nếu chưa có bằng chứng.

## Cấu trúc repository

- `inbox/`: tài liệu thô đang chờ xem xét; xem `inbox/README.md`.
- `knowledge/`: kiến thức bền vững, được nhóm theo lĩnh vực tổng quát.
- `interview/`: câu hỏi phỏng vấn và dàn ý trả lời.
- `practice/`: bài tập, ví dụ mã nguồn và dự án nhỏ.
- `experiences/`: bài học từ dự án thực tế do người dùng cung cấp.
- `roadmaps/`: kế hoạch học tập.
- `reviews/`: nội dung ôn tập bằng phương pháp chủ động hồi tưởng và theo dõi tiến độ.
- `templates/`: các mẫu ghi chú có thể tái sử dụng.
- `INDEX.md`: bản đồ để điều hướng các kiến thức quan trọng.

## An toàn và phạm vi

- Không xóa tài liệu thô trong inbox nếu chưa được cho phép rõ ràng.
- Không commit, push hoặc merge nếu chưa được yêu cầu.
- Không lưu thông tin xác thực, bí mật hoặc thông tin nội bộ công ty.
- Không bổ sung ứng dụng, cơ sở dữ liệu, vector database hoặc hạ tầng RAG nếu chưa có yêu cầu riêng.

