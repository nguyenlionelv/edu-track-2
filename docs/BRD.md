# EduTrack — Business Requirements Document (BRD)

| Thông tin | Giá trị |
| --- | --- |
| Dự án | EduTrack |
| Phiên bản | 1.0 — Baseline yêu cầu nghiệp vụ |
| Ngày | 18/12/2026 |
| Trạng thái | Tổng hợp từ các yêu cầu và quyết định đã chốt. Các quy tắc bổ sung được đánh dấu đề xuất |
| Tài liệu liên quan | [SRS.md](./SRS.md) |

## 1. Bối cảnh và vấn đề nghiệp vụ

Các nền tảng kiểm tra trực tuyến và Learning Management System (LMS) hiện nay đã hỗ trợ giáo viên giao bài, tổ chức kiểm tra và quản lý kết quả. Tuy nhiên, khi giáo viên đã có đề mẫu, tài liệu ôn tập hoặc ngân hàng câu hỏi dưới nhiều định dạng (Word, PDF, ảnh scan...), việc đưa chúng vào hệ thống thường đòi hỏi chuyển đổi định dạng và nhập liệu thủ công.

Câu hỏi, đáp án, công thức toán học, hình minh họa và cấu trúc đề có thể được biểu diễn khác nhau giữa các tài liệu. Quá trình nhập lại gây tốn thời gian, khó tái sử dụng tài nguyên và phát sinh sai sót. Bên cạnh đó, việc xây dựng các đề mới tương đương với đề mẫu hoặc đáp ứng một ma trận đề cũng cần nhiều công sức.

EduTrack được xây dựng nhằm giải quyết những vấn đề này, đồng thời cung cấp các chức năng cần thiết để giáo viên phân phối tài liệu ôn tập, tổ chức kiểm tra và đánh giá học sinh, sinh viên (HSSV).

## 2. Tầm nhìn và định vị sản phẩm

**EduTrack là một AI-powered Assessment Management System — nền tảng quản lý kiểm tra và đánh giá học tập tích hợp AI.**

Hai năng lực khác biệt cốt lõi:

1. **Document Standardization:** Trích xuất, chuẩn hóa và số hóa câu hỏi, đáp án và đề kiểm tra từ tài liệu có sẵn, đồng thời cho phép giáo viên kiểm tra kết quả trước khi sử dụng.
2. **AI-assisted Exam & Question Generation:** Hỗ trợ xây dựng đề kiểm tra mới từ đề mẫu, ngân hàng câu hỏi, tài liệu học tập và các yêu cầu của giáo viên.

EduTrack hỗ trợ tài liệu học tập vì đây là phần cần thiết của quy trình học, ôn tập, luyện tập, kiểm tra và đánh giá. Sản phẩm không hướng đến thay thế toàn bộ LMS hoặc hệ thống quản trị trường học.

## 3. Đối tượng và các bên liên quan (Stakeholders)

| Đối tượng | Nhu cầu / trách nhiệm |
| --- | --- |
| Giáo viên (Teacher) | Upload và chuẩn hóa đề, quản lý ngân hàng đề/câu hỏi, xây dựng đề mới và quản lý lớp, tài liệu, giao bài và chấm điểm. |
| Học sinh, sinh viên (Student) | Truy cập các lớp đang học, tài liệu và bài ôn tập, làm bài kiểm tra và xem kết quả theo quyền được cấp. |
| Quản trị viên tổ chức (Organization Admin) | Quản lý giáo viên, HSSV, lớp học, phân công, cấu hình và kết nối AI của tổ chức. |
| Chủ Workspace cá nhân (Teacher/Owner) | Vừa làm giáo viên vừa thực hiện các quyền quản trị đối với Workspace của mình. |
| Quản trị viên nền tảng (System Admin) | Vận hành và quản trị nền tảng SaaS EduTrack và không mặc nhiên có quyền tham gia lớp hoặc duyệt nội dung giáo viên. |
| Nhà cung cấp AI (AI Provider) | Cung cấp dịch vụ AI theo thông tin xác thực và điều kiện sử dụng tương ứng. |

Đối tượng trọng tâm ở MVP là giáo viên và HSSV của họ. Giáo viên phổ thông là nhóm sử dụng ban đầu. Sản phẩm vẫn cho phép áp dụng cho các môi trường giáo dục khác.

## 4. Business Requirements

| ID | Yêu cầu nghiệp vụ | Giá trị / kết quả mong muốn |
| --- | --- | --- |
| BR-01 | Giảm thời gian và công sức nhập liệu câu hỏi từ tài liệu có sẵn. | Giáo viên không phải nhập lại từng câu khi chuyển một đề có sẵn lên hệ thống, qua đó giảm thao tác thủ công. |
| BR-02 | Chuẩn hóa, số hóa và nâng cao khả năng tái sử dụng đề thi, câu hỏi. | Tài nguyên có cấu trúc nhất quán, dễ tìm kiếm, phân loại, chia sẻ nội bộ và sử dụng trong đề mới. |
| BR-03 | Hỗ trợ giáo viên xây dựng đề kiểm tra mới bằng AI. | Có thể tạo câu hỏi, đáp án, lời giải hoặc đề tương tự, theo nội dung và cấu trúc giáo viên yêu cầu. |
| BR-04 | Đơn giản hóa quy trình giao bài, tổ chức kiểm tra và chấm điểm. | Giáo viên có thể quản lý việc kiểm tra từ lúc tạo đề đến khi công bố kết quả trên cùng hệ thống. |
| BR-05 | Hỗ trợ phân phối tài liệu học tập, tài liệu ôn tập và video hướng dẫn. | HSSV truy cập tài nguyên gắn với lớp và nội dung đang học. Video được triển khai sau MVP. |
| BR-06 | Hỗ trợ giáo viên theo dõi, phân tích và đánh giá kết quả học tập. | Có dữ liệu kết quả phục vụ phát hiện nội dung học sinh chưa nắm vững và điều chỉnh hoạt động dạy học. |
| BR-07 | Hỗ trợ triển khai cho giáo viên cá nhân và các tổ chức giáo dục trên mô hình SaaS. | Tài nguyên, thành viên, quyền truy cập và cấu hình AI được quản lý theo Workspace. Mở rộng cho nhiều đơn vị. |

## 5. Phạm vi nghiệp vụ

### 5.1. Trong phạm vi sản phẩm

- Tài khoản, xác thực và phân quyền.
- Quản lý Workspace, thành viên, lớp học.
- Chuẩn hóa đề và câu hỏi từ tài liệu có sẵn.
- Ngân hàng đề thi và ngân hàng câu hỏi của từng giáo viên.
- Truy cập và tái sử dụng tài nguyên của giáo viên khác trong cùng tổ chức.
- Quản lý tài liệu theo cây thư mục tùy chỉnh.
- Tạo đề thủ công, lấy câu hỏi có sẵn và sinh đề/câu hỏi bằng AI.
- Phân phối tài liệu học tập, tài liệu ôn tập và video hướng dẫn.
- Giao bài, làm bài, nộp bài, chấm điểm và công bố kết quả.
- Thống kê kết quả học tập và thông báo.
- Cấu hình AI theo mô hình Bring Your Own Key (BYOK).
- Quản trị nền tảng SaaS và khả năng thương mại hóa trong các giai đoạn sau.

### 5.2. Ngoài phạm vi hiện tại

- Thay thế toàn bộ LMS hoặc hệ thống quản trị đào tạo.
- Quản lý thời khóa biểu, điểm danh, học phí, hồ sơ hành chính của trường.
- Lớp học trực tuyến qua hội nghị video và diễn đàn thảo luận chuyên biệt.
- Giám sát thi bằng webcam, nhận diện hành vi gian lận nâng cao.
- Huấn luyện mô hình AI riêng như một yêu cầu bắt buộc.

Các chức năng này không nằm trong phạm vi đã xác định và có thể được đánh giá lại qua yêu cầu thay đổi riêng.

## 6. Mô hình tổ chức và quyền sở hữu tài nguyên

### 6.1. Workspace

EduTrack thống nhất hai loại môi trường hoạt động dưới khái niệm Workspace:

| Loại | Thành viên | Đặc điểm |
| --- | --- | --- |
| Organization Workspace | Organization Admin, Teacher, Student | Nhiều giáo viên. Mỗi giáo viên có ngân hàng tài nguyên riêng và được truy cập ngân hàng của giáo viên khác trong cùng tổ chức. |
| Personal Workspace | Teacher (kiêm Owner/Admin), Student | Chủ Workspace là giáo viên và thực hiện cả chức năng giảng dạy và quản trị Workspace. |

Người dùng có thể có vai trò khác nhau tùy Workspace (đề xuất quy tắc nghiệp vụ). Quyền truy cập phải được xét trong Workspace tương ứng, không chỉ dựa trên vai trò toàn cục.

### 6.2. Quyết định nghiệp vụ đã chốt

| ID | Quyết định | Ý nghĩa |
| --- | --- | --- |
| DEC-01 | Ngân hàng đề và ngân hàng câu hỏi thuộc từng giáo viên trong tổ chức. Giáo viên cùng tổ chức có thể truy cập lẫn nhau. | Không gộp toàn bộ tài nguyên thành một ngân hàng vô chủ mà vẫn duy trì nguồn và quyền sở hữu. |
| DEC-02 | Đề thi và câu hỏi trong ngân hàng là độc lập. | Khi đưa câu hỏi vào đề, hoặc trích câu hỏi từ đề vào ngân hàng, tạo bản sao độc lập để giáo viên có thể chỉnh nội dung, đáp án hay điểm mà không làm thay đổi bản nguồn. |
| DEC-03 | Mô hình AI chính thức là BYOK. | Workspace tự cấu hình khóa API của nhà cung cấp. MVP dùng API Key của chủ dự án để thử nghiệm, không yêu cầu người dùng tự cung cấp key. |
| DEC-04 | Cây danh mục tùy chỉnh tương tự hệ thống file/folder máy tính. | Không ép cứng cấp môn → chương → bài → mục. Giáo viên tự đặt tên, tạo, đổi tên, di chuyển và xóa thư mục/tài nguyên. |
| DEC-05 | Video không thuộc MVP. | Tài liệu và bộ ôn tập vẫn thuộc MVP. Các chức năng video được giữ trong phạm vi dài hạn nhưng hoãn triển khai. |

### 6.3. Các quy tắc nghiệp vụ bổ sung (đề xuất)

Các quy tắc dưới đây cụ thể hóa các quyết định đã chốt để có thể thiết kế và kiểm thử. Những nội dung chưa được xác nhận không được xem là một quyết định mới của người dùng.

| ID | Quy tắc |
| --- | --- |
| RULE-01 | Mỗi tài nguyên có một Workspace và chủ sở hữu. Không được truy cập tài nguyên của Workspace khác khi chưa có quyền. |
| RULE-02 | Trong cùng tổ chức, giáo viên được xem và sao chép/tái sử dụng đề, câu hỏi của nhau. Mặc định chỉ chủ sở hữu được sửa/xóa bản gốc. Quyền quản trị, đồng biên tập hoặc hạn chế hiển thị cần được chốt riêng. |
| RULE-03 | Khi sao chép đề/câu hỏi, bản sao thuộc người tạo, có nội dung độc lập với nguồn. Có thể lưu thông tin truy xuất nguồn mà không tạo phụ thuộc cập nhật nội dung vào bản gốc. |
| RULE-04 | Một bài kiểm tra đã giao giữ bản nội dung và đáp án tại thời điểm công bố. Sửa đề gốc không làm thay đổi bài kiểm tra hoặc kết quả đã ghi nhận. Muốn đổi nội dung sau khi giao cần quy trình tạo/công bố phiên bản khác. |
| RULE-05 | HSSV chỉ xem tài nguyên lớp được giáo viên công bố và bài kiểm tra được giao và không có quyền duyệt ngân hàng đề/câu hỏi nội bộ của giáo viên (đặc biệt là đáp án chưa công bố). |
| RULE-06 | Nội dung trích xuất và nội dung do AI sinh phải có bước giáo viên kiểm tra/xác nhận trước khi sử dụng chính thức. AI hỗ trợ chấm tự luận, nhưng giáo viên có quyền quyết định điểm cuối cùng. |
| RULE-07 | Thư mục có thể chứa thư mục con hoặc tài nguyên được phép. Không tạo vòng lặp khi di chuyển. Việc xóa thư mục có nội dung cần cảnh báo/xác nhận, không làm hỏng bài đã giao hoặc dữ liệu kết quả. |
| RULE-08 | API Key của MVP là cấu hình thử nghiệm phía máy chủ, không lưu trong mã nguồn, tài liệu, frontend hoặc gửi đến HSSV. Khi chuyển sang BYOK, key của Workspace chỉ được sử dụng trong phạm vi Workspace đó. |
| RULE-09 | Giáo viên kiểm soát thời điểm hiển thị điểm, đáp án, lời giải và tài liệu. Nộp bài không đồng nghĩa với được xem ngay toàn bộ kết quả. |

## 7. Quy trình nghiệp vụ chính

### 7.1. Nhập và chuẩn hóa đề có sẵn

1. Giáo viên upload đề hoặc bộ câu hỏi.
2. Hệ thống nhận diện định dạng, trích xuất nội dung và dùng OCR đối với nội dung ảnh/scan khi cần.
3. AI hỗ trợ chuẩn hóa câu hỏi, đáp án, lời giải và cấu trúc.
4. Giáo viên xem bản trích xuất, đối chiếu tài liệu gốc, chỉnh sửa và xác nhận.
5. Giáo viên chọn lưu thành đề thi, lưu những câu hỏi được chọn vào ngân hàng hoặc cả hai (các bản nội dung độc lập).
6. Tài nguyên được phân loại trong cây thư mục của ngân hàng tương ứng.

### 7.2. Xây dựng đề mới

Giáo viên có thể tạo đề hoàn toàn thủ công, chọn/sao chép câu hỏi từ ngân hàng của mình hoặc giáo viên cùng tổ chức, sinh đề tương tự đề mẫu hoặc sinh câu hỏi mới từ yêu cầu/tài liệu. Các phương thức có thể kết hợp. Giáo viên kiểm tra đề, xác nhận nội dung, lưu vào ngân hàng đề hoặc xuất ra định dạng cần thiết.

### 7.3. Học tập, giao bài và đánh giá

1. Giáo viên quản lý lớp và tổ chức nội dung theo cây thư mục.
2. Giáo viên công bố tài liệu hướng dẫn, bộ câu hỏi ôn tập và bài luyện tập (video thuộc giai đoạn sau MVP).
3. Giáo viên chọn đề, đặt điều kiện làm bài và công bố bài kiểm tra.
4. HSSV đủ quyền truy cập làm bài, lưu tiến độ và nộp bài.
5. Hệ thống tự động chấm phần khách quan. Giáo viên chấm thủ công hoặc dùng AI hỗ trợ phần tự luận.
6. Giáo viên kiểm duyệt/chỉnh điểm và công bố kết quả.
7. Giáo viên theo dõi kết quả. Báo cáo phân tích chuyên sâu được mở rộng sau MVP.

## 8. Phạm vi MVP và lộ trình

| Nhóm FR | Ưu tiên | Phạm vi MVP / mở rộng |
| --- | --- | --- |
| FR-01 — Authentication & Authorization | P0 | Đăng nhập, quản lý tài khoản cơ bản và phân quyền theo Workspace. |
| FR-02 — Workspace & Member Management | P0 | Hai loại Workspace, quản lý thành viên/cấu hình cơ bản. AI thử nghiệm bằng key chủ dự án. BYOK tự cấu hình, quản lý chi phí/hạn mức nâng cao: sau MVP. |
| FR-03 — Class Management | P0 | Lớp, thành viên, phân công giáo viên, cây nội dung tùy chỉnh. |
| FR-04 — Document Parsing & Standardization | P0 | Import PDF, DOCX, ảnh, trích xuất/chuẩn hóa, xem lại và lưu. Các trường hợp phức tạp cần cảnh báo và chỉnh thủ công. |
| FR-05 — Question Bank Management | P0 | CRUD, tìm kiếm, danh mục, chia sẻ nội bộ và sao chép độc lập và phát hiện trùng lặp đơn giản. Phát hiện trùng ngữ nghĩa nâng cao: sau MVP. |
| FR-06 — Exam Bank & Exam Management | P0 | Tạo, sao chép, quản lý, xem trước, xuất đề và bảo toàn nội dung đã giao. |
| FR-07 — AI Exam & Question Generation | P0 | Sinh đề theo mẫu, lấy câu hỏi từ ngân hàng, AI sinh câu hỏi từ yêu cầu/tài liệu. Giáo viên duyệt. |
| FR-08 — Learning Material Management | P0 (tài liệu) | Upload, quản lý, công bố và tải tài liệu/bộ ôn tập. Video (cả upload, đính kèm link, phát video): sau MVP. |
| FR-09 — Assessment Management | P0 | Giao bài, điều kiện làm bài, lưu tiến độ, nộp bài, lịch sử. |
| FR-10 — Grading & Evaluation | P0 | Chấm khách quan, chấm thủ công, AI hỗ trợ tự luận, duyệt và công bố điểm. |
| FR-11 — Learning Analytics | P1 | MVP có danh sách trạng thái và kết quả cơ bản. Phân tích và báo cáo chi tiết sau MVP. |
| FR-12 — Notification Management | P1 | Hệ thống thông báo/nhắc hạn chủ động sau MVP. Trạng thái bài giao vẫn được hiển thị trong lớp ở MVP. |
| FR-13 — SaaS Platform Management | P2 | MVP cần cấu hình vận hành tối thiểu. Giao diện quản trị nâng cao, gói dịch vụ, thanh toán và hạn mức SaaS sau MVP. |

P0 là ưu tiên dự kiến cho MVP, P1 là mở rộng chức năng và P2 là hoàn thiện nền tảng SaaS. Mức ưu tiên các chi tiết chưa được người dùng chốt là đề xuất, không phải cam kết tiến độ.

## 9. Tiêu chí thành công và nghiệm thu nghiệp vụ

| Yêu cầu | Tiêu chí xác nhận |
| --- | --- |
| BR-01 | Giáo viên có thể nhập tài liệu mẫu thay vì nhập lại từng câu. Đo thời gian hoàn thành cùng bộ đề với cách thủ công và số trường phải sửa. |
| BR-02 | Một tài liệu có thể được chuẩn hóa thành đề và câu hỏi có cấu trúc. Giáo viên cùng tổ chức có thể tái sử dụng. Sửa bản sao không ảnh hưởng nguồn. |
| BR-03 | Giáo viên sinh được đề/câu hỏi theo mẫu hoặc yêu cầu, kiểm tra và sửa trước khi lưu. So sánh với ma trận và kiểm tra độ đúng của đáp án. |
| BR-04 | Hoàn thành luồng từ tạo đề, giao bài, làm bài, nộp bài, chấm và công bố kết quả mà không cần chuyển sang hệ thống khác. |
| BR-05 | HSSV truy cập đúng tài liệu được công bố trong lớp (video chỉ đánh giá ở giai đoạn sau MVP). |
| BR-06 | Giáo viên xem được kết quả từng HSSV/bài giao ở MVP. Các báo cáo phân tích được nghiệm thu ở P1. |
| BR-07 | Tạo được Workspace cá nhân và tổ chức. Kiểm thử cách ly giữa Workspace, chia sẻ tài nguyên đúng nội bộ. BYOK được xác minh ở giai đoạn triển khai chính thức. |

Chỉ số đề nghị theo dõi: thời gian chuẩn hóa/biên tập, tỷ lệ trường được trích đúng, tỷ lệ câu hỏi cần sửa, mức độ đáp ứng ma trận đề, tỷ lệ thao tác giao/nộp bài thành công và độ hài lòng của giáo viên.

Chưa có dữ liệu khảo sát hay kết quả kiểm thử thực tế, vì vậy không áp đặt các ngưỡng phần trăm/giây tùy ý. Các mục tiêu định lượng cần được xác lập dựa trên tập đề thử nghiệm, hạ tầng và quy mô sử dụng thực tế trước khi nghiệm thu sản xuất.

## 10. Ràng buộc, rủi ro và vấn đề còn mở

| Rủi ro / vấn đề | Hướng xử lý |
| --- | --- |
| OCR sai, PDF nhiều cột, công thức hoặc hình ảnh phức tạp, thiếu đáp án | Cho phép đối chiếu tài liệu gốc, đánh dấu thiếu/không chắc chắn, sửa trước khi lưu/công bố. |
| AI sinh câu hỏi sai hoặc đáp án không nhất quán | Kiểm tra cấu trúc, yêu cầu giáo viên duyệt và không tự động công bố nội dung sinh. |
| AI provider lỗi, vượt hạn mức hoặc phát sinh chi phí | Xử lý lỗi minh bạch, giữ dữ liệu đã nhập để thử lại và tách hoạt động thủ công khỏi các phụ thuộc AI. |
| Lộ đề thi, đáp án, thông tin HSSV hoặc key AI | Phân quyền server-side, cách ly Workspace và bảo vệ bí mật và dữ liệu nhạy cảm. |
| Thay đổi nội dung nguồn ảnh hưởng bài đã giao | Dùng bản sao độc lập cho câu hỏi/đề và bản nội dung cố định của bài được giao. |
| Tài liệu nhiều định dạng, video đòi hỏi chi phí lưu trữ và xử lý | Ưu tiên tài liệu PDF, DOCX, ảnh. Không triển khai video ở MVP. |
| Phạm vi mở rộng quá lớn | Ưu tiên chuẩn hóa, sinh đề, giao bài và chấm điểm và giữ rõ phạm vi P0/P1/P2. |

Các điểm cần xác nhận tiếp:

- Quyền đồng biên tập, quyền xóa/quản trị tài nguyên của giáo viên khác, cách chuyển quyền khi giáo viên rời tổ chức.
- Quy tắc phát hiện trùng lặp, xử lý tên trùng và khôi phục thư mục/tài nguyên đã xóa.
- Chính sách ai có quyền quyết định các thay đổi cho bài đã giao, việc thi lại và cách tính điểm cuối cùng khi có nhiều lần làm bài.
- Danh sách môn, chuẩn mức độ nhận thức, rubric, loại câu hỏi đặc thù và độ phức tạp công thức/hình cần hỗ trợ.
- Giới hạn file, quy mô lớp, tải đồng thời, ngưỡng kiểm thử chất lượng AI, chi phí và chính sách lưu trữ dữ liệu.
- Nhà cung cấp AI, mô hình, cơ chế BYOK chi tiết, định dạng export cuối cùng, hạ tầng và thời điểm thương mại hóa.

## 11. Liên kết với SRS

BRD xác định **vì sao hệ thống được xây dựng, giá trị nghiệp vụ, phạm vi và quy tắc nghiệp vụ**. SRS đặc tả hành vi cụ thể của phần mềm qua 13 nhóm Functional Requirements và 10 Non-functional Requirements, cùng tiêu chí kiểm thử và truy vết về BR.

Khi thay đổi quyết định nghiệp vụ, cần cập nhật BRD và các yêu cầu/tiêu chí nghiệm thu liên quan trong SRS để duy trì tính nhất quán.
