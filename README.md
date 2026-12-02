# Gn Drivers Update

Ứng dụng Windows nhỏ gọn giúp **quét, tìm và cài driver** cho máy tính. Chỉ một file `.exe`, không cần cài đặt.

## Tính năng

- **Quét thiết bị:** liệt kê toàn bộ thiết bị trong máy kèm hãng, phiên bản và ngày của driver. Thiết bị thiếu driver, bị lỗi hoặc bị tắt được tô đỏ, có bộ lọc chỉ hiện thiết bị có vấn đề.
- **Tìm driver mới:** tìm driver chưa cài trên Windows Update.
- **Cài driver:** tải và cài các driver đã chọn, tự hỏi khởi động lại nếu cần.
- **Điểm khôi phục:** tự tạo System Restore Point trước khi cài (có thể tắt) để quay lại nếu driver gặp lỗi.
- **Sao lưu driver:** xuất toàn bộ driver đang dùng ra một thư mục, tiện cho việc cài lại Windows.
- **Cài từ thư mục `.inf`:** dùng cho driver tải từ trang hãng (Intel, NVIDIA, Realtek...).

## Yêu cầu

- Windows 10 hoặc Windows 11, 64-bit
- Quyền Administrator
- Kết nối Internet (cho chức năng tìm và cài qua Windows Update)
- Microsoft Edge hoặc Google Chrome (có sẵn trên Windows 10/11) để hiển thị cửa sổ app

## Cách dùng

1. Tải `DriverFinder.exe` ở mục **Releases**.
2. Bấm đúp để chạy, bấm **Yes** ở hộp thoại quyền Administrator.
3. App tự quét thiết bị khi mở.
4. Bấm **Tìm driver mới**, bỏ chọn những driver không cần, rồi bấm **Cài driver đã chọn**.
5. Khởi động lại máy nếu app yêu cầu.

> Windows SmartScreen hoặc phần mềm diệt virus có thể cảnh báo vì file chưa có chữ ký số. Chọn **More info → Run anyway** để chạy tiếp. Bạn có thể tự đọc mã nguồn và biên dịch lại (xem bên dưới) nếu muốn chắc chắn.

## Lưu ý

- Chỉ tìm được driver có trên **Windows Update**. Một số driver (card đồ họa bản mới nhất, touchpad, chipset đặc thù) chỉ có trên trang hãng: hãy tải về, giải nén rồi dùng tab **Sao lưu / Cài thủ công**.
- Nên **sao lưu driver** và giữ tùy chọn tạo điểm khôi phục trước khi cài. Windows chỉ cho tạo 1 điểm khôi phục mỗi 24 giờ.
- Cài sai driver có thể gây lỗi thiết bị. Chỉ cài những driver bạn hiểu rõ.

## Cách hoạt động

App viết bằng **Go**, gói thành một file `.exe`:

- Chạy một máy chủ HTTP cục bộ tại `127.0.0.1` (cổng ngẫu nhiên, chỉ máy bạn truy cập được) và mở giao diện web trong cửa sổ Edge/Chrome dạng app.
- Mỗi tác vụ (quét, tìm, cài, sao lưu) chạy bằng một script PowerShell nhúng sẵn trong file `.exe`, dùng các API có sẵn của Windows: WMI/CIM, Windows Update Agent và `pnputil`.
- Mỗi lần chạy sinh một token ngẫu nhiên; mọi yêu cầu tới máy chủ cục bộ phải kèm token này. App tự thoát khi bạn đóng cửa sổ.
- Không thu thập hay gửi dữ liệu nào ra ngoài, ngoài việc Windows Update tự kết nối tới máy chủ của Microsoft.

## Cấu trúc thư mục

```
main.go           máy chủ cục bộ, quản lý tác vụ nền, mở cửa sổ
web/index.html    giao diện
ps/*.ps1          các script PowerShell: scan, search, install, backup, installinf, pickfolder
```

## Biên dịch từ mã nguồn

Cần [Go](https://go.dev/dl/) 1.21 trở lên.

Trên Windows (PowerShell):

```powershell
$env:CGO_ENABLED = "0"
go build -trimpath -ldflags "-s -w -H=windowsgui" -o DriverFinder.exe .
```

Hoặc biên dịch chéo từ Linux/macOS:

```bash
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-s -w -H=windowsgui" -o DriverFinder.exe .
```

## Miễn trừ trách nhiệm

Phần mềm được cung cấp "nguyên trạng", không đảm bảo. Bạn tự chịu trách nhiệm khi cài driver lên máy của mình.
