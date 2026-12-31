====================================================================
  RDPFlex (x64) — Hướng Dẫn Cài Đặt & Xử Lý Lỗi Trên Máy Thật
  Áp dụng cho Windows 10/11 x64 (lưu ý Windows 11 Home & GPU rời)
====================================================================

LƯU Ý QUAN TRỌNG:
  - Mọi câu lệnh bên dưới PHẢI chạy trong PowerShell (Run as Administrator).
    KHÔNG dán vào cmd.exe.
  - Xem bản hướng dẫn chi tiết có bảng và chú giải đầy đủ tại:
    INSTALL-GUIDE.md (cùng thư mục này).

DANH SÁCH TỆP TRONG BỘ CÀI:
  - rdpflex.dll      : Proxy DLL cho TermService (vá bộ nhớ termsrv.dll)
  - rdpflex-cli.exe  : Công cụ CLI (install / uninstall / status / verify)
  - rdpflex-gui.exe  : Giao diện quản lý cài đặt, verify, log và loopback RDP
  - patterns.json    : Bộ 7 rule AOB (Windows 11 24H2 build 26100.9444 & 26100.10248)
  - install.cmd      : Script cài đặt (tự xin quyền Administrator)
  - uninstall.cmd    : Script gỡ cài đặt & khôi phục termsrv.dll gốc
  - INSTALL-GUIDE.md : Hướng dẫn chi tiết & xử lý sự cố trên máy thật
  - README-DEPLOY.txt: Tệp hướng dẫn nhanh này

--------------------------------------------------------------------
1. CHUẨN BỊ AN TOÀN TRƯỚC KHI CÀI (TRÊN MÁY THẬT)
--------------------------------------------------------------------
  a) Tạo điểm khôi phục hệ thống (Create a restore point):
     - Nhấn phím Win -> gõ "Create a restore point" -> Enter.
     - Chọn ổ C: -> bật System Protection nếu đang Off -> Create...
       (ví dụ: Truoc-khi-cai-RDPFlex).
     - Kiểm tra (PowerShell Admin):
         Get-ComputerRestorePoint | Select-Object -Last 3

  b) Thêm ngoại lệ Windows Defender (tránh bị xóa/cách ly nhầm do
     rdpflex.dll vá trực tiếp bộ nhớ svchost.exe):
     - Windows Security -> Virus & threat protection -> Manage settings
       -> Exclusions -> Add an exclusion -> Folder.
     - Thêm ĐỦ CẢ 2 THƯ MỤC:
         1) Thư mục giải nén bộ cài (vd: C:\Users\<User>\Downloads\RDPFlex-x64)
         2) Thư mục cài đặt hệ thống: C:\Program Files\RDPFlex
     - Kiểm tra (PowerShell Admin):
         (Get-MpPreference).ExclusionPath

  c) Kiểm tra tương thích chỉ đọc (PowerShell Admin tại thư mục RDPFlex-x64):
         .\rdpflex-cli.exe status
         .\rdpflex-cli.exe verify --config ".\patterns.json"
         Write-Host "Verify ExitCode = $LASTEXITCODE"
     - QUY TẮC AN TOÀN: CHỈ cài khi 100% rule đang bật báo [matched]
       (ExitCode = 0), không có PatternNotFound hoặc PatternAmbiguous.

--------------------------------------------------------------------
2. QUY TRÌNH CÀI ĐẶT & GIỮ DỊCH VỤ ỔN ĐỊNH TRÊN MÁY THẬT
--------------------------------------------------------------------
  - Cách 1 (GUI - khuyên dùng):
      Mở rdpflex-gui.exe -> Restart as Administrator -> Verify Patterns
      -> tích "Open Firewall TCP/UDP 3389" -> Install
      -> bấm Refresh và Refresh Log.
  - Cách 2 (Script):
      Chuột phải install.cmd -> Run as administrator.

  Dấu hiệu thành công:
    + Privilege: Administrator | RDPFlex: Installed
    + TermService: Running | UmRdpService: Running
    + TCP 3389: Listening | fDenyTSConnections=0 | fSingleSessionPerUser=0
    + Log (%ProgramData%\RDPFlex\rdpflex.log) có dòng:
      "Applied 7 patch(es) to termsrv.dll" và không có PatternNotFound.

  Đặt TermService tự chạy cùng Windows (quan trọng trên Windows 11 Home):
    PowerShell (Admin):
      Set-Service -Name TermService -StartupType Automatic
      Start-Service -Name TermService
      Get-Service TermService | Select-Object Name, Status, StartType
    -> Kiểm tra: Status = Running, StartType = Automatic.

  Lưu ý khi sửa patterns.json:
    Sửa file trong thư mục tải về KHÔNG tự cập nhật sang
    C:\Program Files\RDPFlex\patterns.json. Phải chạy verify đạt 100%
    [matched] rồi Uninstall -> Install lại (hoặc dừng UmRdpService +
    TermService, copy đè, chạy icacls cấp RX cho *S-1-5-20 rồi start lại).

--------------------------------------------------------------------
3. TẠO TÀI KHOẢN LOCAL & KIỂM THỬ ĐA PHIÊN (127.0.0.2)
--------------------------------------------------------------------
  Lưu ý: Windows chặn RDP với mật khẩu trống; không dùng PIN Hello;
  nên tạo 1 tài khoản Local riêng có mật khẩu mạnh (tránh Microsoft Account).

  PowerShell (Admin):
    net user rdpuser * /add
    Set-LocalUser -Name "rdpuser" -PasswordNeverExpires $true

  Cấp quyền Remote Desktop bằng SID (tránh System error 1376 trên Home):
    - Ưu tiên (Remote Desktop Users):
        Add-LocalGroupMember -SID "S-1-5-32-555" -Member "rdpuser"
    - Dự phòng nếu Win 11 Home không có SID S-1-5-32-555 (Administrators):
        Add-LocalGroupMember -SID "S-1-5-32-544" -Member "rdpuser"
      CẢNH BÁO BẢO MẬT: Tài khoản có quyền quản trị & mở cổng 3389,
      bắt buộc đặt mật khẩu thật mạnh!

  Kiểm thử:
    Bấm "Test Loopback RDP (127.0.0.2)" (hoặc mstsc.exe /v:127.0.0.2)
    -> More choices -> Use a different account -> nhập ".\rdpuser" + mật khẩu.
    -> Phiên mới mở song song, không đẩy phiên màn hình chính ra ngoài.

--------------------------------------------------------------------
4. KHẮC PHỤC LỖI THƯỜNG GẶP (XEM CHI TIẾT TẠI INSTALL-GUIDE.md)
--------------------------------------------------------------------
  [Lỗi 1] Remote Desktop can't connect / TCP 3389: Not Listening / PatternNotFound
    - Fail-safe bỏ qua patch nên Win 11 Home không mở cổng 3389.
    - Cập nhật patterns.json đủ 7 rule khớp 100% khi verify -> cài lại Admin.

  [Lỗi 2] Access denied (3 tình huống)
    - Khi Install đè: Uninstall trước rồi Install lại (hoặc Stop-Service
      UmRdpService, TermService; kiểm tra quyền Admin và ngoại lệ Defender).
    - Log báo win32=5 sau khi chép tay patterns.json (PowerShell Admin):
        icacls "C:\Program Files\RDPFlex\patterns.json" /grant "*S-1-5-20:(RX)"
        Restart-Service TermService -Force
    - Khi đăng nhập 127.0.0.2: kiểm tra mật khẩu không rỗng, đã thêm SID
      S-1-5-32-555 / S-1-5-32-544, và phải gõ tiền tố ".\rdpuser".

  [Lỗi 3] Đặc thù Windows 11 Home (System error 1376, thiếu qwinsta/logoff)
    - Dùng SID S-1-5-32-555 / S-1-5-32-544 thay tên nhóm chữ.
    - Đăng xuất phiên treo: Task Manager (Ctrl+Shift+Esc) -> tab Users ->
      chuột phải user -> Sign off (hoặc WTSLogoffSession trong INSTALL-GUIDE.md).

  [Lỗi 4] Your Remote Desktop Services session has ended
    - A: Kiểm tra log có "Applied 7 patch(es) to termsrv.dll".
    - B: Kiểm tra Test-Path C:\Windows\System32\rfxvmt.dll (nếu False,
         tìm trong C:\Windows\WinSxS chép vào System32 rồi restart TermService).
    - C: Sign off phiên treo cũ của rdpuser trong Task Manager.
    - D: Với GPU rời/tích hợp NVIDIA/AMD/Intel, đặt 5 khóa tắt WDDM/AVC/UDP
         CHỈ áp dụng cho phiên RDP (KHÔNG ảnh hưởng hiệu năng màn hình chính):
         PowerShell (Admin):
           $ts = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services"
           $cl = "$ts\Client"
           New-Item $ts -Force | Out-Null; New-Item $cl -Force | Out-Null
           Set-ItemProperty $ts fEnableWddmDriver 0 -Type DWord
           Set-ItemProperty $ts bEnumerateHWBeforeSW 0 -Type DWord
           Set-ItemProperty $ts AVCHardwareEncodePreferred 0 -Type DWord
           Set-ItemProperty $ts SelectTransport 1 -Type DWord
           Set-ItemProperty $cl fClientDisableUDP 1 -Type DWord
           Restart-Service TermService -Force
         (Hoàn tác: Remove-ItemProperty 5 khóa này rồi Restart-Service TermService -Force)
    - E: Test cô lập mstsc (1280x720, 16-bit, bỏ Printers/Clipboard/Persistent
         bitmap caching) và tạm tắt VPN/Firewall bên thứ 3.

  [Lỗi 5] TermService tự chuyển về Stopped / đổi PID nhiều lần
    - Đặt StartType = Automatic và loại trừ TermService / Remote Desktop Services
      trong Game Booster (như Razer Cortex) hoặc Antivirus.

  [Lỗi 6] Chẩn đoán nhanh gửi log hỗ trợ (PowerShell Admin)
    - Đọc 10 dòng cuối %ProgramData%\RDPFlex\rdpflex.log và các kênh Event Viewer:
      LocalSessionManager/Operational (ID 21,22,24,40), RDPClient/Operational,
      RdpCoreTS/Operational (lọc $_.Id -ne 148), RemoteConnectionManager/Operational,
      Application (ProviderName='Application Error'), System (Service Control Manager
      ID 7031,7034,7036 cho TermService). Xem lệnh đầy đủ trong INSTALL-GUIDE.md.

--------------------------------------------------------------------
5. XỬ LÝ SAU WINDOWS UPDATE (KHI VERIFY BÁO PatternNotFound)
--------------------------------------------------------------------
  - Cơ chế fail-safe giữ máy không crash (chỉ tạm tắt đa phiên / cổng 3389).
  - Copy C:\Windows\System32\termsrv.dll ra C:\Temp\termsrv.dll -> mở bằng
    WinDbg (Open dump file / All files) -> .symfix -> .reload /f termsrv.dll
    -> kiểm tra 4 hàm: CDefPolicy::Query, CSLQuery::Initialize,
    CEnforcementCore::GetInstanceOfTSLicense, CUtils::IsSingleSessionPerUser
    -> cập nhật patterns.json -> chạy verify đạt 100% [matched] -> cài lại.

--------------------------------------------------------------------
6. GỠ CÀI ĐẶT SẠCH & HOÀN TÁC HOÀN TOÀN
--------------------------------------------------------------------
  - Chạy Uninstall trên rdpflex-gui.exe hoặc uninstall.cmd (Run as administrator).
  - Kiểm tra PowerShell (Admin): .\rdpflex-cli.exe status
    -> ServiceDll       : %SystemRoot%\System32\termsrv.dll
    -> ServiceDllBackup : (none)
  - Hoàn tác 5 khóa Registry WDDM/UDP nếu đã đặt ở Mục 4 (Lỗi 4D).
  - Xóa tài khoản test nếu không dùng: net user rdpuser /delete
  - Gỡ 2 ngoại lệ Windows Defender nếu không còn sử dụng RDPFlex.