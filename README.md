# BỘ HỒ SƠ ĐẶC TẢ KỸ THUẬT WEBSITE & QUẢN TRỊ HKD-HIENSOFT
### HƯỚNG DẪN DÀNH CHO GOOGLE ANTIGRAVITY AGENT

Chào mừng bạn đến với dự án xây dựng Website & Hệ thống Quản trị Nội dung (CSM) cho thương hiệu **HKD-HIENSOFT**!

Dự án này được thiết kế theo tiêu chuẩn hiện đại, **100% không cần backend (Serverless Client-Side)**, sử dụng **HTML5, CSS3, JavaScript thuần** kết hợp cơ sở dữ liệu **SQLite chạy trực tiếp trên trình duyệt qua WebAssembly (sql.js)**.

---

## 📁 DANH MỤC CÁC TÀI LIỆU .MD ĐÃ TẠO

Toàn bộ các tài liệu đặc tả chi tiết đã được khởi tạo sẵn trong thư mục dự án để Antigravity đọc và thực thi:

| STT | Tên File | Vai Trò & Mục Đích |
| :---: | :--- | :--- |
| 1 | [`ANTIGRAVITY.md`](file:///d:/Dev/tot-nghiep/ANTIGRAVITY.md) | **Chỉ thị cốt lõi**: Quy tắc bắt buộc, ràng buộc kỹ thuật (No backend, SQLite WASM, tông sáng, logo colors), quy chuẩn mã nguồn. |
| 2 | [`PROJECT_SPEC.md`](file:///d:/Dev/tot-nghiep/PROJECT_SPEC.md) | **Đặc tả dự án & tính năng**: Chi tiết 4 dịch vụ cốt lõi (Hạ tầng, Mail server, Phần mềm, Outsource), cấu trúc từng trang (`index.html`, `about.html`, `news.html`, `contact.html`), Footer có Google Maps bên phải & YouTube. |
| 3 | [`DESIGN_SYSTEM.md`](file:///d:/Dev/tot-nghiep/DESIGN_SYSTEM.md) | **Hệ thống thiết kế UI/UX**: Phân tích màu trích xuất trực tiếp từ `Images/logo.webp` (`#F46627`, `#E5A823`), font tiếng Việt, button, card, CSS Variables. |
| 4 | [`DATABASE_SPEC.md`](file:///d:/Dev/tot-nghiep/DATABASE_SPEC.md) | **Đặc tả CSDL SQLite**: Lược đồ bảng (`services`, `articles`, `contacts`, `company_info`, `admin_auth`), tập lệnh SQL DDL/DML nạp dữ liệu mẫu ban đầu, cơ chế lưu IndexedDB và xuất/nhập file `.sqlite`. |
| 5 | [`CMS_SPEC.md`](file:///d:/Dev/tot-nghiep/CMS_SPEC.md) | **Đặc tả hệ thống quản trị CSM**: Giao diện quản trị `admin.html`, bảo mật đăng nhập, đầy đủ tính năng CRUD cho Dịch vụ, Tin tức, Yêu cầu liên hệ, Cấu hình công ty, Sao lưu CSDL. |
| 6 | [`ROADMAP_PROMPTS.md`](file:///d:/Dev/tot-nghiep/ROADMAP_PROMPTS.md) | **Lộ trình & Prompt mẫu**: 5 câu lệnh prompt mẫu chi tiết từng giai đoạn và 1 Prompt tổng lực để bạn ra lệnh cho Antigravity sinh toàn bộ mã nguồn. |

---

## 🎯 CÁC YÊU CẦU ĐÃ ĐƯỢC CHUẨN HÓA

1. **Thương hiệu & Dịch vụ**:
   - Tên: **HKD-HIENSOFT**
   - 4 Dịch vụ chính:
     - 🖥️ **Hạ tầng**: Máy chủ, mạng LAN/WAN, ảo hóa VMware/Proxmox, an ninh mạng, sao lưu tự động.
     - ✉️ **Mail server**: Email doanh nghiệp theo tên miền riêng, chuẩn SPF/DKIM/DMARC vào Inbox 99%, chống spam/virus.
     - 💻 **Phát triển phần mềm theo yêu cầu**: May đo phần mềm quản trị (ERP mini, CRM), Web App, Mobile App theo quy trình doanh nghiệp.
     - 👥 **Outsource**: Cung cấp kỹ sư IT, gia công trọn gói hoặc cho thuê nhân lực theo dự án.
2. **Cơ sở dữ liệu SQLite & Không Backend**:
   - Chạy SQLite qua WebAssembly (`sql.js`).
   - Lưu trữ tự động vào `IndexedDB` của trình duyệt. Không lo mất dữ liệu khi F5 tải lại trang.
   - Hỗ trợ xuất file `hkd_hiensoft.sqlite` về máy tính hoặc nhập file `.sqlite` từ máy tính lên.
3. **Màu sắc & Giao diện**:
   - Tông màu sáng (`#F8FAFC`, `#FFFFFF`).
   - Màu chủ đạo lấy chính xác từ điểm ảnh của `Images/logo.webp`: Cam công nghệ (`#F46627`) và Vàng hổ phách (`#E5A823`).
4. **Phần Chân Trang (Footer)**:
   - Bản đồ Google Maps nhúng iframe tương tác ở **cột ngoài cùng bên phải cuối trang**.
   - Tích hợp liên kết và video **YouTube** giới thiệu năng lực công nghệ.
5. **Trang Quản Trị (CSM / Admin)**:
   - Quản lý CRUD toàn diện cho Dịch vụ, Tin tức, Yêu cầu khách hàng và Cấu hình thông tin.

---

## 🚀 HƯỚNG DẪN SỬ DỤNG CHO BẠN VỚI ANTIGRAVITY

### Cách 1: Tạo mã nguồn từng bước (Khuyên Dùng Để Kiểm Soát Chất Lượng)
1. Mở file [`ROADMAP_PROMPTS.md`](file:///d:/Dev/tot-nghiep/ROADMAP_PROMPTS.md).
2. Sao chép lần lượt từ **PROMPT 1** đến **PROMPT 5** và gửi cho Antigravity trong khung chat.
3. Antigravity sẽ lần lượt tạo ra `js/db.js`, `css/style.css`, `index.html`, `about.html`, `news.html`, `contact.html`, `admin.html` và `js/admin.js`.

### Cách 2: Yêu cầu Antigravity tạo toàn bộ chỉ với 1 câu lệnh
Bạn chỉ cần gửi nội dung của phần **PROMPT TỔNG LỰC (ALL-IN-ONE PROMPT)** trong file [`ROADMAP_PROMPTS.md`](file:///d:/Dev/tot-nghiep/ROADMAP_PROMPTS.md) cho Antigravity.

---

## 🌐 CÁCH CHẠY THỬ WEBSITE SAU KHI SINH MÃ NGUỒN
Vì là trang web tĩnh không cần backend, bạn có thể:
1. Nhấp đúp chuột trực tiếp vào file `index.html` hoặc `admin.html` để mở bằng trình duyệt (Chrome, Edge, Firefox).
2. Hoặc sử dụng extension **Live Server** trong VS Code / Antigravity để có trải nghiệm mượt mà nhất.
3. Khi triển khai thực tế, bạn chỉ cần tải toàn bộ thư mục này lên GitHub Pages, Vercel, Netlify, Cloudflare Pages hoặc bất kỳ hosting giá rẻ nào là website hoạt động ngay lập tức 24/7 với chi phí máy chủ bằng 0đ!
