 Phân tích: Sự khác biệt về mục đích cấu hình Log giữa môi trường Dev và Prod

1. **Môi trường Dev (Phát triển - Chạy trên máy cá nhân):**
    - **Mục đích:** Gỡ lỗi (debug) nhanh chóng, theo dõi chi tiết từng bước luồng chạy của code, các câu lệnh SQL được sinh ra, các biến được truyền vào.
    - **Cấu hình:** Sử dụng `ConsoleAppender` để in trực tiếp ra màn hình IDE, giúp lập trình viên nhìn thấy ngay lập tức. Đặt mức log ở `DEBUG` để hứng được tối đa thông tin. Không cần lưu file vì server dev thường xuyên khởi động lại và dữ liệu log cũ không có giá trị lâu dài.

2. **Môi trường Prod (Thực tế - Chạy trên Server):**
    - **Mục đích:** Giám sát (monitoring), đối soát (audit) và truy vết nguyên nhân khi xảy ra sự cố (crash, user báo lỗi) mà không làm suy giảm hiệu năng hệ thống.
    - **Cấu hình:** Bắt buộc sử dụng `RollingFileAppender` để ghi ra file vật lý, đảm bảo log không bị mất khi server khởi động lại. Đặt mức log ở `INFO` (hoặc cao hơn như `WARN`, `ERROR`) để tránh "rác" log và tiết kiệm I/O ổ cứng. Áp dụng cơ chế Rotation (cắt file theo dung lượng, ví dụ 10MB) và Retention (xóa file cũ, ví dụ giữ 30 ngày) để ngăn chặn tình trạng tràn ổ cứng (Disk Full) gây sập toàn bộ hệ thống.