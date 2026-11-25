# ĐẶC TẢ HỆ THỐNG QUẢN TRỊ NỘI DUNG (CSM / CMS SPECIFICATION)
## TRANG QUẢN TRỊ HỆ THỐNG: `admin.html`
## ĐẦY ĐỦ CÁC TÍNH NĂNG CRUD TRÊN NỀN TẢNG SQLITE TRÌNH DUYỆT

---

## 1. MỤC TIÊU & PHẠM VI HỆ THỐNG CSM / CMS
- **Tên trang**: Trang Quản Trị HKD-HIENSOFT (`admin.html`).
- **Mục đích**: Cung cấp giao diện trực quan, chuyên nghiệp cho người quản trị website thực hiện toàn bộ các thao tác **CRUD (Create - Read - Update - Delete)** trên cơ sở dữ liệu SQLite mà không cần cài đặt phần mềm backend hay môi trường máy chủ phức tạp.
- **Tính tiện lợi**: Chạy trực tiếp trên trình duyệt, dữ liệu lưu tự động vào `IndexedDB`, có thể xuất nhập file `.sqlite` linh hoạt.

---

## 2. BẢO MẬT & ĐĂNG NHẬP CỤC BỘ (CLIENT-SIDE AUTHENTICATION)
- **Cơ chế xác thực**:
  - Khi chưa đăng nhập: Hiển thị màn hình đăng nhập (Modal / Login Screen) yêu cầu Tên đăng nhập & Mật khẩu.
  - Mật khẩu được băm (hash) bằng thuật toán chuẩn **SHA-256** (sử dụng `crypto.subtle.digest('SHA-256', ...)` có sẵn trong JavaScript hiện đại) và so khớp với bảng `admin_auth` trong SQLite.
  - Thông tin phiên đăng nhập được lưu tạm thời vào `sessionStorage` (`hkd_admin_token`).
  - Nút Đăng xuất (`Logout`): Xóa session và đưa người dùng trở lại màn hình đăng nhập.
  - **Tài khoản quản trị mặc định ban đầu**:
    - Tên đăng nhập: `admin`
    - Mật khẩu: `admin123` *(Có chức năng đổi mật khẩu trong phần cài đặt)*.

---

## 3. BỐ CỤC GIAO DIỆN QUẢN TRỊ (ADMIN LAYOUT & WORKSPACE)

```text
+-----------------------------------------------------------------------------------------+
|                                    TOPBAR ADMIN                                         |
| [LOGO HKD-HIENSOFT] CSM Portal       | [Trạng thái SQLite: Đã kết nối] | Xin chào: Admin |
+-----------------------------------------------------------------------------------------+
|     SIDEBAR MENU     |                               NỘI DUNG CHÍNH                     |
|                      |                                                                  |
| - 📊 Tổng Quan       | +--------------------------------------------------------------+ |
|   (Dashboard)        | | THỐNG KÊ NHANH (CARDS)                                       | |
|                      | | [4 Dịch Vụ] | [3 Bài Viết] | [2 Yêu Cầu Mới] | [DB: 120 KB]   | |
| - ⚙️ Quản Lý Dịch Vụ | +--------------------------------------------------------------+ |
|   (Hạ tầng, Mail...) |                                                                  |
|                      | +--------------------------------------------------------------+ |
| - 📰 Quản Lý Tin Tức | | KHU VỰC THAO TÁC / BẢNG DỮ LIỆU                              | |
|   (Articles CRUD)    | | [Nút Thêm Mới +]   [Ô Tìm Kiếm...]   [Lọc...]                 | |
|                      | |                                                              | |
| - ✉️ Yêu Cầu Liên Hệ | | BẢNG DỮ LIỆU (DATA TABLE)                                    | |
|   (Khách hàng gửi)   | | STT | Tên | Danh mục / Trạng thái | Ngày tạo | Hành động      | |
|                      | |  1  | ... | ...                   | ...      | [Sửa]  [Xóa]   | |
| - 🏢 Cấu Hình Cty    | +--------------------------------------------------------------+ |
|   (Map, YouTube, info)                                                                  |
| - 💾 Sao Lưu CSDL    |                                                                  |
|   (Export / Import)  |                                                                  |
+-----------------------------------------------------------------------------------------+
```

---

## 4. CHI TIẾT TỪNG MODULE QUẢN LÝ (CRUD MODULES)

### 4.1. Module 1: Quản Lý Dịch Vụ (`services`)
Phục vụ quản lý 4 dịch vụ cốt lõi (Hạ tầng, Mail server, Phát triển phần mềm theo yêu cầu, Outsource) và mở rộng dịch vụ mới.

- **Read (Xem danh sách)**:
  - Hiển thị bảng gồm: Icon, Tên dịch vụ, Slug URL, Tóm tắt ngắn, Thứ tự hiển thị, Trạng thái (Đang hiển thị / Tạm ẩn), Nút thao tác.
  - Nút gạt nhanh bật/tắt trạng thái hiển thị (`is_active = 1 / 0`).
- **Create (Thêm mới dịch vụ)**:
  - Mở Modal Thêm Dịch Vụ với các trường:
    - Tên dịch vụ (Text, bắt buộc, tự động tạo slug).
    - Icon minh họa (Chọn FontAwesome hoặc SVG).
    - Đoạn giới thiệu tóm tắt (Textarea ngắn).
    - Nội dung giải pháp chi tiết (HTML/Rich Editor).
    - Các điểm nổi bật (Nhập từng dòng, tự động chuyển thành JSON array).
    - Thứ tự sắp xếp (Số nguyên).
    - Trạng thái kích hoạt (Checkbox).
- **Update (Chỉnh sửa dịch vụ)**:
  - Nhấn nút "Sửa" -> Modal tự động điền toàn bộ thông tin hiện tại của dịch vụ đó.
  - Người dùng sửa đổi và nhấn *"Lưu thay đổi"*.
  - Thực thi câu lệnh `UPDATE services SET ... WHERE id = ?`.
  - Tự động lưu ra IndexedDB và cập nhật ngay lập tức giao diện.
- **Delete (Xóa dịch vụ)**:
  - Nhấn nút "Xóa" -> Hộp thoại xác nhận an toàn: *"Bạn có chắc chắn muốn xóa dịch vụ này không?"*.
  - Nếu xác nhận: `DELETE FROM services WHERE id = ?`.

---

### 4.2. Module 2: Quản Lý Tin Tức & Bài Viết (`articles`)
Phục vụ cập nhật bài viết chia sẻ kinh nghiệm công nghệ, thông báo của công ty.

- **Read (Xem danh sách)**:
  - Bảng hiển thị: Ảnh thu nhỏ, Tiêu đề bài viết, Danh mục (Hạ tầng, Mail Server, Phần Mềm, Outsource), Lượt xem, Ngày đăng, Trạng thái (Xuất bản / Nháp).
  - Thanh tìm kiếm bài viết theo từ khóa và bộ lọc theo danh mục.
- **Create (Thêm mới bài viết)**:
  - Form thêm bài viết:
    - Tiêu đề bài viết.
    - Danh mục (Dropdown: Hạ tầng, Mail Server, Phần mềm, Outsource, Tin doanh nghiệp).
    - Ảnh đại diện (URL ảnh hoặc chọn tải ảnh lên tự động chuyển thành Base64).
    - Tóm tắt bài viết (Meta description).
    - Nội dung chi tiết (Soạn thảo văn bản có định dạng tiêu đề, danh sách, in đậm).
    - Tác giả (Mặc định: HKD-HIENSOFT Tech Team).
    - Tình trạng: Xuất bản ngay (`is_published = 1`) hoặc Lưu nháp (`0`).
- **Update (Sửa bài viết)**:
  - Chỉnh sửa nội dung, tiêu đề, ảnh và cập nhật trường `updated_at`.
- **Delete (Xóa bài viết)**:
  - Xóa bài viết khỏi cơ sở dữ liệu SQLite sau khi xác nhận.

---

### 4.3. Module 3: Quản Lý Yêu Cầu Liên Hệ Khách Hàng (`contacts`)
Nhận và quản lý các thông tin gửi từ biểu mẫu liên hệ trang chủ và `contact.html`.

- **Read (Xem danh bạ khách hàng tiềm năng)**:
  - Bảng danh sách: Thời gian gửi, Họ và tên khách hàng, Số điện thoại/Zalo, Email, Tên công ty, Dịch vụ yêu cầu, Trạng thái xử lý.
  - Nhấp vào hàng để xem cửa sổ chi tiết đầy đủ nội dung yêu cầu của khách hàng.
  - Phân loại bằng huy hiệu màu sắc trực quan:
    - `NEW` (Màu xanh dương): Yêu cầu mới nhận.
    - `PROCESSING` (Màu vàng): Đang liên hệ khảo sát.
    - `CONTACTED` (Màu tím): Đã gửi báo giá.
    - `COMPLETED` (Màu xanh lá): Đã chốt hợp đồng / Hoàn tất.
- **Update (Cập nhật tiến độ xử lý)**:
  - Đổi trạng thái xử lý yêu cầu.
  - Thêm ghi chú nội bộ (Ví dụ: *"Đã gọi điện lúc 10h, khách hẹn gửi báo giá hạ tầng 3 máy chủ qua email"*).
- **Delete (Xóa liên hệ)**:
  - Xóa các liên hệ spam hoặc dữ liệu thử nghiệm.
- **Export Data**:
  - Nút *"Xuất danh sách ra Excel/CSV"* để nhân viên kinh doanh tải về lưu trữ hoặc nhập vào CRM khác.

---

### 4.4. Module 4: Cấu Hình Công Ty & Bản Đồ / YouTube (`company_info`)
Cập nhật thông tin toàn cục của website, đặc biệt là phần chân trang (Footer).

- **Các trường quản lý**:
  - Tên doanh nghiệp: `HKD-HIENSOFT`.
  - Slogan thương hiệu.
  - Số điện thoại Hotline & Số Zalo tư vấn.
  - Email tiếp nhận liên hệ chính thức.
  - Địa chỉ văn phòng / trụ sở công ty.
  - **Liên kết nhúng Google Maps iframe (Hiển thị góc dưới bên phải Footer)**:
    - Quản trị viên chỉ cần dán mã nhúng `<iframe src="..."></iframe>` hoặc link Google Maps vào đây, toàn bộ chân trang sẽ tự động cập nhật bản đồ mới.
  - **Kênh YouTube & Video YouTube giới thiệu**:
    - Đường dẫn kênh YouTube chính thức.
    - Mã nhúng / Link video YouTube giới thiệu giải pháp công nghệ (hiển thị trên trang chủ và footer).
  - Nội dung tóm tắt giới thiệu (Footer) & Nội dung giới thiệu đầy đủ (Trang Về Chúng Tôi).
- **Hành động**: Nhấn nút *"Cập Nhật Thông Tin"* -> Lưu trực tiếp vào bảng `company_info`.

---

### 4.5. Module 5: Quản Lý Cơ Sở Dữ Liệu SQLite (Backup & Restore)
Đảm bảo an toàn dữ liệu 100% cho người dùng khi chạy không cần server.

1. **Xuất file CSDL (.sqlite)**:
   - Nhấn nút: *"Tải Bản Sao Lưu SQLite (.sqlite)"*.
   - Hệ thống gọi `AppDB.exportFile()`, sinh file nhị phân `hkd_hiensoft_backup_[YYYYMMDD].sqlite` và tải về máy tính qua trình duyệt.
   - File này có thể mở bằng bất kỳ phần mềm SQLite nào (DB Browser for SQLite, DBeaver, VS Code SQLite Viewer,...).
2. **Nhập file CSDL (.sqlite / .db)**:
   - Khu vực kéo thả hoặc nút bấm chọn file SQLite từ máy tính.
   - Khi người dùng chọn file, hệ thống đọc binary `FileReader`, nạp trực tiếp vào `sql.js`, ghi đè vào `IndexedDB` và làm mới giao diện ngay lập tức.
3. **Khôi phục dữ liệu ban đầu (Reset to Factory Defaults)**:
   - Dùng khi người dùng muốn đưa website về trạng thái dữ liệu mẫu chuẩn của HKD-HIENSOFT.
