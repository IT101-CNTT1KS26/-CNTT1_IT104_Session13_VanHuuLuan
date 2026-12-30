# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Thuộc tính `rows="5"` trên thẻ `<textarea id="loi-nhan" name="loi_nhan" ...>` | Loại bỏ | Thuộc tính `rows` không nằm trong tập thuộc tính được học của học phần; chiều cao vùng văn bản đã được định nghĩa rõ bằng `height: 160px;` trong `css/style.css`. | `python kiem_tra.py` báo lỗi: `Thuộc tính rows ở <textarea> ở dòng 151 chưa học ở buổi này.` Sau khi bỏ còn 0 lỗi HTML. |
| Quy tắc `.contact-layout` dùng `flex-direction: column; gap: 24px;` gốc và chuyển sang `flex-direction: row; align-items: flex-start; gap: 48px;` ở `min-width: 1024px` kèm `.contact-info { flex: 1; }` và `.contact-form { flex: 2; }` | Giữ | Đúng hướng mobile-first và đúng tỷ lệ `1 : 2` của bản bàn giao thiết kế ở máy tính bảng và máy tính. | Đo thực tế trên Edge: ở `390px` và `768px` xếp dọc bằng bề ngang `.container`; ở `1280px` cột thông tin rộng `332.67px`, biểu mẫu rộng `707.33px` (khớp bản vẽ `332,7 px` và `707,3 px`). |
| Các quy tắc `.form-field input, .form-field textarea` đặt `display: block; width: 100%; padding: 10px 12px; border: 1px solid #7d8c88;` và `.project-card` đặt `display: flex; flex-direction: column;` kèm `.project-link { margin-top: auto; }` | Giữ | Đảm bảo nhãn nằm trên ô nhập, ô nhập đạt vùng chạm `>= 44px`, viền đạt tương phản `>= 3 : 1`, và 4 nút "Xem dự án" thẳng hàng ngang ở đáy thẻ trên màn hình lớn. | Đo thực tế trên Edge: ô nhập cao `47.59px`, nút "Xem dự án" cao `45.59px`, chênh lệch đáy 4 nút dự án ở `1024/1280/1400px` bằng `0px`. |
| Đặt tên tệp ảnh và tiêu đề cá nhân hóa cho dự án Portfolio | Sửa | Bổ sung `width` và `height` số nguyên đúng tỷ lệ gốc của từng tệp PNG (`480×480` cho ảnh đại diện, `480×300` cho 4 ảnh dự án) để trình duyệt giữ chỗ sẵn, tránh xô lệch bố cục khi tải ảnh. | `python kiem_tra.py` báo đạt mục `Thẻ img nào cũng có width, height (số nguyên) đúng tỷ lệ tệp ảnh`. |

## Câu lệnh đã gửi AI

`@[c:\Users\lenovo\Downloads\Portfolio-bo-khoi-dau] - Nộp tệp .zip đặt tên [Tên lớp]_IT104_Session13_[Họ tên không dấu] (ví dụ CNTT1_IT104_Session13_NguyenVanA.zip), bên trong là thư mục portfolio (index.html, css/style.css, images/, lua_chon_ky_thuat.md, nhat_ky_ai.md) tiến hành làm và nén lại thành file zip`
