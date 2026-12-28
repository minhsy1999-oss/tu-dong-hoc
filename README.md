# Tự động học

Ứng dụng hỗ trợ học tập cá nhân trên nền tảng **Bình dân học vụ số** (**Ninh Bình** & **CBCC NQ57**) cho **macOS** và **Windows 10/11**.

> **Lưu ý:**
> - Ứng dụng được phát triển dành cho mục đích cá nhân, không dành cho mục đích kinh doanh.
> - Liên hệ mua API: `tmsyuiop@gmail.com` hoặc tự dùng API có sẵn để dùng AI trả lời câu hỏi!

## Tải phiên bản mới nhất

Truy cập trang phát hành (Releases) để tải bộ cài đặt phù hợp với hệ điều hành:

- **Trang tải về:** https://github.com/minhsy1999-oss/tu-dong-hoc/releases/latest
- **macOS:** tải file `Tu-dong-hoc-macOS-*.zip` và giải nén ra `Tự động học.app`.
- **Windows 10/11:** tải file `Tu-dong-hoc-Windows-*.exe`.

*(Khi cập nhật phiên bản mới, toàn bộ dữ liệu cá nhân, API Key, hồ sơ trình duyệt học và cấu hình tại `~/.openedx_auto_app/` đều được giữ nguyên.)*

## Hướng dẫn mở ứng dụng

### macOS
Sau khi giải nén file `.zip`, nếu macOS báo ứng dụng không xác định hoặc không mở được, hãy mở **Terminal** và chạy lệnh:

```bash
xattr -cr ~/Downloads/"Tự động học.app"
```

Nếu bạn đã kéo ứng dụng vào thư mục **Applications**, hãy chạy:

```bash
xattr -cr "/Applications/Tự động học.app"
```

### Windows 10/11
Mở file `Tu-dong-hoc-Windows-*.exe`. Nếu Windows Defender SmartScreen hiện cảnh báo, bấm **More info** (Thông tin thêm) → **Run anyway** (Vẫn chạy).
