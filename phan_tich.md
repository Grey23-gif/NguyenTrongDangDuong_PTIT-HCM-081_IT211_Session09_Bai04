# Phân tích sự khác biệt giữa môi trường Dev và Prod

## Môi trường Development (Dev)

* Mục tiêu chính là hỗ trợ lập trình viên phát triển và debug ứng dụng.
* Log được in trực tiếp ra Console để dễ quan sát khi chạy chương trình.
* Thường sử dụng mức DEBUG để hiển thị nhiều thông tin chi tiết phục vụ việc tìm lỗi.
* Không cần lưu trữ log lâu dài vì môi trường này chỉ phục vụ quá trình phát triển.

## Môi trường Production (Prod)

* Mục tiêu chính là vận hành hệ thống ổn định và hỗ trợ điều tra sự cố.
* Log phải được lưu ra file để có thể tra cứu lại sau khi ứng dụng restart hoặc gặp lỗi.
* Chỉ ghi từ mức INFO trở lên để giảm dung lượng log và tăng hiệu năng.
* Cần cơ chế Rolling/Rotation để tự động cắt file khi quá lớn.
* Cần cơ chế lưu trữ theo thời gian và tự động xóa log cũ để tránh đầy ổ cứng server.

## Kết luận

* Dev ưu tiên khả năng debug và quan sát trực tiếp.
* Prod ưu tiên tính ổn định, khả năng truy vết sự cố và quản lý dung lượng lưu trữ.
