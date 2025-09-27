# Cookie Session Authentication
 
## Giới thiệu
Repo này minh họa cơ chế **Cookie-Session Authentication** trong Node.js kết hợp MongoDB.  
Ứng dụng có các chức năng:
- Đăng ký (Register)
- Đăng nhập (Login)
- Quản lý cookie & session
- Đăng xuất (Logout)

Kết quả test được lưu trong thư mục `result_test_img/`.

---

##  Kết quả test

### 1. Đăng ký (Register)
![Register](result_test_img/register.png)

### 2. Đăng nhập (Login)
![Login](result_test_img/login.png)

### 3. Cookie sau khi Login
![Cookie After Login](result_test_img/cookie_after_login.png)

### 4. Kiểm tra trong Database
![Check in Database](result_test_img/check_in_database.png)  
![Check in Database 1](result_test_img/check_in_database1.png)

### 5. Kiểm tra Session sau Login
![Check Session After Login](result_test_img/check_session_afterLogin.png)

### 6. Đăng xuất (Logout)
![Logout](result_test_img/logout.png)

### 7. Cookie sau khi Logout
![Cookie After Logout](result_test_img/cookie_after_logout.png)

### 8. Kiểm tra Session sau Logout
![Check Session After Logout](result_test_img/check_session_afterLogout.png)

---

##  Kết luận
- Cookie và session được tạo khi người dùng login và xóa khi logout
- Thông tin session được lưu trong MongoDB.  
- Sau khi logout, session và cookie bị xóa khỏi DB.  
