# WORLD AI — Backend Starter v0.1

Đây là bộ khung khởi đầu có giao diện web mobile và API demo. Nó **chưa phải ứng dụng AI hoàn chỉnh**: chưa có đăng nhập thật, cơ sở dữ liệu, thanh toán, tạo ảnh/video thật, tải video từ nền tảng hay hệ thống xu hướng.

## Chạy thử trên máy tính

1. Cài Node.js phiên bản 20 trở lên.
2. Giải nén thư mục.
3. Mở terminal tại thư mục dự án và chạy:
   `npm install`
4. Sao chép `.env.example` thành `.env`, đặt `ADMIN_TOKEN` thành chuỗi bí mật dài, ngẫu nhiên.
5. Chạy:
   `npm start`
6. Mở trình duyệt tại `http://localhost:3000`

## API demo

- `GET /api/health` — kiểm tra server
- `GET /api/features` — xem tính năng nào chưa tích hợp
- `POST /api/remix/request` — ghi nhận yêu cầu remix mẫu
- `GET /api/remix/jobs` — xem hàng đợi demo
- `GET /api/admin/status` — trạng thái quản trị; gửi header `x-admin-token` với token trong `.env`

## Lộ trình để thành dịch vụ thật

1. Chọn nhà cung cấp AI ảnh/video/LLM/giọng nói; lưu API key trên server, không nhúng vào web.
2. Xây dựng đăng nhập, xác thực, cơ sở dữ liệu người dùng, lịch sử dự án và số dư điểm.
3. Tạo hàng đợi xử lý video, lưu trữ file và theo dõi tiến độ.
4. Tích hợp API xu hướng chính thức hoặc nguồn dữ liệu được cấp phép; không vượt hạn chế tải/xem của nền tảng.
5. Thêm thanh toán, quản lý gói và admin có phân quyền, nhật ký và bảo mật.
6. Triển khai HTTPS trên máy chủ/cloud và kiểm thử trước khi mở cho người dùng.

## Bảo mật

- Không chia sẻ `.env`, API keys hoặc `ADMIN_TOKEN`.
- Chưa đưa starter này lên public production nguyên trạng.
- Admin token ở starter chỉ là lớp bảo vệ mẫu; cần auth/roles và quản lý secrets đúng chuẩn trước khi phát hành.
