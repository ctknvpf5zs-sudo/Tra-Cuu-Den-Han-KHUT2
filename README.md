# KHƯT 2 · Tra cứu đến hạn

Ứng dụng web (điện thoại + máy tính) để cán bộ phòng KHƯT 2 – BIDV Hà Nội xem ngày đến hạn của:

- Khoản vay món
- Khoản vay thấu chi
- Tiền gửi đến hạn

Cách dùng: chọn tên cán bộ → chọn tab → lọc theo Sắp đến hạn / 7 ngày tới / Tháng này / Đã qua / Tất cả.

## Bảo mật dữ liệu

- Dữ liệu khách hàng trong `index.html` được **mã hoá AES-256-GCM** bằng một khoá ngẫu nhiên. Khoá **không** nằm trong repo.
- Khoá chỉ được cấp bởi máy chủ cấp quyền (Google Apps Script của quản trị viên), **tối đa 8 thiết bị**.
- Lần đầu mở trên một thiết bị: nhập họ tên + mật khẩu phòng. Thiết bị thứ 9 bị từ chối dù đúng mật khẩu.
- Thu hồi / cấp lại chỗ: xoá dòng của thiết bị đó trong sheet `THIET_BI`.

## Cập nhật dữ liệu tháng mới

- Trên từng máy: bấm **"Cập nhật từ file Excel mới"** và chọn file DEN_HAN (3 sheet đầu: Khoản vay, Thấu chi, Tiền gửi). File chỉ được đọc trên máy, không gửi đi đâu.
- Cho cả phòng: gửi file mới cho Claude để mã hoá và cập nhật lại `index.html`.
