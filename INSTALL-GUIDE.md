# Hướng Dẫn Cài Đặt & Khắc Phục Sự Cố RDPFlex Trên Máy Thật (Windows 10/11 x64)

Tài liệu này hướng dẫn cài đặt, sử dụng, xử lý lỗi và gỡ bỏ **RDPFlex** trực tiếp trên **PC/laptop thật chạy Windows 10/11 x64** (đặc biệt lưu ý các đặc thù của **Windows 11 Home** và máy có **GPU vật lý NVIDIA/AMD/Intel**).

> **Quy tắc chạy lệnh:** Tất cả câu lệnh trong tài liệu này **phải chạy bằng PowerShell (Run as Administrator)** — tuyệt đối **không** dán vào `cmd.exe`.

## Thành phần bộ cài `RDPFlex-x64`

| Tệp | Vai trò |
| --- | --- |
| `rdpflex.dll` | Proxy DLL nạp bởi dịch vụ `TermService` để vá bộ nhớ `termsrv.dll` khi khởi động dịch vụ. |
| `rdpflex-cli.exe` | Công cụ dòng lệnh quản trị (`install`, `uninstall`, `status`, `verify`). |
| `rdpflex-gui.exe` | Giao diện đồ họa quản lý cài đặt, kiểm tra rule, xem log và mở loopback RDP. |
| `patterns.json` | Cấu hình bộ 7 rule AOB đã kiểm chứng cho Windows 11 24H2 build `26100.9444` & `26100.10248`. |
| `install.cmd` | Script cài đặt nhanh (tự yêu cầu quyền Administrator). |
| `uninstall.cmd` | Script gỡ cài đặt và khôi phục `termsrv.dll` gốc (tự yêu cầu quyền Administrator). |
| `README-DEPLOY.txt` | Bản hướng dẫn nhanh dạng văn bản thuần đi kèm bộ cài. |
| `INSTALL-GUIDE.md` | Tài liệu hướng dẫn chi tiết này. |

---

## 1. Chuẩn bị an toàn trước khi cài (trên máy thật)

### 1.1. Tạo điểm khôi phục hệ thống (System Restore Point)

1. Nhấn phím `Win`, gõ **Create a restore point**, rồi nhấn **Enter**.
2. Trong tab **System Protection**, chọn ổ đĩa **`C:` (System)**.
3. Nếu cột Protection đang là *Off*, bấm **Configure...** -> chọn **Turn on system protection** -> bấm **OK**.
4. Bấm nút **Create...**, đặt tên dễ nhớ (ví dụ: `Truoc-khi-cai-RDPFlex`) -> bấm **Create** -> chờ báo thành công và bấm **Close**.

**Kiểm tra thành công — chạy trong PowerShell (Run as Administrator):**

```powershell
Get-ComputerRestorePoint | Select-Object -Last 3 SequenceNumber, CreationTime, Description
```

*Dấu hiệu thành công:* Thấy dòng có mô tả `Truoc-khi-cai-RDPFlex` vừa tạo.

### 1.2. Thêm ngoại lệ Windows Defender cho cả 2 thư mục

> **Vì sao cần làm bước này?** `rdpflex.dll` vá trực tiếp mã lệnh `termsrv.dll` bên trong bộ nhớ `svchost.exe`, nên Windows Defender rất dễ gắn cờ nhầm (false positive) và tự động cách ly hoặc xóa mất file.

1. Mở **Windows Security** -> **Virus & threat protection**.
2. Ở mục *Virus & threat protection settings*, bấm **Manage settings**.
3. Kéo xuống mục *Exclusions*, bấm **Add or remove exclusions**.
4. Bấm **Add an exclusion** -> chọn **Folder**, và thêm **đủ cả 2 thư mục**:
   - Thư mục giải nén bộ cài (ví dụ: `C:\Users\<User>\Downloads\RDPFlex-x64`)
   - Thư mục cài đặt hệ thống: `C:\Program Files\RDPFlex`

**Kiểm tra thành công — chạy trong PowerShell (Run as Administrator):**

```powershell
(Get-MpPreference).ExclusionPath
```

*Dấu hiệu thành công:* Danh sách in ra có cả đường dẫn thư mục `RDPFlex-x64` đã giải nén và `C:\Program Files\RDPFlex`.

### 1.3. Kiểm tra tương thích ở chế độ chỉ đọc trước khi cài

Bước này **không** chỉnh sửa Registry, không đụng tới dịch vụ và không vá bộ nhớ.

Mở **PowerShell (Run as Administrator)** tại thư mục giải nén `RDPFlex-x64` (ví dụ `cd "$env:USERPROFILE\Downloads\RDPFlex-x64"`), sau đó chạy:

```powershell
.\rdpflex-cli.exe status
.\rdpflex-cli.exe verify --config ".\patterns.json"
Write-Host "Verify ExitCode = $LASTEXITCODE"
```

*Dấu hiệu thành công:*
- Lệnh `status` hiển thị phiên bản `termsrv.dll` hiện tại (ví dụ: `6.2.26100.10248`).
- Lệnh `verify` in ra `Verify ExitCode = 0` và **100% rule đang bật báo `[matched]`** (với bộ mặc định là đủ 7/7 rule `[matched]`).
- **Tuyệt đối không** có dòng `[not-found]` (`PatternNotFound`) hoặc `[ambiguous]` (`PatternAmbiguous`).

> **Quy tắc an toàn:** **CHỈ** tiến hành cài đặt khi **100% rule đang bật báo `[matched]`** và exit code bằng `0`. Nếu có rule không khớp, dừng lại và xem **Mục 5 (Xử lý sau Windows Update)**.

---

## 2. Quy trình cài đặt & giữ dịch vụ ổn định trên máy thật

### 2.1. Cách cài bằng GUI (khuyên dùng)

1. Mở tệp `rdpflex-gui.exe` trong thư mục `RDPFlex-x64`.
2. Bấm **Restart as Administrator** (xác nhận hộp thoại UAC).
3. Bấm **Verify Patterns** và đảm bảo toàn bộ rule đều có trạng thái `Matched`.
4. Tích chọn ô **Open Firewall TCP/UDP 3389**.
5. Bấm **Install** và chờ hoàn tất.
6. Bấm **Refresh** và **Refresh Log** để kiểm tra trạng thái sau khi cài.

### 2.2. Cách cài bằng script

- Chuột phải vào tệp `install.cmd` -> chọn **Run as administrator**.
- Chờ cửa sổ dòng lệnh hoàn tất và hiện thông báo `[OK] RDPFlex installed successfully.`

### 2.3. Dấu hiệu cài đặt thành công

Đối chiếu trực tiếp trên `rdpflex-gui.exe` (hoặc chạy `.\rdpflex-cli.exe status` trong PowerShell Admin):

- `Privilege: Administrator`, `RDPFlex: Installed`
- `TermService: Running`, `UmRdpService: Running`
- `TCP 3389: Listening` (hoặc `TCP 3389 listen : YES` trên CLI)
- `fDenyTSConnections=0 | fSingleSessionPerUser=0`
- Khung log (`%ProgramData%\RDPFlex\rdpflex.log`) hiển thị:
  `Applied 7 patch(es) to termsrv.dll`
  và **không** có dòng `PatternNotFound`.

### 2.4. Đặt `TermService` tự động chạy cùng Windows

Trên **Windows 11 Home**, kiểu khởi động mặc định của `TermService` là `Manual` nên dịch vụ dễ bị tự dừng hoặc không chạy lại sau khi khởi động máy.

**Chạy trong PowerShell (Run as Administrator):**

```powershell
Set-Service -Name TermService -StartupType Automatic
Start-Service -Name TermService
Get-Service -Name TermService | Select-Object Name, Status, StartType
```

*Dấu hiệu thành công:* Cột `Status` là **`Running`** và cột `StartType` là **`Automatic`**.

### 2.5. Lưu ý quan trọng khi chỉnh sửa `patterns.json`

Việc sửa tệp `patterns.json` trong thư mục tải về (`Downloads\RDPFlex-x64`) **KHÔNG** tự động cập nhật sang tệp đang chạy tại `C:\Program Files\RDPFlex\patterns.json`.

Sau khi sửa xong, bắt buộc làm theo một trong hai cách sau:
- **Cách 1 (khuyên dùng):** Chạy `.\rdpflex-cli.exe verify --config ".\patterns.json"` đạt 100% `[matched]` -> mở `rdpflex-gui.exe` (Admin) -> bấm **Uninstall** -> sau đó bấm **Install** lại.
- **Cách 2 (chép tay):** Chạy `verify` đạt 100% `[matched]` -> dừng `UmRdpService` rồi `TermService` -> copy đè sang `C:\Program Files\RDPFlex\patterns.json` -> cấp lại quyền đọc cho `NetworkService` -> bật lại dịch vụ (**chạy trong PowerShell Run as Administrator**):

```powershell
.\rdpflex-cli.exe verify --config ".\patterns.json"
if ($LASTEXITCODE -eq 0) {
    Stop-Service -Name UmRdpService -Force -ErrorAction SilentlyContinue
    Stop-Service -Name TermService -Force
    Copy-Item -Path ".\patterns.json" -Destination "C:\Program Files\RDPFlex\patterns.json" -Force
    icacls "C:\Program Files\RDPFlex\patterns.json" /grant "*S-1-5-20:(RX)"
    Start-Service -Name TermService
    Start-Service -Name UmRdpService -ErrorAction SilentlyContinue
    Get-Content "$env:ProgramData\RDPFlex\rdpflex.log" -Tail 5
} else {
    Write-Host "DUNG LAI: patterns.json chua khop 100%!" -ForegroundColor Red
}
```

*Dấu hiệu thành công:* Log mới nhất in ra `Applied 7 patch(es) to termsrv.dll` và không có `win32=5`.

---

## 3. Tạo tài khoản Local & Kiểm thử đa phiên trên máy thật (`127.0.0.2`)

Khuyên tạo **1 tài khoản Local riêng** có **mật khẩu mạnh** để kiểm thử:
- Windows **chặn** đăng nhập RDP đối với tài khoản có mật khẩu trống.
- **Không** dùng mã PIN Windows Hello cho kết nối RDP.
- Tránh kiểm thử lần đầu bằng Microsoft Account (dễ lỗi xác thực tên đăng nhập).

### 3.1. Tạo tài khoản Local có mật khẩu

**Chạy trong PowerShell (Run as Administrator):**

```powershell
net user rdpuser * /add
Set-LocalUser -Name "rdpuser" -PasswordNeverExpires $true
Get-LocalUser -Name "rdpuser" | Select-Object Name, Enabled, PasswordExpires
```

*(Khi được hỏi `Type a password for the user:`, nhập mật khẩu mạnh rồi Enter — ký tự sẽ không hiển thị trên màn hình — sau đó nhập lại lần 2 để xác nhận).*

*Dấu hiệu thành công:* Lệnh báo `The command completed successfully.` và `Get-LocalUser` hiển thị `Enabled = True`, `PasswordExpires` để trống.

### 3.2. Cấp quyền đăng nhập Remote Desktop theo SID chuẩn

Dùng SID chuẩn giúp tránh lỗi `System error 1376` trên **Windows 11 Home** (không có sẵn nhóm `Remote Desktop Users`) hoặc Windows dùng ngôn ngữ khác tiếng Anh.

**Chạy trong PowerShell (Run as Administrator):**

- **Ưu tiên 1** — thêm vào nhóm *Remote Desktop Users* theo SID chuẩn `S-1-5-32-555`:

```powershell
Add-LocalGroupMember -SID "S-1-5-32-555" -Member "rdpuser"
Get-LocalGroupMember -SID "S-1-5-32-555"
```

- **Phương án dự phòng** — nếu Windows 11 Home báo nhóm `S-1-5-32-555` không tồn tại, thêm vào nhóm *Administrators* theo SID `S-1-5-32-544`:

```powershell
Add-LocalGroupMember -SID "S-1-5-32-544" -Member "rdpuser"
Get-LocalGroupMember -SID "S-1-5-32-544"
```

> **Cảnh báo bảo mật:** Khi dùng phương án dự phòng `S-1-5-32-544`, vì máy thật đã mở cổng TCP/UDP `3389` và tài khoản `rdpuser` có toàn quyền **Administrator**, bạn **bắt buộc** phải đặt mật khẩu thật mạnh (dài, trộn chữ hoa/thường/số/ký tự đặc biệt) và xóa tài khoản này ngay sau khi kiểm thử xong nếu không còn dùng.

*Dấu hiệu thành công:* `Get-LocalGroupMember` liệt kê `<TênMáy>\rdpuser`.

### 3.3. Kiểm thử kết nối song song (`127.0.0.2`)

1. Trên `rdpflex-gui.exe`, bấm **Test Loopback RDP (127.0.0.2)** (hoặc chạy `mstsc.exe /v:127.0.0.2` trong **PowerShell (Run as Administrator)**).
2. Khi hộp thoại đăng nhập hiện ra, bấm **More choices** -> **Use a different account**.
3. Nhập đúng tiền tố tài khoản Local:
   - **Username:** `.\rdpuser`
   - **Password:** mật khẩu vừa tạo ở bước 3.1.
4. Bấm **OK** (nếu hiện cảnh báo chứng chỉ, chọn **Yes**).

*Dấu hiệu thành công:* Cửa sổ Remote Desktop mở desktop của `rdpuser` **song song**, phiên màn hình chính của máy thật **không** bị đá ra ngoài.

---

## 4. Khắc phục các lỗi thường gặp trên máy thật (Troubleshooting Playbook)

### Lỗi 1 — `Remote Desktop can't connect` / `TCP 3389: Not Listening` / Log báo `PatternNotFound`

- **Triệu chứng:** Không kết nối được tới `127.0.0.2`; trên GUI hiện `TCP 3389: Not Listening`; trong log `%ProgramData%\RDPFlex\rdpflex.log` có dòng `PatternNotFound` (hoặc số patch được áp dụng nhỏ hơn 7).
- **Nguyên nhân:** Chưa có rule khớp với build `termsrv.dll` hiện tại của máy. Nhờ cơ chế an toàn (fail-safe), RDPFlex bỏ qua patch để giữ `TermService` không bị crash, nhưng trên Windows 11 Home điều đó khiến cổng 3389 không được mở.
- **Cách sửa & lệnh kiểm tra — chạy trong PowerShell (Run as Administrator):**
  1. Cập nhật `patterns.json` đủ 7 rule cho build hiện tại (xem **Mục 5** nếu vừa Windows Update).
  2. Kiểm tra chỉ đọc:
     ```powershell
     .\rdpflex-cli.exe verify --config ".\patterns.json"
     Write-Host "ExitCode = $LASTEXITCODE"
     ```
  3. Chỉ khi đạt `ExitCode = 0` và 7/7 `[matched]`, mở `rdpflex-gui.exe` (Run as Administrator) -> **Uninstall** -> **Install** lại.
  4. Kiểm tra lại cổng lắng nghe:
     ```powershell
     .\rdpflex-cli.exe status
     Get-NetTCPConnection -LocalPort 3389 -State Listen
     ```
     *Dấu hiệu thành công:* `TCP 3389 listen : YES` và log hiện `Applied 7 patch(es) to termsrv.dll`.

---

### Lỗi 2 — `Access denied` (3 tình huống riêng biệt)

#### Tình huống A: `Access denied` lúc bấm **Install** đè
- **Triệu chứng:** Không ghi đè được `C:\Program Files\RDPFlex\rdpflex.dll` hoặc `patterns.json` khi cài đặt.
- **Nguyên nhân:** `TermService` đang chạy và khóa file `rdpflex.dll`, chưa chạy với quyền Administrator, hoặc Windows Defender chặn file.
- **Cách sửa & kiểm tra:**
  1. Đảm bảo đã thêm ngoại lệ Windows Defender cho cả 2 thư mục (Mục 1.2).
  2. Mở `rdpflex-gui.exe` -> bấm **Restart as Administrator** -> bấm **Uninstall** trước -> sau đó mới bấm **Install** lại.
  3. Nếu vẫn bị khóa, dừng dịch vụ bằng **PowerShell (Run as Administrator)** trước khi cài lại:
     ```powershell
     Stop-Service -Name UmRdpService -Force -ErrorAction SilentlyContinue
     Stop-Service -Name TermService -Force
     Get-Service TermService, UmRdpService | Select-Object Name, Status
     ```
     *Dấu hiệu thành công:* Cả hai dịch vụ ở trạng thái `Stopped` trước khi bấm **Install**.

#### Tình huống B: Log `rdpflex.log` có mã `win32=5` sau khi chép tay `patterns.json`
- **Triệu chứng:** `rdpflex.log` báo lỗi đọc `patterns.json` kèm `win32=5` (`ERROR_ACCESS_DENIED`), dẫn tới không vá được `termsrv.dll`.
- **Nguyên nhân:** Sau khi copy đè thủ công, tài khoản `NetworkService` (`S-1-5-20`) bị mất quyền đọc tệp `C:\Program Files\RDPFlex\patterns.json`.
- **Cách sửa & lệnh kiểm tra — chạy trong PowerShell (Run as Administrator):**
  ```powershell
  icacls "C:\Program Files\RDPFlex\patterns.json" /grant "*S-1-5-20:(RX)"
  Restart-Service -Name TermService -Force
  Start-Sleep -Seconds 2
  Get-Content "$env:ProgramData\RDPFlex\rdpflex.log" -Tail 5
  ```
  *Dấu hiệu thành công:* Lệnh `icacls` báo `Successfully processed 1 files` và log mới nhất báo `Applied 7 patch(es) to termsrv.dll`.

#### Tình huống C: `Access denied` hoặc sai thông tin lúc đăng nhập `127.0.0.2`
- **Triệu chứng:** Hộp thoại đăng nhập RDP báo không được phép truy cập / từ chối mật khẩu dù đã gõ đúng.
- **Nguyên nhân:** Tài khoản chưa có mật khẩu (mật khẩu rỗng), chưa được thêm vào nhóm SID `S-1-5-32-555` / `S-1-5-32-544`, hoặc quên tiền tố `.\` trước tên tài khoản Local.
- **Cách sửa & kiểm tra — chạy trong PowerShell (Run as Administrator):**
  ```powershell
  Get-LocalUser -Name "rdpuser" | Select-Object Name, Enabled, PasswordRequired
  Get-LocalGroupMember -SID "S-1-5-32-555" -ErrorAction SilentlyContinue
  Get-LocalGroupMember -SID "S-1-5-32-544" -ErrorAction SilentlyContinue
  ```
  Sau đó khi đăng nhập `mstsc.exe /v:127.0.0.2`, bắt buộc nhập **`.\rdpuser`** (không chỉ gõ `rdpuser`).
  *Dấu hiệu thành công:* Đăng nhập vào màn hình desktop của `rdpuser` không báo lỗi.

---

### Lỗi 3 — Lỗi đặc thù Windows 11 Home (`System error 1376`, `qwinsta`/`logoff` báo `not recognized`)

- **Triệu chứng:**
  - Chạy `net localgroup "Remote Desktop Users" rdpuser /add` báo `System error 1376 has occurred. The specified local group does not exist.`
  - Chạy `qwinsta` hoặc `logoff` báo `'qwinsta' is not recognized...` / `The term 'logoff' is not recognized...`.
- **Nguyên nhân:** Phiên bản Windows 11 Home không tạo sẵn nhóm `Remote Desktop Users` theo tên chữ và không cài kèm bộ tiện ích CLI `qwinsta.exe` / `logoff.exe`.
- **Cách sửa & lệnh kiểm tra:**
  1. **Cấp quyền nhóm:** Dùng SID chuẩn `S-1-5-32-555` (hoặc dự phòng `S-1-5-32-544`) theo hướng dẫn ở **Mục 3.2**.
  2. **Xem và đăng xuất phiên đang treo (Cách 1 — GUI nhanh nhất):**
     Mở **Task Manager (`Ctrl + Shift + Esc`)** -> tab **Users** -> chuột phải vào tài khoản `rdpuser` -> chọn **Sign off**.
  3. **Xem và đăng xuất phiên đang treo (Cách 2 — PowerShell gọi Win32 API `wtsapi32.dll::WTSLogoffSession`):**
     **Chạy trong PowerShell (Run as Administrator):**
     ```powershell
     # Xem SessionId của các tiến trình đang chạy theo từng user
     Get-Process -IncludeUserName | Where-Object { $_.UserName -like "*rdpuser*" } |
         Select-Object -First 10 ProcessName, SessionId, UserName

     # Khai báo hàm Win32 WTSLogoffSession và đăng xuất theo SessionId (thay số 2 bằng ID thực tế)
     Add-Type -Namespace Win32 -Name Wts -MemberDefinition @"
     [System.Runtime.InteropServices.DllImport("wtsapi32.dll", SetLastError = true)]
     public static extern bool WTSLogoffSession(System.IntPtr hServer, int SessionId, bool bWait);
     "@
     $sessionId = 2  # Đổi thành SessionId thực tế của rdpuser
     $ok = [Win32.Wts]::WTSLogoffSession([IntPtr]::Zero, $sessionId, $true)
     Write-Host "WTSLogoffSession($sessionId) = $ok (LastError=$([Runtime.InteropServices.Marshal]::GetLastWin32Error()))"
     ```
     *Dấu hiệu thành công:* In ra `WTSLogoffSession(...) = True` và tài khoản `rdpuser` biến mất khỏi tab **Users** trong Task Manager.

---

### Lỗi 4 — `Your Remote Desktop Services session has ended` (màn hình trắng vài giây rồi ngắt, hoặc ngắt ngay sau đăng nhập)

- **Triệu chứng:** Đăng nhập được vào `127.0.0.2`, hiện màn hình trắng/đen vài giây hoặc nháy lên rồi đóng ngay kèm thông báo *Your Remote Desktop Services session has ended*.
- **Nguyên nhân:** Thiếu rule vá (`LocalOnly` hoặc `SingleUser`), thiếu `rfxvmt.dll` trên Windows 11 Home, phiên cũ của `rdpuser` bị treo, hoặc xung đột driver đồ họa phần cứng WDDM/AVC/UDP của GPU rời/tích hợp trên máy thật.
- **Cách sửa theo thứ tự từ Bước A đến Bước E:**

#### Bước A — Kiểm tra đủ 7 patch trong log
**Chạy trong PowerShell (Run as Administrator):**
```powershell
Get-Content "$env:ProgramData\RDPFlex\rdpflex.log" -Tail 10
```
*Dấu hiệu đạt:* Phải có dòng **`Applied 7 patch(es) to termsrv.dll`**. Nếu thiếu rule `LocalOnly` hoặc `SingleUser`, phiên sẽ bị cắt ngay sau khi xác thực.

#### Bước B — Kiểm tra tệp `rfxvmt.dll` (hay thiếu trên Windows 11 Home)
**Chạy trong PowerShell (Run as Administrator):**
```powershell
Test-Path "C:\Windows\System32\rfxvmt.dll"
```
Nếu trả về **`False`**, tìm bản `amd64` sẵn có trong `C:\Windows\WinSxS`, chép sang `System32` và khởi động lại `TermService`:
```powershell
$src = Get-ChildItem -Path "C:\Windows\WinSxS" -Filter "rfxvmt.dll" -Recurse -ErrorAction SilentlyContinue |
    Where-Object { $_.FullName -like "*amd64*" } |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1
if ($src) {
    Copy-Item -Path $src.FullName -Destination "C:\Windows\System32\rfxvmt.dll" -Force
    Restart-Service -Name TermService -Force
    Test-Path "C:\Windows\System32\rfxvmt.dll"
} else {
    Write-Host "Khong tim thay rfxvmt.dll trong WinSxS" -ForegroundColor Yellow
}
```
*Dấu hiệu đạt:* Lệnh `Test-Path` trả về `True`.

#### Bước C — Đăng xuất hẳn phiên cũ đang treo của `rdpuser`
Mở **Task Manager (`Ctrl + Shift + Esc`) -> tab Users -> chuột phải `rdpuser` -> Sign off** (hoặc dùng đoạn `WTSLogoffSession` ở Lỗi 3) trước khi thử kết nối lại.

#### Bước D — Tắt tăng tốc WDDM/AVC phần cứng & ép thuần TCP cho riêng phiên RDP (rất hay gặp trên PC/laptop có GPU NVIDIA/AMD/Intel)

> **Lưu ý quan trọng:** 5 khóa Registry bên dưới **CHỈ** áp dụng bên trong phiên Remote Desktop (RDP), **KHÔNG** làm giảm hiệu năng GPU, chơi game hay làm việc đồ họa trên màn hình chính của máy thật.

**Chạy trong PowerShell (Run as Administrator):**
```powershell
$tsKey = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services"
$clientKey = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services\Client"

New-Item -Path $tsKey -Force | Out-Null
New-Item -Path $clientKey -Force | Out-Null

Set-ItemProperty -Path $tsKey -Name "fEnableWddmDriver" -Type DWord -Value 0
Set-ItemProperty -Path $tsKey -Name "bEnumerateHWBeforeSW" -Type DWord -Value 0
Set-ItemProperty -Path $tsKey -Name "AVCHardwareEncodePreferred" -Type DWord -Value 0
Set-ItemProperty -Path $tsKey -Name "SelectTransport" -Type DWord -Value 1
Set-ItemProperty -Path $clientKey -Name "fClientDisableUDP" -Type DWord -Value 1

Restart-Service -Name TermService -Force

# Kiểm tra lại giá trị vừa đặt
Get-ItemProperty -Path $tsKey | Select-Object fEnableWddmDriver, bEnumerateHWBeforeSW, AVCHardwareEncodePreferred, SelectTransport
Get-ItemProperty -Path $clientKey | Select-Object fClientDisableUDP
```
*Dấu hiệu đạt:* 5 giá trị hiển thị đúng `0, 0, 0, 1` và `fClientDisableUDP = 1`, sau đó kết nối lại `mstsc.exe /v:127.0.0.2` ổn định không bị ngắt.

**Đoạn lệnh hoàn tác (xóa cả 5 khóa về mặc định của Windows) — chạy trong PowerShell (Run as Administrator):**
```powershell
$tsKey = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services"
$clientKey = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services\Client"

Remove-ItemProperty -Path $tsKey -Name "fEnableWddmDriver", "bEnumerateHWBeforeSW", "AVCHardwareEncodePreferred", "SelectTransport" -ErrorAction SilentlyContinue
Remove-ItemProperty -Path $clientKey -Name "fClientDisableUDP" -ErrorAction SilentlyContinue
Restart-Service -Name TermService -Force
Write-Host "Da hoan tac 5 khoa Registry WDDM/AVC/UDP ve mac dinh."
```

#### Bước E — Test cô lập bằng `mstsc` chế độ tối giản
1. Mở `mstsc.exe`, nhập `127.0.0.2`, bấm **Show Options**.
2. Tab **Display:** Kéo độ phân giải về **1280 × 720**, mục Colors chọn **High Color (16 bit)**.
3. Tab **Local Resources:** Bỏ tích **Printers** và **Clipboard**.
4. Tab **Experience:** Bỏ tích **Persistent bitmap caching**.
5. Tạm tắt VPN hoặc Firewall của bên thứ 3 nếu đang bật, rồi bấm **Connect**.

*Dấu hiệu đạt:* Vào được desktop `rdpuser` mượt mà mà không bị ngắt phiên.

---

### Lỗi 5 — `TermService` tự chuyển về `Stopped` hoặc đổi PID nhiều lần trong `rdpflex.log`

- **Triệu chứng:** Cứ vài phút/sau khi mở game lại mất kết nối RDP; kiểm tra `.\rdpflex-cli.exe status` thấy `TermService : Stopped`, hoặc trong `rdpflex.log` cột PID thay đổi liên tục.
- **Nguyên nhân:** Kiểu khởi động của `TermService` đang là `Manual` (mặc định trên Windows 11 Home), hoặc phần mềm tối ưu game/Game Booster (như Razer Cortex) hoặc Antivirus tự động dừng dịch vụ `Remote Desktop Services`.
- **Cách sửa & lệnh kiểm tra — chạy trong PowerShell (Run as Administrator):**
  1. Đặt `TermService` sang `Automatic`:
     ```powershell
     Set-Service -Name TermService -StartupType Automatic
     Start-Service -Name TermService
     Get-Service -Name TermService | Select-Object Name, Status, StartType
     ```
  2. Mở phần mềm Game Booster / Antivirus đang dùng -> tìm danh sách dịch vụ/ứng dụng bị tạm dừng -> bỏ chọn hoặc đưa **`Remote Desktop Services` (`TermService`)** vào danh sách loại trừ (whitelist).
  *Dấu hiệu thành công:* `StartType = Automatic`, `Status = Running` và PID trong `rdpflex.log` giữ nguyên ổn định.

---

### Lỗi 6 — Bộ lệnh PowerShell chẩn đoán nhanh khi cần gửi log hỗ trợ

**Chạy trong PowerShell (Run as Administrator)** để thu thập đủ thông tin log trong một lần:

```powershell
Write-Host "=== 1. rdpflex.log (10 dong cuoi) ===" -ForegroundColor Cyan
Get-Content "$env:ProgramData\RDPFlex\rdpflex.log" -Tail 10 -ErrorAction SilentlyContinue

Write-Host "`n=== 2. LocalSessionManager (ID 21, 22, 24, 40) ===" -ForegroundColor Cyan
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-TerminalServices-LocalSessionManager/Operational'
    Id      = 21, 22, 24, 40
} -MaxEvents 15 -ErrorAction SilentlyContinue | Format-Table TimeCreated, Id, Message -Wrap

Write-Host "`n=== 3. RDPClient/Operational ===" -ForegroundColor Cyan
Get-WinEvent -LogName 'Microsoft-Windows-TerminalServices-RDPClient/Operational' -MaxEvents 15 -ErrorAction SilentlyContinue |
    Format-Table TimeCreated, Id, Message -Wrap

Write-Host "`n=== 4. RdpCoreTS/Operational (bo ID 148 de tranh tran log) ===" -ForegroundColor Cyan
Get-WinEvent -LogName 'Microsoft-Windows-RemoteDesktopServices-RdpCoreTS/Operational' -MaxEvents 100 -ErrorAction SilentlyContinue |
    Where-Object { $_.Id -ne 148 } | Select-Object -First 15 |
    Format-Table TimeCreated, Id, Message -Wrap

Write-Host "`n=== 5. RemoteConnectionManager/Operational ===" -ForegroundColor Cyan
Get-WinEvent -LogName 'Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational' -MaxEvents 15 -ErrorAction SilentlyContinue |
    Format-Table TimeCreated, Id, Message -Wrap

Write-Host "`n=== 6. Application Error ===" -ForegroundColor Cyan
Get-WinEvent -FilterHashtable @{
    LogName      = 'Application'
    ProviderName = 'Application Error'
} -MaxEvents 10 -ErrorAction SilentlyContinue | Format-Table TimeCreated, Id, Message -Wrap

Write-Host "`n=== 7. Service Control Manager (TermService: ID 7031, 7034, 7036) ===" -ForegroundColor Cyan
Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'Service Control Manager'
    Id           = 7031, 7034, 7036
} -MaxEvents 40 -ErrorAction SilentlyContinue |
    Where-Object { $_.Message -match 'TermService|Remote Desktop Services' } |
    Select-Object -First 15 |
    Format-Table TimeCreated, Id, Message -Wrap
```

*Dấu hiệu thành công:* Lệnh chạy sạch không bị tràn bởi sự kiện đóng kênh ảo (ID 148) và hiển thị rõ mốc thời gian xảy ra lỗi để gửi kèm khi cần hỗ trợ.

---

## 5. Xử lý sau Windows Update (khi `verify` báo `PatternNotFound`)

Khi Windows Update thay thế tệp `C:\Windows\System32\termsrv.dll` sang bản vá mới, các chuỗi byte cũ có thể không còn khớp.

- **An toàn mặc định:** Nhờ cơ chế **fail-safe**, máy thật sẽ **không** bị crash hay treo dịch vụ; RDPFlex chỉ tạm bỏ qua patch và Windows tạm tắt đa phiên / đóng cổng 3389.

**Quy trình tự cập nhật `patterns.json` bằng WinDbg:**

1. Copy tệp `termsrv.dll` mới ra thư mục tạm để phân tích an toàn — **chạy trong PowerShell (Run as Administrator):**
   ```powershell
   New-Item -ItemType Directory -Path "C:\Temp" -Force | Out-Null
   Copy-Item -Path "C:\Windows\System32\termsrv.dll" -Destination "C:\Temp\termsrv.dll" -Force
   ```
2. Mở **WinDbg** -> **File** -> **Open dump file** -> đổi bộ lọc sang **All files (`*.*`)** -> mở `C:\Temp\termsrv.dll`.
3. Trong cửa sổ lệnh WinDbg, nạp symbol của Microsoft:
   ```text
   .symfix
   .reload /f termsrv.dll
   ```
4. Tìm và đối chiếu byte thực tế của **4 hàm mục tiêu**:
   - `CDefPolicy::Query`
   - `CSLQuery::Initialize` (4 vị trí: `bRemoteConnAllowed`, `bFUSEnabled`, `bMultimonAllowed`, `lMaxUserSessions`)
   - `CEnforcementCore::GetInstanceOfTSLicense`
   - `CUtils::IsSingleSessionPerUser`
5. Cập nhật lại các rule tương ứng trong `patterns.json` (tại thư mục `RDPFlex-x64`).
6. Kiểm tra chỉ đọc bằng **PowerShell (Run as Administrator):**
   ```powershell
   .\rdpflex-cli.exe verify --config ".\patterns.json"
   ```
   *Dấu hiệu thành công:* **100% rule đang bật báo `[matched]`** (exit code `0`).
7. Cài lại bằng `rdpflex-gui.exe` (Admin) -> **Uninstall** -> **Install**, sau đó xóa `C:\Temp\termsrv.dll` khi xong.

---

## 6. Gỡ cài đặt sạch & Hoàn tác hoàn toàn trên máy thật

1. Mở `rdpflex-gui.exe` -> bấm **Restart as Administrator** -> bấm **Uninstall** (hoặc chuột phải `uninstall.cmd` -> **Run as administrator**).
2. Xác nhận `termsrv.dll` đã được khôi phục về gốc — **chạy trong PowerShell (Run as Administrator):**
   ```powershell
   .\rdpflex-cli.exe status
   ```
   *Dấu hiệu thành công:*
   - `ServiceDll       : %SystemRoot%\System32\termsrv.dll`
   - `ServiceDllBackup : (none)`
3. Nếu trước đó đã áp dụng 5 khóa Registry WDDM/AVC/UDP ở **Mục 4 (Lỗi 4 — Bước D)**, chạy lệnh hoàn tác:
   ```powershell
   $tsKey = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services"
   $clientKey = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services\Client"
   Remove-ItemProperty -Path $tsKey -Name "fEnableWddmDriver", "bEnumerateHWBeforeSW", "AVCHardwareEncodePreferred", "SelectTransport" -ErrorAction SilentlyContinue
   Remove-ItemProperty -Path $clientKey -Name "fClientDisableUDP" -ErrorAction SilentlyContinue
   Restart-Service -Name TermService -Force
   ```
4. Xóa tài khoản kiểm thử `rdpuser` (nếu không còn sử dụng) — **chạy trong PowerShell (Run as Administrator):**
   ```powershell
   net user rdpuser /delete
   ```
5. Nếu không còn sử dụng RDPFlex, mở **Windows Security -> Virus & threat protection -> Manage settings -> Exclusions** và gỡ bỏ 2 ngoại lệ thư mục (`RDPFlex-x64` và `C:\Program Files\RDPFlex`).

*Dấu hiệu hoàn tác hoàn chỉnh:* `TermService` trỏ về `%SystemRoot%\System32\termsrv.dll`, không còn backup, không còn tài khoản test `rdpuser`, và máy trở lại cấu hình Windows mặc định ban đầu.

