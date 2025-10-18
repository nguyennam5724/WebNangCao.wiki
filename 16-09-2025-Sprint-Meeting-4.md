# 16 09 2025 Sprint Meeting 4
# User Story 8: Database (Model)
# What it is (Miêu tả)
 Model là một class đại diện cho một bảng trong cơ sở dữ liệu. Mỗi đối tượng của Model tương ứng với một bản ghi trong bảng.
 Model được dùng để định nghĩa cấu trúc dữ liệu, các quan hệ giữa các bảng và các hành vi liên quan đến dữ liệu.
Trong Laravel, Model hoạt động thông qua Eloquent ORM, giúp lập trình viên thao tác với cơ sở dữ liệu bằng hướng đối tượng thay vì viết truy vấn SQL.
# Lợi ích:
Giảm lỗi khi thao tác dữ liệu.
Giúp code dễ đọc, dễ bảo trì.
Cho phép tái sử dụng và mở rộng linh hoạt.
# User Story 9: Migration
# What it is (Miêu tả)
 Migration là cách quản lý và thay đổi cấu trúc cơ sở dữ liệu bằng code trong Laravel.
 Thay vì chỉnh sửa trực tiếp trong database, các thay đổi được thực hiện thông qua file migration, giúp kiểm soát lịch sử thay đổi và đồng bộ giữa nhiều lập trình viên.
# Công dụng:
Tạo, sửa, xóa bảng và cột.
Rollback (quay lại phiên bản trước) khi cần.
Giúp đồng bộ cấu trúc database giữa các môi trường phát triển.
# Lợi ích:
Dễ quản lý và kiểm soát lịch sử thay đổi.
Tránh xung đột khi làm việc nhóm.
Giúp triển khai database nhất quán giữa các máy.
# User Story 10: Eloquent ORM
# What it is (Miêu tả)
 Eloquent là ORM (Object Relational Mapper) của Laravel. ORM cho phép thao tác với cơ sở dữ liệu bằng các đối tượng PHP thay vì viết truy vấn SQL thủ công.
 Mỗi model trong Eloquent kế thừa từ lớp Model và có thể thực hiện các thao tác thêm, sửa, xóa, tìm kiếm dữ liệu cũng như thiết lập các mối quan hệ giữa các bảng.
Lợi ích:
Giúp code ngắn gọn, dễ hiểu.
Tăng tính bảo mật (chống SQL Injection).
Dễ dàng xây dựng quan hệ dữ liệu (1-1, 1-n, n-n).
