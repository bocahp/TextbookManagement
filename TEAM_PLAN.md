# Ke hoach phan cong TextbookHub

## Vai tro

### Thanh vien 1 – Dieu phoi project, tai khoan va phan quyen
- Quan ly repository, Maven project chung va tich hop.
- Phat trien UserBean, UserDAO, UserBO.
- Login, Register, Logout, Session.
- AuthenticationFilter va AdminFilter.
- Quan ly tai khoan Admin neu con thoi gian.
- Branch: `feature/auth-access`.

### Thanh vien 2 – Quan ly giao trinh va danh muc
- CategoryBean/DAO/BO/Servlet/JSP.
- TextbookBean/DAO/BO/Servlet/JSP.
- Xem danh sach, chi tiet, tim kiem, them, cap nhat, xoa.
- Chi Admin duoc thay doi du lieu; Guest va User duoc xem/tim kiem.
- Branch: `feature/textbooks`.

### Thanh vien 3 – Tuong tac cua sinh vien
- FavoriteBean/DAO/BO/Servlet/JSP.
- ReviewBean/DAO/BO/Servlet/JSP.
- Them/xoa yeu thich; tao/sua/xoa danh gia cua chinh minh.
- Sau khi hoan thanh phan bat buoc, co the lam TextbookRequestBean/DAO/BO/Servlet/JSP.
- Branch: `feature/favorites-reviews`.

## Thu tu uu tien
1. Bat buoc: xac thuc, phan quyen, xem/tim kiem giao trinh, CRUD giao trinh, CRUD danh muc.
2. Mo rong: yeu thich va danh gia.
3. Neu con thoi gian: yeu cau bo sung giao trinh va trang quan tri/thong ke.

## Quy uoc chung
- Java source/release 17; Tomcat 9; `javax.servlet` 4.0.1; Maven WAR; MySQL/MariaDB.
- Package va ten truong Bean phai theo dung project scaffold, khong tu y doi ten.
- JSP chi dung EL/JSTL de hien thi; khong viet JDBC, SQL hoac goi DAO/BO trong JSP.
- Servlet goi BO; BO goi DAO; DAO truy cap Database.
- Dung `PreparedStatement` va try-with-resources.
- Request GET chi doc/tim kiem/mo form; POST dung cho create/update/delete.
- Dang ky moi mac dinh role `USER`; khong cho User tu nang quyen.
- Khong commit `.idea/`, `target/`, file IDE ca nhan, password hoac thong tin ket noi rieng.

## Quy trinh Git
1. `main`: ban on dinh de nop.
2. `develop`: nhanh tich hop cua nhom.
3. Moi thanh vien lam tren nhanh `feature/...` tu `develop`.
4. Commit nho, message ro rang.
5. Push nhanh va tao Pull Request vao `develop`.
6. It nhat mot thanh vien khac review truoc khi merge.
7. Khong push truc tiep vao `main`; khong force-push nhanh dung chung.

## Definition of Done cho moi chuc nang
- Bean/DAO/BO/Servlet/JSP duoc dat dung package va URL da thong nhat.
- Kiem tra phan quyen o server-side.
- Du lieu nhap duoc validate o BO; SQL dung PreparedStatement.
- Co thong bao thanh cong/that bai.
- Build Maven thanh cong va da kiem tra chuc nang tren Tomcat/MySQL truoc khi merge.
