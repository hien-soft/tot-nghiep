# ĐẶC TẢ YÊU CẦU DỰ ÁN (PROJECT SPECIFICATION)
## WEBSITE & HỆ THỐNG QUẢN TRỊ HKD-HIENSOFT

---

## 1. THÔNG TIN THƯƠNG HIỆU & DOANH NGHIỆP
- **Tên doanh nghiệp**: HKD-HIENSOFT
- **Slogan gợi ý**: *"Giải Pháp Hạ Tầng Vững Chắc - Phần Mềm Đột Phá Doanh Nghiệp"*
- **Mục tiêu website**:
  - Giới thiệu năng lực công nghệ và dịch vụ chuyên sâu của HKD-HIENSOFT.
  - Xây dựng uy tín với khách hàng doanh nghiệp trong nước và quốc tế.
  - Thu thập thông tin khách hàng tiềm năng thông qua biểu mẫu liên hệ trực tuyến.
  - Cung cấp trang quản trị (CSM/CMS) để chủ sở hữu dễ dàng quản lý dịch vụ, bài viết tin tức, thông điệp khách hàng mà không cần đụng vào mã nguồn.

---

## 2. CHI TIẾT CÁC SẢN PHẨM & DỊCH VỤ CỐT LÕI

### 2.1. Dịch vụ Hạ Tầng (Infrastructure Solutions)
- **Mô tả**: Tư vấn, thiết kế, triển khai và bảo trì hệ thống hạ tầng CNTT toàn diện cho doanh nghiệp từ quy mô vừa và nhỏ (SME) đến doanh nghiệp lớn.
- **Các giải pháp chi tiết**:
  - Máy chủ vật lý (Dedicated Server), Máy chủ ảo (VPS/Cloud Server).
  - Thiết kế và thi công hệ thống mạng nội bộ LAN/WAN/VPN bảo mật cao.
  - Ảo hóa hệ thống (VMware, Proxmox, KVM) tối ưu chi phí phần cứng.
  - Hệ thống sao lưu dự phòng dữ liệu tự động (Disaster Recovery & Backup).
  - Tường lửa và an ninh mạng phòng chống tấn công DDoS, mã độc Ransomware.

### 2.2. Dịch vụ Mail Server (Doanh Nghiệp)
- **Mô tả**: Xây dựng hệ thống email doanh nghiệp độc lập theo tên miền riêng (`tenban@tencongty.com`), nâng cao uy tín thương hiệu và bảo mật thư tín tuyệt đối.
- **Các tính năng nổi bật**:
  - Cấu hình chuẩn xác 100% các bản ghi xác thực: SPF, DKIM, DMARC, PTR giúp gửi thư vào Inbox, không rơi vào Spam.
  - Tích hợp bộ lọc Antispam & Antivirus nhiều lớp theo thời gian thực.
  - Dung lượng linh hoạt, quản lý phân quyền và kiểm soát luồng gửi nhận của nhân viên.
  - Webmail giao diện hiện đại, đồng bộ danh bạ, lịch làm việc trên Outlook, điện thoại iOS/Android.
  - Hỗ trợ chuyển đổi dữ liệu mượt mà từ Google Workspace, Microsoft 365, cPanel.

### 2.3. Phát Triển Phần Mềm Theo Yêu Cầu (Custom Software Development)
- **Mô tả**: Phân tích quy trình kinh doanh thực tế để lập trình phần mềm may đo riêng biệt, giải quyết triệt để bài toán quản lý và vận hành.
- **Năng lực triển khai**:
  - Hệ thống Web Application quản trị nội bộ: ERP mini, CRM quản lý khách hàng, HRM nhân sự, Quản lý kho vận.
  - Phần mềm quản lý bán hàng đa kênh, cổng thông tin khách hàng (Customer Portal).
  - Ứng dụng di động (Mobile App) trên iOS và Android.
  - Tích hợp API các cổng thanh toán điện tử (VNPay, MoMo, ZaloPay), Hóa đơn điện tử, Đơn vị vận chuyển.
  - Bàn giao mã nguồn hoàn chỉnh, bảo hành lâu dài và đào tạo sử dụng tận tình.

### 2.4. Dịch vụ Outsource (Gia Công Phần Mềm & Cho Thuê Nhân Lực IT)
- **Mô tả**: Cung cấp đội ngũ kỹ sư phần mềm chất lượng cao, linh hoạt theo dự án, giúp đối tác tiết kiệm tới 50% chi phí tuyển dụng và vận hành.
- **Hình thức hợp tác**:
  - **Dự án trọn gói (Fixed-Price Project)**: Cam kết đúng tiến độ, chất lượng và ngân sách đã ký kết.
  - **Nhân sự chuyên trách (Dedicated Team / Staff Augmentation)**: Cung cấp Frontend, Backend, Tester, DevOps làm việc trực tiếp theo chỉ đạo của đối tác.
  - **Bảo trì & Nâng cấp hệ thống (Maintenance & Support)**: Tiếp nhận, tối ưu hiệu năng và phát triển tính năng mới cho các hệ thống phần mềm cũ.

---

## 3. CẤU TRÚC VÀ TÍNH NĂNG CHI TIẾT CỦA CÁC TRANG

### 3.1. Trang Chủ (`index.html`)
1. **Header & Navigation**:
   - Logo thương hiệu lấy từ `Images/logo.webp` (kích thước tối ưu hiển thị sắc nét).
   - Menu điều hướng: Trang Chủ, Về Chúng Tôi, Dịch Vụ (Menu Dropdown: Hạ tầng, Mail server, Phát triển phần mềm, Outsource), Tin Tức, Liên Hệ.
   - Nút hành động nổi bật (CTA Button): *"Nhận Báo Giá"* hoặc *"Tư Vấn Miễn Phí"*.
2. **Hero Banner Section**:
   - Tiêu đề công nghệ ấn tượng, thông điệp giá trị cốt lõi của HKD-HIENSOFT.
   - Nút xem dịch vụ và nút liên hệ hotline nhanh.
   - Đồ họa minh họa hoặc badge cam kết chất lượng.
3. **Thống Kê Nổi Bật (Stats / Counter Section)**:
   - Các con số ấn tượng: Số năm kinh nghiệm, Dự án hoàn thành, Tỉ lệ uptime hệ thống (99.9%), Khách hàng hài lòng.
4. **Khu Vực 4 Dịch Vụ Cốt Lõi (Core Services Grid)**:
   - Hiển thị 4 thẻ dịch vụ với Icon tương ứng, tóm tắt giải pháp, nút *"Xem chi tiết"*.
5. **Khối Giới Thiệu Nhanh Về HKD-HIENSOFT (About Preview)**:
   - Đoạn văn ngắn giới thiệu định vị thương hiệu, kèm hình ảnh và nút chuyển sang trang `about.html`.
6. **Khối Video YouTube Giới Thiệu (YouTube Highlight Section)**:
   - Nhúng video YouTube chính thức giới thiệu giải pháp hoặc video công nghệ của HKD-HIENSOFT.
7. **Khối Tin Tức Mới Nhất (Latest News)**:
   - Hiển thị 3 bài viết công nghệ mới nhất đọc động từ cơ sở dữ liệu SQLite.
8. **Khối Kêu Gọi Hành Động (CTA Section)**:
   - Nền cam thương hiệu `#F46627`, khuyến khích khách hàng liên hệ ngay để nhận khảo sát miễn phí.
9. **Chân Trang (Footer)**: Xem mục 3.5.

---

### 3.2. Trang Về Chúng Tôi (`about.html`)
1. **Banner Trang (Page Header)**:
   - Tiêu đề: *"Về HKD-HIENSOFT - Đối Tác Công Nghệ Tin Cậy Của Doanh Nghiệp"*.
2. **Câu Chuyện Thương Hiệu & Tầm Nhìn**:
   - Quá trình hình thành, niềm đam mê tạo nên những giải pháp hạ tầng ổn định và phần mềm chuẩn xác.
3. **Sứ Mệnh & Tầm Nhìn Chiến Lược**:
   - Sứ mệnh: Tối ưu hóa chi phí vận hành và tăng tốc chuyển đổi số cho doanh nghiệp.
   - Tầm nhìn: Trở thành đơn vị hàng đầu về dịch vụ hạ tầng, mail server và phát triển phần mềm theo yêu cầu.
4. **Giá Trị Cốt Lõi (Core Values)**:
   - **Tận Tâm (Dedication)**: Đồng hành 24/7 cùng sự ổn định của hệ thống khách hàng.
   - **Chính Xác (Precision)**: Chuẩn hóa quy trình, mã nguồn sạch, bảo mật nghiêm ngặt.
   - **Đột Phá (Innovation)**: Luôn cập nhật công nghệ hiện đại nhất.
   - **Minh Bạch (Transparency)**: Rõ ràng về tiến độ, chi phí và quyền sở hữu trí tuệ.
5. **Năng Lực Công Nghệ (Technology Stack)**:
   - Hạ tầng: Linux (Ubuntu, CentOS, Rocky), Windows Server, Docker, Nginx, Proxmox, AWS, Cloudflare.
   - Phần mềm: JavaScript, Python, PHP, C#, SQLite/MySQL/PostgreSQL, RESTful API.
6. **Cam Kết Chất Lượng**: SLA 99.9%, bảo mật dữ liệu tuyệt đối theo thỏa thuận NDA.

---

### 3.3. Trang Tin Tức (`news.html` & `news-detail.html`)
1. **Trang Danh Sách Tin Tức (`news.html`)**:
   - Bộ lọc theo danh mục: Tất cả, Kiến thức Hạ tầng, Bảo mật Mail Server, Xu hướng Phần mềm, Kinh nghiệm Outsource.
   - Ô tìm kiếm bài viết trực tiếp theo từ khóa (tìm kiếm tức thì trên SQLite).
   - Lưới danh sách bài viết: Ảnh đại diện, ngày đăng, tác giả, tóm tắt nội dung, nút đọc tiếp.
   - Phân trang hoặc tải thêm bài viết mượt mà.
2. **Trang Chi Tiết Bài Viết (`news-detail.html`)**:
   - Nhận tham số URL `?id=<article_id>` từ SQLite.
   - Tiêu đề bài viết, ngày đăng, danh mục.
   - Nội dung bài viết đầy đủ (hỗ trợ định dạng HTML phong phú).
   - Thanh chia sẻ mạng xã hội.
   - Danh sách 3 bài viết liên quan cùng chủ đề.

---

### 3.4. Trang Liên Hệ (`contact.html`)
1. **Thông Tin Liên Hệ Trực Tiếp**:
   - Địa chỉ văn phòng / trụ sở HKD-HIENSOFT.
   - Số điện thoại Hotline / Zalo hỗ trợ kỹ thuật và kinh doanh.
   - Email tiếp nhận yêu cầu báo giá và hỗ trợ.
   - Giờ làm việc: Thứ Hai - Thứ Bảy (8:00 - 17:30), Trực kỹ thuật khẩn cấp 24/7.
2. **Biểu Mẫu Gửi Yêu Cầu Tư Vấn (Contact Form)**:
   - Các trường nhập liệu:
     - Họ và tên khách hàng (Bắt buộc).
     - Số điện thoại / Zalo (Bắt buộc).
     - Địa chỉ Email (Bắt buộc).
     - Tên công ty / doanh nghiệp (Tùy chọn).
     - Dịch vụ quan tâm (Chọn: Hạ tầng, Mail server, Phát triển phần mềm theo yêu cầu, Outsource, Khác).
     - Nội dung yêu cầu chi tiết (Bắt buộc).
   - Xử lý khi nhấn *"Gửi Yêu Cầu"*:
     - Kiểm tra tính hợp lệ dữ liệu (Validate client-side).
     - Lưu trực tiếp thông tin vào bảng `contacts` trong cơ sở dữ liệu SQLite cục bộ (WebAssembly).
     - Hiển thị thông báo thành công (Toast notification) đẹp mắt và làm mới form.
     - Dữ liệu này sẽ xuất hiện ngay trong trang quản trị `admin.html` để nhân viên phụ trách quản lý.

---

### 3.5. Chân Trang Chuẩn (Global Footer)
- **Cột 1 (Bên trái): Thông tin thương hiệu**:
  - Logo `Images/logo.webp` kèm tên HKD-HIENSOFT.
  - Đoạn giới thiệu ngắn về sứ mệnh.
  - Kênh truyền thông: Liên kết hoặc icon YouTube, Facebook, LinkedIn, Zalo.
- **Cột 2: Danh mục Dịch vụ**:
  - Liên kết nhanh đến 4 dịch vụ: Hạ tầng mạng, Mail Server, Lập trình phần mềm, Gia công Outsource.
- **Cột 3: Liên kết nhanh & Pháp lý**:
  - Về Chúng Tôi, Tin Tức, Chính Sách Bảo Mật, Quy Định Bảo Hành, Trang Quản Trị (Admin Portal).
- **Cột 4 (Bên phải cuối trang - Bắt buộc theo yêu cầu)**:
  - Bản đồ Google Maps nhúng iframe tương tác trực tiếp, chỉ rõ địa chỉ và vị trí của HKD-HIENSOFT.
  - Hotline hỗ trợ nhanh bên dưới bản đồ.
- **Dòng bản quyền dưới cùng**:
  - `© 2026 HKD-HIENSOFT. Tất cả quyền được bảo lưu.`
