# HỆ THỐNG THIẾT KẾ GIAO DIỆN (UI/UX DESIGN SYSTEM)
## THƯƠNG HIỆU: HKD-HIENSOFT

---

## 1. PHÂN TÍCH BẢNG MÀU TỪ LOGO (`Images/logo.webp`)

Dựa trên kết quả phân tích kỹ thuật các điểm ảnh từ file ảnh thực tế `Images/logo.webp`, hệ thống màu thương hiệu được định nghĩa như sau:

| Tên Biến CSS | Mã Màu HEX | RGB | Ý Nghĩa & Mục Đích Sử Dụng |
| :--- | :--- | :--- | :--- |
| `--color-primary` | `#F46627` | `rgb(244, 102, 39)` | Màu cam chủ đạo từ logo: Nút CTA, tiêu đề điểm nhấn, hover, icon chính. |
| `--color-primary-hover` | `#E05315` | `rgb(224, 83, 21)` | Trạng thái hover/active của nút cam. |
| `--color-primary-light` | `#FFF3EC` | `rgb(255, 243, 236)` | Nền cam cực nhạt dùng làm highlight badge, icon background. |
| `--color-secondary` | `#E5A823` | `rgb(229, 168, 35)` | Màu vàng hổ phách từ logo: Đường viền vi tính, tag phụ, huy hiệu nổi bật. |
| `--color-secondary-light` | `#FEF9C3` | `rgb(254, 249, 195)` | Nền vàng nhạt cho thông báo hoặc ngôi sao đánh giá. |
| `--color-bg-body` | `#F8FAFC` | `rgb(248, 250, 252)` | **Tông màu nền sáng**: Nền trang web tạo cảm giác hiện đại, dịu mắt. |
| `--color-bg-surface` | `#FFFFFF` | `rgb(255, 255, 255)` | Nền card, thẻ dịch vụ, modal, bảng biểu, navbar. |
| `--color-text-main` | `#0F172A` | `rgb(15, 23, 42)` | Màu chữ đen xám đậm (Slate 900) độ tương phản cao, chống lóa. |
| `--color-text-muted` | `#64748B` | `rgb(100, 116, 139)` | Màu chữ phụ, mô tả ngắn, ngày đăng bài viết, placeholder. |
| `--color-border` | `#E2E8F0` | `rgb(226, 232, 240)` | Viền thẻ, đường kẻ phân cách, khung nhập liệu input. |
| `--color-success` | `#10B981` | `rgb(16, 185, 129)` | Trạng thái thành công, thông báo lưu dữ liệu SQLite. |
| `--color-danger` | `#EF4444` | `rgb(239, 68, 68)` | Nút xóa trong CMS, cảnh báo lỗi. |

---

## 2. BỘ THƯ VIỆN BIẾN CSS CHUẨN (`css/style.css`)

```css
:root {
  /* Brand Colors */
  --color-primary: #F46627;
  --color-primary-hover: #E05315;
  --color-primary-light: #FFF3EC;
  --color-secondary: #E5A823;
  --color-secondary-light: #FEF9C3;
  
  /* Neutral Colors (Light Theme) */
  --color-bg-body: #F8FAFC;
  --color-bg-surface: #FFFFFF;
  --color-text-main: #0F172A;
  --color-text-muted: #64748B;
  --color-border: #E2E8F0;
  
  /* Status Colors */
  --color-success: #10B981;
  --color-warning: #F59E0B;
  --color-danger: #EF4444;
  --color-info: #3B82F6;

  /* Typography */
  --font-family-base: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  --font-family-heading: 'Be Vietnam Pro', 'Inter', sans-serif;

  /* Spacing */
  --spacing-xs: 0.25rem;  /* 4px */
  --spacing-sm: 0.5rem;   /* 8px */
  --spacing-md: 1rem;     /* 16px */
  --spacing-lg: 1.5rem;   /* 24px */
  --spacing-xl: 2.5rem;   /* 40px */
  --spacing-2xl: 4rem;    /* 64px */

  /* Border Radius */
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  /* Elevation Shadows */
  --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.07), 0 2px 4px -2px rgba(0, 0, 0, 0.05);
  --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.08), 0 4px 6px -4px rgba(0, 0, 0, 0.03);
  --shadow-hover: 0 12px 24px -4px rgba(244, 102, 39, 0.15);

  /* Transition */
  --transition-fast: 0.15s ease-in-out;
  --transition-normal: 0.3s ease-in-out;
}
```

---

## 3. QUY CHUẨN TYPOGRAPHY (CHỮ VIẾT TIẾNG VIỆT)

- **Phông chữ khuyên dùng**: Nhúng Google Font `Be Vietnam Pro` (dành cho tiêu đề H1-H6) và `Inter` (dành cho nội dung bài viết body). Cả hai phông đều hỗ trợ đầy đủ các dấu thanh tiếng Việt đẹp mắt, sắc nét và hiện đại.
- **Thang kích thước chữ**:
  - **H1 (Hero Heading)**: 2.5rem (40px) - 3rem (48px), Font Weight: 800, Line-height: 1.2
  - **H2 (Section Heading)**: 2rem (32px), Font Weight: 700, Line-height: 1.3
  - **H3 (Card Title)**: 1.25rem (20px), Font Weight: 600, Line-height: 1.4
  - **Body text**: 1rem (16px), Font Weight: 400, Line-height: 1.6
  - **Small / Meta**: 0.875rem (14px), Font Weight: 400, Màu `--color-text-muted`

---

## 4. QUY CHUẨN CÁC THÀNH PHẦN GIAO DIỆN (UI COMPONENTS)

### 4.1. Nút Bấm (Buttons)
1. **Button Primary (`.btn-primary`)**:
   - Nền cam `--color-primary` (`#F46627`), chữ trắng, bo góc `8px`, hiệu ứng bóng mờ nhẹ.
   - Khi hover: Nền chuyển thành `--color-primary-hover` (`#E05315`), nâng nhẹ lên 2px với `--shadow-hover`.
2. **Button Outline (`.btn-outline`)**:
   - Viền `2px solid var(--color-primary)`, chữ cam, nền trong suốt.
   - Khi hover: Nền cam, chữ trắng.
3. **Button Secondary / Gold (`.btn-secondary`)**:
   - Nền vàng `--color-secondary` (`#E5A823`), chữ trắng, dùng cho các thông báo đặc biệt.

### 4.2. Thẻ Dịch Vụ (Service Cards)
- Nền trắng tinh khiết `--color-bg-surface` (`#FFFFFF`).
- Đường viền mỏng tinh tế `1px solid var(--color-border)`.
- Icon dịch vụ đặt trong hình tròn nền `--color-primary-light` với icon màu cam `#F46627`.
- Hiệu ứng Hover: Card nhấc nhẹ lên (`transform: translateY(-6px)`), viền chuyển cam và bóng đổ tỏa ra màu cam nhẹ.

### 4.3. Bố Cục Chân Trang & Bản Đồ Google Maps (Footer Layout)
- **Cấu trúc Footer Grid**:
  ```text
  +-----------------------------------------------------------------------------------------+
  |                                        FOOTER GRID                                      |
  | +--------------------+ +-------------------+ +-------------------+ +------------------+ |
  | | CỘT 1: THƯƠNG HIỆU | | CỘT 2: DỊCH VỤ    | | CỘT 3: LIÊN KẾT   | | CỘT 4 (BÊN PHẢI) | |
  | | - Logo HKD-HIENSOFT| | - Hạ tầng mạng    | | - Về chúng tôi    | | BẢN ĐỒ GOOGLE    | |
  | | - Mô tả tóm tắt    | | - Mail server     | | - Tin tức công nghệ| | MAPS NHÚNG       | |
  | | - Kênh YouTube     | | - Phần mềm theo yc| | - Báo giá         | | (Tương tác trực  | |
  | |   & Mạng xã hội    | | - Outsource IT    | | - Trang Quản Trị  | |  tiếp vị trí cty)| |
  | +--------------------+ +-------------------+ +-------------------+ +------------------+ |
  +-----------------------------------------------------------------------------------------+
  |              BẢN QUYỀN © 2026 HKD-HIENSOFT - TẤT CẢ QUYỀN ĐƯỢC BẢO LƯU.                |
  +-----------------------------------------------------------------------------------------+
  ```
- **Quy định vị trí Google Maps**:
  - Luôn nằm ở cột ngoài cùng bên phải của Footer (`grid-column: 4` trên Desktop hoặc chiếm toàn chiều rộng trên Mobile).
  - Khung `iframe` bo góc `--radius-md` (10px), có viền sáng, tỉ lệ khung hình chuẩn `aspect-ratio: 16/9` hoặc chiều cao cố định `220px`.
  - Bên dưới bản đồ hiển thị địa chỉ văn phòng rõ ràng kèm nút chỉ đường trực tiếp.

### 4.4. Tích hợp Khối Video YouTube
- Tại Trang Chủ (`index.html`) và Footer:
  - Có khung nhúng video YouTube giới thiệu hoặc card liên kết đến Kênh YouTube chính thức của HKD-HIENSOFT.
  - Sử dụng thẻ nhúng chuẩn `<iframe loading="lazy" src="https://www.youtube.com/embed/..." allowfullscreen></iframe>` đảm bảo không làm chậm tốc độ tải trang.

---

## 5. ĐIỂM NGẮT THIẾT BỊ (RESPONSIVE BREAKPOINTS)
- **Mobile**: `< 640px` (Toàn bộ grid chuyển về 1 cột, menu đổi thành hamburger slide menu).
- **Tablet**: `640px` - `1024px` (Grid 2 cột, padding vừa vặn).
- **Desktop**: `> 1024px` (Container max-width `1200px` căn giữa màn hình).
