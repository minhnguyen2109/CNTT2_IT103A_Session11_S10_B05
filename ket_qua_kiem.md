# Phiếu kết quả kiểm

Họ tên: Nguyễn Minh
Lớp: CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chrome

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | không |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng `#ffffff`. Bộ chọn `.footer-col h2` có 1 lớp và 1 thẻ, ưu tiên cao hơn `h2` trong nhóm tiêu đề có 0 lớp và 1 thẻ, dù viết trước |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa `#1f5f8b`. Cả hai bộ chọn `h2` đều có 0 lớp và 1 thẻ nên quy tắc trong nhóm `h1, h2, h3` viết sau được áp dụng |
