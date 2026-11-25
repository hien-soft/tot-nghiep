# THIẾT KẾ CƠ SỞ DỮ LIỆU SQLITE (DATABASE SPECIFICATION)
## HỆ THỐNG CƠ SỞ DỮ LIỆU SQLITE CHẠY TRONG TRÌNH DUYỆT (NO BACKEND)

---

## 1. GIẢI PHÁP KỸ THUẬT: SQLITE TRÊN TRÌNH DUYỆT BẰNG WEBASSEMBLY (`sql.js`)

Để đáp ứng 100% yêu cầu:
- **Không có backend** (Chỉ chạy HTML, CSS, JavaScript thuần).
- **Cơ sở dữ liệu: SQLite chuẩn**.

Chúng tôi áp dụng giải pháp **`sql.js`** – bản chuyển thể chính thức của SQLite sang **WebAssembly (WASM)**.

### Cơ chế hoạt động:
```text
  +-----------------------------------------------------------------------------------+
  |                               TRÌNH DUYỆT WEB (BROWSER)                           |
  |                                                                                   |
  |   +--------------------------+               +--------------------------------+   |
  |   | Giao diện HTML/JS        |               | sql.js (WebAssembly Engine)    |   |
  |   | - index.html / admin.html| <===========> | - Thực thi SQL chuẩn:          |   |
  |   | - js/main.js / admin.js  |   SQL Query   |   SELECT, INSERT, UPDATE,      |   |
  |   +--------------------------+               |   DELETE, CREATE TABLE         |   |
  |                |                             +--------------------------------+   |
  |                |                                             |                    |
  |                | Auto-Sync Binary Array                      | Export Binary      |
  |                v                                             v                    |
  |   +---------------------------------------+   +-------------------------------+   |
  |   | IndexedDB / LocalStorage              |   | Tải file .sqlite về máy tính  |   |
  |   | - Khóa: "hkd_hiensoft_sqlite_db"      |   | Nạp file .sqlite từ máy tính  |   |
  |   | - Dữ liệu không mất khi reload/tắt web|   | (Tính năng Sao lưu/Khôi phục) |   |
  |   +---------------------------------------+   +-------------------------------+   |
  +-----------------------------------------------------------------------------------+
```

1. **Khởi tạo (Initialization)**: Khi trang web được mở, file `js/db.js` kiểm tra xem trong `IndexedDB` đã có dữ liệu binary của SQLite chưa.
2. **Nạp CSDL**: Nếu có, nó nạp dữ liệu này vào bộ nhớ WebAssembly của `sql.js`. Nếu chưa có (lần đầu truy cập), nó tự động chạy script tạo bảng và nạp dữ liệu mẫu ban đầu (Seed Data).
3. **Thực thi truy vấn**: Mọi thao tác CRUD (Tạo, Đọc, Cập nhật, Xóa) đều dùng cú pháp SQL chuẩn (`db.run("INSERT INTO ...")`, `db.exec("SELECT ...")`).
4. **Tự động lưu (Auto-Persistence)**: Sau mỗi câu lệnh thay đổi dữ liệu (`INSERT/UPDATE/DELETE`), binary array `db.export()` sẽ được tự động ghi đè vào `IndexedDB` của trình duyệt.
5. **Sao lưu & Khôi phục file thật**: Người dùng có thể nhấn nút **"Xuất file SQLite"** để tải về máy file `hkd_hiensoft.sqlite` thực thụ, hoặc chọn **"Nhập file SQLite"** để khôi phục dữ liệu ở bất kỳ máy tính nào.

---

## 2. LƯỢC ĐỒ CƠ SỞ DỮ LIỆU (DATABASE SCHEMA - DDL)

### 2.1. Bảng Thông Tin Công Ty (`company_info`)
Lưu trữ thông tin liên hệ, giới thiệu, mã nhúng bản đồ Google Map và kênh YouTube để quản trị viên có thể thay đổi trong CMS.

```sql
CREATE TABLE IF NOT EXISTS company_info (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    company_name TEXT NOT NULL DEFAULT 'HKD-HIENSOFT',
    slogan TEXT,
    phone TEXT NOT NULL,
    hotline TEXT,
    email TEXT NOT NULL,
    address TEXT NOT NULL,
    google_map_embed TEXT NOT NULL,
    youtube_channel_url TEXT,
    youtube_video_embed TEXT,
    about_short TEXT,
    about_story TEXT,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 2.2. Bảng Dịch Vụ Cốt Lõi (`services`)
Lưu trữ 4 dịch vụ chính và các dịch vụ mở rộng trong tương lai.

```sql
CREATE TABLE IF NOT EXISTS services (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    slug TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    icon TEXT NOT NULL,            -- Tên class icon hoặc mã SVG
    summary TEXT NOT NULL,         -- Đoạn giới thiệu ngắn
    content TEXT NOT NULL,         -- Nội dung chi tiết giải pháp (HTML/Markdown)
    features_json TEXT,            -- Mảng JSON các điểm nổi bật / tính năng
    sort_order INTEGER DEFAULT 0,  -- Thứ tự sắp xếp hiển thị
    is_active INTEGER DEFAULT 1,   -- 1: Hiển thị, 0: Ẩn
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 2.3. Bảng Tin Tức & Bài Viết (`articles`)
Lưu trữ các bài viết kiến thức công nghệ, hướng dẫn hạ tầng, tin tức doanh nghiệp.

```sql
CREATE TABLE IF NOT EXISTS articles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    slug TEXT UNIQUE NOT NULL,
    title TEXT NOT NULL,
    category TEXT NOT NULL,        -- Hạ tầng, Mail Server, Phần Mềm, Outsource
    thumbnail TEXT NOT NULL,       -- Đường dẫn ảnh hoặc base64
    summary TEXT NOT NULL,
    content TEXT NOT NULL,         -- Nội dung bài viết chi tiết
    author TEXT DEFAULT 'HKD-HIENSOFT Tech Team',
    views INTEGER DEFAULT 0,
    is_published INTEGER DEFAULT 1,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 2.4. Bảng Yêu Cầu Liên Hệ & Báo Giá (`contacts`)
Lưu thông tin khách hàng gửi từ form liên hệ `contact.html` và modal trên trang chủ.

```sql
CREATE TABLE IF NOT EXISTS contacts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    full_name TEXT NOT NULL,
    phone TEXT NOT NULL,
    email TEXT NOT NULL,
    company_name TEXT,
    service_id INTEGER,           -- ID dịch vụ mà khách hàng chọn
    message TEXT NOT NULL,
    status TEXT DEFAULT 'NEW',    -- NEW: Mới, PROCESSING: Đang xử lý, CONTACTED: Đã liên hệ, COMPLETED: Hoàn tất
    notes TEXT,                   -- Ghi chú của quản trị viên
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 2.5. Bảng Tài Khoản Quản Trị Cục Bộ (`admin_auth`)
Quản lý mã PIN hoặc mật khẩu truy cập trang quản trị CMS cục bộ.

```sql
CREATE TABLE IF NOT EXISTS admin_auth (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,  -- Mật khẩu mã hóa SHA-256
    role TEXT DEFAULT 'admin',
    last_login DATETIME
);
```

---

## 3. DỮ LIỆU MẪU BAN ĐẦU (SEED DATA - DML)

Dưới đây là tập lệnh SQL nạp sẵn dữ liệu ban đầu chuẩn chỉ khi khởi tạo website lần đầu:

```sql
-- 1. Dữ liệu Thông Tin Công Ty
INSERT INTO company_info (
    company_name, slogan, phone, hotline, email, address,
    google_map_embed, youtube_channel_url, youtube_video_embed,
    about_short, about_story
) VALUES (
    'HKD-HIENSOFT',
    'Giải Pháp Hạ Tầng Toàn Diện - Phần Mềm Đột Phá Doanh Nghiệp',
    '0909 123 456',
    '0988 888 999',
    'contact@hiensoft.vn',
    'Tầng 5, Tòa Nhà Công Nghệ Số, TP. Hồ Chí Minh, Việt Nam',
    'https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3919.424167419717!2d106.69834731533415!3d10.77878436210041!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x31752f385570472f%3A0x1187c14f8beeb688!2zQuG6v24gVGjDoG5oLCBRdeG6rW4gMSwgSOG7kyBDaMOtIE1pbmgsIFZp4buHdCBOYW0!5e0!3m2!1svi!2s!4v1680000000000!5m2!1svi!2s',
    'https://www.youtube.com/@HKD-HIENSOFT',
    'https://www.youtube.com/embed/dQw4w9WgXcQ',
    'HKD-HIENSOFT là đối tác tin cậy cung cấp giải pháp hạ tầng máy chủ vững chắc, hệ thống mail server bảo mật cao và phát triển phần mềm theo yêu cầu chất lượng cao.',
    'Được thành lập với sứ mệnh đồng hành cùng sự phát triển của doanh nghiệp thời kỳ số hóa, HKD-HIENSOFT quy tụ đội ngũ chuyên gia hạ tầng mạng và kỹ sư phần mềm dày dặn kinh nghiệm. Chúng tôi cam kết đem lại những hệ thống vận hành ổn định 99.9%, an toàn dữ liệu và tối ưu chi phí đầu tư.'
);

-- 2. Dữ liệu 4 Dịch Vụ Cốt Lõi
INSERT INTO services (slug, name, icon, summary, content, features_json, sort_order, is_active) VALUES
(
    'ha-tang',
    'Giải Pháp Hạ Tầng Doanh Nghiệp',
    'fa-solid fa-server',
    'Tư vấn, thiết kế, triển khai hệ thống máy chủ vật lý, ảo hóa, mạng LAN/WAN và sao lưu dữ liệu tự động.',
    '<p>HKD-HIENSOFT cung cấp giải pháp hạ tầng CNTT toàn diện giúp doanh nghiệp xây dựng nền tảng phần cứng và mạng ổn định, an toàn tuyệt đối. Chúng tôi đảm nhận từ khâu khảo sát, thiết kế kiến trúc, lắp đặt máy chủ chuyên dụng đến thiết lập hệ thống tường lửa phòng chống tấn công mạng.</p>',
    '["Triển khai máy chủ Dedicated Server, Cloud VPS hiệu năng cao", "Quy hoạch mạng nội bộ LAN, VPN kết nối liên chi nhánh an toàn", "Ảo hóa hệ thống VMware, Proxmox tiết kiệm 40% chi phí phần cứng", "Hệ thống sao lưu dự phòng tự động (Automated Backup & Disaster Recovery)", "Bảo trì định kỳ và hỗ trợ xử lý sự cố 24/7 SLA 99.9%"]',
    1, 1
),
(
    'mail-server',
    'Hệ Thống Mail Server Doanh Nghiệp',
    'fa-solid fa-envelope-open-text',
    'Xây dựng hệ thống email theo tên miền riêng bảo mật cao, tỉ lệ vào Inbox 99%, chống spam và virus hiệu quả.',
    '<p>Dịch vụ Email Server chuyên nghiệp của HKD-HIENSOFT giúp doanh nghiệp khẳng định thương hiệu, bảo mật tài liệu nội bộ và gửi thư vào hộp thư đến (Inbox) của đối tác một cách chuẩn xác, không bị đánh giá spam.</p>',
    '["Cấu hình chuẩn hóa 100% bản ghi xác thực SPF, DKIM, DMARC, PTR", "Hệ thống lọc Antispam và diệt virus thư điện tử nhiều lớp", "Webmail hiện đại, đồng bộ danh bạ và lịch trên Outlook, Mobile", "Phân quyền quản trị dung lượng từng tài khoản linh hoạt", "Hỗ trợ di chuyển toàn bộ dữ liệu email cũ không gián đoạn liên lạc"]',
    2, 1
),
(
    'phat-trien-phan-mem',
    'Phát Triển Phần Mềm Theo Yêu Cầu',
    'fa-solid fa-code',
    'Thiết kế và lập trình phần mềm quản lý, ứng dụng Web/App may đo chuẩn xác theo quy trình kinh doanh của khách hàng.',
    '<p>Chúng tôi phát triển phần mềm theo yêu cầu nhằm giải quyết những bài toán đặc thù mà các phần mềm đóng gói sẵn trên thị trường không đáp ứng được. Mỗi dòng mã nguồn được tối ưu về tốc độ, bảo mật và khả năng mở rộng.</p>',
    '["Phần mềm quản trị nội bộ: Mini ERP, CRM, HRM, Quản lý kho", "Ứng dụng Web App và Mobile App trên iOS và Android", "Tích hợp cổng thanh toán trực tuyến, hóa đơn điện tử, đơn vị vận chuyển", "Bàn giao toàn bộ mã nguồn và tài liệu hướng dẫn chi tiết", "Bảo hành miễn phí 12 tháng và hỗ trợ nâng cấp liên tục"]',
    3, 1
),
(
    'outsource',
    'Gia Công Phần Mềm & Outsource IT',
    'fa-solid fa-users-gear',
    'Cung cấp đội ngũ kỹ sư phần mềm chuyên nghiệp, linh hoạt theo dự án, tối ưu đến 50% chi phí vận hành cho đối tác.',
    '<p>Dịch vụ Outsource của HKD-HIENSOFT mang đến nguồn nhân lực công nghệ thông tin chất lượng cao, giúp đối tác rút ngắn thời gian đưa sản phẩm ra thị trường (Time-to-Market) với chi phí hợp lý nhất.</p>',
    '["Mô hình hợp tác linh hoạt: Dự án trọn gói hoặc Cho thuê nhân sự chuyên trách", "Đội ngũ lập trình viên thông thạo các công nghệ mới nhất", "Quy trình kiểm thử chất lượng phần mềm (QA/QC) nghiêm ngặt", "Ký kết thỏa thuận bảo mật thông tin (NDA) chặt chẽ", "Báo cáo tiến độ minh bạch theo phương pháp Agile/Scrum"]',
    4, 1
);

-- 3. Dữ liệu Tin Tức Mẫu Ban Đầu
INSERT INTO articles (slug, title, category, thumbnail, summary, content, author) VALUES
(
    'tam-quan-trong-cua-ha-tang-mang-on-dinh',
    'Tầm Quan Trọng Của Việc Quy Hoạch Hạ Tầng Mạng Ổn Định Cho Doanh Nghiệp',
    'Hạ tầng',
    'Images/logo.webp',
    'Hạ tầng mạng giống như mạch máu của doanh nghiệp số. Một sự cố gián đoạn nhỏ cũng có thể gây thiệt hại hàng trăm triệu đồng...',
    '<p>Trong kỷ nguyên số hóa, toàn bộ hoạt động giao tiếp, gửi nhận hóa đơn, quản trị kho và làm việc từ xa đều phụ thuộc vào đường truyền mạng. Do đó, việc xây dựng một hệ thống mạng ổn định, có đường truyền dự phòng (Failover) và bảo mật tường lửa là ưu tiên sống còn của mọi doanh nghiệp hiện đại.</p>',
    'HKD-HIENSOFT Network Specialist'
),
(
    'giai-phap-chong-roi-vao-spam-khi-gui-email-doanh-nghiep',
    'Làm Thế Nào Để Email Doanh Nghiệp Không Bị Rơi Vào Hộp Thư Rác (Spam)?',
    'Mail Server',
    'Images/logo.webp',
    'Tại sao email gửi cho khách hàng lại bị báo Spam? Tìm hiểu cách cấu hình SPF, DKIM và DMARC chuẩn chỉ nhất.',
    '<p>Để email của bạn được các nhà cung cấp như Google, Microsoft tin cậy, tên miền phải được cấu hình đầy đủ 3 bản ghi: SPF (xác minh IP gửi), DKIM (chữ ký số) và DMARC (chính sách xử lý khi giả mạo). HKD-HIENSOFT hỗ trợ chuẩn hóa 100% các tiêu chuẩn này.</p>',
    'HKD-HIENSOFT Mail Admin'
),
(
    'khi-nao-doanh-nghiep-nen-may-do-phan-mem-rieng',
    'Khi Nào Doanh Nghiệp Nên Lập Trình Phần Mềm May Đo Thay Vì Mua Sẵn?',
    'Phần Mềm',
    'Images/logo.webp',
    'Phân tích chi phí và hiệu quả giữa việc mua phần mềm đóng gói hàng tháng so với việc đầu tư một phần mềm tùy biến theo quy trình...',
    '<p>Khi quy trình kinh doanh của doanh nghiệp có những bước độc thù mà các phần mềm có sẵn trên thị trường bắt bạn phải thay đổi cách làm việc, đó là lúc phần mềm may đo thể hiện ưu thế vượt trội: Không mất phí thuê bao hàng tháng, toàn quyền sở hữu dữ liệu và tùy biến không giới hạn.</p>',
    'HKD-HIENSOFT Lead Developer'
);

-- 4. Tài khoản Quản trị Mẫu (Mật khẩu mặc định: admin123)
-- Hash SHA-256 của 'admin123': 240be518fabd2724ddb6f04eeb1da5967448d7e831c08c8fa822809f74c720a9
INSERT INTO admin_auth (username, password_hash, role) VALUES (
    'admin',
    '240be518fabd2724ddb6f04eeb1da5967448d7e831c08c8fa822809f74c720a9',
    'superadmin'
);
```

---

## 4. BẢNG MÃ JS WRAPPER QUẢN LÝ CSDL (`js/db.js`)
File `js/db.js` sẽ đóng gói các hàm:
- `AppDB.init()`: Khởi động WebAssembly và tải CSDL từ IndexedDB.
- `AppDB.query(sql, params)`: Thực thi SELECT trả về mảng Object JSON.
- `AppDB.run(sql, params)`: Thực thi INSERT/UPDATE/DELETE và tự động lưu vào IndexedDB.
- `AppDB.exportFile()`: Tải file `.sqlite` về máy tính.
- `AppDB.importFile(file)`: Nhận file `.sqlite` từ người dùng, nạp lại CSDL.
- `AppDB.resetDefaults()`: Đưa cơ sở dữ liệu về trạng thái ban đầu khi cần thiết.
