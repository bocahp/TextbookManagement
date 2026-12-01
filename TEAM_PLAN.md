# KẾ HOẠCH PHÂN CÔNG DỰ ÁN TEXTBOOKHUB

## 1. Thông tin chung

- Tên dự án: TextbookHub – Website quản lý và tra cứu giáo trình.
- Môn học: Công nghệ Web.
- Công nghệ: Java JSP–Servlet theo mô hình MVC.
- Application Server: Apache Tomcat 9.
- Build Tool: Maven, packaging WAR.
- Java compiler release: 17.

### Mục tiêu

Xây dựng website cho phép người dùng tra cứu giáo trình, quản lý danh mục, yêu thích và đánh giá giáo trình. Admin có thể quản lý giáo trình, danh mục và tài khoản người dùng.

**Nguyên tắc thực hiện:** Hoàn thành toàn bộ chức năng cơ bản trước. Chỉ bắt đầu chức năng nâng cao khi các module cơ bản đã chạy ổn định và tích hợp thành công.

## 2. Phân công thành viên

### Thành viên 1 – Trưởng nhóm: Authentication & User Management

**Branch:** `feature/auth-access`

**Database phụ trách:** `users`

#### Công việc cơ bản

1. Xây dựng `UserBean.java`.
2. Xây dựng `UserDAO.java`.
3. Xây dựng `UserBO.java`.
4. Xây dựng chức năng đăng ký tài khoản.
5. Xây dựng chức năng đăng nhập.
6. Xây dựng chức năng đăng xuất.
7. Mã hóa mật khẩu bằng BCrypt.
8. Quản lý Session.
9. Xây dựng `AuthenticationFilter`.
10. Xây dựng `AdminFilter`.
11. Phân quyền Guest, User và Admin.
12. Xây dựng chức năng xem và cập nhật thông tin cá nhân.
13. Admin xem danh sách tài khoản.
14. Admin khóa và mở khóa tài khoản.

#### Công việc nâng cao nếu còn thời gian

- Đổi mật khẩu.
- Cải thiện quản lý hồ sơ cá nhân.
- Hoàn thiện quản lý trạng thái tài khoản.
- Hỗ trợ các chức năng thống kê tài khoản.

#### Trách nhiệm chung của trưởng nhóm

- Quản lý repository GitHub.
- Quản lý Maven project và cấu hình chung.
- Điều phối quy ước package, URL mapping và database.
- Phối hợp thiết kế schema và quản lý file `database_setup.sql`.
- Review Pull Request của các thành viên.
- Tích hợp các module vào nhánh `develop`.
- Kiểm thử hệ thống tổng thể.
- Chuẩn bị báo cáo và demo.

### Thành viên 2 – Textbook & Category Management

**Branch:** `feature/textbooks`

**Database phụ trách:** `textbooks`, `categories`

#### Công việc cơ bản

1. Xây dựng `TextbookBean.java`.
2. Xây dựng `TextbookDAO.java`.
3. Xây dựng `TextbookBO.java`.
4. Xây dựng `CategoryBean.java`.
5. Xây dựng `CategoryDAO.java`.
6. Xây dựng `CategoryBO.java`.
7. Hiển thị danh sách giáo trình.
8. Hiển thị chi tiết giáo trình.
9. Tìm kiếm giáo trình theo tên.
10. Lọc giáo trình theo danh mục.
11. Admin thêm giáo trình.
12. Admin cập nhật giáo trình.
13. Admin xóa giáo trình.
14. Admin xem danh sách danh mục.
15. Admin thêm danh mục.
16. Admin cập nhật danh mục.
17. Admin xóa danh mục.
18. Validate dữ liệu đầu vào trước khi lưu.

#### Công việc nâng cao nếu còn thời gian

- Tìm kiếm theo tên, tác giả và ISBN.
- Lọc theo năm xuất bản.
- Phân trang.
- Sắp xếp giáo trình.
- Hiển thị giáo trình mới nhất.
- Hỗ trợ ảnh bìa bằng URL hoặc upload ảnh.

### Thành viên 3 – Favorites & Reviews

**Branch:** `feature/favorites-reviews`

**Database phụ trách:** `favorites`, `reviews`

#### Công việc cơ bản

1. Xây dựng `FavoriteBean.java`.
2. Xây dựng `FavoriteDAO.java`.
3. Xây dựng `FavoriteBO.java`.
4. Xây dựng `ReviewBean.java`.
5. Xây dựng `ReviewDAO.java`.
6. Xây dựng `ReviewBO.java`.
7. User thêm giáo trình vào danh sách yêu thích.
8. User xóa giáo trình khỏi danh sách yêu thích.
9. Hiển thị danh sách giáo trình yêu thích.
10. User đánh giá giáo trình từ 1 đến 5 sao.
11. User viết nhận xét.
12. User chỉnh sửa đánh giá của chính mình.
13. User xóa đánh giá của chính mình.
14. Hiển thị danh sách đánh giá tại trang chi tiết giáo trình.

#### Công việc nâng cao nếu còn thời gian

- Tính điểm đánh giá trung bình.
- Thống kê số lượt đánh giá.
- Phân trang phần nhận xét.
- Admin ẩn hoặc kiểm duyệt đánh giá.
- Xây dựng module yêu cầu bổ sung giáo trình.

Module yêu cầu bổ sung giáo trình chỉ triển khai sau khi hoàn thành các chức năng cơ bản. Khi bắt đầu, cần thống nhất và bổ sung bảng `textbook_requests` vào database.

## 3. Phạm vi chức năng

### 3.1. Chức năng cơ bản – ưu tiên hoàn thành

**Guest**

- Xem trang chủ.
- Xem danh sách giáo trình.
- Xem chi tiết giáo trình.
- Tìm kiếm theo tên giáo trình.
- Lọc theo danh mục.

**User**

- Đăng ký.
- Đăng nhập, đăng xuất.
- Xem và cập nhật thông tin cá nhân.
- Thêm và xóa giáo trình yêu thích.
- Xem danh sách yêu thích.
- Thêm, sửa và xóa đánh giá của chính mình.

**Admin**

- Đăng nhập khu vực quản trị.
- Thêm, sửa, xóa giáo trình.
- Quản lý danh mục.
- Xem danh sách tài khoản.
- Khóa và mở khóa tài khoản.

### 3.2. Chức năng nâng cao – chỉ làm khi hoàn thành cơ bản

- Đổi mật khẩu.
- Phân trang và tìm kiếm nhiều điều kiện.
- Sắp xếp giáo trình.
- Thống kê trên Dashboard.
- Kiểm duyệt đánh giá.
- Yêu cầu bổ sung giáo trình.
- Các cải tiến về giao diện và trải nghiệm người dùng.

## 4. Database thống nhất

Tên database:

```text
textbookhub_db
```

DBMS: MariaDB 10.4.32.

File tạo database:

```text
database_setup.sql
```

### Các bảng cơ bản

| Bảng | Trách nhiệm |
|---|---|
| `users` | Thành viên 1 |
| `categories` | Thành viên 2 |
| `textbooks` | Thành viên 2 |
| `favorites` | Thành viên 3 |
| `reviews` | Thành viên 3 |

### Quy ước dữ liệu

| Bảng | Trường | Giá trị |
|---|---|---|
| users | role | `USER`, `ADMIN` |
| users | status | `ACTIVE`, `LOCKED` |
| textbooks | status | `ACTIVE`, `INACTIVE` |
| reviews | rating | Từ 1 đến 5 |

### Quy tắc nghiệp vụ

1. Guest không cần tài khoản trong bảng `users`.
2. Tài khoản đăng ký mới luôn có role `USER`.
3. Không cho phép người dùng tự đăng ký hoặc tự cập nhật role `ADMIN`.
4. User có trạng thái `LOCKED` không được đăng nhập và sử dụng các chức năng yêu cầu đăng nhập.
5. Guest chỉ xem các giáo trình có trạng thái `ACTIVE`.
6. Chỉ Admin mới được thêm, sửa và xóa giáo trình, danh mục.
7. Chỉ người dùng đã đăng nhập mới được thêm/xóa yêu thích và đánh giá.
8. Mỗi User chỉ được có một đánh giá cho một giáo trình. Khi đánh giá lại, cập nhật bản ghi cũ.
9. User chỉ được sửa hoặc xóa đánh giá của chính mình.
10. Không xóa danh mục nếu vẫn còn giáo trình đang tham chiếu đến danh mục đó.
11. Ưu tiên khóa tài khoản hoặc chuyển giáo trình sang `INACTIVE` thay vì xóa vật lý khi cần giữ lại lịch sử dữ liệu.

### Quy ước khi làm việc với database

- Mọi thành viên phải sử dụng cùng cấu trúc database từ `database_setup.sql`.
- Mỗi thành viên tạo database riêng trên máy bằng cùng file SQL.
- Không tự ý đổi tên bảng, cột, khóa chính hoặc khóa ngoại.
- Không tự ý thay đổi kiểu dữ liệu hoặc thêm/xóa cột mà chưa trao đổi với nhóm.
- Nếu cần thay đổi schema, phải thông báo cho trưởng nhóm và cập nhật file SQL chung.
- Khi lưu ISBN không có giá trị, cần dùng `NULL` thay vì chuỗi rỗng để tránh xung đột với UNIQUE.
- Không sử dụng dữ liệu giả lập thay cho database khi bàn giao chức năng.

## 5. Quy ước kiến trúc MVC

Tất cả thành viên phải tuân thủ cấu trúc:

```text
JSP (View)
    |
Servlet (Controller)
    |
BO (Business Object)
    |
DAO (Data Access Object)
    |
MariaDB
```

### Bean

- Đại diện cho dữ liệu của các bảng.
- Sử dụng thuộc tính private và getter/setter.
- Không thực hiện truy vấn database.

### DAO

- Chịu trách nhiệm truy vấn database.
- Sử dụng JDBC và PreparedStatement.
- Sử dụng try-with-resources.
- Không xử lý điều hướng JSP hoặc Session.

### BO

- Chứa nghiệp vụ.
- Kiểm tra và validate dữ liệu.
- Gọi DAO để thao tác dữ liệu.
- Không viết SQL trực tiếp trong BO.

### Servlet / Controller

- Nhận HTTP request.
- Lấy dữ liệu từ request.
- Gọi BO.
- Đưa dữ liệu sang JSP.
- Forward hoặc redirect.

### JSP / View

- Chỉ hiển thị dữ liệu bằng EL/JSTL.
- Không viết SQL/JDBC.
- Không gọi DAO hoặc BO trực tiếp.
- Đặt trong `WEB-INF/views`.

### Filter

- Kiểm tra trạng thái đăng nhập.
- Kiểm tra vai trò và quyền truy cập.
- Không chỉ dựa vào việc ẩn nút trên giao diện.

## 6. Quy ước kỹ thuật

- Java source/release: 17.
- Servlet API: `javax.servlet` 4.0.1.
- JSP API: 2.3.3.
- JSTL: 1.2.
- Tomcat: 9.x.
- Maven WAR.
- MariaDB: 10.4.32.
- Sử dụng `PreparedStatement`.
- Đóng connection, statement và result set đúng cách.
- Không đặt SQL/JDBC trong Servlet và JSP.
- GET chỉ sử dụng để đọc dữ liệu, tìm kiếm và mở form.
- POST sử dụng cho thao tác thêm, sửa, xóa và cập nhật dữ liệu.
- Sử dụng PRG (Post/Redirect/Get) sau khi xử lý POST thành công.
- Hiển thị thông báo lỗi và thành công rõ ràng.
- Không để lỗi SQL hoặc thông tin nhạy cảm hiển thị trực tiếp cho người dùng.

### Các file và cấu hình dùng chung

Các thành viên không được tự ý thay đổi những thành phần sau mà chưa trao đổi:

- `pom.xml`
- `web.xml`
- `database_setup.sql`
- `DBConnection.java`
- Package chung và các class tiện ích dùng chung.
- Quy ước URL mapping.
- Layout và thành phần giao diện dùng chung.

## 7. Quy trình GitHub

Repository:

https://github.com/bocahp/TextbookManagement

### Các nhánh

| Branch | Mục đích |
|---|---|
| `main` | Phiên bản ổn định để nộp |
| `develop` | Nhánh tích hợp chung |
| `feature/auth-access` | Thành viên 1 |
| `feature/textbooks` | Thành viên 2 |
| `feature/favorites-reviews` | Thành viên 3 |

### Bước 1. Clone project

```powershell
git clone https://github.com/bocahp/TextbookManagement.git
cd TextbookManagement
```

### Bước 2. Checkout develop

```powershell
git fetch origin
git switch -c develop --track origin/develop
```

### Bước 3. Tạo feature branch

Ví dụ thành viên 2:

```powershell
git switch -c feature/textbooks
```

Mỗi thành viên sử dụng đúng nhánh đã được phân công.

### Bước 4. Commit và push

```powershell
git add .
git commit -m "feat: describe implemented feature"
git push -u origin feature/your-module
```

### Bước 5. Tạo Pull Request

- Base repository: `bocahp/TextbookManagement`.
- Base branch: `develop`.
- Compare branch: feature branch của thành viên.
- Mô tả rõ chức năng đã thực hiện.
- Liệt kê các file chính đã thay đổi.
- Ghi rõ kết quả build và kiểm thử.
- Đính kèm ảnh giao diện nếu PR có thay đổi JSP/CSS.

### Bước 6. Review và merge

- Trưởng nhóm hoặc thành viên khác review code.
- Kiểm tra việc tuân thủ MVC.
- Kiểm tra quyền truy cập ở phía server.
- Kiểm tra truy vấn SQL và validate dữ liệu.
- Yêu cầu chỉnh sửa nếu có lỗi.
- Chỉ merge khi Pull Request đạt yêu cầu.

### Quy tắc bắt buộc

1. Không commit trực tiếp lên `main`.
2. Không push trực tiếp lên `develop`.
3. Mỗi thành viên làm việc trên feature branch riêng.
4. Không force-push lên nhánh dùng chung.
5. Không commit mật khẩu, thông tin kết nối database thật hoặc file cấu hình chứa bí mật.
6. Không commit `.idea/`, `target/` và file cấu hình IDE cá nhân.
7. Không tự ý merge PR chưa được review.

## 8. Definition of Done – Tiêu chí hoàn thành

Một chức năng được xem là hoàn thành khi đáp ứng các yêu cầu:

- Có đầy đủ Bean, DAO, BO, Servlet và JSP phù hợp với chức năng.
- Đặt class đúng package và tuân thủ URL mapping đã thống nhất.
- Truy vấn dữ liệu thành công trên MariaDB.
- Validate dữ liệu đầu vào ở BO.
- Sử dụng PreparedStatement và try-with-resources.
- Phân quyền được kiểm tra ở server-side.
- Có thông báo thành công và thất bại.
- Kiểm tra các trường hợp dữ liệu không hợp lệ.
- Không để lộ thông tin nhạy cảm hoặc lỗi SQL cho người dùng.
- Maven build thành công.
- Đã kiểm tra chức năng thực tế trên Tomcat 9 và MariaDB.
- Pull Request đã được review và chấp thuận trước khi merge.

## 9. Kế hoạch triển khai

### Giai đoạn 1 – Chuẩn bị

- Thống nhất database và kiến trúc.
- Clone project.
- Kiểm tra Maven, JDK, Tomcat và MariaDB.
- Tạo feature branch.
- Thống nhất package, Bean, URL mapping và các class dùng chung.

### Giai đoạn 2 – Phát triển chức năng cơ bản

- Thành viên 1: Authentication & User Management.
- Thành viên 2: Textbook & Category Management.
- Thành viên 3: Favorites & Reviews.

Các module được phát triển song song theo phạm vi đã thống nhất.

### Giai đoạn 3 – Tích hợp

- Tạo Pull Request vào `develop`.
- Review và xử lý lỗi.
- Kiểm tra sự tương thích giữa các module.
- Chạy thử các luồng chức năng liên kết.

### Giai đoạn 4 – Kiểm thử và hoàn thiện

- Kiểm thử Guest, User và Admin.
- Kiểm thử CRUD.
- Kiểm thử yêu thích và đánh giá.
- Kiểm tra các trường hợp nhập dữ liệu không hợp lệ.
- Kiểm tra phân quyền và bảo mật cơ bản.
- Hoàn thiện giao diện.

### Giai đoạn 5 – Phát triển nâng cao

Chỉ bắt đầu khi toàn bộ chức năng cơ bản đã hoàn thành và tích hợp ổn định.

- Phân trang.
- Tìm kiếm nhiều điều kiện.
- Thống kê Dashboard.
- Kiểm duyệt đánh giá.
- Yêu cầu bổ sung giáo trình.

### Giai đoạn 6 – Nộp sản phẩm

- Kiểm thử tổng thể.
- Cập nhật README và tài liệu báo cáo.
- Chuẩn bị slide.
- Chuẩn bị dữ liệu demo.
- Merge phiên bản hoàn thiện từ `develop` sang `main`.

---

**Nguyên tắc chung của nhóm:** Hoàn thành chức năng cơ bản trước, tuân thủ kiến trúc MVC, sử dụng chung database và quy ước code, review trước khi tích hợp. Mục tiêu là xây dựng một sản phẩm hoàn chỉnh, có thể chạy và trình diễn thực tế.