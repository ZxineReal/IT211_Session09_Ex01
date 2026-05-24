- **Không kiểm soát được luồng log:** `System.out.println()` in ra console mặc định (standard output), 
không thể điều khiển được định dạng, mức độ log (INFO, WARN, ERROR), 
hay chuyển hướng đến các hệ thống lưu trữ log tập trung (Elasticsearch, CloudWatch, Splunk). 
Khi server restart, toàn bộ log bị mất – đúng như tình huống hiện tại.

- **Hiệu năng kém, đặc biệt khi có lỗi:** `e.printStackTrace()` sinh ra một lượng lớn dữ liệu, 
đồng bộ và ghi trực tiếp vào console. Hành vi này làm chậm ứng dụng trong môi trường đa luồng (high concurrency), 
thậm chí có thể gây ra nghẽn I/O hoặc gián đoạn luồng xử lý chính.

- **Không thể phân loại, lọc, hoặc cảnh báo:** Trong Production, cần phân biệt lỗi nghiêm trọng (ERROR) và thông tin thường (INFO). 
System.out không hỗ trợ khái niệm mức độ log. Không thể cấu hình gửi cảnh báo realtime (ví dụ qua Slack, email) khi lỗi xảy ra, 
không thể bật/tắt log theo môi trường (dev, staging, prod) mà không rebuild code.