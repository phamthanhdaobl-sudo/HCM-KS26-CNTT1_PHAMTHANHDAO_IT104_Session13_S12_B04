# BÀI THỰC HÀNH IT104 – SESSION 12 – S12-B04

## Thông tin sinh viên

- **Họ và tên:** Phạm Thành Đạo
- **Lớp:** HCM-KS26-CNTT1
- **Mã sinh viên:** N26DTCN007
- **Môn học:** IT104 – Phát triển giao diện web
- **Bài thực hành:** S12-B04 – Khung lọc ẩn, lưới một cột và nút Thêm vào giỏ
- **Dự án:** Góc Phím Chuột
- **Ngày thực hiện:** 29/12/2026

## 1. Mục tiêu thực hiện

Hoàn thiện bố cục phần nội dung trang Góc Phím Chuột theo khung điện thoại trong bản bàn giao thiết kế. Khung lọc được giữ nguyên trong HTML nhưng ẩn bằng CSS. Tám thẻ sản phẩm được bố trí thành một cột bằng Flexbox. Liên kết “Thêm vào giỏ” được hiển thị dạng khối và có vùng chạm cao tối thiểu 44 px.

## 2. Các quy tắc CSS đã triển khai

### 2.1. Nội dung chính – `main`

```css
main {
  padding: 16px;
}
```

- Đệm cả bốn phía: 16 px.
- Không đặt chiều rộng hoặc vị trí cố định.

### 2.2. Khung lọc – `.filter-panel`

```css
.filter-panel {
  display: none;
  padding: 16px;
  border: 1px solid #d6dce5;
  border-radius: 12px;
  background-color: #ffffff;
}
```

- `display: none`: ẩn khung lọc và các phần tử con, đồng thời không giữ khoảng trống trong bố cục.
- `padding: 16px`: đệm bên trong 16 px.
- `border: 1px solid #d6dce5`: viền liền 1 px, màu viền nhạt.
- `border-radius: 12px`: bo góc 12 px.
- `background-color: #ffffff`: nền trắng.
- Khung lọc vẫn tồn tại trong HTML, không xóa nội dung.

### 2.3. Lưới sản phẩm – `.product-grid`

```css
.product-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}
```

- `display: flex`: tạo hộp linh hoạt.
- `flex-wrap: wrap`: cho phép phần tử con xuống dòng khi không còn đủ chỗ.
- `gap: 16px`: tạo khoảng cách 16 px giữa các thẻ.

### 2.4. Thẻ sản phẩm – `.product-card`

```css
.product-card {
  flex: 1 1 100%;
  padding: 12px;
  border: 1px solid #d6dce5;
  border-radius: 12px;
  background-color: #ffffff;
}
```

- `flex: 1 1 100%` tương đương `flex-grow: 1`, `flex-shrink: 1`, `flex-basis: 100%`.
- Kích thước cơ sở 100% khiến mỗi thẻ chiếm trọn một dòng của lưới, vì vậy tám thẻ được xếp thành tám dòng.
- Hệ số giãn 1 cho phép thẻ lấp phần không gian còn thừa trên dòng.
- Hệ số co 1 cho phép thẻ co lại khi cần thiết.
- `padding: 12px`: đệm bên trong 12 px.
- `border: 1px solid #d6dce5`: viền liền 1 px, màu viền nhạt.
- `border-radius: 12px`: bo góc 12 px.
- `background-color: #ffffff`: nền trắng.
- Không đặt `width` hoặc `margin`; chiều rộng được quyết định bởi Flexbox và khoảng cách được quản lý bằng `gap` của lưới.

### 2.5. Liên kết Thêm vào giỏ – `.add-link`

```css
.add-link {
  display: block;
  padding: 10px 16px;
  border-radius: 8px;
  font-weight: 700;
  text-align: center;
  text-decoration: none;
  color: #ffffff;
  background-color: #1d4ed8;
}
```

- `display: block`: biến liên kết thành phần tử khối để đệm trên và dưới tham gia vào chiều cao vùng chạm.
- `padding: 10px 16px`: đệm trên dưới 10 px, trái phải 16 px.
- `border-radius: 8px`: bo góc 8 px.
- `font-weight: 700`: chữ đậm.
- `text-align: center`: căn giữa nội dung.
- `text-decoration: none`: bỏ gạch chân mặc định của liên kết.
- `color: #ffffff`: chữ trắng.
- `background-color: #1d4ed8`: nền xanh điện.

## 3. Tính toán vùng chạm nút Thêm vào giỏ

Cỡ chữ kế thừa từ `body` là 1 rem = 16 px. Dòng cao là 1.6.

- Chiều cao dòng chữ: `1.6 × 16 = 25.6 px`.
- Đệm trên: `10 px`.
- Đệm dưới: `10 px`.
- Tổng chiều cao vùng chạm: `25.6 + 10 + 10 = 45.6 px`.

**Kết quả:** 45,6 px, đáp ứng yêu cầu vùng chạm tối thiểu 44 px.

## 4. Kích thước và bố cục mong đợi

### Ở khung điện thoại rộng 390 px

- Khung lọc không hiển thị do `display: none`.
- Phần `main` có đệm trái và phải 16 px, nên chiều rộng vùng nội dung là `390 - 16 - 16 = 358 px`.
- Lưới có tám thẻ sản phẩm, mỗi thẻ chiếm một dòng nhờ `flex-basis: 100%`.
- Mỗi thẻ có đệm trái và phải 12 px cùng hai viền 1 px; chiều rộng vùng ảnh là `358 - 12 - 12 - 1 - 1 = 332 px`.
- Ảnh giữ tỷ lệ gốc 4:3 nhờ quy tắc `max-width: 100%; height: auto`, nên kích thước ảnh là 332 × 249 px.
- Mỗi nút “Thêm vào giỏ” có chiều cao vùng chạm 45,6 px.
- Không cần cuộn ngang.

### Ở khung rộng 1280 px

- Quy tắc gốc vẫn xếp mỗi thẻ thành một dòng vì chưa bổ sung điểm ngắt cho bài này.
- `main` có đệm trái và phải 16 px, nên vùng nội dung rộng `1280 - 16 - 16 = 1248 px`.
- Mỗi thẻ rộng 1248 px.
- Ảnh không bị phóng lớn hơn kích thước gốc 480 × 360 px do quy tắc `max-width: 100%`.

## 5. Kiểm tra yêu cầu

- [x] Giữ nguyên HTML và nội dung tám sản phẩm.
- [x] Giữ nguyên bộ nhận diện và quy tắc ảnh có sẵn.
- [x] Viết tiếp CSS ở cuối `style.css`.
- [x] Có đủ năm quy tắc gốc: `main`, `.filter-panel`, `.product-grid`, `.product-card`, `.add-link`.
- [x] Các quy tắc được viết ngoài mọi khối `@media`.
- [x] Khung lọc được ẩn bằng `display: none`.
- [x] Lưới sử dụng `display: flex`, `flex-wrap: wrap` và `gap: 16px`.
- [x] Thẻ sản phẩm sử dụng `flex: 1 1 100%`.
- [x] Nút Thêm vào giỏ sử dụng `display: block` và đệm 10 px theo chiều dọc.
- [x] Không đặt `width` hoặc `position` cố định cho các khối được yêu cầu.

