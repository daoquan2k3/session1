# Báo cáo: Xử lý trùng cổng 8080 và chẩn đoán kết nối mạng

## Tình huống 1: Ứng dụng báo lỗi trùng cổng kết nối 8080 (Address already in use)

**1. Lệnh kiểm tra tiến trình chiếm cổng:**
\`\`\`bash
sudo ss -tulpn | grep :8080
\`\`\`
* **Giải thích:** * `ss -tulpn`: Liệt kê tất cả các cổng mạng đang lắng nghe (listening) trên hệ thống (TCP/UDP), kèm theo thông tin tiến trình (PID).
  * `grep :8080`: Lọc và chỉ hiển thị các dòng có chứa chuỗi ":8080".

**2. Lệnh tắt tiến trình để giải phóng cổng:**
\`\`\`bash
sudo kill -9 <PID>
\`\`\`
*(Ghi chú: Thay `<PID>` bằng Process ID tìm được từ lệnh trên)*
* **Giải thích:** Lệnh `kill -9` gửi tín hiệu SIGKILL để buộc hệ điều hành chấm dứt ngay lập tức tiến trình có mã PID tương ứng, giải phóng cổng 8080 cho ứng dụng `user-service`.

---

## Tình huống 2: Ứng dụng không kết nối được tới Database PostgreSQL (IP 10.0.1.20, Port 5432)

**1. Lệnh kiểm tra đường truyền vật lý:**
\`\`\`bash
ping -c 4 10.0.1.20
\`\`\`
* **Giải thích:** Gửi 4 gói tin ICMP Echo Request tới IP `10.0.1.20` để kiểm tra xem máy chủ Database có đang hoạt động và có thể kết nối được qua mạng hay không.

**2. Lệnh kiểm tra trạng thái cổng 5432:**
\`\`\`bash
nc -zv 10.0.1.20 5432
\`\`\`
* **Giải thích:** Sử dụng công cụ Netcat (`nc`) với cờ `-z` (chế độ quét, không gửi dữ liệu) và `-v` (hiển thị chi tiết) để kiểm tra xem cổng dịch vụ 5432 của PostgreSQL tại IP đích có đang mở và sẵn sàng nhận kết nối hay không.