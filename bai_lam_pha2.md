# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:** Phan Huy Hưng
- **Lớp:** CNTT1
- **Link repository:** https://github.com/devhngg05/HCM-K26-CNTT1_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
  https://share.gemini.google/P1u9AuoQi4co

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 2–5: `img { width: 100%; height: 300px; }` (ép cố định `height: 300px;`) | Ở mọi bề rộng (320px–1400px), tất cả ảnh (ảnh hero và ảnh các thẻ dịch vụ) bị ép chiều cao cố định 300px nên bị kéo giãn/bóp méo, không giữ đúng tỉ lệ khung hình gốc. | Đổi thành `img { max-width: 100%; height: auto; }` để ảnh co giãn theo khung chứa và giữ đúng tỉ lệ gốc. |
| 2 | Dòng 19: `@media (min-width: 768)` (thiếu đơn vị `px`) | Ở bề rộng từ 768px trở lên (768px, 1024px, 1280px…), trình duyệt bỏ qua toàn bộ khối media query không hợp lệ này; khối `.hero` không nằm ngang (ảnh vẫn rộng 100%) và `.card` vẫn xếp dọc thay vì chuyển sang nằm ngang. | Thêm đơn vị `px`: sửa thành `@media (min-width: 768px)`. |
| 3 | Dòng 35: `flex-basis: 50%;` (trong `@media (min-width: 1024px)`) | Ở bề rộng từ 1024px trở lên (1024px, 1280px…), do `.card-list` có `gap: 1.25rem` (20px) nên tổng chiều rộng 2 thẻ (`50% + 50% + 1.25rem > 100%`) vượt khung chứa, khiến thẻ thứ hai bị rớt xuống dòng và chỉ hiển thị 1 thẻ mỗi hàng thay vì 2 thẻ. | Đổi `flex-basis: 50%;` thành `flex-basis: 48%;` để trừ khoảng cách `gap`, giúp hiển thị đúng 2 thẻ trên một hàng. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 | Không |
| 768px | 1 | 691.19 | Không |
| 1280px | 2 | 547.19 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Tất cả số đo ở 390px, 768px và 1280px đều khớp với yêu cầu Mục 4.7 (1/1/2 thẻ mỗi hàng, `.card` và `.hero` xếp dọc dưới 768px và nằm ngang từ 768px, không cuộn ngang ở mọi bề rộng từ 320px đến 1400px).
