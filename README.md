# TextbookHub – Website quản lý và tra cứu giáo trình

**TextbookHub** là đồ án nhóm môn Công nghệ Web, được xây dựng bằng Java JSP–Servlet theo mô hình MVC. Website hỗ trợ người dùng tra cứu giáo trình, quản lý danh mục, lưu giáo trình yêu thích và đánh giá giáo trình.

## 1. Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Programming Language | Java |
| Java Source / Compiler Release | 17 |
| Servlet API | `javax.servlet` 4.0.1 |
| JSP API | 2.3.3 |
| JSTL | 1.2 |
| Application Server | Apache Tomcat 9.x |
| Build Tool | Maven |
| Packaging | WAR |
| Database | MariaDB 10.4.32 |
| Database Access | JDBC |
| IDE | IntelliJ IDEA / Eclipse / VS Code |

Có thể sử dụng JDK 17 hoặc phiên bản mới hơn có hỗ trợ biên dịch Java 17. Môi trường phát triển hiện tại của nhóm sử dụng Amazon Corretto 19 với compiler release 17.

**Lưu ý:** Nhóm thống nhất sử dụng Tomcat 9 và `javax.servlet`. Không sử dụng `jakarta.servlet` của Tomcat 10+ trong dự án này.

## 2. Chức năng hệ thống

Hệ thống có ba nhóm người dùng:

### Guest – Khách

- Xem trang chủ.
- Xem danh sách giáo trình.
- Xem chi tiết giáo trình.
- Tìm kiếm giáo trình theo tên.
- Lọc giáo trình theo danh mục.

### User – Người dùng

- Đăng ký tài khoản.
- Đăng nhập và đăng xuất.
- Xem và cập nhật thông tin cá nhân.
- Thêm giáo trình vào danh sách yêu thích.
- Xóa giáo trình khỏi danh sách yêu thích.
- Xem danh sách giáo trình yêu thích.
- Viết đánh giá và nhận xét giáo trình.
- Chỉnh sửa hoặc xóa đánh giá của chính mình.

### Admin – Quản trị viên

- Đăng nhập vào khu vực quản trị.
- Xem và quản lý danh sách giáo trình.
- Thêm, chỉnh sửa và xóa giáo trình.
- Quản lý danh mục giáo trình.
- Xem danh sách tài khoản người dùng.
- Khóa và mở khóa tài khoản người dùng.

### Chức năng mở rộng

Nhóm sẽ chỉ triển khai sau khi hoàn thành và kiểm thử các chức năng cơ bản:

- Phân trang.
- Tìm kiếm và lọc nhiều điều kiện.
- Sắp xếp giáo trình.
- Thống kê trên trang Admin.
- Kiểm duyệt đánh giá.
- Yêu cầu bổ sung giáo trình.

## 3. Kiến trúc dự án

Dự án áp dụng mô hình MVC kết hợp ba tầng Bean – DAO – BO.

```text
src/main/java/
│
├── controller/
│   ├── auth/
│   ├── admin/
│   ├── textbook/
│   ├── category/
│   ├── favorite/
│   └── review/
│
├── filter/
│
├── model/
│   ├── bean/
│   ├── dao/
│   └── bo/
│
└── util/
```

```text
src/main/webapp/
│
├── WEB-INF/
│   ├── views/
│   │   ├── auth/
│   │   ├── admin/
│   │   ├── textbook/
│   │   ├── category/
│   │   ├── favorite/
│   │   └── review/
│   │
│   └── web.xml
│
├── assets/
│   ├── css/
│   ├── images/
│   └── js/
│
└── index.jsp
```

### Trách nhiệm của từng tầng

| Tầng | Trách nhiệm |
|---|---|
| Bean | Đại diện cho các thực thể dữ liệu |
| DAO | Truy cập MariaDB bằng JDBC |
| BO | Xử lý nghiệp vụ và kiểm tra dữ liệu |
| Servlet / Controller | Nhận request, gọi BO, điều hướng |
| Filter | Xác thực đăng nhập và kiểm tra quyền |
| JSP / View | Hiển thị dữ liệu bằng EL/JSTL |

## 4. Database

Tên database:

```text
textbookhub_db
```

DBMS: MariaDB 10.4.32.

Encoding: `utf8mb4`.

Storage Engine: InnoDB.

### Các bảng dữ liệu cơ bản

| Bảng | Chức năng |
|---|---|
| `users` | Lưu tài khoản và thông tin người dùng |
| `categories` | Lưu danh mục giáo trình |
| `textbooks` | Lưu thông tin giáo trình |
| `favorites` | Lưu danh sách giáo trình yêu thích |
| `reviews` | Lưu đánh giá và nhận xét |

Database được quản lý bằng file:

```text
database_setup.sql
```

File này bao gồm câu lệnh tạo database, các bảng, ràng buộc dữ liệu và danh mục mẫu.

### Quy ước dữ liệu

- `users.role`: `USER`, `ADMIN`.
- `users.status`: `ACTIVE`, `LOCKED`.
- `textbooks.status`: `ACTIVE`, `INACTIVE`.
- `reviews.rating`: giá trị từ 1 đến 5.
- Mỗi User chỉ có một đánh giá cho một giáo trình.

Guest không cần tài khoản trong bảng `users`.

### Import Database

1. Khởi động MySQL/MariaDB trong XAMPP.
2. Mở phpMyAdmin tại `http://localhost/phpmyadmin`.
3. Chọn mục Import hoặc SQL.
4. Chọn hoặc chạy file `database_setup.sql`.
5. Kiểm tra database `textbookhub_db` và 5 bảng đã được tạo.

Mỗi thành viên cần tạo database riêng trên máy cá nhân bằng cùng file SQL.

## 5. Cài đặt và chạy dự án

### Bước 1. Clone repository

```powershell
git clone https://github.com/bocahp/TextbookManagement.git
cd TextbookManagement
```

### Bước 2. Checkout nhánh develop

```powershell
git fetch origin
git switch -c develop --track origin/develop
```

### Bước 3. Tạo feature branch cá nhân

Mỗi thành viên tạo nhánh theo module được phân công.

Ví dụ:

```powershell
git switch -c feature/auth-access
```

Tên nhánh của từng thành viên:

- `feature/auth-access`
- `feature/textbooks`
- `feature/favorites-reviews`

### Bước 4. Cấu hình môi trường

- Cài JDK và Maven.
- Cài Apache Tomcat 9.
- Khởi động MariaDB bằng XAMPP.
- Import `database_setup.sql`.
- Cấu hình thông tin kết nối trong lớp `DBConnection` sau khi nhóm triển khai.

Không commit mật khẩu database hoặc thông tin kết nối cá nhân lên GitHub.

### Bước 5. Mở project

Mở thư mục dự án bằng IntelliJ IDEA dưới dạng Maven project.

Chọn JDK, reload Maven và kiểm tra các dependencies.

### Bước 6. Build project

Chạy tại thư mục chứa `pom.xml`:

```powershell
mvn clean package
```

Nếu build thành công, file WAR sẽ được tạo tại:

```text
target/TextbookManagement.war
```

### Bước 7. Chạy trên Tomcat

Triển khai file WAR lên Apache Tomcat 9 hoặc cấu hình Tomcat Server trực tiếp trong IntelliJ IDEA.

Kiểm tra các chức năng bằng trình duyệt sau khi server khởi động.

## 6. Quy tắc kiến trúc và lập trình

1. JSP chỉ hiển thị dữ liệu bằng EL/JSTL.
2. Servlet gọi BO; BO gọi DAO; DAO truy cập Database.
3. Không đặt SQL/JDBC trong Servlet hoặc JSP.
4. Sử dụng `PreparedStatement` để truy vấn database.
5. Sử dụng try-with-resources để đóng tài nguyên.
6. Kiểm tra dữ liệu đầu vào trong BO trước khi lưu.
7. Kiểm tra quyền truy cập ở phía server.
8. Tài khoản đăng ký mới luôn có role `USER`.
9. Không cho phép User tự thay đổi quyền thành `ADMIN`.
10. GET chỉ dùng để xem dữ liệu, tìm kiếm hoặc mở form; POST dùng cho thao tác thêm, sửa, xóa và cập nhật dữ liệu.
11. Sau khi xử lý POST thành công, sử dụng Redirect để tránh gửi lại biểu mẫu khi tải lại trang.

## 7. Quy trình Git và Pull Request

Repository:

https://github.com/bocahp/TextbookManagement

Các nhánh chính:

| Branch | Mục đích |
|---|---|
| `main` | Phiên bản ổn định để nộp |
| `develop` | Nhánh tích hợp chung |
| `feature/*` | Nhánh phát triển chức năng |

Quy trình làm việc:

1. Clone repository.
2. Checkout `develop`.
3. Tạo feature branch theo nhiệm vụ.
4. Code và kiểm thử chức năng.
5. Commit với message rõ ràng.
6. Push feature branch lên GitHub.
7. Tạo Pull Request vào `develop`.
8. Chờ review và xử lý góp ý.
9. Merge sau khi được chấp thuận.

Không push trực tiếp lên `main` hoặc `develop`.

Mỗi Pull Request cần có mô tả chức năng, các thay đổi chính và kết quả kiểm thử.

## 8. Phân công nhóm

| Thành viên | Module | Branch |
|---|---|---|
| Thành viên 1 – Trưởng nhóm | Authentication & User Management | `feature/auth-access` |
| Thành viên 2 | Textbook & Category Management | `feature/textbooks` |
| Thành viên 3 | Favorites & Reviews | `feature/favorites-reviews` |

Chi tiết trách nhiệm, danh sách chức năng, quy tắc phối hợp và tiêu chí hoàn thành được quy định trong file `TEAM_PLAN.md`.

---

**Repository:** https://github.com/bocahp/TextbookManagement

**Project:** TextbookHub – Website quản lý và tra cứu giáo trình.