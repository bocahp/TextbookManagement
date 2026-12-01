# TextbookHub – Website quản lý và tra cứu giáo trình

Đồ án nhóm môn Công nghệ Web, triển khai bằng JSP–Servlet theo mô hình MVC.

## Công nghệ thống nhất

- Java source/release: 17
- Servlet API: `javax.servlet` 4.0.1
- JSP API: 2.3.3
- JSTL: 1.2
- Apache Tomcat: 9.x
- Build: Maven, packaging WAR
- Database: MySQL hoặc MariaDB (chạy qua XAMPP)

## Cấu trúc chính

- `controller`: Servlet nhận request và điều hướng
- `filter`: xác thực đăng nhập và phân quyền
- `model/bean`: các thực thể dữ liệu
- `model/dao`: truy cập Database bằng JDBC
- `model/bo`: nghiệp vụ, chỉ gọi DAO
- `WEB-INF/views`: JSP, không truy cập trực tiếp từ trình duyệt
- `database_setup.sql`: tạo Database và các bảng ban đầu

## Quy tắc kiến trúc

1. JSP chỉ hiển thị dữ liệu bằng EL/JSTL.
2. Servlet gọi BO; BO gọi DAO; DAO truy cập Database.
3. Không đặt SQL/JDBC trong Servlet hoặc JSP.
4. Tài khoản đăng ký mới mặc định có role `USER`.
5. Chỉ Admin được thêm, sửa, xóa giáo trình và quản lý danh mục/tài khoản.
6. Không commit mật khẩu, file cấu hình bí mật, `target/` hoặc `.idea/` lên Git.

## Import Database

1. Khởi động MySQL trong XAMPP.
2. Mở phpMyAdmin.
3. Import file `database_setup.sql`.
4. Cấu hình thông tin kết nối trong lớp DBConnection sẽ được nhóm triển khai; không commit thông tin mật khẩu thật lên repository.

## Build project

Mở project bằng IntelliJ IDEA dưới dạng Maven project, chọn JDK 19 (compiler release 17), reload Maven, sau đó chạy Maven `clean` và `package`.

File WAR được tạo tại `target/TextbookManagement.war`.

## Quy trình Git

- `main`: phiên bản ổn định để nộp.
- `develop`: nhánh tích hợp.
- Mỗi thành viên làm trên `feature/<ten-module>` và tạo Pull Request vào `develop`.

Không commit trực tiếp lên `main` hoặc `develop` nếu chưa thống nhất với nhóm.
