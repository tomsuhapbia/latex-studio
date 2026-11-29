# LaTeX Studio

Soạn thảo LaTeX và xem PDF ngay trong một cửa sổ Windows.

[Tải bộ cài Windows x64 2.0.1](https://github.com/tomsuhapbia/latex-studio/releases/download/v2.0.1/LaTeXStudio-Setup-2.0.1.exe) · [SHA-256](https://github.com/tomsuhapbia/latex-studio/releases/download/v2.0.1/SHA256SUMS-2.0.1.txt) · [Các phiên bản](https://github.com/tomsuhapbia/latex-studio/releases) · [Lịch sử cập nhật](CHANGELOG.md)

**Google Drive vẫn đang trong quá trình phát triển.** Bộ cài công khai chưa kèm cấu hình kết nối. Dùng **Export PDF** rồi tải file lên Drive thủ công nếu cần.

## Có gì mới trong 2.0.1?

- **Làm việc với nhiều project và tự khôi phục bố cục.** Mở nhiều project trong một cửa sổ, chuyển qua lại mà vẫn giữ tài liệu đang soạn và tự động khôi phục các tab/khung chia đôi khi mở lại ứng dụng.
- **Soạn thảo song song ổn định hơn.** Mở hai tài liệu cạnh nhau để đối chiếu, sửa nội dung và xem PDF trong cùng cửa sổ; giữ an toàn bản sửa khi đóng tab dùng chung và tách lịch sử hoàn tác giữa hai khung.
- **Chia sẻ hoạt động trên Discord.** Xem trước trạng thái hiển thị trên Discord, giữ đồng hồ thời lượng phiên chạy liên tục khi chuyển project và đồng bộ tin cậy hơn.
- **Quản lý tài nguyên tốt hơn.** Giới hạn bộ nhớ giữ bản build gần nhất theo LRU và dọn sạch trạng thái khi đóng, đổi tên hoặc xoá file/project.

## Tính năng

- Soạn LaTeX với gợi ý lệnh, xem trước công thức, tìm và thay thế, tự lưu và khôi phục bản nháp.
- Biên dịch bằng pdfLaTeX, XeLaTeX hoặc LuaLaTeX. Mỗi tài liệu giữ bản PDF thành công gần nhất để xem và xuất.
- Quản lý project, nhập thư mục có sẵn và thêm hình ảnh hoặc tài liệu tham khảo.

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
