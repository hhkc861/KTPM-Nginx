# BÀI THỰC HÀNH NGINX - RATE LIMITING

- **Môn học:** Kiến trúc phần mềm
- **Lớp:** INT3105 1
- **Họ và tên:** Hà Hoàng Kim Chi
- **Mã sinh viên:** 24021393

## Cấu hình

Giới hạn 5 request/giây trên mỗi IP, burst = 10.
Các request vượt khả năng cho phép nhận HTTP 429.

## 1. Gửi 30 request khi có nodelay

- HTTP 200: 11
- HTTP 429: 19
- Tổng thời gian: 0,049 giây.

Các request trong burst được chuyển tiếp ngay,
những request vượt burst bị từ chối.

![Có nodelay](screenshots/with-nodelay.png)

## 2. Gửi 30 request sau khi bỏ nodelay

- HTTP 200: 30
- HTTP 429: 0
- Tổng thời gian: 5,847 giây.

Khi bỏ `nodelay`, các request vượt tốc độ nhưng vẫn nằm
trong burst phải chờ. Do gửi request tuần tự, Nginx
điều tiết khoảng 200ms/request nên cả 30 request đều
thành công. Nếu vượt burst, request vẫn bị từ chối.

![Không có nodelay](screenshots/without-nodelay.png)

## Kết luận

Rate Limiting giúp bảo vệ backend khỏi quá tải.
Khi có nodelay, các request trong burst được chuyển
tiếp ngay. Khi bỏ nodelay, Nginx điều tiết request
theo tốc độ đã cấu hình, giúp tải phân bố đều hơn.
