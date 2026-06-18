# BÀI 2: TỐI ƯU HÓA PROMPT ĐẶC TẢ YÊU CẦU CHỨC NĂNG

## Prompt hoàn chỉnh

**Vai trò (Role):**
Bạn là Business Analyst (BA) có kinh nghiệm xây dựng tài liệu SRS cho các hệ thống thương mại điện tử.

**Mục tiêu (Goal):**
Viết tài liệu Functional Requirements cho module Authentication của dự án Shop AI.

**Ngữ cảnh (Context):**
Hệ thống sử dụng JWT để xác thực người dùng và RBAC (Role-Based Access Control) để phân quyền. Người dùng đăng nhập bằng username/email và mật khẩu để truy cập hệ thống.

**Ràng buộc (Constraints):**

* Mô tả đầy đủ luồng đăng nhập thành công.
* Mô tả dữ liệu đầu vào, đầu ra và các quy tắc nghiệp vụ.
* Bắt buộc đặc tả cách xử lý các trường hợp ngoại lệ:

  1. Người dùng nhập sai mật khẩu quá 5 lần.
  2. Token JWT hết hạn trong khi phiên làm việc đang diễn ra.
  3. Tài khoản ở trạng thái Inactive nhưng vẫn cố gắng đăng nhập.
* Không tự giả định các yêu cầu ngoài phạm vi được cung cấp.

**Định dạng (Format):**
Trình bày theo cấu trúc:

1. Functional Requirement ID
2. Tên chức năng
3. Mô tả
4. Input
5. Output
6. Main Flow
7. Business Rules
8. Exception Handling
9. Acceptance Criteria

Hãy tạo tài liệu Functional Requirements hoàn chỉnh theo cấu trúc trên.

Prompt này đáp ứng đủ **5 thành phần (Vai trò – Mục tiêu – Ngữ cảnh – Ràng buộc – Định dạng)** và đã cài cắm đầy đủ **3 Edge Cases bắt buộc**.
