# Bài 1 (SS14): Giao tiếp giữa 2 người khổng lồ (Prometheus + Grafana)

## 1. File `docker-compose.yml` hoàn chỉnh

Xem tệp đầy đủ tại: [`docker-compose.yml`](./docker-compose.yml) (kèm cấu hình auto-provisioning Data Source tại [`grafana/provisioning/datasources/prometheus.yml`](./grafana/provisioning/datasources/prometheus.yml)).

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.enable-lifecycle'

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    depends_on:
      - prometheus

volumes:
  prometheus_data:
  grafana_data:
```

---

## 2. Các bước thêm Prometheus làm Data Source trên Grafana UI

1. Khởi chạy cụm container:
   ```bash
   docker compose up -d
   ```
2. Mở trình duyệt truy cập Grafana tại `http://<IP_VPS>:3000` (hoặc `http://localhost:3000`), đăng nhập với tài khoản mặc định **`admin` / `admin`**.
3. Ở thanh menu bên trái, vào **Connections** $\rightarrow$ **Data sources** $\rightarrow$ nhấn **Add data source**.
4. Chọn **Prometheus**.
5. Tại ô **Connection / Prometheus server URL**, nhập chính xác:
   ```text
   http://prometheus:9090
   ```
6. Cuộn xuống dưới nhấn nút **Save & test** $\rightarrow$ hiển thị thông báo xanh **`Successfully queried the Prometheus API.`** là kết nối thành công.

---

## 3. Trả lời câu hỏi bẫy: URL truyền vào là `http://localhost:9090` hay `http://prometheus:9090`?

* **Đáp án đúng:** **`http://prometheus:9090`**
* **Giải thích dựa trên kiến trúc mạng Docker Compose:**
  1. **Mạng nội bộ Docker Compose:** Khi chạy `docker compose up -d`, hai service `prometheus` và `grafana` chạy trên **hai container tách biệt** nằm trong cùng một mạng Bridge nội bộ của Docker Compose.
  2. **Ý nghĩa của `localhost`:** Bên trong container `grafana`, từ khóa `localhost` (`127.0.0.1`) chỉ trỏ về **chính container Grafana** (nơi chỉ có Grafana lắng nghe ở cổng `3000`, hoàn toàn không có Prometheus ở cổng `9090`). Nếu nhập `http://localhost:9090`, Grafana sẽ báo lỗi `connection refused`.
  3. **Cơ chế Embedded DNS:** Docker Compose cung cấp máy chủ DNS nội bộ tự động phân giải **tên service** (`prometheus`) thành địa chỉ IP nội bộ của container Prometheus. Vì vậy, Grafana gọi tới `http://prometheus:9090` sẽ kết nối thông suốt ngay cả khi không public port 9090 ra ngoài.
