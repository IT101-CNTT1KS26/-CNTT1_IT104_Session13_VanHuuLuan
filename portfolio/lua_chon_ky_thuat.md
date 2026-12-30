# Lựa chọn kỹ thuật và lý do

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

**Lựa chọn:** Dùng Flexbox xuống dòng (`display: flex; flex-wrap: wrap; gap: 24px;`) trên `.project-list`, và đổi kích thước cơ sở phần trăm theo từng mốc: quy tắc gốc `flex: 1 1 100%` (1 thẻ/dòng), từ `768px` đặt `flex-basis: 40%` (2 thẻ/dòng), và từ `1024px` đặt `flex-basis: 20%` (4 thẻ/dòng). Với lưới kỹ năng `.skill-list` (`gap: 12px`) dùng cùng nguyên lý: `flex: 1 1 40%` ở điện thoại (2 thẻ/dòng), `flex-basis: 30%` từ `768px` (3 thẻ/dòng), và `flex-basis: 14%` từ `1024px` (6 thẻ/dòng).

**Lý do:** Nếu dùng cơ sở cố định theo `px` (như `240px`), khi đổi bề rộng từ `1024px` lên `1280px` số thẻ mỗi dòng dễ nhảy không đúng bản vẽ hoặc không đều giữa hai mốc. Dùng phần trăm kết hợp `flex-grow: 1` đảm bảo đúng số thẻ ở mọi kích thước: ở `768px`, `2 × 40% + 24px < 100%` còn `3 × 40% > 100%`; ở `1024px` và `1280px`, `4 × 20% + 72px < 100%` còn `5 × 20% > 100%`. Đo thực tế trên Edge: ở `1280px` mỗi thẻ dự án rộng đúng `254px` (4 thẻ/dòng), ở `1024px` rộng `218.25px` (4 thẻ/dòng), ở `768px` (vùng hiển thị có thanh cuộn `753px`) rộng `332.5px` (2 thẻ/dòng).

## 2. Cách đặt điểm ngắt và thứ tự viết

**Lựa chọn:** Viết CSS theo hướng ưu tiên điện thoại trước (mobile-first): toàn bộ quy tắc gốc ngoài `@media` dành cho màn hình hẹp (`320px–767px`), sau đó đặt đúng hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)` ở cuối tệp `css/style.css`, không trộn `max-width`.

**Lý do:** Cách viết từ hẹp đến rộng giúp hai khối truy vấn sau chỉ cần ghi phần thay đổi thay vì lặp lại toàn bộ thuộc tính, hạn chế lỗi bị quy tắc gốc đè. Hai mốc `768px` và `1024px` khớp với lúc bố cục và nội dung bắt đầu có đủ chỗ để chuyển sang dạng ngang (header, hero, chân trang chuyển từ `768px`; vùng Liên hệ chia tỷ lệ `1 : 2` và lưới 4/6 cột chuyển từ `1024px`). Đo thực tế cho thấy ở `390px` header cao `122.59px`, ở `768px`, `1024px` và `1280px` header gọn một hàng cao `73px`; vùng Liên hệ ở `1280px` có cột thông tin rộng `332.67px` và biểu mẫu rộng `707.33px` (đúng tỷ lệ `1 : 2` với bản thiết kế).

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

**Lựa chọn:** Dùng lớp `.container` với `max-width: 1152px; margin: 0 auto; padding: 0 16px;` (tăng lên `0 32px` từ `768px`), kết hợp `* { box-sizing: border-box; }` và `img { max-width: 100%; height: auto; }`. Các phần tử con trong Flexbox không đặt `width` cố định vượt quá `288px` ở quy tắc gốc (ảnh đại diện đặt `160px` gốc, tăng lên `240px` từ `768px` và `320px` từ `1024px`).

**Lý do:** Khi kéo màn hình từ `320px` tới `1400px`, nền của từng mục vẫn phủ hết bề ngang nhưng phần nội dung dừng gọn ở vùng `1088px` (đo tại `1280px` và `1400px`), đọc thoải mái và không vỡ dòng. Nhờ `box-sizing: border-box` và ảnh co theo hộp chứa, mọi bề rộng kiểm thử trên Edge (`320`, `390`, `768`, `1024`, `1280`, `1400px`) đều có `scrollWidth === clientWidth`, không xuất hiện thanh cuộn ngang, và toàn bộ vùng chạm (`logo`, liên kết menu, nút bấm, ô nhập, liên kết chân trang) đều đạt từ `45.59px` đến `52px` (vượt ngưỡng `44px`).
