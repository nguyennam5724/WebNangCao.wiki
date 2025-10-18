# December 13 Sprint Meeting 5
# User Story 11: CRUD User
# Mục tiêu: Cho phép quản trị viên quản lý người dùng với các thao tác Tạo – Xem – Sửa – Xóa, có xác thực và bảo mật.
# 1. Create (Tạo user)
Form có @csrf để chống CSRF.
Validation Frontend: kiểm tra dữ liệu rỗng, email sai định dạng.
Validation Backend: kiểm tra username/email trùng, email hợp lệ, mật khẩu (nếu có).
Khi hợp lệ, lưu vào database (create).
# 2. Read (Xem danh sách user)
Lấy toàn bộ user bằng User::all() hoặc query tương đương.
Có thể phân trang nếu cần.
Chỉ admin được xem danh sách.
# 3. Edit (Chỉnh sửa user)
Form có @csrf.
Validation tương tự phần Create, tránh sửa thành username/email bị trùng.
Có thể dùng userValidate() hoặc Request riêng để xác thực dữ liệu.
# 4. Delete (Xóa user)
Xóa bằng method DELETE và dùng @csrf.
Có bước xác nhận trước khi xóa.
Chỉ admin có quyền.
# User Story 12: Authentication
# Mục tiêu: Xây dựng hệ thống đăng nhập, đăng xuất, session an toàn, dùng Breeze hoặc hệ thống tương đương.
Nội dung triển khai:
Cài Breeze (php artisan breeze:install) để có sẵn login, register, logout.
Bảo vệ session bằng middleware auth.
Tất cả form POST/PUT/DELETE đều có @csrf.
Validation Frontend: kiểm tra email, trường nhập rỗng, định dạng.
Validation Backend: kiểm tra username/email đã tồn tại, từ chối dữ liệu không hợp lệ.
Giao diện hiển thị lỗi trực tiếp dưới input.
