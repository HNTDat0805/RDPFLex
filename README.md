# RDPFlex (Windows 10/11 x64)

Công cụ hỗ trợ **đa phiên Remote Desktop (RDP)** trực tiếp trên máy Windows 10/11 x64 (đặc biệt tối ưu cho **Windows 11 Home**) theo cơ chế **vá bộ nhớ an toàn (fail-safe in-memory patching)** thông qua `TermService` — không sửa đè tệp hệ thống `C:\Windows\System32\termsrv.dll` trên ổ cứng.

> **Lý do tạo app:** Tôi tạo ra app này chỉ để treo máy **Bee Swarm Simulator** song song nhiều phiên trên cùng một máy mà không ảnh hưởng phiên làm việc chính.

> **Bản quyền:** Proprietary — All Rights Reserved. Xem chi tiết tại [LICENSE](./LICENSE). Repository này **chỉ phát hành bản đã đóng gói và tài liệu hướng dẫn người dùng cuối**.

---

## Tải xuống bản phát hành mới nhất

Tải tại trang **[Releases](https://github.com/HNTDat0805/RDPFlex/releases/latest)** — mỗi bản phát hành gồm 3 tệp:

| Tệp | Mô tả |
| --- | --- |
| `RDPFlex-x64.zip` | Bộ cài đầy đủ (`rdpflex.dll`, `rdpflex-cli.exe`, `rdpflex-gui.exe`, `patterns.json`, `install.cmd`, `uninstall.cmd`, `INSTALL-GUIDE.md`, `README-DEPLOY.txt`). |
| `patterns.json` | Tệp rule AOB rời để người dùng dễ cập nhật nhanh khi có build Windows mới. |
| `SHA256SUMS.txt` | Mã băm SHA-256 kiểm tra toàn vẹn tệp trước khi cài đặt. |

## Bảng tương thích đã kiểm chứng

| Hệ điều hành | Build `termsrv.dll` | Trạng thái |
| --- | --- | --- |
| Windows 11 24H2 x64 (Home / Pro) | `26100.9444` | Đã kiểm chứng **7/7 rule `[matched]`** |
| Windows 11 24H2 x64 (Home / Pro) | `26100.10248` | Đã kiểm chứng **7/7 rule `[matched]`** |

> Nếu Windows Update nâng cấp `termsrv.dll` sang build mới khác, cơ chế fail-safe sẽ tự động bỏ qua patch để tránh crash máy. Xem cách kiểm tra và tự cập nhật tại [INSTALL-GUIDE.md](./INSTALL-GUIDE.md#5-xử-lý-sau-windows-update-khi-verify-báo-patternnotfound).

---

## Kiểm tra toàn vẹn SHA-256 (khuyên dùng trước khi giải nén)

**Chạy trong PowerShell (Run as Administrator)** tại thư mục chứa tệp vừa tải:

```powershell
Get-FileHash .\RDPFlex-x64.zip -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

So sánh chuỗi `Hash` (không phân biệt chữ hoa/thường) trùng khớp hoàn toàn với dòng `RDPFlex-x64.zip` trong `SHA256SUMS.txt`.

---

## Bắt đầu nhanh trên máy thật

> Xem hướng dẫn đầy đủ từng bước và xử lý mọi lỗi thường gặp (Windows 11 Home, GPU rời NVIDIA/AMD/Intel, `rfxvmt.dll`, `System error 1376`, `win32=5`, Event Viewer) tại **[INSTALL-GUIDE.md](./INSTALL-GUIDE.md)** hoặc bản tóm tắt **[README-DEPLOY.txt](./README-DEPLOY.txt)**.

1. **Tạo điểm khôi phục hệ thống** (**Create a restore point** cho ổ `C:`).
2. **Thêm ngoại lệ Windows Defender** cho cả **2 thư mục**: thư mục giải nén `RDPFlex-x64` và `C:\Program Files\RDPFlex` (do `rdpflex.dll` vá trực tiếp bộ nhớ `svchost.exe`).
3. **Kiểm tra chỉ đọc trước khi cài** — chạy trong **PowerShell (Run as Administrator)** tại thư mục `RDPFlex-x64`:
   ```powershell
   .\rdpflex-cli.exe status
   .\rdpflex-cli.exe verify --config ".\patterns.json"
   ```
   Chỉ tiếp tục cài khi **100% rule đang bật báo `[matched]`** (exit code `0`).
4. **Cài đặt:** Mở `rdpflex-gui.exe` -> **Restart as Administrator** -> **Verify Patterns** -> tích **Open Firewall TCP/UDP 3389** -> **Install** (hoặc chuột phải `install.cmd` -> **Run as administrator**).
5. **Đặt `TermService` tự chạy cùng Windows** (quan trọng trên Windows 11 Home):
   ```powershell
   Set-Service -Name TermService -StartupType Automatic
   ```
6. **Kiểm thử đa phiên (`127.0.0.2`):** Tạo 1 tài khoản Local có mật khẩu mạnh, cấp quyền theo SID `S-1-5-32-555` (hoặc `S-1-5-32-544` nếu Home không có), rồi bấm **Test Loopback RDP (127.0.0.2)** và đăng nhập bằng `.\<tên_user>`.

---

## Tài liệu

- [INSTALL-GUIDE.md](./INSTALL-GUIDE.md) — Hướng dẫn cài đặt, tạo tài khoản, Troubleshooting Playbook & gỡ cài đặt sạch trên máy thật.
- [README-DEPLOY.txt](./README-DEPLOY.txt) — Bản hướng dẫn nhanh dạng văn bản thuần (UTF-8).
- [LICENSE](./LICENSE) — Điều khoản bản quyền (Proprietary — All Rights Reserved).

