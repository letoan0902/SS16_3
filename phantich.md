# Phân tích ngắn

Bài thực hành cần thay cơ chế người dùng ghi cứng bằng mô hình lấy dữ liệu từ database. Lớp `User` lưu thông tin đăng nhập và trạng thái tài khoản, `UserRepository` hỗ trợ truy vấn người dùng theo `username`, còn `UserPrincipal` đóng vai trò chuyển dữ liệu `User` sang chuẩn `UserDetails` để Spring Security đọc được username, password, quyền và trạng thái enabled.
