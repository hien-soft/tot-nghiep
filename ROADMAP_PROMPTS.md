# LỘ TRÌNH TRIỂN KHAI & CÂU LỆNH PROMPT MẪU CHO ANTIGRAVITY
## DỰ ÁN: WEBSITE & QUẢN TRỊ HKD-HIENSOFT (NO BACKEND - SQLITE WASM)

---

## 1. LỘ TRÌNH TRIỂN KHAI TỪNG BƯỚC (STEP-BY-STEP ROADMAP)

Để đảm bảo mã nguồn sinh ra hoàn hảo, không bị thiếu sót và chạy mượt mà ngay trên máy tính của bạn, quá trình phát triển được chia thành 5 giai đoạn:

```text
Giai đoạn 1: Thiết lập Cơ sở dữ liệu SQLite Client-side & Thư viện (js/db.js)
       ↓
Giai đoạn 2: Xây dựng Hệ thống Phong cách & Giao diện chuẩn (css/style.css, css/admin.css)
       ↓
Giai đoạn 3: Triển khai các Trang Giao diện Người dùng (index.html, about.html, news.html, contact.html)
       ↓
Giai đoạn 4: Triển khai Trang Quản trị CSM & Hệ thống CRUD SQLite (admin.html, js/admin.js)
       ↓
Giai đoạn 5: Tích hợp Bản đồ Google Maps, YouTube Embed & Kiểm thử tổng thể
```

---

## 2. CÁC CÂU LỆNH PROMPT MẪU DÀNH CHO BẠN KHI DÙNG ANTIGRAVITY

Bạn có thể sao chép trực tiếp các đoạn Prompt dưới đây và gửi cho Antigravity để Antigravity tự động tạo từng phần mã nguồn theo chuẩn:

---

### PROMPT 1: KHỞI TẠO CSDL SQLITE WEBASSEMBLY (`js/db.js`)

```markdown
Hãy đọc tài liệu `DATABASE_SPEC.md` và `ANTIGRAVITY.md` trong thư mục dự án, sau đó tạo file `js/db.js` với các yêu cầu sau:
1. Tải và khởi tạo thư viện `sql.js` (SQLite WebAssembly) qua CDN chính thức của cdnjs (`sql-wasm.js` và `sql-wasm.wasm`).
2. Tích hợp cơ chế tự động nạp và lưu trữ dữ liệu nhị phân SQLite vào `IndexedDB` của trình duyệt dưới khóa `hkd_hiensoft_sqlite_db`.
3. Nếu lần đầu mở trang (chưa có dữ liệu trong IndexedDB), hãy tự động chạy toàn bộ script DDL tạo bảng (`company_info`, `services`, `articles`, `contacts`, `admin_auth`) và nạp đầy đủ Seed Data mẫu chuẩn tiếng Việt cho HKD-HIENSOFT đã mô tả trong `DATABASE_SPEC.md`.
4. Cung cấp đối tượng toàn cục `window.AppDB` với các hàm tiện ích:
   - `AppDB.init()`: Khởi động engine và nạp DB.
   - `AppDB.query(sql, params)`: Trả về mảng Object chứa kết quả SELECT.
   - `AppDB.run(sql, params)`: Thực thi INSERT/UPDATE/DELETE và tự động lưu vào IndexedDB.
   - `AppDB.exportFile()`: Tải file `hkd_hiensoft.sqlite` về máy tính người dùng.
   - `AppDB.importFile(file)`: Đọc file SQLite tải lên từ máy tính và ghi đè vào IndexedDB.
   - `AppDB.resetDefaults()`: Đưa cơ sở dữ liệu về lại mẫu ban đầu.
5. Đảm bảo mã nguồn JavaScript thuần ES6+, xử lý Promise/Async-Await mượt mà, có cơ chế bắt lỗi an toàn (try-catch).
```

---

### PROMPT 2: XÂY DỰNG TOÀN BỘ CSS PHONG CÁCH SÁNG (`css/style.css` & `css/admin.css`)

```markdown
Hãy đọc tài liệu `DESIGN_SYSTEM.md` và kiểm tra file logo tại `Images/logo.webp`, sau đó tạo file `css/style.css` và `css/admin.css` với các yêu cầu sau:
1. `css/style.css`:
   - Định nghĩa đầy đủ `:root` CSS variables với bảng màu chuẩn trích xuất từ logo: Màu chính `--color-primary: #F46627`, màu phụ `--color-secondary: #E5A823`, nền sáng `--color-bg-body: #F8FAFC`, bề mặt trắng `--color-bg-surface: #FFFFFF`, chữ đậm `--color-text-main: #0F172A`, viền `--color-border: #E2E8F0`.
   - Thiết lập CSS Reset hiện đại, Typography Google Font `Be Vietnam Pro` và `Inter` hỗ trợ dấu tiếng Việt cực đẹp.
   - Định dạng Header/Navbar dính (Sticky Header), thanh tìm kiếm, menu đa cấp, nút hành động (Button Primary, Button Outline).
   - Định dạng các Section: Hero Banner công nghệ, Lưới 4 dịch vụ cốt lõi (Hạ tầng, Mail server, Phát triển phần mềm, Outsource), Khối Về Chúng Tôi, Khối Video YouTube, Lưới Tin tức, Form Liên Hệ.
   - Định dạng Footer chuẩn 4 cột: Cột 1 Giới thiệu & Kênh YouTube, Cột 2 Dịch vụ, Cột 3 Liên kết nhanh, Cột 4 (bên phải cuối trang) chứa khung nhúng Google Maps iframe bo góc 10px kèm địa chỉ.
   - Đảm bảo 100% Responsive cho Mobile, Tablet và Desktop bằng CSS Flexbox và Grid thuần (không dùng thư viện ngoài).
2. `css/admin.css`:
   - Giao diện Admin Dashboard hiện đại, chuyên nghiệp, tông màu sáng sạch sẽ.
   - Bố cục Sidebar bên trái, Topbar ở trên, Nội dung chính dạng Data Table với các nút thao tác Sửa/Xóa/Thêm mới, Form Modal popup, Badge trạng thái nhiều màu.
```

---

### PROMPT 3: TẠO TRANG CHỦ (`index.html`) VÀ LOGIC HIỂN THỊ (`js/main.js`)

```markdown
Hãy đọc `PROJECT_SPEC.md` và `DESIGN_SYSTEM.md`, sau đó tạo file `index.html` và `js/main.js`:
1. `index.html`:
   - Cấu trúc HTML5 ngữ nghĩa đầy đủ thẻ meta SEO tiếng Việt, Favicon từ `Images/logo.webp`, FontAwesome CDN, Google Fonts.
   - Navbar hiển thị logo `Images/logo.webp`, tên thương hiệu HKD-HIENSOFT, menu liên kết: Trang Chủ, Về Chúng Tôi, Dịch Vụ, Tin Tức, Liên Hệ, nút CTA "Nhận Báo Giá".
   - Hero Section: Slogan công nghệ, nút khám phá dịch vụ và nút gọi hotline.
   - Thống kê nổi bật (Counter Stats: 10+ năm kinh nghiệm, 500+ dự án, 99.9% uptime).
   - Khối 4 Dịch vụ chính: Lấy dữ liệu động từ SQLite (`ha-tang`, `mail-server`, `phat-trien-phan-mem`, `outsource`) hoặc hiển thị tĩnh mượt mà dự phòng.
   - Khối Giới Thiệu Tóm Tắt về HKD-HIENSOFT kèm nút xem chi tiết dẫn đến `about.html`.
   - Khối Video YouTube nhúng chính thức giới thiệu năng lực công nghệ của HKD-HIENSOFT.
   - Khối Tin Tức Công Nghệ Mới Nhất (3 bài viết mới nhất).
   - Khối CTA nền cam thương hiệu `#F46627`.
   - Footer 4 cột chuẩn: Bên phải cuối trang là Google Maps nhúng iframe tương tác trực tiếp vị trí công ty, bên trái có link Kênh YouTube.
2. `js/main.js`:
   - Tự động gọi `AppDB.init()` khi tải trang.
   - Lấy dữ liệu từ SQLite để render linh hoạt danh sách dịch vụ và tin tức mới nhất.
   - Xử lý tương tác Mobile menu (Hamburger menu toggle).
   - Xử lý gửi Form liên hệ nhanh: validate dữ liệu, tự động lưu vào bảng `contacts` trong SQLite và hiển thị thông báo popup Toast thành công.
```

---

### PROMPT 4: TẠO TRANG VỀ CHÚNG TÔI, TIN TỨC VÀ LIÊN HỆ (`about.html`, `news.html`, `contact.html`)

```markdown
Hãy đọc `PROJECT_SPEC.md`, sau đó tạo 3 trang: `about.html`, `news.html` và `contact.html` tuân thủ cùng phong cách giao diện và chung Header/Footer:
1. `about.html`:
   - Giới thiệu chi tiết HKD-HIENSOFT, câu chuyện thương hiệu, Sứ mệnh, Tầm nhìn, 4 Giá trị cốt lõi (Tận tâm, Chính xác, Đột phá, Minh bạch), Đội ngũ chuyên gia và Năng lực hạ tầng/phần mềm.
2. `news.html` và `news-detail.html`:
   - Hiển thị danh sách các bài viết kiến thức công nghệ về Hạ tầng, Mail server, Phần mềm may đo, Outsource.
   - Tích hợp bộ lọc danh mục và ô tìm kiếm bài viết trực tiếp trên SQLite.
   - Nhấp vào bài viết sẽ mở trang `news-detail.html?id=...` đọc nội dung từ CSDL SQLite.
3. `contact.html`:
   - Bố cục 2 cột: Cột trái là thông tin công ty (Địa chỉ, Hotline, Email, Giờ làm việc) kèm bản đồ Google Maps; Cột phải là Biểu mẫu gửi yêu cầu tư vấn/báo giá.
   - Khi khách hàng nhấn gửi form, lưu thông tin vào bảng `contacts` trong SQLite, hiển thị thông báo cảm ơn và hướng dẫn liên hệ trực tiếp.
```

---

### PROMPT 5: TẠO TRANG QUẢN TRỊ CSM ĐẦY ĐỦ CRUD (`admin.html` & `js/admin.js`)

```markdown
Hãy đọc tài liệu `CMS_SPEC.md` và `DATABASE_SPEC.md`, sau đó tạo file `admin.html` và `js/admin.js`:
1. Màn hình Đăng nhập (Login):
   - Form yêu cầu Tên đăng nhập & Mật khẩu (mặc định: admin / admin123).
   - Xác thực mật khẩu bằng SHA-256 qua SQLite bảng `admin_auth`. Lưu session đăng nhập vào `sessionStorage`.
2. Giao diện Quản trị viên (Sau khi đăng nhập):
   - Sidebar chọn module: 📊 Tổng Quan, ⚙️ Dịch Vụ, 📰 Tin Tức, ✉️ Yêu Cầu Liên Hệ, 🏢 Cấu Hình Cty & Map/YouTube, 💾 Sao Lưu CSDL.
   - Dashboard: Đếm tổng số Dịch vụ, Bài viết, Yêu cầu liên hệ mới, Dung lượng CSDL.
3. Chức năng CRUD hoàn chỉnh:
   - **Quản lý Dịch vụ**: Xem danh sách, Thêm dịch vụ mới, Sửa thông tin dịch vụ, Xóa dịch vụ, Bật/tắt hiển thị.
   - **Quản lý Tin tức**: Xem danh sách, Thêm bài viết mới, Sửa bài viết, Xóa bài viết, Lọc theo danh mục.
   - **Quản lý Yêu cầu Liên hệ**: Xem danh sách khách gửi từ form, Xem chi tiết nội dung, Đổi trạng thái (NEW -> PROCESSING -> CONTACTED -> COMPLETED), Ghi chú, Xóa yêu cầu.
   - **Cấu hình Công ty**: Cập nhật Tên cty, Hotline, Email, Địa chỉ, Mã nhúng Google Map iframe góc dưới bên phải, Link Kênh & Video YouTube.
   - **Sao lưu & Phục hồi CSDL SQLite**: Nút xuất tải file `hkd_hiensoft.sqlite` về máy; Nút tải file `.sqlite` từ máy tính lên để ghi đè; Nút khôi phục dữ liệu mẫu ban đầu.
4. Mỗi thao tác Thêm/Sửa/Xóa phải tự động cập nhật vào `IndexedDB` và làm mới bảng dữ liệu tức thì không cần tải lại toàn trang.
```

---

### PROMPT TỔNG LỰC (ALL-IN-ONE PROMPT): NẾU BẠN MUỐN ANTIGRAVITY LÀM TOÀN BỘ TRONG 1 LẦN

```markdown
Xin chào Antigravity! Tôi muốn bạn đọc toàn bộ các file đặc tả trong dự án: `ANTIGRAVITY.md`, `PROJECT_SPEC.md`, `DESIGN_SYSTEM.md`, `DATABASE_SPEC.md`, `CMS_SPEC.md`.
Sau đó, hãy tạo toàn bộ mã nguồn hoàn chỉnh cho website HKD-HIENSOFT bao gồm:
1. `js/db.js`: Quản lý SQLite WebAssembly (`sql.js`), đồng bộ IndexedDB, đầy đủ Seed Data và hàm Export/Import file `.sqlite`.
2. `css/style.css`: Giao diện phong cách sáng hiện đại, màu sắc dựa theo `Images/logo.webp` (`#F46627`, `#E5A823`), responsive 100%.
3. `css/admin.css`: Giao diện trang quản trị CSM chuyên nghiệp.
4. `index.html` và `js/main.js`: Trang chủ đầy đủ 4 dịch vụ (Hạ tầng, Mail server, Phát triển phần mềm theo yêu cầu, Outsource), video YouTube, form liên hệ và footer có Google Maps nhúng bên phải cuối trang.
5. `about.html`: Trang Về Chúng Tôi.
6. `news.html` & `news-detail.html`: Trang Tin tức công nghệ đọc dữ liệu từ SQLite.
7. `contact.html`: Trang Liên hệ thu thập thông tin lưu vào SQLite.
8. `admin.html` và `js/admin.js`: Trang CSM Quản trị hệ thống với đầy đủ chức năng CRUD cho tất cả các module trên, đăng nhập bảo mật và sao lưu file `.sqlite`.
Hãy đảm bảo mọi file hoạt động gắn kết hoàn hảo, không có lỗi console, không cần backend server nào!
```
