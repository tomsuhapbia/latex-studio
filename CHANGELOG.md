# Lịch sử cập nhật

## 2.1.2

- **Làm mới giao diện chia sẻ & trạng thái Google Drive.** Thiết kế lại hộp thoại **Share PDF on Google Drive** (banner trạng thái quyền truy cập trực quan, thẻ Link access và Add people bo tròn hiện đại, nút sao chép liên kết có phản hồi dấu tick xanh) và popover trạng thái Drive (icon trạng thái theo màu, thẻ thông tin chi tiết và nút **Share PDF…** nổi bật).
- **Thanh công cụ dạng Pill Dock & thanh điều khiển PDF nổi.** Gom cụm nút thao tác ở **Project files** và **Source editor** vào thanh dock viên thuốc với nút tròn mềm mại và tooltip nổi hiển thị phím tắt dạng `<kbd>`; đồng bộ nút **Export PDF** cùng kiểu pill với **Recompile** (có spinner khi đang biên dịch), đồng bộ nút ẩn/hiện sidebar và thêm tab project; chuyển thanh điều khiển PDF (`- 100% + 🔍 | trang`) thành dock kính mờ nổi gọn gàng ở đáy khung xem PDF.
- **Nâng cấp thanh trạng thái & Diagnostics.** Bổ sung chấm màu trạng thái biên dịch, nút pill chọn file chính (`Main · ...`) có icon tài liệu, cùng chấm trạng thái và badge đếm số lỗi/cảnh báo ngay trên tiêu đề **Compilation results**.

**Google Drive vẫn đang trong quá trình phát triển.** Bộ cài công khai 2.1.2 chưa kèm cấu hình kết nối Google Drive.

## 2.1.1

- **Tự động phục hồi file lock MiKTeX bị treo (`package-manager.lock`).** Bổ sung kiểm tra và dọn an toàn các file `package-manager.lock` rỗng hoặc thuộc tiến trình đã kết thúc trước khi cài gói, sau khi hủy/timeout tiến trình MiKTeX và tự thử lại khi gặp lỗi `invalid stoi argument`, giúp việc cài gói qua Auto Package Installer ổn định và không làm ảnh hưởng MiKTeX Console.
- **Cô lập hoàn toàn môi trường kiểm thử E2E.** Mock đầy đủ bước biên dịch `allowAutoInstall` trong bộ test Playwright để kiểm thử tự động không bao giờ can thiệp vào bộ cài MiKTeX trên máy.

**Google Drive vẫn đang trong quá trình phát triển.** Bộ cài công khai 2.1.1 chưa kèm cấu hình kết nối Google Drive.

## 2.1.0

- **Tự động phát hiện & cài gói LaTeX ngay trong ứng dụng (Auto Package Installer).** Khi bạn dán (paste) một đoạn mã `.tex` từ nguồn ngoài vào trình soạn thảo hoặc biên dịch gặp lỗi thiếu gói, LaTeX Studio tự quét các lệnh `\usepackage`, `\documentclass`, `\RequirePackage`, ngôn ngữ `babel` (gồm cả `main=...`), thư viện TikZ/PGFPlots/`tcolorbox` và bật cửa sổ cài gói ngay trong app thay vì phải mở MiKTeX Console thủ công.
- **Ánh xạ chính xác gói MiKTeX / TeX Live & tự biên dịch lại.** Tra cứu trực tiếp `findtexmf` và danh mục `package-manifests.ini` của MiKTeX (hoặc `kpsewhich`/`tlmgr` trên TeX Live) để gom đúng tên gói (như `tikz.sty → pgf`, `subcaption.sty → caption`, `IEEEtran.cls → ieeetran`), bỏ qua comment, khối `verbatim` và file `.sty`/`.cls` cục bộ; hiển thị mô tả, dung lượng, tiến trình cài từng gói, log cài đặt và nút hủy giữa chừng, sau đó tự biên dịch lại kèm tự cài các gói phụ thuộc gián tiếp.
- **Tùy chọn chế độ cài gói & nút cài nhanh 1-click.** Hỗ trợ 3 chế độ **Ask to install** (mặc định), **Auto-install** và **Off** trong menu **Compiler settings** (kèm nút **Check packages…**) cùng nút **Install \<package\>…** ngay trong khung lỗi Diagnostics khi biên dịch thiếu thư viện.
- **Tinh chỉnh nền giấy hạt & thanh tab nhiều project.** Làm sắc nét hiệu ứng vân giấy (`--paper-grain` / `--chrome-grain`) trên cả chế độ sáng và tối, đồng thời kiểm thử giữ gọn thanh tab khi mở nhiều project cùng lúc.

**Google Drive vẫn đang trong quá trình phát triển.** Bộ cài công khai 2.1.0 chưa kèm cấu hình kết nối Google Drive.

## 2.0.2

- **Báo lỗi trực tiếp & Sửa nhanh 1-click (Inline Diagnostics & Quick Fix).** Đánh dấu lỗi/cảnh báo ngay trên dòng code trong editor, hiện tooltip giải thích kèm nút sửa nhanh cho các lỗi phổ biến (thiếu gói `amsmath`/`amssymb`/`graphicx`/`hyperref`…, thiếu mã hóa tiếng Việt `T5`, thiếu `\end{...}`, dấu `_` chưa escape).
- **Trải nghiệm viết chuyên sâu.** Thêm nhảy đồng bộ tức thì từ dòng code sang vị trí tương ứng trên PDF (**Ctrl + J** hoặc nút trên thanh soạn thảo, không cần biên dịch lại), bộ đếm từ thông minh (bỏ qua lệnh LaTeX và chú thích) ở thanh dưới, và **Focus Mode** (**Alt + Shift + F**, thoát bằng **Esc**) để ẩn thanh bên khi tập trung viết.
- **Xuất dự án linh hoạt (ZIP sạch / Thư mục / Tệp riêng lẻ).** Bổ sung hộp thoại xuất nguồn cho phép chọn xuất gói `.zip` sạch (tự bỏ `.aux`, `.log`, `.studio`), sao chép ra thư mục sạch hoặc lưu từng file lẻ, với tùy chọn lấy toàn bộ project hay đánh dấu chọn từng file/thư mục cụ thể.
- **Tinh chỉnh giao diện & tối ưu độ mượt.** Thiết kế lại nút đóng tab dùng icon SVG sắc nét ẩn/hiện mượt khi rê chuột (tab chưa lưu hiển thị chấm tròn `•`), thêm đường phân cách dọc mảnh 1px giữa các khung, đồng bộ font hệ thống **Be Vietnam Pro** (thêm nét 600, nhịp chữ 400/500 thanh gọn như logo *LaTeX Studio*), tối ưu đường dẫn gõ phím O(1), cache mục lục `#outline`, cache preamble khi build, adaptive disk watch và lược bỏ bộ font Cyrillic dư thừa.

**Google Drive vẫn đang trong quá trình phát triển.** Bộ cài công khai 2.0.2 chưa kèm cấu hình kết nối Google Drive.

## 2.0.1

- **Khôi phục bố cục làm việc.** Tự động mở lại các tab project và khung soạn thảo song song sau khi khởi động lại ứng dụng; dọn trạng thái khi đóng hết project hoặc xoá project.
- **Ổn định soạn thảo song song.** Sửa lỗi mất chỉnh sửa khi đóng tab ở khung chính trong lúc khung phụ đang mở cùng file; tách lịch sử hoàn tác (`Ctrl + Z`) khi đồng bộ nội dung giữa hai khung.
- **Sửa lỗi chuyển project & đa cửa sổ.** Sửa phím `Enter` trên nút `Split`/`Window` trong hộp thoại chuyển project, xử lý sạch lỗi khi tải project, lưu và cảnh báo khi mở trùng project ở cửa sổ mới.
- **Tối ưu bộ nhớ và Discord Rich Presence.** Giới hạn bộ nhớ giữ bản build theo LRU, dọn bản build khi xoá/đổi tên file hoặc project, và sửa lỗi bỏ sót lần cập nhật trạng thái Discord khi đổi ngữ cảnh đồng thời.

**Google Drive vẫn đang trong quá trình phát triển.** Bộ cài công khai 2.0.1 chưa kèm cấu hình kết nối Google Drive.

## 2.0.0

- **Làm việc với nhiều project.** Mở nhiều project trong một cửa sổ và chuyển qua lại mà vẫn giữ các tài liệu đang soạn.
- **Soạn thảo song song.** Mở hai tài liệu cạnh nhau để đối chiếu, sửa nội dung và xem PDF ngay trong cùng cửa sổ.
- **Chia sẻ hoạt động trên Discord.** Xem trước trạng thái hiển thị trên Discord và theo dõi thời lượng phiên làm việc khi chuyển project.
- Cải thiện tốc độ mở lại nhiều tài liệu và xử lý thay đổi khi làm việc ở hai khung soạn thảo.

**Google Drive vẫn đang trong quá trình phát triển.** Bộ cài công khai 2.0.0 chưa kèm cấu hình kết nối Google Drive.

## 1.2.4 — Cập nhật ngày 26/11/2026

[Ghi chú phát hành](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.2.4) · [Bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.2.4/LaTeXStudio-Setup-1.2.4.exe) · [Tệp SHA-256](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.2.4/SHA256SUMS-1.2.4.txt)

- Hiển thị trang hiện tại và tổng số trang cạnh kính lúp trong khung PDF. Bộ đếm cập nhật khi cuộn, thu phóng hoặc chuyển tài liệu.
- **Recompile** biên dịch tài liệu `.tex` độc lập đang mở và lưu PDF thành công gần nhất theo từng tài liệu. Các tệp chương dùng qua `\input` vẫn biên dịch qua tài liệu chính.
- Google Drive đồng bộ theo tên file nguồn, ví dụ `main2.tex` tạo `main2.pdf`. Trạng thái đồng bộ và chia sẻ đi theo PDF đang xem.
- Nhấn **Enter** để xác nhận tên khi tạo file hoặc project. Dùng **×** để đóng tab.

### Bản phát hành ngày 24/11/2026

#### Soạn thảo & Gợi ý lệnh

- Gợi ý lệnh phân biệt lệnh LaTeX, lệnh package và macro/môi trường tự định nghĩa trong project (hỗ trợ cả `\NewDocumentCommand`, `\DeclarePairedDelimiter` và các thay đổi chưa lưu trong tab đang mở).
- **Enter** sau `\\` giữ nguyên lệnh xuống dòng; **Enter** sau `\begin` tạo cặp môi trường đổi tên đồng thời; gõ `\{` tự chèn `\}`.
- Tối ưu độ mượt khi gõ trên tài liệu dài (không dựng lại toàn bộ cây file/tab/outline ở mỗi phím), chuyển tab tức thì không rơi ký tự và giữ nguyên lịch sử hoàn tác (**Ctrl + Z**) khi tệp thay đổi từ ngoài đĩa.

#### Xem PDF, Biên dịch & Hiệu năng

- Giảm 75% bộ nhớ dựng trang PDF mặc định và tải kính lúp độ nét cao 2× theo nhu cầu; hiển thị trang đích nhanh hơn với PDF nhiều trang.
- Giữ cache `.aux` khi chỉnh sửa tệp `.tex` con được `\input`, giảm thời gian biên dịch lại cho project nhiều chương.
- Tách cảnh báo BibTeX khỏi lỗi biên dịch, sửa phân tích log với tên tệp/nhãn có dấu chấm, tăng cường sandbox TeX (`openin_any=p`/`openout_any=p`), bỏ qua proxy hệ thống khi kiểm tra máy chủ cục bộ và hỗ trợ đổi tên chỉ khác hoa/thường trên Windows.
- Thu gọn khoảng 2,5 MiB dung lượng bộ cài (chuyển nền mờ sang WebP, bỏ font `.woff`/`.ttf` thừa trên WebView2 và loại bỏ trang thử nghiệm cũ).

#### Google Drive & Giao diện

- Thêm **Share PDF…** trong menu trạng thái Google Drive để bật/tắt quyền xem qua liên kết, sao chép liên kết và gửi lời mời qua email với quyền **Viewer**, **Commenter** hoặc **Editor**.
- Tối ưu đồng bộ Google Drive (giảm các lượt gọi API dư thừa và tái sử dụng phiên kết nối), giữ các project đã ghim luôn ở đầu danh sách, đồng bộ hộp thoại xác nhận theo giao diện sáng/tối và dọn sạch dữ liệu thừa khi xóa project.

## 1.2.2 — 21/11/2026

[Ghi chú phát hành](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.2.2) · [Bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.2.2/LaTeXStudio-Setup-1.2.2.exe) · [Tệp SHA-256](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.2.2/SHA256SUMS-1.2.2.txt)

### Soạn thảo

- Thêm **Find and Replace** cho file đang mở. Dùng **Ctrl + F** để tìm và **Ctrl + H** để chuyển tới ô thay thế.
- Hỗ trợ phân biệt hoa thường, khớp nguyên từ và biểu thức chính quy. Hiển thị số kết quả, cho phép đi tới kết quả trước hoặc sau, chọn tất cả kết quả, thay từng chỗ hoặc thay tất cả. Có thể hoàn tác bằng **Ctrl + Z**.

### Xem PDF

- Giữ **Ctrl** và lăn chuột trong khung PDF để thu phóng quanh vị trí con trỏ. Dùng **−** và **+** trên thanh dưới khung PDF, hoặc bấm mức phần trăm để trở về chế độ vừa chiều rộng.
- Giữ nút chuột trái trên trang PDF để soi 2×. Kính lúp nằm trong khung xem và tự tắt khi thả chuột hoặc kéo ra khỏi khung. Bấm biểu tượng kính lúp trên thanh PDF để bật hoặc tắt thao tác giữ chuột.

## 1.2.1 — 18/11/2026

[Ghi chú phát hành](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.2.1) · [Bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.2.1/LaTeXStudio-Setup-1.2.1.exe) · [Tệp SHA-256](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.2.1/SHA256SUMS-1.2.1.txt)

- Khôi phục hàng đợi đồng bộ nếu bản PDF cũ không còn nhưng đã có bản mới hợp lệ. Ứng dụng tiếp tục trên cùng file Drive và báo xung đột nếu file trên Drive đã được chỉnh sửa.
- Biểu tượng Drive cho biết bản PDF đang chờ, lần tải lên gần nhất và lịch thử lại. Khi cần, ứng dụng hiện thao tác **Retry** hoặc **Reconnect**.
- Settings giữ bốn mục ở sidebar. Các thẻ bên phải cân đối trên cửa sổ rộng, xếp dọc khi thiếu chỗ và hiển thị lưu ý cạnh thao tác liên quan.
- **Settings → About → LaTeX environment → Run check** thử biên dịch một mẫu nhỏ. Phép thử không sửa project, tự cài gói hay tải mẫu lên Drive.

## 1.2.0 — 18/11/2026

[Ghi chú phát hành](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.2.0) · [Bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.2.0/LaTeXStudio-Setup-1.2.0.exe) · [Tệp SHA-256](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.2.0/SHA256SUMS-1.2.0.txt)

- Đồng bộ PDF lên Google Drive theo từng project. Chỉ bản biên dịch thành công được tải lên; hàng đợi có thể tiếp tục sau khi mở lại ứng dụng và cập nhật cùng file Drive.
- Settings thêm tùy chỉnh màu HEX, Light/Dark/Auto và độ hạt, đồng thời cho phép xem và chuyển workspace mà không di chuyển các file nguồn.
- Files và Outline cuộn riêng, có thể kéo thanh chia để điều chỉnh chiều cao.
- Tự thử lại khi lỗi làm mới phiên đăng nhập tạm thời và xử lý phiên tải lên hết hạn giữa chừng.

## 1.1.6

### Cài đặt và lưu project

- Thêm bước chọn workspace; tự tạo thư mục Latex Compiler khi cài đặt.
- Mặc định dùng Documents trên máy mới, nhận diện workspace cũ khi nâng cấp.
- Lưu project, bản nháp và dữ liệu ứng dụng trong workspace; giữ dữ liệu khi gỡ cài đặt.
- Thay ô tick shortcut bằng checkbox chuẩn để tránh bị cắt ở mức scale cao.

### Import và giao diện

- Bật xử lý DPI cho cửa sổ chọn thư mục và xuất PDF để tránh Windows phóng mờ.
- Import tài nguyên trên Windows không còn phụ thuộc vào hard link.
- Recompile và Export PDF cùng hàng với PDF Preview; Recompile có màu indigo.
- Thanh tiêu đề dùng gradient trắng xám với hiệu ứng hạt nhẹ.
- Thêm menu dấu chấm Rename/Delete cho từng file và bỏ Find file.
- Ẩn dòng All changes saved; vẫn hiển thị trạng thái cần chú ý khi lưu.

### Bộ phát hành

- README dành cho người sử dụng, danh sách phiên bản và bộ cài tương ứng.
- Loại bỏ tài nguyên font cũ không còn dùng khỏi bộ cài.
- Kèm mã SHA-256 để kiểm tra tính toàn vẹn của bộ cài.

## 1.1.5 — Bản lưu trữ

[Xem Release v1.1.5](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.1.5) · [Tải bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.5/LaTeXStudio-Setup-1.1.5.exe) · [SHA256SUMS.txt](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.5/SHA256SUMS.txt)

Bộ cài gốc **24,98 MB**, số ProductVersion đã được đối chiếu với tên phiên bản. Đây là bản lưu trữ được đăng bổ sung, không phải bản build lại từ mã nguồn hiện tại.

Chưa có nhật ký thay đổi riêng đã được xác nhận cho bản này. Ghi chú Release có hướng dẫn cài đặt, yêu cầu bộ TeX và cách kiểm tra SHA-256; không gán ngược các thay đổi của bản mới hơn.

## 1.1.4 — Bản lưu trữ

[Xem Release v1.1.4](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.1.4) · [Tải bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.4/LaTeXStudio-Setup-1.1.4.exe) · [SHA256SUMS.txt](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.4/SHA256SUMS.txt)

Bộ cài gốc **24,97 MB**, số ProductVersion đã được đối chiếu với tên phiên bản. Đây là bản lưu trữ được đăng bổ sung, không phải bản build lại từ mã nguồn hiện tại.

Chưa có nhật ký thay đổi riêng đã được xác nhận cho bản này. Ghi chú Release có hướng dẫn cài đặt, yêu cầu bộ TeX và cách kiểm tra SHA-256; không gán ngược các thay đổi của bản mới hơn.

## 1.1.3 — Bản lưu trữ

[Xem Release v1.1.3](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.1.3) · [Tải bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.3/LaTeXStudio-Setup-1.1.3.exe) · [SHA256SUMS.txt](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.3/SHA256SUMS.txt)

Bộ cài gốc **24,97 MB**, số ProductVersion đã được đối chiếu với tên phiên bản. Đây là bản lưu trữ được đăng bổ sung, không phải bản build lại từ mã nguồn hiện tại.

Chưa có nhật ký thay đổi riêng đã được xác nhận cho bản này. Ghi chú Release có hướng dẫn cài đặt, yêu cầu bộ TeX và cách kiểm tra SHA-256; không gán ngược các thay đổi của bản mới hơn.

## 1.1.2 — Bản lưu trữ

[Xem Release v1.1.2](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.1.2) · [Tải bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.2/LaTeXStudio-Setup-1.1.2.exe) · [SHA256SUMS.txt](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.2/SHA256SUMS.txt)

Bộ cài gốc **24,97 MB**, số ProductVersion đã được đối chiếu với tên phiên bản. Đây là bản lưu trữ được đăng bổ sung, không phải bản build lại từ mã nguồn hiện tại.

Chưa có nhật ký thay đổi riêng đã được xác nhận cho bản này. Ghi chú Release có hướng dẫn cài đặt, yêu cầu bộ TeX và cách kiểm tra SHA-256; không gán ngược các thay đổi của bản mới hơn.

## 1.1.1 — Bản lưu trữ

[Xem Release v1.1.1](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.1.1) · [Tải bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.1/LaTeXStudio-Setup-1.1.1.exe) · [SHA256SUMS.txt](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.1/SHA256SUMS.txt)

Bộ cài gốc **24,97 MB**, số ProductVersion đã được đối chiếu với tên phiên bản. Đây là bản lưu trữ được đăng bổ sung, không phải bản build lại từ mã nguồn hiện tại.

Chưa có nhật ký thay đổi riêng đã được xác nhận cho bản này. Ghi chú Release có hướng dẫn cài đặt, yêu cầu bộ TeX và cách kiểm tra SHA-256; không gán ngược các thay đổi của bản mới hơn.

## 1.1.0 — Bản lưu trữ

[Xem Release v1.1.0](https://github.com/tomsuhapbia/latex-studio/releases/tag/v1.1.0) · [Tải bộ cài Windows x64](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.0/LaTeXStudio-Setup-1.1.0.exe) · [SHA256SUMS.txt](https://github.com/tomsuhapbia/latex-studio/releases/download/v1.1.0/SHA256SUMS.txt)

Bộ cài gốc **22,46 MB**, số ProductVersion đã được đối chiếu với tên phiên bản. Đây là bản lưu trữ được đăng bổ sung, không phải bản build lại từ mã nguồn hiện tại.

Chưa có nhật ký thay đổi riêng đã được xác nhận cho bản này. Ghi chú Release có hướng dẫn cài đặt, yêu cầu bộ TeX và cách kiểm tra SHA-256; không gán ngược các thay đổi của bản mới hơn.
