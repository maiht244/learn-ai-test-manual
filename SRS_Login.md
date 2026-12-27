# SRS – Module Login (CRM Anh Tester Demo, khu vực Admin)

| Thuộc tính | Giá trị |
|---|---|
| Phiên bản | 1.0 |
| Ngày khảo sát | 27/12/2026 |
| URL | `https://crm.anhtester.com/admin/authentication` |
| Phương pháp | Khảo sát hộp đen trên giao diện và HTTP header công khai; người yêu cầu tự thực hiện các bước nhập mật khẩu |

**Ký hiệu trạng thái** dùng trong toàn tài liệu:

| Ký hiệu | Ý nghĩa |
|---|---|
| ✅ | Đã quan sát trực tiếp trên hệ thống |
| ⚠️ | Giả định, **chưa kiểm chứng**, cần xác nhận trước khi viết test case |
| ❌ | Đã quan sát, hành vi hiện tại không đạt yêu cầu đề xuất |

> **Chưa kiểm chứng (⚠️):** khả năng ghi nhớ của Remember me, thời hạn phiên, khóa khi đăng nhập sai nhiều lần, tài khoản bị vô hiệu hóa, gửi email và đặt lại mật khẩu. Các mục này cần xác nhận trước khi dùng làm kết quả mong đợi của test case.

---

## 1. Giới thiệu

### 1.1. Mục đích
Đặc tả yêu cầu của module Login dành cho người dùng nội bộ (Admin/Staff), làm cơ sở cho việc phát triển và kiểm thử.

### 1.2. Phạm vi
- Đăng nhập bằng email và mật khẩu.
- Ghi nhớ đăng nhập (Remember me).
- Quên mật khẩu (bước yêu cầu khôi phục).
- Bảo vệ trang quản trị khi chưa đăng nhập.
- Đăng xuất.

**Ngoài phạm vi:** trang đăng nhập khách hàng (`/authentication/login`), đăng ký tài khoản, quản lý người dùng và phân quyền.

### 1.3. Tác nhân

| Tác nhân | Mô tả |
|---|---|
| Khách (chưa đăng nhập) | Truy cập trang Login, trang Quên mật khẩu |
| Admin / Staff | Người dùng có tài khoản, đăng nhập vào khu vực quản trị |
| Hệ thống email | Gửi liên kết khôi phục mật khẩu ⚠️ |

---

## 2. Tổng quan luồng

```mermaid
flowchart TD
    A[Truy cập /admin] -->|Chưa đăng nhập| B[Trang Login]
    B -->|Nhấn Login| C{Dữ liệu hợp lệ?}
    C -->|Thiếu trường| B
    C -->|Đủ trường| D{Xác thực đúng?}
    D -->|Sai| B
    D -->|Đúng| E[Dashboard]
    B -->|Forgot Password?| F[Trang Quên mật khẩu]
    F -->|Go back to login| B
    E -->|Logout| B
```

---

## 3. Đặc tả giao diện

### 3.1. Màn hình Login
Tiêu đề tab: `CRM - Anh Tester Demo - Login`. Ngôn ngữ hiển thị: tiếng Anh.

| # | Thành phần | Loại | Thuộc tính / hành vi | TT |
|---|---|---|---|---|
| 1 | Logo Anh Tester | Ảnh + liên kết | Trỏ về `/`, chuyển hướng tới `/authentication/login` (trang khách hàng) | ✅ |
| 2 | "Login" | Tiêu đề | Văn bản tĩnh | ✅ |
| 3 | "Welcome, please sign in to your dashboard" | Mô tả | Văn bản tĩnh | ✅ |
| 4 | Email Address | `input type="email"`, name `email` | Tự focus khi mở trang; không có `required`, `maxlength`, placeholder | ✅ |
| 5 | Password | `input type="password"`, name `password` | Che ký tự; không có `required`, `maxlength`; không có nút hiện/ẩn mật khẩu | ✅ |
| 6 | Forgot Password? | Liên kết | Mở `/admin/authentication/forgot_password` | ✅ |
| 7 | Remember me | Checkbox, name `remember` | Mặc định không chọn | ✅ |
| 8 | Login | Nút submit, rộng toàn khung | `POST /admin/authentication` | ✅ |
| 9 | `csrf_token_name` | Trường ẩn | Token chống CSRF, 32 ký tự | ✅ |
| 10 | Khung thông báo lỗi | Alert nền đỏ nhạt | Hiển thị phía trên trường Email, mỗi lỗi một khung | ✅ |

**Thứ tự Tab (theo DOM):** Logo → Email → Forgot Password? → Password → Remember me → Login ✅

### 3.2. Màn hình Forgot Password

| # | Thành phần | Loại | Thuộc tính / hành vi | TT |
|---|---|---|---|---|
| 1 | "Forgot Password" | Tiêu đề | Văn bản tĩnh | ✅ |
| 2 | Email Address | `input type="email"` | Không có `required` | ✅ |
| 3 | Confirm | Nút submit | `POST /admin/authentication/forgot_password` | ✅ |
| 4 | Go back to login | Liên kết | Quay lại trang Login | ✅ |
| 5 | `csrf_token_name` | Trường ẩn | Token chống CSRF | ✅ |

---

## 4. Yêu cầu chức năng

### FR-01 – Hiển thị trang Login ✅
- Hệ thống phải hiển thị trang Login khi truy cập `/admin/authentication`.
- Con trỏ phải được đặt sẵn ở trường Email.

### FR-02 – Đăng nhập thành công ✅
- **Tiền điều kiện:** tài khoản tồn tại và đang hoạt động.
- **Luồng chính:** nhập email → nhập mật khẩu → nhấn Login (hoặc Enter).
- **Kết quả:** hệ thống tạo phiên đăng nhập và đưa người dùng vào Dashboard (`/admin`, tiêu đề tab `Dashboard`), hoặc về trang đã bị chặn trước đó (xem FR-07).
- Gửi form bằng phím Enter: ⚠️ chưa kiểm tra.

### FR-03 – Đăng nhập thất bại
- Sai mật khẩu: ở lại trang Login, hiển thị `Invalid email or password`, cả Email và Password đều bị xóa trống ✅
- Email không tồn tại: hiển thị cùng thông báo trên, không tiết lộ trường nào sai ⚠️
- Tài khoản bị vô hiệu hóa: không cho đăng nhập và hiển thị thông báo phù hợp ⚠️

### FR-04 – Kiểm tra dữ liệu đầu vào

| Mã | Điều kiện | Kết quả | TT |
|---|---|---|---|
| FR-04.1 | Email và Password đều trống | Hiển thị `The Password field is required.` và `The Email Address field is required.` (theo thứ tự này) | ✅ |
| FR-04.2 | Email hợp lệ, Password trống | Hiển thị `The Password field is required.` | ✅ |
| FR-04.3 | Email thiếu `@` (ví dụ `abc`) | Trình duyệt chặn gửi form, hiện tooltip HTML5 (nội dung tùy trình duyệt) | ✅ |
| FR-04.4 | Email trống, Password có giá trị | Hiển thị `The Email Address field is required.` | ⚠️ |
| FR-04.5 | Email sai định dạng nhưng vượt qua kiểm tra của trình duyệt (ví dụ `a@b`) | Server từ chối với thông báo email không hợp lệ | ⚠️ |

Sau khi server trả lỗi, giá trị Email đã nhập **bị xóa** ✅ (xem vấn đề #4).

### FR-05 – Remember me ⚠️
- Nếu được chọn khi đăng nhập thành công: người dùng vẫn đăng nhập sau khi đóng và mở lại trình duyệt.
- Nếu không chọn: phiên kết thúc theo thời hạn session.
- Đăng xuất phải hủy trạng thái ghi nhớ ✅ (xem FR-08.5)
- Lưu ý khi kiểm thử: cookie `sp_session` cấp cho khách có `Max-Age=28800` (quan sát trước khi đăng nhập). Nếu phiên đăng nhập cũng vậy, đóng rồi mở lại trình duyệt **không** phân biệt được có hay không có Remember me. Cần xóa cookie `sp_session` (DevTools) hoặc chờ quá 8 giờ.
- Thời hạn ghi nhớ: **chưa xác định**.

### FR-06 – Quên mật khẩu

| Mã | Điều kiện | Kết quả | TT |
|---|---|---|---|
| FR-06.1 | Nhấn "Forgot Password?" | Mở trang Forgot Password | ✅ |
| FR-06.2 | Email trống → Confirm | Hiển thị `Email not found` | ✅ (xem vấn đề #3) |
| FR-06.3 | Email không tồn tại → Confirm | Hiển thị `Email not found` | ✅ (xem vấn đề #2) |
| FR-06.4 | Email tồn tại → Confirm | Gửi email chứa liên kết đặt lại mật khẩu | ⚠️ |
| FR-06.5 | Liên kết đặt lại mật khẩu | Dùng một lần và có thời hạn | ⚠️ |

### FR-07 – Kiểm soát truy cập
- Truy cập `/admin` khi chưa đăng nhập phải chuyển hướng (HTTP 307) về `/admin/authentication` ✅
- Mọi URL con trong `/admin/*` phải được bảo vệ tương tự. Đã kiểm tra `/admin/clients` sau khi đăng xuất: chuyển về Login ✅; các URL khác ⚠️
- Người đã đăng nhập mở lại trang Login được chuyển tới `/admin/` ✅
- Sau khi đăng nhập, hệ thống đưa người dùng về trang quản trị đã bị chặn trước đó (quan sát với `/admin/clients`) thay vì Dashboard ✅

### FR-08 – Đăng xuất

| Mã | Điều kiện | Kết quả | TT |
|---|---|---|---|
| FR-08.1 | Chọn "Logout" trên giao diện quản trị | Gọi `/admin/authentication/logout` | ✅ (đọc từ mã trang) |
| FR-08.2 | Mở `/admin/authentication/logout` khi đang đăng nhập | Kết thúc phiên, về trang Login, không có thông báo | ✅ |
| FR-08.3 | Nhấn Back sau khi đăng xuất | Không xem được Dashboard, vẫn ở trang Login | ✅ |
| FR-08.4 | Đang có bộ đếm giờ (timer) chạy khi chọn Logout | Hiện popup cảnh báo trước khi đăng xuất | ⚠️ (có trong mã trang, chưa chạy thử) |
| FR-08.5 | Đăng xuất khi đã chọn Remember me | Mở lại `/admin` bị đưa về trang Login | ✅ |

---

## 5. Yêu cầu phi chức năng

### 5.1. Bảo mật

| Mã | Yêu cầu | Hiện trạng | TT |
|---|---|---|---|
| NFR-S01 | Form có token CSRF | Có trên cả hai form; cookie CSRF sống 3660 giây | ✅ |
| NFR-S02 | Cookie phiên có `HttpOnly`, `SameSite`, `Secure` | Trên HTTPS: `sp_session` có `HttpOnly; SameSite=Lax; secure`, sống 28800 giây (8 giờ) | ✅ |
| NFR-S03 | HTTP phải chuyển hướng sang HTTPS | HTTP trả về 200 và phục vụ form, cookie không có `Secure` | ❌ |
| NFR-S04 | Có header `Strict-Transport-Security` | Không thấy trong response | ❌ |
| NFR-S05 | Chống clickjacking (`X-Frame-Options` hoặc CSP `frame-ancestors`) | Không thấy trong response | ❌ |
| NFR-S06 | Trang xác thực không được cache | `Cache-Control: no-store, no-cache, must-revalidate` | ✅ |
| NFR-S07 | Giới hạn số lần đăng nhập sai (khóa tạm hoặc CAPTCHA) | Không thấy CAPTCHA khi mở trang; chưa thử đăng nhập sai nhiều lần | ⚠️ |
| NFR-S08 | Đổi session ID sau khi đăng nhập | Chưa kiểm tra | ⚠️ |
| NFR-S09 | Mật khẩu lưu dạng băm mạnh | Không kiểm tra được từ bên ngoài | ⚠️ |
| NFR-S10 | Script trên trang không đọc được cookie phiên | Khi đã đăng nhập, `document.cookie` rỗng | ✅ |
| NFR-S11 | Đăng xuất được bảo vệ chống CSRF (POST kèm token) | Đăng xuất bằng GET, URL không kèm token | ❌ |

### 5.2. Khả dụng và tương thích

| Mã | Yêu cầu | Hiện trạng | TT |
|---|---|---|---|
| NFR-U01 | Hiển thị tốt trên màn hình 375×812 | Không có cuộn ngang, bố cục co đúng | ✅ |
| NFR-U02 | Cho phép người dùng phóng to trang | Viewport đặt `user-scalable=no, maximum-scale=1` | ❌ |
| NFR-U03 | Trường nhập có label liên kết | Email, Password, Remember me đều có label | ✅ |
| NFR-U04 | Chạy trên Chrome, Firefox, Edge, Safari bản mới | Chỉ mới xem trên trình duyệt Chromium tích hợp | ⚠️ |
| NFR-P01 | Trang Login tải trong ≤ 3 giây (đề xuất) | Chưa đo | ⚠️ |

---

## 6. Vấn đề phát hiện và đề xuất

| # | Mức độ (đề xuất) | Vấn đề | Đề xuất |
|---|---|---|---|
| 1 | Cao | Trang đăng nhập truy cập được qua HTTP, mật khẩu có thể bị gửi không mã hóa | Chuyển hướng 301 sang HTTPS, bật HSTS |
| 2 | Trung bình | `Email not found` cho phép dò email tồn tại (user enumeration) | Dùng thông báo trung lập cho mọi trường hợp |
| 3 | Thấp | Để trống email ở Forgot Password vẫn báo `Email not found` | Báo `The Email Address field is required.` |
| 4 | Thấp | Email bị xóa sau khi đăng nhập lỗi | Giữ lại giá trị email |
| 5 | Trung bình | Thiếu header chống clickjacking | Thêm `X-Frame-Options` hoặc CSP |
| 6 | Thấp | Thứ tự Tab: từ Email nhảy sang "Forgot Password?" trước Password | Đặt liên kết sau trường Password trong DOM |
| 7 | Thấp | Logo trên trang Admin dẫn sang trang đăng nhập khách hàng | Xác nhận đây có phải chủ đích |
| 8 | Thấp | Không cho phóng to trên di động | Bỏ `user-scalable=no` |
| 9 | Thấp | Trang Forgot Password có tiêu đề tab `... - Login` | Đổi thành `... - Forgot Password` |
| 10 | Thấp | Đăng xuất bằng GET không có token: liên kết từ trang khác có thể khiến người dùng bị đăng xuất | Chuyển sang POST kèm token CSRF |

---

## 7. Tiêu chí chấp nhận

| Mã | Given | When | Then | TT |
|---|---|---|---|---|
| AC-01 | Chưa đăng nhập | Truy cập `/admin` | Được chuyển về trang Login | ✅ |
| AC-02 | Ở trang Login | Để trống cả hai trường, nhấn Login | Hiện 2 thông báo bắt buộc | ✅ |
| AC-03 | Ở trang Login | Nhập email, bỏ trống mật khẩu | Hiện thông báo bắt buộc mật khẩu | ✅ |
| AC-04 | Ở trang Login | Nhập `abc` vào Email, nhấn Login | Form không được gửi | ✅ |
| AC-05 | Có tài khoản hợp lệ | Nhập đúng thông tin, nhấn Login | Vào Dashboard | ✅ |
| AC-06 | Có tài khoản hợp lệ | Nhập sai mật khẩu | Ở lại Login, hiện `Invalid email or password` | ✅ |
| AC-07 | Đã chọn Remember me và đăng nhập | Xóa cookie `sp_session`, mở lại `/admin` | Vẫn đăng nhập | ⚠️ |
| AC-08 | Đã đăng nhập | Đăng xuất rồi nhấn Back | Không xem được trang quản trị | ✅ |
| AC-09 | Ở trang Forgot Password | Nhập email không tồn tại, nhấn Confirm | Hiện `Email not found` (hành vi hiện tại) | ✅ |
| AC-10 | Đã đăng nhập | Mở trang Login | Được chuyển tới `/admin/` | ✅ |
| AC-11 | Đã đăng xuất | Mở `/admin/clients` | Được chuyển về trang Login | ✅ |
| AC-12 | Vừa bị chặn khi mở `/admin/clients` | Đăng nhập đúng | Vào trang Customers | ✅ |

---

## 8. Câu hỏi cần làm rõ

1. Nội dung thông báo khi tài khoản bị vô hiệu hóa? Email không tồn tại có dùng cùng thông báo với sai mật khẩu không?
2. Sau bao nhiêu lần sai thì khóa hoặc yêu cầu CAPTCHA?
3. Remember me có hiệu lực bao lâu?
4. Quy tắc mật khẩu (độ dài, độ phức tạp) là gì?
5. Có xác thực hai lớp (2FA) không?
6. URL đã bị chặn được ghi nhớ bao lâu, và có bị giới hạn trong cùng tên miền không (tránh open redirect)?
7. Thời hạn của liên kết đặt lại mật khẩu?
