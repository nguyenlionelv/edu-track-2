# EduTrack — Software Requirements Specification (SRS)

| Thông tin | Giá trị |
| --- | --- |
| Dự án | EduTrack |
| Phiên bản | 1.0 — Baseline yêu cầu phần mềm |
| Ngày | 18/12/2026 |
| Trạng thái | Đặc tả ban đầu. Quy tắc triển khai bổ sung và ngưỡng chưa chốt được nêu rõ |
| Tài liệu nghiệp vụ | [BRD.md](./BRD.md) |

## 1. Giới thiệu

### 1.1. Mục đích

Tài liệu xác định các yêu cầu chức năng (Functional Requirements — FR), phi chức năng (Non-functional Requirements — NFR), quy tắc dữ liệu, quyền hạn, luồng xử lý và tiêu chí kiểm thử cho EduTrack. Tài liệu là cơ sở cho thiết kế kiến trúc, cơ sở dữ liệu, API, giao diện, triển khai và kiểm thử.

EduTrack là nền tảng quản lý kiểm tra và đánh giá học tập tích hợp AI, tập trung vào chuẩn hóa tài liệu đề thi có sẵn và hỗ trợ tạo đề/câu hỏi mới. EduTrack không phải một LMS toàn diện nhưng cung cấp tài liệu hướng dẫn, ôn tập và các chức năng tổ chức kiểm tra cần thiết.

### 1.2. Quy ước

- FR-01 đến FR-13: 13 nhóm yêu cầu chức năng đã xác định.
- Mỗi nhóm có các yêu cầu chi tiết theo mã FR-xx.yy. Một yêu cầu được đánh dấu theo giai đoạn:
  - **P0:** Phạm vi MVP đề xuất.
  - **P1:** Mở rộng sau MVP.
  - **P2:** Hoàn thiện nền tảng SaaS, thương mại hóa.
- NFR-01 đến NFR-10: 10 nhóm yêu cầu phi chức năng.
- BR-01 đến BR-07 và DEC-01 đến DEC-05 tham chiếu đến tài liệu BRD.
- Tiêu chí nghiệm thu kèm mỗi nhóm FR/NFR là điều kiện cần kiểm tra ở giai đoạn tương ứng, không phải tuyên bố đã kiểm thử.
- Quy tắc chi tiết chưa được người dùng xác nhận sử dụng đường cơ sở đề xuất tại mục 3. Ngưỡng định lượng và lựa chọn kỹ thuật chưa chốt được gom ở mục 10.

### 1.3. Thuật ngữ

| Thuật ngữ | Định nghĩa |
| --- | --- |
| Workspace | Không gian quản lý tài nguyên, thành viên và cấu hình riêng của cá nhân hoặc tổ chức. |
| Question Bank | Tập câu hỏi thuộc sở hữu của một giáo viên trong Workspace. |
| Exam Bank | Tập đề thi thuộc sở hữu của một giáo viên trong Workspace. |
| Exam | Đề thi/đề luyện tập có thể lưu, chỉnh sửa, sao chép hoặc xuất. |
| Assessment | Bài kiểm tra/luyện tập được giao, có nội dung đề cố định tại lúc công bố và cấu hình làm bài. |
| Attempt | Một lần HSSV thực hiện Assessment. |
| Rubric | Tiêu chí, thang điểm và hướng dẫn chấm cho câu hỏi tự luận. |
| BYOK | Bring Your Own Key — Workspace sử dụng API Key do chính cá nhân/tổ chức cung cấp. |
| Human-in-the-loop | Giáo viên kiểm tra, hiệu chỉnh và xác nhận kết quả do AI/trích xuất tạo ra. |
| Folder tree | Cây thư mục tùy chỉnh theo kiểu hệ thống file/folder, không quy định độ sâu theo môn/chương/bài. |

## 2. Mô tả hệ thống tổng thể

### 2.1. Tác nhân

| Tác nhân | Vai trò |
| --- | --- |
| System Admin | Vận hành nền tảng SaaS và quản lý Workspace, tài khoản và dịch vụ ở các giai đoạn phù hợp. |
| Organization Admin | Quản trị Workspace tổ chức, quản lý người dùng, lớp và cấu hình của tổ chức. |
| Teacher | Quản lý tài nguyên của mình, truy cập tài nguyên giáo viên khác trong cùng tổ chức, quản lý lớp, giao bài và chấm. |
| Teacher/Owner | Chủ Workspace cá nhân, có quyền Teacher đồng thời với quyền quản trị Workspace của mình. |
| Student | HSSV được tham gia lớp, truy cập nội dung đã công bố, làm bài và xem kết quả được phép. |
| AI Provider | Hệ thống ngoài cung cấp dịch vụ AI và được gọi thông qua thông tin xác thực thích hợp. |

Một người có thể có các vai trò khác nhau trong những Workspace khác nhau. Với Organization Admin đồng thời là giáo viên, quyền giảng dạy được cấp theo vai trò Teacher. Quyền quản trị không mặc nhiên cho phép sửa nội dung đề của người khác.

### 2.2. Mô hình quyền truy cập đề xuất

Các thao tác dưới đây được kiểm tra tại máy chủ, không chỉ tại giao diện. Ma trận triển khai này cụ thể hóa quyết định cho phép giáo viên trong cùng tổ chức truy cập ngân hàng của nhau. Quyền sửa/xóa chéo chưa được chốt và mặc định bị hạn chế.

| Hành động | Org Admin | Teacher | Teacher/Owner | Student |
| --- | --- | --- | --- | --- |
| Quản trị Workspace | Có | Không | Workspace cá nhân | Không |
| Quản lý thành viên toàn Workspace | Có | Không | Có | Không |
| Quản lý/cấu hình AI toàn Workspace | Có | Không | Có | Không |
| Phân công giáo viên, quản lý lớp toàn Workspace | Có | Không | Có | Không |
| Quản lý lớp/HSSV được phụ trách | Khi có quyền lớp | Có | Có | Không |
| Tạo, sửa, xóa ngân hàng đề/câu hỏi của mình | Nếu kiêm Teacher | Có | Có | Không |
| Xem và sao chép đề/câu hỏi của giáo viên khác trong cùng tổ chức | Nếu kiêm Teacher | Có | Không áp dụng | Không |
| Sửa/xóa đề/câu hỏi gốc của giáo viên khác | Không mặc định | Không mặc định | Không áp dụng | Không |
| Quản lý tài liệu, bài giao và điểm trong lớp phụ trách | Nếu có quyền lớp và quyền giảng dạy | Có | Có | Không |
| Xem tài liệu/bài giao đã công bố và được cấp quyền | Theo quyền lớp | Theo quyền lớp | Theo quyền lớp | Có |
| Làm bài và xem kết quả riêng theo cấu hình | Khi tham gia như Student | Khi tham gia như Student | Khi tham gia như Student | Có |

System Admin không mặc nhiên là Teacher/Student trong mọi Workspace. Thao tác quản trị cần quyền riêng và giới hạn theo mục đích vận hành.

### 2.3. Sơ đồ ngữ cảnh nghiệp vụ

```mermaid
flowchart LR
    A["Organization Admin / Owner"] --> W["EduTrack"]
    T["Teacher"] --> W
    S["Student"] --> W
    SA["System Admin"] --> W
    W --> P["AI Provider"]
    P --> W
    W --> T
    W --> S
```

EduTrack xử lý tài nguyên, lớp, đề/câu hỏi, bài giao, lần làm bài và điểm. AI Provider là phụ thuộc bên ngoài cho chuẩn hóa, sinh câu hỏi/đề và hỗ trợ chấm tự luận, không quyết định quyền truy cập và không lưu giữ API Key trên client.

## 3. Quy tắc xuyên suốt và quyết định nghiệp vụ

### 3.1. Các quyết định đã chốt

| Mã | Yêu cầu áp dụng | FR liên quan |
| --- | --- | --- |
| DEC-01 | Mỗi giáo viên có ngân hàng đề/câu hỏi riêng. Giáo viên cùng tổ chức truy cập được ngân hàng của nhau. | FR-02, FR-05, FR-06, FR-07 |
| DEC-02 | Đề và câu hỏi ngân hàng độc lập. Đưa vào đề, lấy từ đề hoặc sao chép giữa ngân hàng tạo bản nội dung độc lập, không đồng bộ nội dung tự động. | FR-04, FR-05, FR-06, FR-07 |
| DEC-03 | Chính thức dùng BYOK. MVP thử nghiệm bằng API Key của chủ dự án phía server. | FR-02, FR-04, FR-07, FR-10, FR-13 |
| DEC-04 | Cây danh mục tùy chỉnh như file/folder. | FR-03, FR-05, FR-06, FR-08, FR-09 |
| DEC-05 | Video không thuộc MVP. | FR-08 |

### 3.2. Độc lập nội dung giữa các tài nguyên

Khái niệm tài nguyên trong ngân hàng và nội dung đã sử dụng phải tách biệt.

```mermaid
flowchart LR
    Q["Question Bank: Q1"] -->|"Sao chép nội dung"| EQ["Exam: Q1 copy"]
    EQ -->|"Lưu/sao chép câu hỏi từ đề"| Q2["Question Bank: Q2"]
    EQ -->|"Công bố bài kiểm tra"| A["Assessment snapshot"]
    A --> R["Attempt & Grade"]
```

- Chỉnh Question Bank: Q1 không làm thay đổi nội dung đã đưa vào Exam.
- Chỉnh câu hỏi trong Exam không ghi ngược vào Q1 hoặc Q2.
- Cùng một câu hỏi nguồn có thể xuất hiện trong nhiều đề với đáp án, nội dung và điểm khác nhau.
- Sao chép tài nguyên từ giáo viên khác tạo bản riêng thuộc người sao chép.
- Có thể lưu định danh nguồn để truy xuất lịch sử, nhưng không dùng nguồn làm nội dung trực tiếp khi làm bài.
- Bản nội dung của bài đã công bố giữ cả câu hỏi, phương án, đáp án, điểm và rubric tại thời điểm công bố. Chính sách cố định bản công bố là đề xuất để đảm bảo công bằng. Thay đổi sau công bố sử dụng phiên bản riêng, không ghi đè bài cũ.
- Công thức, hình minh họa và tệp phụ thuộc phải được giữ khả dụng với bản đã công bố. Xóa nguồn không làm mất tài nguyên cần cho bài đã giao.

### 3.3. Cây thư mục tùy chỉnh

Quy tắc đề xuất cụ thể hóa hành vi file/folder:

- Mỗi cây có thư mục gốc xác định phạm vi: ngân hàng câu hỏi của giáo viên, ngân hàng đề của giáo viên hoặc nội dung của lớp.
- Một thư mục có thể chứa nhiều thư mục con và tài nguyên thích hợp với loại cây. Không bắt buộc đặt tên môn, chương, bài hoặc mục.
- Cung cấp tạo, đổi tên, di chuyển, xóa, duyệt và tìm kiếm tài nguyên/thư mục và hỗ trợ hiển thị đường dẫn vị trí tài nguyên.
- Tài nguyên có một vị trí chính trong cây tương ứng. Sao chép tạo mục độc lập. Việc gắn thẻ bổ sung không bắt buộc.
- Không được di chuyển thư mục vào chính nó hoặc vào thư mục con của nó và không được chuyển sang Workspace khác bằng thao tác hệ thống file thông thường.
- Kiểm tra xung đột tên cùng thư mục, hiển thị lỗi hoặc yêu cầu người dùng chọn tên khác, không ghi đè âm thầm.
- Khi xóa thư mục không rỗng, hiển thị phạm vi bị ảnh hưởng và yêu cầu xác nhận. Không xóa bài đã giao, attempt, điểm hoặc bản nội dung cố định do xóa bản nguồn. Cơ chế thu hồi, soft delete hoặc thùng rác cần chốt trước khi triển khai.

### 3.4. Cấu hình AI và xử lý lỗi

- MVP sử dụng key do chủ dự án cấu hình trong môi trường backend/secret store. Không yêu cầu nhập key từ người dùng và không gửi key về client. Key thực tế không nằm trong tài liệu này.
- Giai đoạn BYOK: Organization Admin hoặc Teacher/Owner cung cấp và kiểm tra key riêng của Workspace, chọn cấu hình được hệ thống hỗ trợ. Các request dùng đúng key của Workspace. Không dùng key của Workspace khác để fallback khi key bị lỗi.
- Request chỉ truyền dữ liệu cần thiết cho chức năng, tránh gửi thông tin nhận dạng HSSV không cần thiết, nhất là chấm tự luận.
- Khi trích xuất hoặc AI generation lỗi, giữ tài liệu, bản chỉnh sửa và kết quả hợp lệ đã có và cho phép thử lại hoặc chỉnh thủ công. Không ghi đè dữ liệu khi retry.
- Nội dung AI là bản nháp cho đến khi giáo viên xác nhận. Dữ liệu thiếu/sai định dạng phải được đánh dấu thay vì tự coi là chính xác.
- Lựa chọn provider, model, timeout, số lần retry, giới hạn chi phí và định mức là quyết định thiết kế/cấu hình cần xác nhận. Không yêu cầu đào tạo model riêng.

## 4. Functional Requirements (FR)

### FR-01 — Authentication & Authorization

**Tác nhân:** Tất cả người dùng. **Giai đoạn:** P0. **Truy vết:** BR-07.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-01.01 | Hệ thống phải hỗ trợ đăng ký, đăng nhập, đăng xuất và khôi phục mật khẩu hoặc cơ chế tương đương của nhà cung cấp xác thực. | P0 |
| FR-01.02 | Người dùng phải xem và cập nhật thông tin cá nhân được phép thay đổi. | P0 |
| FR-01.03 | Hệ thống phải xác định danh tính, phiên đăng nhập, Workspace và vai trò phù hợp trước các thao tác được bảo vệ. | P0 |
| FR-01.04 | Hệ thống phải giới hạn quyền truy cập theo Workspace, vai trò, quyền sở hữu tài nguyên và thành viên lớp. Hệ thống từ chối truy cập trực tiếp tới tài nguyên trái quyền. | P0 |
| FR-01.05 | Người dùng có quyền tham gia nhiều Workspace phải có thể chọn/chuyển ngữ cảnh hoạt động giữa các Workspace đó. | P0 |

**Nghiệm thu:** Người dùng đăng nhập bằng thông tin hợp lệ. Thao tác trái quyền bị từ chối dù gọi trực tiếp API. Chuyển Workspace không làm lẫn dữ liệu. HSSV không thể mở đáp án chưa công bố bằng URL trực tiếp.

### FR-02 — Workspace & Member Management

**Tác nhân:** Organization Admin, Teacher/Owner và thành viên được mời. **Giai đoạn:** P0/P1. **Truy vết:** BR-02, BR-07.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-02.01 | Hỗ trợ tạo và quản lý hai loại Workspace: Organization và Personal. Khi tạo Workspace, hệ thống gán Owner/Admin ban đầu phù hợp. | P0 |
| FR-02.02 | Admin được xem, thêm/mời, cập nhật vai trò và loại bỏ thành viên trong Workspace của mình. | P0 |
| FR-02.03 | Hỗ trợ mời thành viên bằng email, mã hoặc đường dẫn. Thành viên chỉ được thêm khi cơ chế mời hợp lệ. | P0 |
| FR-02.04 | Hỗ trợ quản lý cấu hình Workspace và danh sách giáo viên/HSSV, đảm bảo không xóa nhầm dữ liệu học tập gắn với thành viên. | P0 |
| FR-02.05 | Mỗi giáo viên có khu vực ngân hàng đề và câu hỏi riêng. Cho phép giáo viên khác trong cùng tổ chức truy cập theo quy tắc mục 3. | P0 |
| FR-02.06 | Các chức năng AI trong MVP sử dụng key thử nghiệm được cấu hình phía server bởi chủ dự án. | P0 |
| FR-02.07 | Admin/Owner phải có thể tự cấu hình provider, key BYOK, kiểm tra kết nối, thay đổi hoặc thu hồi cấu hình. Hệ thống chỉ hiển thị key đã che. | P1 |
| FR-02.08 | Admin/Owner có thể xem lượng sử dụng AI, lỗi/hạn mức và chi phí ước tính nếu nhà cung cấp cung cấp dữ liệu giá phù hợp. Cho phép cấu hình giới hạn sử dụng. | P1 |

**Nghiệm thu:** Tạo được hai loại Workspace. Thành viên được mời vào đúng tổ chức. Teacher không được quản trị toàn tổ chức nếu không có vai trò. Key không xuất hiện trên client. BYOK kiểm thử ở P1 bằng hai cấu hình Workspace khác nhau.

### FR-03 — Class Management

**Tác nhân:** Admin, Teacher, Teacher/Owner, Student. **Giai đoạn:** P0. **Truy vết:** BR-04, BR-05, BR-06, BR-07.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-03.01 | Admin có thể tạo, chỉnh sửa, lưu trữ/xóa lớp theo chính sách dữ liệu và phân công giáo viên phụ trách. Teacher có thể quản lý lớp mình tạo/được giao theo quyền. | P0 |
| FR-03.02 | Giáo viên có quyền quản lý lớp phải xem, thêm hoặc loại bỏ HSSV. Hỗ trợ tham gia bằng mã lớp hoặc đường dẫn hợp lệ. | P0 |
| FR-03.03 | Giáo viên phải tạo/đổi tên/di chuyển/xóa cây thư mục nội dung lớp, không bắt buộc số cấp thư mục. | P0 |
| FR-03.04 | HSSV được xem danh sách lớp, giáo viên phụ trách, cây nội dung và danh sách tài liệu/bài kiểm tra đã công bố mà mình được phép truy cập. | P0 |
| FR-03.05 | Giáo viên xem danh sách HSSV, trạng thái làm bài và kết quả cơ bản trong lớp được phân công. | P0 |

**Nghiệm thu:** Tạo lớp với cây thư mục tùy chỉnh có nhiều cấp. HSSV tham gia bằng mã lớp và chỉ thấy nội dung được công bố. Người không thuộc lớp không truy cập được bài được giao riêng. Xóa thư mục bài nguồn không xóa kết quả đã có.

### FR-04 — Document Parsing & Standardization

**Tác nhân:** Teacher. **Giai đoạn:** P0. **Truy vết:** BR-01, BR-02. Đây là một trong hai năng lực cốt lõi.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-04.01 | Giáo viên upload đề thi hoặc bộ câu hỏi ở dạng PDF, DOCX hoặc ảnh phổ biến. Hệ thống phải xác thực định dạng, kích thước và quyền lưu trữ và từ chối tệp không được hỗ trợ. | P0 |
| FR-04.02 | Hệ thống trích xuất văn bản, sử dụng OCR đối với tài liệu scan hoặc ảnh khi cần và hiển thị tiến độ/trạng thái xử lý. | P0 |
| FR-04.03 | Hệ thống nhận diện phần, câu hỏi, loại câu hỏi, nội dung, phương án, đáp án, lời giải, điểm nếu có trong tài liệu. Trường chưa có phải để trống/đánh dấu, không tự coi là đáp án nguồn chính xác. | P0 |
| FR-04.04 | Hệ thống hỗ trợ câu trắc nghiệm, đúng/sai, trả lời ngắn và tự luận và bảo toàn công thức toán học, bảng và hình minh họa trong giới hạn định dạng hỗ trợ, báo lỗi phần không thể nhận diện. | P0 |
| FR-04.05 | Hệ thống chuẩn hóa kết quả về cấu trúc nội bộ nhất quán và đánh dấu lỗi, trường thiếu hoặc nội dung cần kiểm tra. Nếu có suy luận AI phải phân biệt với nội dung trích từ tài liệu. | P0 |
| FR-04.06 | Giáo viên được xem tài liệu gốc và bản chuẩn hóa, sửa, thêm, xóa, đổi thứ tự câu, chỉnh đáp án/lời giải và xác nhận kết quả. | P0 |
| FR-04.07 | Giáo viên được chọn lưu đề vào Exam Bank, lưu một nhóm hoặc toàn bộ câu hỏi vào Question Bank, hoặc thực hiện cả hai. Hệ thống tạo nội dung độc lập theo DEC-02. | P0 |
| FR-04.08 | Hỗ trợ nhập hàng loạt câu hỏi và chọn thư mục đích và hiển thị tình trạng thành công/thất bại và thông tin các mục cần sửa. | P0 |
| FR-04.09 | Khi tệp không đọc được, OCR/AI lỗi hoặc phản hồi không hợp lệ, hệ thống không tạo tài nguyên chính thức sai lệch. Hệ thống phải cho phép chỉnh sửa, thử lại hoặc bỏ bản nháp. | P0 |

**Luồng chính:**

```mermaid
flowchart TD
    U["Upload tài liệu"] --> V{"Tệp hợp lệ?"}
    V -->|Không| E["Thông báo lỗi"]
    V -->|Có| P["Parsing / OCR"]
    P --> X["AI chuẩn hóa"]
    X --> R["Bản nháp và cảnh báo"]
    R --> H["Giáo viên đối chiếu, chỉnh sửa"]
    H --> C{"Xác nhận nội dung?"}
    C -->|Chưa| H
    C -->|Có| S["Lưu vào ngân hàng đã chọn"]
    P -. Lỗi .-> E
    X -. Lỗi .-> E
    E -. Khắc phục và thử lại .-> U
```

**Nghiệm thu:** Dùng ít nhất một tài liệu mẫu đọc được cho từng loại PDF, DOCX và ảnh scan. Giáo viên xem được bản nguồn và sửa trường sai. Tài liệu thiếu đáp án được đánh dấu. Lưu cả đề và câu hỏi, sửa một bên không đổi bên còn lại. Tệp lỗi hoặc AI timeout không làm mất bản nguồn/bản chỉnh sửa đã lưu.

### FR-05 — Question Bank Management

**Tác nhân:** Teacher. **Giai đoạn:** P0/P1. **Truy vết:** BR-01, BR-02, BR-03.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-05.01 | Giáo viên có thể tạo, xem, sửa, xóa/lưu trữ và tìm kiếm câu hỏi thuộc ngân hàng của mình. | P0 |
| FR-05.02 | Câu hỏi có cấu trúc phù hợp với loại câu hỏi, gồm nội dung, phương án (nếu có), đáp án, lời giải, điểm mặc định, mức độ, nguồn và tài nguyên minh họa nếu có. | P0 |
| FR-05.03 | Cho phép tạo/đổi tên/di chuyển/xóa thư mục và phân loại câu hỏi trong cây tùy chỉnh và tìm kiếm/lọc theo thư mục, loại, nội dung và mức độ nếu có. | P0 |
| FR-05.04 | Giáo viên được duyệt/tìm kiếm câu hỏi của giáo viên khác trong cùng tổ chức, với thông tin chủ sở hữu và khả năng sao chép/tái sử dụng. | P0 |
| FR-05.05 | Mỗi câu hỏi sao chép vào ngân hàng khác hoặc vào đề phải là bản nội dung độc lập, có thể chỉnh sửa mà không làm ảnh hưởng nguồn. | P0 |
| FR-05.06 | Hỗ trợ import câu hỏi qua FR-04, export các câu hỏi được chọn thành tài liệu theo định dạng hỗ trợ và cho phép bao gồm hoặc loại bỏ đáp án/lời giải. | P0 |
| FR-05.07 | Hệ thống cảnh báo các mục nghi trùng khớp nội dung/đáp án đơn giản. Giáo viên quyết định giữ cả hai hoặc xử lý thủ công, không tự động ghi đè. | P0 |
| FR-05.08 | Có thể bổ sung phát hiện câu hỏi tương đồng ngữ nghĩa hoặc gần trùng bằng AI. | P1 |

**Nghiệm thu:** GV A và GV B trong tổ chức xem được ngân hàng nhau. GV B sao chép câu hỏi của A và sửa bản riêng mà A không đổi. GV khác Workspace không truy cập được. Các trường hợp tên trùng, di chuyển vòng lặp thư mục, xóa có dữ liệu phụ thuộc được xử lý theo mục 3.

### FR-06 — Exam Bank & Exam Management

**Tác nhân:** Teacher. **Giai đoạn:** P0. **Truy vết:** BR-02, BR-03, BR-04.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-06.01 | Giáo viên tạo đề thủ công từ các câu hỏi tạo trực tiếp, nhập từ tài liệu hoặc sao chép từ Question Bank. | P0 |
| FR-06.02 | Giáo viên quản lý đề: xem, chỉnh sửa, đổi tên, sao chép, tìm kiếm, lưu trữ và xóa theo quyền. | P0 |
| FR-06.03 | Cho phép tổ chức đề theo cây thư mục tùy chỉnh, duyệt và sao chép đề từ giáo viên khác cùng tổ chức. | P0 |
| FR-06.04 | Giáo viên có thể thêm/xóa/sắp xếp câu hỏi, phân nhóm/phần, điều chỉnh nội dung, điểm, đáp án và hướng dẫn trong phạm vi đề. Tổng điểm phải được kiểm tra/tính nhất quán theo cấu trúc chấm. | P0 |
| FR-06.05 | Cho phép lưu một hoặc nhiều câu hỏi từ đề vào Question Bank dưới dạng bản sao độc lập. Chỉnh sửa không ghi ngược vào nguồn. | P0 |
| FR-06.06 | Giáo viên xem trước đề, kiểm tra dữ liệu bắt buộc và cấu hình điểm trước khi xuất hoặc giao bài. | P0 |
| FR-06.07 | Hỗ trợ xuất đề ra PDF, DOCX theo định dạng thống nhất. Lựa chọn bản có/không có đáp án và lời giải. | P0 |
| FR-06.08 | Duy trì nguồn gốc và bản nội dung đề đã giao để chỉnh/sao chép đề gốc không ảnh hưởng bài cũ. Giao lại phiên bản mới khi cần thay đổi nội dung. | P0 |

**Nghiệm thu:** Tạo một đề từ hai câu hỏi ngân hàng, chỉnh câu hỏi trong đề và xác minh ngân hàng không đổi. Sao chép đề của giáo viên khác, chỉnh bản riêng không ảnh hưởng bản gốc. Xuất PDF/DOCX có và không đáp án. Nội dung và công thức được giữ theo giới hạn hỗ trợ. Sau khi giao bài, sửa/xóa đề gốc không làm đổi đề đã giao.

### FR-07 — AI Exam & Question Generation

**Tác nhân:** Teacher. AI Provider là tác nhân bên ngoài. **Giai đoạn:** P0. **Truy vết:** BR-02, BR-03. Đây là năng lực cốt lõi thứ hai.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-07.01 | Hỗ trợ sinh đề tương tự từ đề mẫu, dựa trên chủ đề, cấu trúc, loại câu hỏi, độ khó và yêu cầu giáo viên. | P0 |
| FR-07.02 | Hỗ trợ tạo đề bằng chọn/tổ hợp câu hỏi từ ngân hàng của giáo viên hoặc giáo viên khác cùng tổ chức, không bắt buộc gọi AI. | P0 |
| FR-07.03 | Hỗ trợ AI sinh câu hỏi mới từ nội dung/chủ đề/yêu cầu/tài liệu giáo viên được quyền sử dụng và có thể sinh đáp án và lời giải. | P0 |
| FR-07.04 | Giáo viên thiết lập các ràng buộc sinh đề: số lượng, loại câu hỏi, chủ đề/danh mục, mức độ nhận thức/độ khó, điểm và tổng điểm nếu có. | P0 |
| FR-07.05 | Hỗ trợ ma trận đề theo chủ đề và mức độ. Hệ thống kiểm tra số lượng, loại, điểm và độ phủ ma trận có thể xác minh được, cảnh báo phần không đáp ứng/thiếu nguồn. | P0 |
| FR-07.06 | Cho phép kết hợp câu hỏi có sẵn với câu hỏi AI sinh để tạo một đề, bảo đảm nội dung đã chọn là độc lập với câu hỏi nguồn. | P0 |
| FR-07.07 | Kết quả sinh được hiển thị dưới dạng bản nháp, giáo viên có thể chỉnh, chọn/bỏ câu hoặc yêu cầu sinh lại. Chỉ lưu chính thức khi giáo viên xác nhận. | P0 |
| FR-07.08 | Giáo viên lưu đề và các câu hỏi được chọn vào ngân hàng tương ứng. Kết quả không tự động giao cho HSSV. | P0 |
| FR-07.09 | Hệ thống xử lý phản hồi AI không hợp lệ, lỗi kết nối, quá hạn mức, giải thích trạng thái, giữ bản nháp và hỗ trợ thử lại theo chính sách cấu hình. | P0 |

**Ví dụ ma trận đề (minh họa, không phải cấu hình bắt buộc):**

| Chủ đề | Nhận biết | Thông hiểu | Vận dụng | Tổng |
| --- | ---: | ---: | ---: | ---: |
| Căn bậc hai | 4 | 3 | 2 | 9 |
| Hệ phương trình | 3 | 2 | 1 | 6 |
| Hình học | 2 | 2 | 1 | 5 |
| Tổng | 9 | 7 | 4 | 20 |

**Nghiệm thu:** Sinh một đề từ đề mẫu và một bộ câu hỏi từ tài liệu. Tạo đề theo ma trận 20 câu, xác minh bằng cấu trúc và kiểm duyệt của giáo viên. Nếu AI phân loại sai mức độ hoặc đáp án không đúng, giáo viên sửa được trước khi lưu. Thiếu số câu hoặc tài nguyên cần báo lỗi/cảnh báo, không tự công bố.

### FR-08 — Learning Material Management

**Tác nhân:** Teacher, Student. **Giai đoạn:** P0 cho tài liệu, P1 cho video. **Truy vết:** BR-05.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-08.01 | Giáo viên upload và quản lý tài liệu học tập/hướng dẫn, bộ câu hỏi ôn tập ở các định dạng được hỗ trợ như PDF, DOCX, PPTX và hình ảnh. | P0 |
| FR-08.02 | Giáo viên tạo, đổi tên, tổ chức, di chuyển tài liệu trong cây thư mục nội dung được tùy chỉnh và xóa/lưu trữ theo quyền. | P0 |
| FR-08.03 | Giáo viên có thể đính kèm hoặc liên kết tài liệu hướng dẫn, đề ôn tập đã được phép công bố vào bài kiểm tra hoặc nội dung lớp. | P0 |
| FR-08.04 | Giáo viên thiết lập hiển thị và quyền tải xuống tài liệu đối với HSSV đủ quyền. Tài liệu chưa công bố không được truy cập bởi HSSV. | P0 |
| FR-08.05 | HSSV duyệt, xem trước (với loại tệp hỗ trợ xem trực tuyến) hoặc tải xuống tài liệu đã công bố theo quyền và không được truy cập trực tiếp đến bản đáp án nội bộ chưa cấp quyền. | P0 |
| FR-08.06 | Giáo viên upload video hoặc đính kèm đường dẫn video, quản lý video theo cây nội dung và quyền hiển thị. HSSV xem video. | P1 — ngoài MVP |

**Lưu ý MVP:** Không phát triển upload, lưu trữ, xử lý/transcode, nhúng link hay trình phát video. Hỗ trợ tài liệu và bộ ôn tập không bị hoãn theo video. Quyền chặn download từ giao diện/endpoint không thể đảm bảo ngăn tuyệt đối việc người dùng sao chép hoặc chụp nội dung đã xem.

**Nghiệm thu:** Giáo viên upload tài liệu vào thư mục tùy chọn và công bố cho lớp. HSSV đúng lớp xem/tải được theo cài đặt, HSSV khác hoặc nội dung chưa công bố bị từ chối. Chức năng video chỉ nghiệm thu ở P1.

### FR-09 — Assessment Management

**Tác nhân:** Teacher, Student. **Giai đoạn:** P0. **Truy vết:** BR-04, BR-05.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-09.01 | Giáo viên chọn đề để tạo bài luyện tập hoặc bài kiểm tra và giao cho lớp hoặc các HSSV được chọn trong lớp. | P0 |
| FR-09.02 | Hỗ trợ thiết lập ngày/giờ mở và đóng, thời lượng, số lần làm tối đa và các quy tắc làm bài. Hệ thống kiểm tra tính hợp lệ của cấu hình thời gian/số lần. | P0 |
| FR-09.03 | Hỗ trợ đảo thứ tự câu hỏi và phương án đáp án khi cấu hình cho phép, không đảo các câu/phương án phụ thuộc thứ tự hoặc không phù hợp với cấu trúc đề. | P0 |
| FR-09.04 | Giáo viên thiết lập thời điểm/quyền hiển thị điểm, đáp án và lời giải. | P0 |
| FR-09.05 | Khi công bố bài, hệ thống cố định nội dung, đáp án, điểm, rubric và điều kiện áp dụng tương ứng với phiên bản bài kiểm tra. | P0 |
| FR-09.06 | HSSV được xem danh sách bài được giao, điều kiện làm, trạng thái, nội dung khi có quyền. Hệ thống không trả đáp án chưa được công bố trong dữ liệu làm bài. | P0 |
| FR-09.07 | HSSV bắt đầu bài hợp lệ, trả lời câu hỏi, lưu tiến độ và tiếp tục lần làm đang còn hiệu lực. Máy chủ kiểm soát thời hạn và số lần làm. | P0 |
| FR-09.08 | HSSV nộp bài. Hệ thống xác nhận và ghi nhận dữ liệu của đúng lần làm bài. Retry hoặc nộp lặp không được tạo thêm lần nộp/điểm trùng. | P0 |
| FR-09.09 | Giáo viên theo dõi trạng thái giao/làm/nộp bài và danh sách HSSV. HSSV xem lịch sử lần làm, điểm/đáp án/lời giải theo quyền. | P0 |

**Quy tắc thời gian đề xuất:** Nếu có giới hạn thời lượng và giờ đóng thì hạn nộp là thời điểm sớm hơn giữa giờ đóng và giờ bắt đầu cộng thời lượng. Hết hạn, hệ thống khóa chỉnh sửa và ghi nhận/nộp phần trả lời đã lưu theo chính sách auto-submit và không chấp nhận câu trả lời mới sau hạn. Chính sách ngoại lệ, gia hạn và làm lại cần được chốt trước khi triển khai.

**Nghiệm thu:** Tạo bài giao có thời lượng, thời hạn và giới hạn 1 lần. HSSV đúng đối tượng bắt đầu được, tải lại trang giữ tiến độ đã lưu, hết hạn không sửa được. Nộp lặp không sinh kết quả trùng. Sửa đề nguồn không đổi bài đã giao. Không thấy lời giải nếu chưa công bố.

### FR-10 — Grading & Evaluation

**Tác nhân:** Teacher, Student. AI Provider hỗ trợ chấm. **Giai đoạn:** P0. **Truy vết:** BR-04, BR-06.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-10.01 | Hệ thống tự chấm câu hỏi khách quan theo đáp án/quy tắc điểm của bản đề đã giao, không dùng AI cho việc so khớp đáp án xác định. | P0 |
| FR-10.02 | Giáo viên chấm điểm thủ công cho câu hỏi/bài làm, xem câu trả lời và thêm nhận xét. Câu không có quy tắc chấm xác định được chuyển sang trạng thái cần duyệt. | P0 |
| FR-10.03 | Với câu tự luận, giáo viên thiết lập rubric hoặc hướng dẫn chấm, có thể yêu cầu AI đề xuất điểm và nhận xét dựa trên câu trả lời và rubric. | P0 |
| FR-10.04 | Kết quả AI phải được hiển thị là điểm đề xuất và nằm trong giới hạn điểm câu. Giáo viên có thể chấp nhận hoặc chỉnh sửa. | P0 |
| FR-10.05 | Hệ thống tính tổng theo các điểm thành phần hợp lệ và phân biệt chưa chấm/chưa duyệt, điểm đã duyệt và điểm đã công bố. | P0 |
| FR-10.06 | Giáo viên có thể chấm lại/điều chỉnh điểm với lịch sử thay đổi tối thiểu (người chỉnh, thời điểm, giá trị cũ/mới) và không xóa dữ liệu lần làm bài gốc. | P0 |
| FR-10.07 | Giáo viên công bố kết quả. HSSV xem điểm, nhận xét, đáp án, lời giải theo cấu hình hiển thị và quyền trên bài giao. | P0 |
| FR-10.08 | Khi AI lỗi hoặc trả điểm/nhận xét không hợp lệ, giáo viên vẫn có thể chấm thủ công. Hệ thống không tự công bố điểm AI. | P0 |

**Quy tắc chấm:** Kiểu trắc nghiệm/đúng-sai/trả lời ngắn cần quy tắc xác định rõ (bao gồm điểm thành phần nếu có, đáp án tương đương/dung sai khi phù hợp). Nếu chưa hỗ trợ quy tắc đó thì phải chuyển giáo viên chấm, không đánh giá bằng phép so khớp tùy tiện. Rubric tự luận do giáo viên xác định, không tự sinh điểm vượt thang.

**Nghiệm thu:** Bài có trắc nghiệm và tự luận được chấm đúng theo đáp án cố định của bài giao. AI tự luận đặt điểm đề xuất. Giáo viên có thể chỉnh, kiểm tra tổng điểm và công bố. HSSV chỉ xem dữ liệu được phép. Lỗi AI không chặn chấm tay.

### FR-11 — Learning Analytics

**Tác nhân:** Teacher, Organization Admin/Owner theo quyền dữ liệu. **Giai đoạn:** P1. Dữ liệu kết quả cơ bản được cung cấp ở FR-03/09/10 trong P0. **Truy vết:** BR-06.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-11.01 | Thống kê số HSSV được giao, đã làm, đã nộp, được chấm và tỷ lệ hoàn thành. | P1 |
| FR-11.02 | Thống kê điểm theo lớp, HSSV, bài kiểm tra và hiển thị điểm trung bình và phân bố điểm với phạm vi/tiêu chí lọc rõ ràng. | P1 |
| FR-11.03 | Tính tỷ lệ trả lời đúng theo từng câu hỏi trên các lần làm hợp lệ, phân biệt câu bỏ trống, tự luận hoặc câu chấm chưa hoàn tất. | P1 |
| FR-11.04 | Phân tích kết quả theo chủ đề, thư mục hoặc nhãn câu hỏi và hỗ trợ nhận diện kiến thức còn yếu, không suy luận quá mức khi thiếu dữ liệu. | P1 |
| FR-11.05 | Cho phép lọc theo lớp, bài, HSSV, khoảng thời gian hoặc chủ đề và export báo cáo kết quả trong phạm vi quyền. | P1 |

**Nghiệm thu:** Với một tập kết quả có đáp án biết trước, số lượng, điểm trung bình, tỷ lệ hoàn thành và tỷ lệ đúng khớp với phép tính kiểm chứng. Báo cáo nêu rõ mẫu số (ví dụ số lần làm hợp lệ đã chọn), không mặc định coi bài chưa chấm là điểm 0. Không để Admin/Teacher đọc kết quả ngoài phạm vi được cấp.

### FR-12 — Notification Management

**Tác nhân:** Teacher, Student, Admin. **Giai đoạn:** P1. **Truy vết:** BR-04, BR-05.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-12.01 | Tạo thông báo cho HSSV đủ quyền khi có bài được giao mới. | P1 |
| FR-12.02 | Hỗ trợ nhắc nhở trước hạn nộp bài theo cài đặt, không nhắc sai bài đã hoàn thành theo chính sách. | P1 |
| FR-12.03 | Thông báo khi giáo viên công bố tài liệu mới. | P1 |
| FR-12.04 | Thông báo khi kết quả kiểm tra được công bố. | P1 |
| FR-12.05 | Người dùng xem thông báo, trạng thái đã đọc/chưa đọc và mở tài nguyên nếu vẫn có quyền. Hệ thống xử lý sự kiện lặp để tránh gửi thông báo trùng ngoài chủ ý. | P1 |

**Nghiệm thu:** Giao bài mới cho một lớp tạo thông báo cho đúng đối tượng. HSSV khác không được nhận. Mở thông báo vẫn kiểm tra quyền truy cập hiện hành. Kênh email/push chưa phải yêu cầu bắt buộc.

### FR-13 — SaaS Platform Management

**Tác nhân:** System Admin. **Giai đoạn:** vận hành tối thiểu P0, chức năng nâng cao P2. **Truy vết:** BR-07.

| ID | Yêu cầu hệ thống | Ưu tiên |
| --- | --- | --- |
| FR-13.01 | MVP phải có cơ chế vận hành tối thiểu để cấu hình hệ thống và key thử nghiệm qua môi trường phía server, quản lý sự cố và khôi phục hoạt động. Không bắt buộc có giao diện System Admin nâng cao. | P0 |
| FR-13.02 | System Admin quản lý danh sách, trạng thái hoạt động của Workspace và tài khoản theo quyền vận hành. | P2 |
| FR-13.03 | System Admin quản lý các gói dịch vụ, đăng ký gói và hạn mức tài nguyên/sử dụng theo Workspace. | P2 |
| FR-13.04 | Hỗ trợ theo dõi tình trạng hoạt động hệ thống, thống kê tài nguyên và quản lý sự cố vận hành. | P2 |
| FR-13.05 | Hỗ trợ ghi nhận đăng ký dịch vụ, thanh toán và trạng thái thuê bao khi thương mại hóa, chưa lựa chọn nhà cung cấp thanh toán. | P2 |
| FR-13.06 | Các thao tác quản trị đặc quyền phải được kiểm soát và ghi nhận, không mặc định lộ bí mật AI, bài làm hay nội dung riêng của Workspace. | P2 |

**Nghiệm thu:** MVP vận hành được các luồng AI với key server mà không cần người dùng khai báo key. Khi triển khai P2, quản trị viên nền tảng quản lý trạng thái dịch vụ và các gói theo đúng quyền. Hành động đặc quyền được lưu vết và không phá vỡ cách ly dữ liệu.

## 5. Yêu cầu dữ liệu và Domain Model khái niệm

Đây là mô hình nghiệp vụ logic, chưa phải schema SQL hay thiết kế database vật lý. Tên thực thể/cột có thể thay đổi khi thiết kế.

| Thực thể | Dữ liệu chính | Ràng buộc |
| --- | --- | --- |
| User | ID, thông tin cá nhân, thông tin xác thực tham chiếu | Không dùng vai trò toàn cục để thay quyền Workspace. |
| Workspace | ID, tên, loại Organization/Personal, trạng thái, owner | Có ranh giới dữ liệu riêng. |
| WorkspaceMembership | User, Workspace, vai trò, trạng thái | Vai trò xét trong Workspace. |
| AIConfiguration | Workspace, provider/model, tham chiếu bí mật, trạng thái | MVP có key thử nghiệm server. Dữ liệu BYOK lưu bảo mật theo Workspace. |
| Class | Workspace, tên lớp, giáo viên phụ trách | Quyền quản lý theo phân công. |
| ClassMembership | Class, User, vai trò/thành viên lớp | User đủ quyền Workspace/lớp. |
| Folder | Workspace, phạm vi cây, owner hoặc class, parent, tên | Không có chu trình. Thư mục con cùng phạm vi cây. |
| SourceDocument | Workspace, owner, tệp, loại/định dạng, trạng thái import | Có quyền truy cập và lưu trữ an toàn. |
| ImportJob / ImportDraft | SourceDocument, kết quả trích xuất, lỗi, bản nháp, trạng thái | Không coi kết quả là chính thức trước khi xác nhận. |
| Question | Workspace, owner, folder, nội dung, loại, đáp án, lời giải, mức độ, điểm mặc định, nguồn | Thuộc Question Bank riêng. Sửa không làm thay đổi bản sao trong Exam. |
| Exam | Workspace, owner, folder, tiêu đề, mô tả, cấu trúc | Thuộc Exam Bank riêng. |
| ExamQuestion | Exam, vị trí, bản nội dung câu hỏi, điểm, đáp án/rubric, tham chiếu nguồn tùy chọn | Nội dung riêng và không phụ thuộc việc đọc câu hỏi gốc để hiển thị hoặc chấm. |
| LearningMaterial | Workspace, lớp, folder, owner, tệp/liên kết tài nguyên, trạng thái | Quyền hiển thị/tải. Loại video ngoài MVP. |
| GenerationJob / GenerationDraft | Workspace, teacher, đầu vào, ràng buộc, nháp, trạng thái/lỗi | Nội dung sinh không tự động là đề chính thức. |
| Assessment | Class, teacher, loại bài, nội dung đề cố định, cấu hình thời gian/lượt/hiển thị | Bản nội dung không thay đổi theo Exam nguồn. |
| AssessmentRecipient | Assessment, Student | Xác định HSSV được giao. Có thể materialize khi giao hoặc lưu quan hệ tương đương. |
| Attempt | Assessment, Student, lần làm, thời gian bắt đầu/hạn/nộp, trạng thái | Chỉ HSSV được giao. Giới hạn lượt làm. Bản nộp không bị ghi đè ngoài quy trình. |
| Response | Attempt, định danh câu trong bản đề, nội dung trả lời, thời điểm lưu | Lưu độc lập với Answer Key và hạn chế truy cập theo chủ thể. |
| Grade / GradeItem | Attempt, điểm từng câu/tổng, trạng thái duyệt/công bố, nhận xét và lịch sử | Giữ được lịch sử chỉnh điểm và điểm được công bố. |
| Notification | Workspace, user, loại, tài nguyên liên quan, trạng thái đọc | P1. Xác thực quyền khi truy cập tài nguyên. |
| Subscription / Usage | Workspace, gói, kỳ sử dụng và hạn mức | Quản lý AI nâng cao P1. Gói dịch vụ SaaS P2. |

### 5.1. Quan hệ logic chính

```mermaid
erDiagram
    USER ||--o{ WORKSPACE_MEMBERSHIP : joins
    WORKSPACE ||--o{ WORKSPACE_MEMBERSHIP : contains
    WORKSPACE ||--o{ CLASS : contains
    CLASS ||--o{ CLASS_MEMBERSHIP : includes
    USER ||--o{ CLASS_MEMBERSHIP : participates
    WORKSPACE ||--o{ QUESTION : scopes
    USER ||--o{ QUESTION : owns
    WORKSPACE ||--o{ EXAM : scopes
    USER ||--o{ EXAM : owns
    FOLDER o|--o{ FOLDER : parent_of
    FOLDER ||--o{ QUESTION : contains
    FOLDER ||--o{ EXAM : contains
    FOLDER ||--o{ LEARNING_MATERIAL : contains
    CLASS ||--o{ LEARNING_MATERIAL : publishes
    EXAM ||--o{ EXAM_QUESTION : contains_copy
    QUESTION o|--o{ EXAM_QUESTION : optional_provenance
    CLASS ||--o{ ASSESSMENT : assigns
    ASSESSMENT ||--|{ ASSESSMENT_QUESTION : freezes_snapshot
    ASSESSMENT ||--o{ ASSESSMENT_RECIPIENT : targets
    USER ||--o{ ASSESSMENT_RECIPIENT : receives
    ASSESSMENT_RECIPIENT ||--o{ ATTEMPT : takes
    ATTEMPT ||--o{ RESPONSE : contains
    ASSESSMENT_QUESTION ||--o{ RESPONSE : answers
    ATTEMPT ||--o| GRADE : evaluated_by
    GRADE ||--o{ GRADE_ITEM : includes
```

AssessmentQuestion là thực thể khái niệm cho câu hỏi thuộc bản đề cố định của Assessment (có thể hiện thực bằng snapshot có cấu trúc hoặc các bản ghi bất biến). Quan hệ nguồn Question/Exam chỉ mô tả xuất xứ, không được làm nội dung bài đã giao phụ thuộc vào cập nhật/xóa bản gốc.

### 5.2. Trạng thái đề xuất

| Đối tượng | Trạng thái logic |
| --- | --- |
| Import/Generation | Đã tiếp nhận → Đang xử lý → Cần kiểm duyệt → Đã xác nhận/lưu. Có thể lỗi hoặc hủy. |
| Exam | Nháp → Sẵn sàng sử dụng → Lưu trữ. Chỉnh bản nguồn không ghi vào Assessment đã công bố. |
| Assessment | Nháp → Đã công bố (có thể chưa mở) → Đang mở → Đã đóng → Lưu trữ. |
| Attempt | Đang làm → Đã nộp (bao gồm tự động nộp khi quá hạn nếu áp dụng). Điểm được quản lý riêng. |
| Grade | Chưa hoàn tất → Cần duyệt → Đã duyệt → Đã công bố. Việc chỉnh điểm sau công bố cần lưu lịch sử. |
| LearningMaterial | Nháp → Đã công bố → Ẩn/lưu trữ. |

Không bắt buộc triển khai thành đúng một cột trạng thái vì có thể tính từ thời gian và dữ liệu liên quan. Trạng thái thực tế và chuyển trạng thái ngoại lệ cần được thiết kế, nhưng phải bảo toàn điều kiện nghiệp vụ trên.

## 6. Yêu cầu giao diện và tích hợp

### 6.1. Giao diện chức năng

| Nhóm màn hình | Yêu cầu |
| --- | --- |
| Tài khoản & Workspace | Đăng nhập, chọn Workspace, quản lý hồ sơ. |
| Quản trị | Thành viên, vai trò, lớp, cấu hình và thống kê sử dụng AI theo giai đoạn. |
| Ngân hàng câu hỏi/đề thi | Duyệt cây thư mục như file explorer, tìm kiếm, lọc, xem nguồn/chủ sở hữu, sao chép, chỉnh sửa theo quyền. |
| Import & Review | Upload, trạng thái xử lý, giao diện đối chiếu tài liệu gốc và bản trích xuất, cảnh báo, chỉnh sửa, chọn vị trí lưu. |
| Exam Builder & AI Generation | Soạn đề, lựa chọn từ ngân hàng, cấu hình ma trận, sinh/kiểm duyệt, xem trước và export. |
| Lớp học | Danh sách lớp/HSSV, cây nội dung, tài liệu, bài giao và trạng thái công bố. |
| Làm bài | Thông tin điều kiện, nội dung, công thức/hình, nhập lựa chọn/câu trả lời, tiến độ lưu, thời gian còn lại và xác nhận nộp. |
| Chấm điểm | Danh sách bài làm, đáp án/rubric, điểm đề xuất AI, sửa điểm và công bố. |
| Báo cáo/thông báo | Tổng quan kết quả cơ bản P0. Phân tích, export báo cáo, thông báo P1. |
| Video | Quản lý và xem video P1, không triển khai màn hình video trong MVP. |

### 6.2. Định dạng và giao tiếp bên ngoài

- Import đề/câu hỏi: PDF, DOCX, các định dạng ảnh phổ biến (đề xuất PNG/JPEG). PDF văn bản và PDF scan cần luồng phù hợp.
- Tài liệu học tập: PDF, DOCX, PPTX, ảnh. Xem trước nếu có khả năng, tải xuống theo quyền.
- Export đề/câu hỏi: PDF, DOCX, có lựa chọn bao gồm/không bao gồm đáp án, lời giải.
- Dữ liệu chuẩn hóa: cấu trúc nhất quán, biểu diễn được câu hỏi, phương án, đáp án, điểm, lời giải, công thức, bảng và hình. Có thể dùng LaTeX cho công thức. Schema kỹ thuật và quy tắc biểu diễn bảng/phương án sẽ được xác định ở giai đoạn thiết kế.
- AI Provider: tích hợp qua server, hỗ trợ key được cấu hình phù hợp, kiểm tra phản hồi trước khi tính là kết quả hợp lệ.
- Các lỗi upload, truy cập, xử lý AI, lưu, xuất hay nộp bài cần thông báo rõ thao tác thất bại và hướng xử lý, không lộ thông tin nhạy cảm trong thông báo.

Không yêu cầu một công nghệ frontend, backend, database, dịch vụ OCR hay provider cụ thể ở tài liệu SRS này.

## 7. Non-functional Requirements (NFR)

| ID | Nhóm | Yêu cầu có thể xác minh | Tiêu chí kiểm tra |
| --- | --- | --- | --- |
| NFR-01 | Security | Mọi chức năng được bảo vệ phải xác thực/ủy quyền phía server, dùng kênh truyền mã hóa khi triển khai thực tế. Bí mật không nằm trong source, client, log hoặc phản hồi lỗi. Xác thực và kiểm soát upload, không hiển thị tùy ý nội dung thực thi. | Kiểm thử truy cập trái quyền, URL trực tiếp, tệp ngoài định dạng, rò rỉ key và đáp án chưa công bố và kiểm tra cấu hình truyền tải. |
| NFR-02 | Data Isolation | Tài nguyên, membership, tệp, dữ liệu kết quả và BYOK phải được giới hạn theo Workspace. Chia sẻ giữa giáo viên chỉ trong cùng tổ chức theo quyền. | Dùng hai Workspace có nhiều vai trò, thử đọc/sửa/xóa/download chéo. Dữ liệu và key không được lẫn. |
| NFR-03 | Performance | Các thao tác thường dùng phải phản hồi phù hợp với quy mô sử dụng. Import/OCR, sinh đề và chấm AI không chặn toàn bộ hoạt động hệ thống và phải thể hiện trạng thái xử lý. | Đo thời gian phản hồi P95, tải đồng thời khi bắt đầu/nộp bài và thời gian xử lý tác vụ AI trên tập tài liệu mẫu. Ngưỡng chưa chốt. |
| NFR-04 | Scalability | Có khả năng mở rộng số người dùng, Workspace, tài liệu và tác vụ xử lý. Các công việc nặng phải có cơ chế kiểm soát tài nguyên/quá tải phù hợp. | Thử tăng tải và kích thước dữ liệu và kiểm tra giới hạn, hàng xử lý và việc một Workspace không làm gián đoạn ngoài phạm vi. Mức tải cần xác nhận. |
| NFR-05 | Reliability | Bảo toàn lần làm bài, tiến độ đã xác nhận lưu, bản nội dung đã giao và điểm, bảo đảm nộp bài an toàn khi retry. Lỗi AI không làm mất nguồn/bản nháp hoặc ngăn thao tác thủ công. Có backup và khôi phục phù hợp với triển khai. | Mô phỏng mất kết nối, lỗi AI, gửi lại nộp bài, sửa/xóa nguồn, thử khôi phục dữ liệu và xác minh dữ liệu đã được xác nhận lưu không bị mất trong tình huống kiểm thử. RPO/RTO cần chốt. |
| NFR-06 | Usability | Giao diện nhất quán, dễ hiểu đối với giáo viên không chuyên công nghệ, cây thư mục quen thuộc, thông báo lỗi/trạng thái rõ và xác nhận khi xóa nhiều tài nguyên hoặc nộp bài. | Giáo viên thử hoàn thành các luồng import-review, tạo/giao đề và chấm mà không phải biết cấu trúc kỹ thuật. Thu thời gian, lỗi thao tác và phản hồi. |
| NFR-07 | Maintainability | Phân tách các trách nhiệm xác thực, quản lý dữ liệu, xử lý tài liệu, AI, giao bài/chấm điểm và có tài liệu cấu hình và kiểm thử hồi quy cho quy tắc cốt lõi. Không ấn định microservices hay monolith. | Review ranh giới module, cấu hình provider, chạy kiểm thử cho import, phân quyền, sao chép độc lập và chấm/nộp bài. |
| NFR-08 | AI Reliability | Kiểm tra định dạng và tính đầy đủ của đầu ra AI, có đối chiếu/kiểm duyệt của giáo viên và xử lý provider lỗi, timeout và chi phí sử dụng. Không bảo đảm AI đúng tuyệt đối. | Dùng tài liệu chuẩn để đo độ đúng trích xuất, tỷ lệ câu cần sửa và tuân thủ ma trận và thử phản hồi thiếu/sai, lỗi mạng, vượt quota. Chỉ lưu/công bố kết quả theo quy tắc duyệt. |
| NFR-09 | Compatibility | Hỗ trợ trình duyệt phổ biến trên máy tính, máy tính bảng, điện thoại. Luồng làm bài, đọc tài liệu và công thức/hình không bị mất nội dung quan trọng khi đổi kích thước. | Kiểm tra các màn hình chính trên desktop/mobile/tablet và các trình duyệt/phiên bản sẽ chốt và thử tài liệu PDF/DOCX/ảnh hợp lệ. |
| NFR-10 | Data Privacy | Chỉ thu thập và chia sẻ dữ liệu HSSV cần thiết, giới hạn quyền xem điểm/bài làm, giảm dữ liệu nhận dạng trong request AI và có quy định truy cập, giữ và xóa dữ liệu phù hợp với phạm vi triển khai. | Kiểm tra HSSV không xem bài làm/điểm của người khác, log và payload AI không chứa dữ liệu nhận dạng không cần thiết và xác nhận quy trình xử lý dữ liệu và chính sách lưu trữ trước vận hành thật. |

Các yêu cầu định lượng chưa được khảo sát hoặc benchmark, do đó chưa đưa ra cam kết SLA, tỷ lệ chính xác, tải đồng thời, dung lượng hoặc thời gian xử lý tùy ý.

## 8. Traceability Matrix — BR ↔ FR

| Business Requirement | Nhóm FR thực hiện trực tiếp/hỗ trợ | Bằng chứng nghiệm thu chính |
| --- | --- | --- |
| BR-01 — Giảm nhập liệu thủ công | FR-04, FR-05 | Import và chuẩn hóa đề mẫu. Giáo viên kiểm tra/chỉnh và lưu hàng loạt. |
| BR-02 — Chuẩn hóa và tái sử dụng | FR-02, FR-04, FR-05, FR-06, FR-07 | Dữ liệu chuẩn hóa, ngân hàng từng GV, truy cập nội bộ, bản sao độc lập và export. |
| BR-03 — Tạo đề với AI | FR-05, FR-06, FR-07 | Sinh theo mẫu/yêu cầu/ma trận, kết hợp câu hỏi sẵn có và kiểm duyệt. |
| BR-04 — Giao bài, kiểm tra, chấm | FR-03, FR-06, FR-09, FR-10, FR-12 | Hoàn thành quy trình giao → làm → nộp → chấm → công bố. Thông báo ở P1. |
| BR-05 — Tài liệu và video | FR-03, FR-08, FR-09, FR-12 | Tài liệu/bộ ôn tập được phân phối đúng lớp ở P0. Video và thông báo ở P1. |
| BR-06 — Theo dõi và đánh giá | FR-03, FR-10, FR-11 | Kết quả cơ bản ở P0. Thống kê và báo cáo phân tích P1. |
| BR-07 — SaaS cá nhân/tổ chức | FR-01, FR-02, FR-03, FR-13 | Workspace, thành viên, cách ly. BYOK P1. Quản trị SaaS nâng cao P2. |

NFR-01 đến NFR-10 áp dụng xuyên suốt các FR phù hợp. Đặc biệt NFR-01/02/10 chi phối mọi chức năng có quyền truy cập, NFR-03/04/05 chi phối xử lý tài liệu và bài thi, NFR-08 chi phối FR-04/07/10.

## 9. Kiểm thử chấp nhận hệ thống (UAT)

| ID | Kịch bản | Kết quả mong đợi | Giai đoạn |
| --- | --- | --- | --- |
| UAT-01 | Tạo Workspace tổ chức, cá nhân, mời GV/HSSV và chuyển ngữ cảnh | Quyền và dữ liệu đúng theo Workspace, không truy cập chéo. | P0 |
| UAT-02 | Tạo ngân hàng riêng của GV A, để GV B cùng tổ chức xem/sao chép | Bản nguồn giữ chủ sở hữu. GV B sửa bản sao không đổi bản gốc. GV khác tổ chức bị từ chối. | P0 |
| UAT-03 | Upload PDF văn bản, DOCX và ảnh scan hợp lệ có nhiều loại câu hỏi | Trích xuất thành bản nháp, cảnh báo phần thiếu/lỗi, sửa được rồi lưu. | P0 |
| UAT-04 | Lưu cả đề và câu hỏi từ bản chuẩn hóa, chỉnh từng phía | Các bản nội dung độc lập, không tự cập nhật qua nguồn. | P0 |
| UAT-05 | Tạo cây thư mục tùy chỉnh, đổi tên, di chuyển, thử vòng lặp, xóa thư mục không rỗng | Hành vi nhất quán, từ chối vòng lặp/ghi đè trái phép, xác nhận xóa và giữ dữ liệu bài đã giao. | P0 |
| UAT-06 | Sinh đề tương tự và sinh theo ma trận và thử lỗi AI | Có nháp, kiểm tra ràng buộc, cho phép sửa. Lỗi không mất nháp hoặc công bố tự động. | P0 |
| UAT-07 | Upload, công bố tài liệu và giao bài cho lớp/HSSV cụ thể | Chỉ người được phép thấy đúng tài liệu/bài. Video không có trong MVP. | P0 |
| UAT-08 | Giao bài, thay đổi câu hỏi/đề nguồn sau khi giao | Nội dung và quy tắc điểm của bài đã công bố không đổi. | P0 |
| UAT-09 | Làm bài, mất kết nối, mở lại, hết hạn và nộp lặp | Dữ liệu đã lưu được khôi phục, server kiểm soát thời gian, không tạo bản nộp/điểm trùng. | P0 |
| UAT-10 | Chấm khách quan, AI đề xuất điểm tự luận, GV chỉnh và công bố | Điểm tính đúng quy tắc. Điểm AI chưa duyệt không tự công bố. HSSV chỉ nhận kết quả được phép. | P0 |
| UAT-11 | Kiểm tra key thử nghiệm và các endpoint dữ liệu | Key không bị lộ. Truy cập trái quyền và đáp án chưa công bố bị từ chối. | P0 |
| UAT-12 | Hai Workspace cấu hình BYOK khác nhau, một key bị thu hồi | Mỗi Workspace dùng đúng key. Key lỗi không được fallback sang key Workspace khác. | P1 |
| UAT-13 | Thống kê kết quả, công bố video và thông báo đúng đối tượng | Báo cáo khớp tập dữ liệu. Video truy cập theo quyền. Thông báo đúng người. | P1 |
| UAT-14 | Quản trị gói dịch vụ, hạn mức, trạng thái Workspace | Quyền nền tảng đúng, thay đổi có lưu vết, cách ly dữ liệu không bị phá vỡ. | P2 |

## 10. Ràng buộc MVP, giả định và các mục cần xác nhận tiếp

### 10.1. Ràng buộc đã chốt

- BYOK là mô hình mục tiêu, nhưng MVP thử nghiệm bằng API Key riêng của chủ dự án.
- Không triển khai video trong MVP, kể cả upload, phát hoặc nhúng link video.
- Giáo viên giữ ngân hàng riêng và được truy cập ngân hàng đồng nghiệp trong cùng tổ chức.
- Đề thi và câu hỏi ngân hàng là các bản độc lập khi sao chép qua lại.
- Danh mục là cây thư mục tự định nghĩa, không hard-code môn/chương/bài/mục.

### 10.2. Giả định nghiệp vụ và thông số TBD

Xem [Giả định nghiệp vụ và thông số cần xác nhận](./SRS-TBD.md).

### 10.3. Phạm vi thiết kế kỹ thuật tiếp theo

Tài liệu này chưa chọn công nghệ, kiến trúc triển khai, schema database vật lý, API contracts hoặc phương thức lưu trữ tệp. Các tài liệu thiết kế nên xuất phát từ BRD/SRS, làm rõ các mục TBD trước khi cam kết triển khai và nghiệm thu.

Đặc biệt cần thiết kế nhất quán quyền theo Workspace, vòng đời bản nháp AI, tính độc lập câu hỏi/đề, bản nội dung cố định của Assessment, quản lý key theo giai đoạn và khả năng khôi phục bài làm. Mọi thay đổi làm thay đổi yêu cầu người dùng đã chốt phải được phản ánh lại trong cả BRD và SRS.
