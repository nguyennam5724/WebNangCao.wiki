7 /10 /2025 Sprint Meetting 7

# User Story 14: Phát triển RESTful API trong Laravel
# Miêu tả (What it is)
 RESTful API là một kiểu thiết kế API tuân theo các nguyên tắc của REST (Representational State Transfer). REST định nghĩa cách giao tiếp giữa client và server thông qua các phương thức HTTP cơ bản như GET, POST, PUT, PATCH, và DELETE.
Trong Laravel, RESTful API giúp xây dựng hệ thống backend có khả năng cung cấp dữ liệu và xử lý yêu cầu từ nhiều loại client khác nhau (web, mobile, hoặc ứng dụng bên thứ ba).
 Laravel hỗ trợ mạnh mẽ việc tạo RESTful API thông qua route, controller, middleware, và Eloquent ORM.
# Mục tiêu:
Xây dựng một API chuẩn REST để cung cấp dữ liệu cho frontend.
Giúp frontend hoặc ứng dụng khác có thể truy cập, lấy và gửi dữ liệu dễ dàng.
Đảm bảo dữ liệu được truyền tải nhanh, an toàn và thống nhất.
Code minh họa:

Demo (Screenshot)
 Hiển thị kết quả khi gọi API bằng Postman hoặc trình duyệt:
GET /api/users → Trả về danh sách người dùng ở dạng JSON.
POST /api/users → Tạo mới một người dùng.
PUT /api/users/{id} → Cập nhật thông tin người dùng.
DELETE /api/users/{id} → Xóa người dùng theo ID.
# User Story 15: API Controller trong Laravel
# Miêu tả (What it is)
 API Controller trong Laravel là một loại controller được thiết kế để xử lý các yêu cầu từ API thay vì trả về view HTML.
 Controller này chịu trách nhiệm nhận request từ client, gọi đến model hoặc service để xử lý logic nghiệp vụ, sau đó trả về response dạng JSON cho client.
Trong ứng dụng Laravel, việc tách biệt API Controller và Web Controller giúp tổ chức mã nguồn rõ ràng, dễ bảo trì và phù hợp cho các dự án có cả phần web và mobile app.
Chức năng chính:
Nhận và xử lý request từ client (GET, POST, PUT, DELETE).
Gọi đến Model để thao tác dữ liệu.
Trả về phản hồi dạng JSON (API Response).
Code minh họa:
Demo (Screenshot)
 Khi kiểm thử bằng Postman hoặc trình duyệt:
Truy cập GET /api/users → trả về danh sách người dùng.
Gửi POST /api/users kèm dữ liệu → tạo người dùng mới.
Gửi DELETE /api/users/{id} → xóa người dùng.


