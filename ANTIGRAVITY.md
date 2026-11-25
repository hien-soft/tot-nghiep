# ANTIGRAVITY DIRECTIVE: HKD-HIENSOFT WEBSITE & CMS

> **Tài liệu cấu hình chỉ thị cấp cao dành cho Google Antigravity Agent.**
> Antigravity PHẢI đọc và tuân thủ các quy tắc trong tài liệu này trước và trong suốt quá trình sinh mã nguồn (code generation).

---

## 1. TỔNG QUAN DỰ ÁN
- **Tên doanh nghiệp**: HKD-HIENSOFT
- **Lĩnh vực hoạt động**: Cung cấp giải pháp Công nghệ Thông tin, Hạ tầng mạng máy chủ và Phát triển phần mềm.
- **Sản phẩm / Dịch vụ chính**:
  1. **Hạ tầng (IT Infrastructure)**: Máy chủ, mạng doanh nghiệp, ảo hóa, an ninh mạng, lưu trữ dữ liệu.
  2. **Mail server**: Hệ thống thư điện tử chuyên nghiệp cho doanh nghiệp, bảo mật SPF/DKIM/DMARC, phòng chống spam/virus.
  3. **Phát triển phần mềm theo yêu cầu**: Thiết kế & lập trình Website, Web App, Mobile App, ERP/CRM theo quy trình riêng của khách hàng.
  4. **Outsource (Gia công phần mềm)**: Cung cấp đội ngũ kỹ sư IT, gia công module, vận hành và bảo trì hệ thống.
- **Trang giao diện người dùng (Client Pages)**:
  - Trang Chủ (`index.html`) tích hợp tổng quan giới thiệu và dịch vụ
  - Trang Về Chúng Tôi (`about.html`)
  - Trang Tin Tức (`news.html` & `news-detail.html`)
  - Trang Liên Hệ (`contact.html`)
- **Trang Quản trị (CMS / CSM Portal)**:
  - Trang Quản trị (`admin.html`) có đầy đủ CRUD cho tất cả module: Dịch vụ, Tin tức, Yêu cầu liên hệ, Thông tin công ty.

---

## 2. RÀNG BUỘC KỸ THUẬT BẮT BUỘC (CRITICAL CONSTRAINTS)

### 2.1. Không có Backend (100% Serverless & Client-Side)
- **Công nghệ**: HTML5 thuần, CSS3 hiện đại, JavaScript thuần (ES6+).
- **Tuyệt đối không dùng**: Node.js, Express, PHP, Python, Java, Ruby, C# backend server hay bất kỳ runtime server nào.
- Toàn bộ ứng dụng phải chạy mượt mà ngay trên trình duyệt web thông qua `file://` hoặc bất kỳ Static Hosting nào (GitHub Pages, Netlify, Vercel, Cloudflare Pages, Nginx tĩnh).

### 2.2. Cơ sở dữ liệu: SQLite WebAssembly (`sql.js`)
- Do không có backend, cơ sở dữ liệu **SQLite** được vận hành trực tiếp trong trình duyệt qua **WebAssembly** (`sql.js` CDN).
- **Cơ chế lưu trữ và đồng bộ**:
  - Dữ liệu SQLite được khởi tạo và lưu trữ nhị phân (`Uint8Array`) vào `IndexedDB` hoặc `localStorage` của trình duyệt.
  - Có chức năng xuất (Export) tải file `hkd_hiensoft.sqlite` về máy tính.
  - Có chức năng nhập (Import) nạp file SQLite `.db` hoặc `.sqlite` có sẵn để khôi phục dữ liệu.
  - Cung cấp sẵn cơ chế Seed Data (dữ liệu mẫu ban đầu) nếu cơ sở dữ liệu chưa được khởi tạo.

### 2.3. Bảng màu & Giao diện (Dựa trên `Images/logo.webp`)
- **Tông màu nền**: Nền sáng chủ đạo (Light Mode) sạch sẽ, hiện đại, mang phong cách công nghệ cao.
- **Màu sắc thương hiệu chính (Brand Palette)**:
  - **Màu chủ đạo (Primary)**: `#F46627` (Cam công nghệ rực rỡ từ logo).
  - **Màu phụ trợ (Secondary/Accent)**: `#E5A823` (Vàng ánh kim ấm áp từ logo).
  - **Màu nhấn đậm (Primary Dark)**: `#D35400` / `#C0392B`.
  - **Màu nền sáng (Background Light)**: `#F8FAFC` (Slate nhạt) và `#FFFFFF` (Trắng tinh khiết).
  - **Màu chữ chính (Text Main)**: `#0F172A` (Slate đậm, độ tương phản cao, dễ đọc).
  - **Màu chữ phụ (Text Muted)**: `#64748B`.
  - **Màu viền (Border)**: `#E2E8F0`.

### 2.4. Phần chân trang (Footer)
- Phía bên phải cuối trang: Nhúng bản đồ **Google Maps iframe** hiển thị vị trí trụ sở công ty.
- Tích hợp liên kết / nhúng video **YouTube** giới thiệu năng lực công nghệ hoặc kênh YouTube của HKD-HIENSOFT.
- Thông tin bản quyền, giấy phép kinh doanh, hotline, email liên hệ.

---

## 3. DANH SÁCH TÀI LIỆU CHI TIẾT TRONG BỘ SPEC
Antigravity cần đọc các tài liệu sau theo thứ tự trước khi thực hiện viết code:
1. `PROJECT_SPEC.md`: Đặc tả chi tiết tính năng từng trang, cấu trúc HTML và trải nghiệm người dùng.
2. `DESIGN_SYSTEM.md`: Thiết kế giao diện, mã màu, Typography, Button, Card, CSS Variables.
3. `DATABASE_SPEC.md`: Lược đồ CSDL SQLite, câu lệnh DDL `CREATE TABLE`, DML `INSERT` dữ liệu mẫu, và wrapper `db.js`.
4. `CMS_SPEC.md`: Đặc tả hệ thống Quản trị nội dung (CSM / Admin), giao diện CRUD và quy trình Import/Export SQLite.
5. `ROADMAP_PROMPTS.md`: Các kịch bản prompt chi tiết để sinh mã nguồn từng bước.

---

## 4. QUY TẮC SINH MÃ NGUỒN CHO ANTIGRAVITY (CODING CONVENTIONS)
- **Tổ chức thư mục chuẩn**:
  ```text
  /
  ├── Images/
  │   ├── logo.webp          (Logo hiện có)
  │   └── ...                (Các ảnh minh họa dịch vụ, banner)
  ├── css/
  │   ├── style.css          (CSS chính cho toàn bộ trang công khai)
  │   └── admin.css          (CSS riêng cho trang quản trị CMS)
  ├── js/
  │   ├── sql-wasm.js        (Thư viện sql.js hoặc nạp từ CDN uy tín)
  │   ├── db.js              (Module khởi tạo, truy vấn SQLite & lưu trữ IndexedDB)
  │   ├── main.js            (Logic render trang công khai, slider, mobile menu)
  │   └── admin.js           (Logic CRUD quản trị, export/import CSDL)
  ├── index.html             (Trang chủ HKD-HIENSOFT)
  ├── about.html             (Trang Về Chúng Tôi)
  ├── news.html              (Trang Tin tức & Kiến thức)
  ├── news-detail.html       (Trang Chi tiết bài viết tin tức)
  ├── contact.html           (Trang Liên hệ & Yêu cầu dịch vụ)
  └── admin.html             (Trang CSM / Quản trị hệ thống)
  ```
- **Semantic HTML**: Sử dụng đầy đủ `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`.
- **Responsive**: 100% thân thiện với thiết bị di động (Mobile, Tablet, Desktop) sử dụng CSS Flexbox & CSS Grid, không bắt buộc cài Bootstrap nặng nề nếu tự viết CSS tối ưu.
- **Tiếng Việt Unicode**: Toàn bộ file sử dụng mã hóa UTF-8, nội dung tiếng Việt có dấu chỉn chu, chuyên nghiệp.
- **Hiệu năng cao**: Tối ưu tốc độ tải trang, icon sử dụng SVG nhẹ hoặc FontAwesome CDN.
