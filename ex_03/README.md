# Bài 3 (SS14): Đứng trên vai người khổng lồ (Import Template ID 4701)

## 1. Thao tác Import Dashboard ID `4701` (JVM Micrometer)

1. Mở giao diện Grafana (`http://<IP>:3000`) và đăng nhập.
2. Ở menu bên trái, vào **Dashboards** $\rightarrow$ nhấn **New** $\rightarrow$ chọn **Import**.
3. Tại ô **Import via grafana.com**, nhập ID: **`4701`** rồi nhấn nút **Load**.
4. Tại màn hình cấu hình sau khi tải template:
   - Kiểm tra tên Dashboard (`JVM (Micrometer)`).
   - Ở mục chọn Data Source phía dưới (ô **Prometheus**), chọn Data Source **Prometheus** đã tạo ở Bài 1.
5. Nhấn nút **Import** để hoàn tất và xem Dashboard.

---

## 2. Mô tả 3 biểu đồ quan trọng nhất đối với ứng dụng Java Spring Boot

1. **JVM Heap Memory (Used / Committed / Max — `jvm_memory_used_bytes{area="heap"}`):**
   - **Ý nghĩa:** Hiển thị dung lượng bộ nhớ Heap mà các object Java đang chiếm dụng so với giới hạn tối đa (`-Xmx`).
   - **Tác dụng vận hành:** Giúp phát hiện sớm hiện tượng **Memory Leak** (đường biểu đồ tăng dốc đều qua thời gian và không tụt xuống sau các đợt Garbage Collection) trước khi ứng dụng sập vì lỗi `java.lang.OutOfMemoryError: Java heap space`.

2. **GC Pause Duration / Collections (`jvm_gc_pause_seconds_sum` & `count`):**
   - **Ý nghĩa:** Theo dõi số lần và tổng thời gian bộ thu gom rác (Garbage Collector) làm ứng dụng bị tạm dừng ("Stop-the-World").
   - **Tác dụng vận hành:** Khi GC chạy quá lâu hoặc liên tục, các API Spring Boot sẽ bị treo/chậm bất thường (tăng latency đột biến) dù CPU hoặc Database vẫn bình thường.

3. **JVM Live Threads (`jvm_threads_live_threads`) & HTTP Request Latency (`http_server_requests_seconds`):**
   - **Ý nghĩa:** Theo dõi số lượng Thread đang chạy (bao gồm Tomcat worker threads, daemon threads) và thời gian phản hồi trung bình/p95/p99 của các API HTTP.
   - **Tác dụng vận hành:** Phát hiện kịp thời tình trạng **Thread leak**, **Deadlock** hoặc cạn kiệt Thread pool khi có nhiều request bị nghẽn chờ I/O/Database.

---

## 3. Trả lời câu hỏi bẫy: Khắc phục lỗi "No data" & biến `application` trống rỗng

* **Nguyên nhân:** Template **JVM (Micrometer) ID 4701** sử dụng biến lọc `$application` ở đầu trang dựa trên Prometheus label `application="..."`. Nếu `application.yml` của Spring Boot thiếu cấu hình gắn tag này, các metric xuất ra không có label `application`, khiến dropdown biến `application` trống rỗng và toàn bộ biểu đồ báo **"No data"**.
* **Cách sửa trong `application.yml`** (xem file mẫu tại [`application.yml`](./application.yml)):
  Thiếu dòng **`application: ${spring.application.name}`** bên dưới mục `management.metrics.tags`:
  ```yaml
  spring:
    application:
      name: ecommerce-api

  management:
    metrics:
      tags:
        application: ${spring.application.name}
  ```
  Sau khi bổ sung và khởi động lại Spring Boot (hoặc reload config), Micrometer sẽ tự động gắn thêm nhãn `application="ecommerce-api"` vào mọi metric trên `/actuator/prometheus`, biến `$application` trên Dashboard 4701 sẽ tự động nhận giá trị và hiển thị dữ liệu đầy đủ.
