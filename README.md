# LaTeX Studio

Soạn thảo LaTeX và xem PDF ngay trong một cửa sổ Windows.

[Tải bộ cài Windows x64 2.0.2](https://github.com/tomsuhapbia/latex-studio/releases/download/v2.0.2/LaTeXStudio-Setup-2.0.2.exe) · [SHA-256](https://github.com/tomsuhapbia/latex-studio/releases/download/v2.0.2/SHA256SUMS-2.0.2.txt) · [Các phiên bản](https://github.com/tomsuhapbia/latex-studio/releases) · [Lịch sử cập nhật](CHANGELOG.md)

**Google Drive vẫn đang trong quá trình phát triển.** Bộ cài công khai chưa kèm cấu hình kết nối. Dùng **Export PDF** rồi tải file lên Drive thủ công nếu cần.

## Có gì mới trong 2.0.2?

- **Báo lỗi trực tiếp trên dòng code & Sửa nhanh 1-click.** Đánh dấu lỗi/cảnh báo ngay trong khung soạn thảo và gợi ý sửa nhanh cho lỗi thiếu gói (`amsmath`, `amssymb`, `graphicx`…), mã hóa tiếng Việt `T5`, thiếu `\end{...}` hoặc dấu `_` chưa escape.
- **Đồng bộ PDF tức thì, Đếm từ & Focus Mode.** Nhấn **Ctrl + J** để nhảy PDF tới đúng dòng đang soạn không cần biên dịch lại, theo dõi số từ thực (đã bỏ macro TeX) ở thanh dưới và bật **Focus Mode** (**Alt + Shift + F**) để viết tập trung.
- **Xuất dự án linh hoạt (ZIP sạch / Thư mục / Tệp riêng lẻ).** Chọn xuất toàn bộ project sạch (tự bỏ file tạm `.aux`/`.log`/`.studio`) hoặc chọn từng file/thư mục cụ thể sang `.zip`, thư mục sạch hay file lẻ.
- **Giao diện tinh gọn & độ mượt cao hơn.** Nút đóng tab SVG sắc nét ẩn/hiện khi rê chuột, vạch phân cách mảnh giữa các khung, typography **Be Vietnam Pro** đồng bộ và tối ưu hiệu năng gõ trên tài liệu dài.

## Tính năng

- Soạn LaTeX với gợi ý lệnh, xem trước công thức, báo lỗi inline + sửa nhanh, tìm và thay thế, tự lưu và khôi phục bản nháp.
- Biên dịch bằng pdfLaTeX, XeLaTeX hoặc LuaLaTeX. Mỗi tài liệu giữ bản PDF thành công gần nhất để xem, đồng bộ hai chiều và xuất PDF/ZIP/thư mục.
- Làm việc với nhiều project trong một cửa sổ, soạn thảo song song và tự khôi phục bố cục làm việc.

## Cài đặt

1. Tải và mở bộ cài `.exe` của phiên bản mong muốn.
2. Chọn thư mục workspace. Với máy mới, mặc định là **Documents\Latex Compiler**; setup sẽ tự tạo thư mục này.
3. Chọn tạo shortcut Desktop nếu cần, rồi hoàn tất cài đặt.
4. Mở LaTeX Studio từ Start Menu hoặc shortcut.
5. Chọn **New project** để bắt đầu, hoặc **Import folder** để đưa project có sẵn vào workspace.

Ứng dụng cần Windows 10 (1809 trở lên) hoặc Windows 11 x64, Microsoft WebView2 Runtime và một bộ TeX có compiler phù hợp, chẳng hạn MiKTeX hoặc TeX Live. Setup kiểm tra WebView2 và hỗ trợ cài nếu thiếu; bước này cần Internet. Bộ TeX và các gói LaTeX được cài riêng. Sau khi có đủ các thành phần này, bạn có thể soạn và biên dịch offline.

## Project được lưu ở đâu?

Project mới nằm ngay trong workspace đã chọn: ví dụ `Documents\Latex Compiler\Bao-cao\main.tex`. Import tạo một bản sao trong workspace và giữ nguyên thư mục gốc. Bản nháp, danh mục project và dữ liệu ứng dụng nằm trong thư mục `.studio` bên trong workspace.

Khi nâng cấp, setup ưu tiên workspace đã dùng. Các bản cũ lưu ở `D:\Latex Compiler` tiếp tục được nhận diện. Gỡ ứng dụng không xóa workspace và tài liệu của bạn.

## Phím tắt

| Phím | Thao tác |
| --- | --- |
| Ctrl + Shift + O | Chuyển project |
| Ctrl + `\` | Chia đôi khung soạn thảo |
| Ctrl + Shift + V | Hiện hoặc ẩn PDF khi chia đôi khung |
| Ctrl + J | Nhảy tới vị trí tương ứng trên PDF |
| Alt + Shift + F | Bật/tắt Focus Mode |
| Ctrl + S | Lưu |
| Ctrl + Enter | Biên dịch |
| Ctrl + F / Ctrl + H | Tìm / thay thế trong file đang mở |
| Ctrl + lăn chuột trong PDF | Thu phóng quanh con trỏ |
| Giữ chuột trái trên trang PDF | Soi 2× khi kính lúp được bật |
| Ctrl + P | Mở nhanh file |
| Ctrl + Space | Gợi ý lệnh |
| Ctrl + B / Ctrl + I | Đậm / nghiêng |
| Ctrl + T / Ctrl + U | Thêm / bỏ chú thích dòng |
| Ctrl + Shift + P | Xem trước tại con trỏ |
| Ctrl + Shift + S | Xuất PDF |
| Ctrl + , | Mở Settings |
| F2 | Đổi tên file |

## Hỗ trợ

Nếu biên dịch thất bại, dùng **Settings → About → LaTeX environment → Run check** để kiểm tra compiler. Nếu mẫu chạy được nhưng project vẫn lỗi, xem log biên dịch để xác định gói, font hoặc dòng LaTeX cần sửa. Khi báo lỗi trong [Issues](https://github.com/tomsuhapbia/latex-studio/issues), hãy ghi phiên bản ứng dụng, các bước tái hiện và ảnh thông báo lỗi; bỏ thông tin riêng tư trước khi gửi.

Repository này dành cho tài liệu sử dụng và các bản phát hành. Mã nguồn phát triển không được phân phối tại đây. [Thông báo giấy phép của các thành phần bên thứ ba](THIRD_PARTY_NOTICES.txt) cũng đi kèm bộ cài.
