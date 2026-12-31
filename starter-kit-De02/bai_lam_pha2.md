# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:** Đỗ Nguyễn Trung Kiên
- **Lớp:** HCM-KS26-CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/YiWR3jv9xRd9

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | @media (min-width: 768) (thiếu px) |  từ 768px trở lên bị bỏ qua; header không sang hàng ngang,.card giữ nguyên mobile. |  Sửa: min-width: 768px. |
| 2 | Đảo thứ tự 1024px trước 768px | từ 1024px trở lên bị 768px ghi đè; lưới .card còn 2 cột thay vì 3 cột. | Sửa: đặt 768px trước 1024px. |
| 3 | height: 300px trên img | mọi bề rộng đều dễ méo/bóp ảnh. | Sửa: height: auto; |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
