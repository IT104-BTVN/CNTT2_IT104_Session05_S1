# Thiết kế giao diện: Vườn rau cộng đồng Luống Xanh (S05-S1)

## 1. Bảng màu (5 vai trò)

| Vai trò | Mã HEX | Nền đặt lên | Tỷ lệ tương phản (DevTools) | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| Nền trang | `#f7f9f2` | - | - | Xanh kem nhạt, dịu mắt khi đọc ngoài trời nắng |
| Chữ chính | `#18261a` | `#f7f9f2` | ~14,7 : 1 | Vượt mức tối thiểu 7 : 1 cho chữ thân bài |
| Màu chính (tiêu đề, điều hướng) | `#1e5631` | `#f7f9f2` | ~8,1 : 1 | Xanh lá đậm, mang màu sắc vườn rau |
| Màu nhấn (dòng thu hoạch) | `#8a4b08` | `#f7f9f2` | ~6,8 : 1 | Nâu đất/hổ phách đậm, giúp lịch thu hoạch nổi bật rõ |
| Chữ phụ (chân trang) | `#4e5d4e` | `#f7f9f2` | ~6,5 : 1 | Xám xanh trầm, vẫn đảm bảo ≥ 4,5 : 1 |

## 2. Kiểu chữ

- **Phông chữ:** `Arial, Helvetica, sans-serif` (phông có sẵn trên máy, không chân, dễ đọc trên màn hình điện thoại ngoài trời).
- **Cỡ chữ thân bài:** `18px` (`p`, `li`, `td`, `th`, `nav a`).
- **Tiêu đề:** `h1` `28px`, `h2` `22px`, tên khu tập thể `.site-name` `20px`.
- **Chiều cao dòng (`line-height`):** `1.6` cho thân bài, `1.3` cho tiêu đề.

## 3. Bảng quy tắc CSS

| Bộ chọn | Số phần tử khớp | Mục đích |
| :--- | :---: | :--- |
| `body` | 1 | Thiết lập nền trang, màu chữ chính, phông chữ, cỡ chữ 18px và chiều cao dòng |
| `.site-name` | 1 | Tên khu tập thể Gò Mây ở phần đầu trang |
| `h1` | 1 | Tiêu đề chính của trang |
| `h2` | 4 | Tiêu đề các mục và phần lưu ý |
| `nav a` | 3 | Liên kết điều hướng ở đầu trang (màu chính, không gạch chân hoặc rõ nét) |
| `.harvest-item` | 3 | Các dòng lịch thu hoạch cần làm nổi bật |
| `main a` | 1 | Liên kết nội quy vườn trong bài (giữ gạch chân để dễ nhận biết) |
| `th` | 2 | Tiêu đề cột bảng phân công tưới |
| `td` | 4 | Ô dữ liệu bảng phân công tưới |
| `aside p` | 1 | Nội dung phần lưu ý không phun thuốc trừ sâu |
| `footer p` | 1 | Chữ phụ ở chân trang |

## 4. Bảng tự kiểm

| Điều cần kiểm | Công cụ | Kết quả |
| :--- | :--- | :--- |
| Chữ chính đọc rõ ngoài trời (≥ 7 : 1) | Bảng chọn màu, ngăn Styles | `#18261a` trên `#f7f9f2` : ~14,7 : 1 (Đạt) |
| Màu nhấn lịch thu hoạch nổi bật (≥ 4,5 : 1) | Bảng chọn màu, ngăn Styles | `#8a4b08` trên `#f7f9f2` : ~6,8 : 1 (Đạt) |
| Chân trang đọc rõ (≥ 4,5 : 1) | Bảng chọn màu, ngăn Styles | `#4e5d4e` trên `#f7f9f2` : ~6,5 : 1 (Đạt) |
| Cỡ chữ thân bài và chiều cao dòng | Ngăn Computed | `p`, `li`, `td`, `th`, `nav a` đều `18px`, `line-height: 1.6` (Đạt) |
| Liên kết trong bài dễ nhận ra | Kiểm tra trực quan & ngăn Styles | `main a` có màu `#1e5631` và `text-decoration: underline` (Đạt) |
| Quy ước mã & phạm vi thuộc tính | Đọc soát `css/style.css` | Không có `id`, không `!important`, chỉ dùng thuộc tính Session 05, HEX viết thường (Đạt) |