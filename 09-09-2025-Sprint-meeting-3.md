# 09 09 2025 Sprint meeting 3
# Sprint 3 — Module 2: Building Web Applications with Laravel
# Mục tiêu:
Nắm vững cách xây dựng ứng dụng web theo mô hình MVC trong Laravel, bao gồm:
* Routing
* Controllers
* Views
* Database Migrations
* Eloquent ORM
* Middleware
* Authentication
* Blade Templating System
# User Story 5: Routing in Laravel Khái niệm
Route định nghĩa URL và ánh xạ tới hành động xử lý (callback hoặc controller method). Laravel hỗ trợ nhiều HTTP methods như GET, POST, PUT, DELETE,... Routing giúp ứng dụng được tổ chức theo mô hình MVC rõ ràng và có cấu trúc.
# Nội dung chính
Định nghĩa route đơn giản (closure hoặc view).
Truyền tham số động vào route ({id}, {slug}, ...).
Gắn route với controller method.
Đặt tên cho route để tiện sử dụng khi generate URL.
# User Story 6: Controllers in Laravel Khái niệm
Controller là lớp trung gian xử lý request: → Gọi logic nghiệp vụ (Model hoặc Service). → Trả về View, JSON, hoặc Redirect.
# Nội dung chính: 
Tạo controller bằng Artisan (php artisan make:controller).
Multi-action controller: chứa nhiều action trong cùng một controller.
Resource controller: tuân thủ chuẩn RESTful.
Giữ controller "mỏng" (thin controller) – di chuyển logic phức tạp sang service riêng.
Tích hợp với middleware, authorization, validation để tăng tính bảo mật và kiểm soát request.
User Story 7: Views in Laravel Khái niệm
View là nơi hiển thị dữ liệu cho người dùng (thường là file Blade). Controller truyền dữ liệu từ backend sang View.
# Nội dung chính:
Sử dụng Blade Template Engine để quản lý giao diện.
Tái sử dụng layout thông qua @extends và @section.
Sử dụng các directive tiện lợi (@if, @foreach, @include, ...).
Hiển thị biến an toàn bằng cú pháp {{ }}
