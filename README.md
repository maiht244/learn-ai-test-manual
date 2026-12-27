# learn-ai-test-manual

Repo thực hành **kiểm thử thủ công (manual testing) với sự hỗ trợ của AI**: khảo sát một ứng dụng web, viết đặc tả yêu cầu và làm cơ sở để thiết kế test case.

## Ứng dụng được khảo sát

CRM bản demo của Anh Tester, khu vực quản trị: <https://crm.anhtester.com/admin/authentication>

## Cấu trúc thư mục

```
.
├── SRS_Login.md                 # SRS module Login (bản 1.0)
├── reqs/
│   └── requirements_login.md    # Yêu cầu của module Login (đang để trống)
├── LICENSE
└── README.md
```

## Tài liệu

[SRS_Login.md](SRS_Login.md) gồm:

- Phạm vi, tác nhân và sơ đồ luồng đăng nhập.
- Đặc tả giao diện màn hình Login và Forgot Password.
- Yêu cầu chức năng và phi chức năng.
- Các vấn đề phát hiện kèm đề xuất.
- Tiêu chí chấp nhận (Given / When / Then) và câu hỏi cần làm rõ.

Trạng thái của từng yêu cầu được đánh dấu như sau:

| Ký hiệu | Ý nghĩa |
|---|---|
| ✅ | Đã quan sát trực tiếp trên hệ thống |
| ⚠️ | Giả định, chưa kiểm chứng; cần xác nhận trước khi viết test case |
| ❌ | Hành vi hiện tại không đạt yêu cầu đề xuất |

Kết quả khảo sát phản ánh hệ thống tại ngày 27/12/2026 và có thể thay đổi khi bản demo được cập nhật.

## Lưu ý

- Không commit mật khẩu, token hoặc file `.env` (đã khai báo trong `.gitignore`).
- Đây là bản demo dùng chung: tránh thay đổi hoặc xóa dữ liệu của người khác khi kiểm thử.

## Giấy phép

Phát hành theo [MIT License](LICENSE).
