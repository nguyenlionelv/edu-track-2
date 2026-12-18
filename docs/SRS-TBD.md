# Giả định nghiệp vụ và thông số cần xác nhận

Tài liệu bổ sung cho [SRS của EduTrack](./SRS.md).

| ID | Vấn đề | Đường cơ sở / việc cần chốt |
| --- | --- | --- |
| TBD-01 | Quyền sửa/xóa tài nguyên chung | Đề xuất chỉ chủ sở hữu sửa/xóa gốc. Chốt quyền Org Admin, đồng biên tập, chuyển quyền khi GV rời tổ chức. |
| TBD-02 | Xóa, khôi phục và tên thư mục | Đề xuất xác nhận xóa thư mục không rỗng, tránh ghi đè tên trùng, giữ dữ liệu lịch sử. Chốt thùng rác/soft-delete, thời gian giữ và xử lý từng loại tài nguyên. |
| TBD-03 | Bài đã giao, làm lại và điểm | Đề xuất snapshot cố định. Cần chốt chính sách công bố phiên bản mới, gia hạn, tự nộp quá hạn và chọn điểm khi làm nhiều lần. |
| TBD-04 | Cấu trúc/chấm câu hỏi đặc thù | Chốt biến thể trắc nghiệm nhiều đáp án, cụm đúng/sai, trả lời ngắn, dung sai, điểm thành phần, rubric và yêu cầu môn học. |
| TBD-05 | Định dạng tài liệu | Chốt phạm vi định dạng ảnh, bảng/công thức, export template, giới hạn file/số trang, kích thước câu hỏi và tiêu chí OCR/Parsing. |
| TBD-06 | AI Provider & BYOK | Chốt model/provider, cấu hình phù hợp, timeout/retry, quota, cơ chế tính chi phí, chính sách lưu dữ liệu của provider và cách chuyển từ key MVP sang BYOK. |
| TBD-07 | Hiệu năng và năng lực | Chốt tải đồng thời, quy mô lớp/Workspace, thời gian P95, dung lượng lưu và SLA sau khi đo thử. |
| TBD-08 | Chất lượng AI | Xây dựng tập đề chuẩn, tiêu chí đúng nội dung/đáp án, tỷ lệ cần sửa và độ đáp ứng ma trận. Đặt ngưỡng nghiệm thu sau benchmark. |
| TBD-09 | Khôi phục và tương thích | Chốt chu kỳ backup, RPO/RTO, phiên bản trình duyệt, thiết bị và khả năng xem công thức/tài liệu. |
| TBD-10 | Dữ liệu và thương mại hóa | Chốt thời gian lưu, xóa dữ liệu, quyền chia sẻ tài liệu, chính sách riêng tư với HSSV, dịch vụ video, gói SaaS và thanh toán (sau MVP). |
