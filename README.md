# ATBM Quiz — Nhập môn An toàn và Bảo mật thông tin

Website trắc nghiệm tĩnh gồm 530 câu hỏi. Không cần cài backend hoặc cơ sở dữ liệu.

## Chạy trên máy tính (khuyến nghị)

**Không mở `index.html` bằng cách nhấp đúp** (địa chỉ bắt đầu bằng `file://`), vì trình duyệt thường chặn JavaScript đọc file JSON cục bộ.

1. Giải nén toàn bộ website vào một thư mục.
2. Mở thư mục đó bằng VS Code.
3. Cài extension **Live Server** nếu máy chưa có.
4. Nhấp chuột phải `index.html` → **Open with Live Server**.
5. Website sẽ mở ở một địa chỉ dạng `http://127.0.0.1:5500/`.

## Đưa lên GitHub Pages

1. Tạo repository GitHub.
2. Mở thư mục website sau khi giải nén.
3. Upload **toàn bộ các file nằm bên trong thư mục** lên cùng một cấp ở repository (không chỉ upload `index.html`, không để `questions.json` trong thư mục con khác).
4. Phải có đủ các file: `index.html`, `app.js`, `styles.css`, `questions.json`.
5. Vào **Settings → Pages**.
6. Chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)`, rồi Save.
7. Đợi GitHub Pages triển khai xong và mở URL website.

Nếu dùng Netlify, có thể kéo thả trực tiếp thư mục đã giải nén (thư mục chứa `index.html` và `questions.json`) vào trang triển khai thủ công của Netlify.

## Lưu ý khi tải lên

- Không đổi tên `questions.json` thành `Questions.json`, `question.json` hoặc tên khác.
- `questions.json` phải nằm cùng cấp với `index.html` và `app.js`.
- ZIP này chứa các file website ngay ở thư mục gốc để tránh tạo thêm một cấp thư mục ngoài ý muốn.
- Nếu vẫn lỗi, trang sẽ hiện chi tiết HTTP/đường dẫn để xác định nguyên nhân.

## Nội dung

- `index.html`: giao diện.
- `styles.css`: giao diện responsive.
- `app.js`: điều khiển bộ đề, chấm câu, giải thích và kết quả.
- `questions.json`: ngân hàng 530 câu hỏi.
- `BAO_CAO_RA_SOAT_DAP_AN.md`: ghi chú rà soát đáp án.
