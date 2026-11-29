# Bài 2 (SS14): Vẽ biểu đồ sức khỏe VPS

## 1. Các bước tạo Dashboard mới trên Grafana

*(File JSON mẫu có thể import trực tiếp đã lưu tại: [`vps-health-dashboard.json`](./vps-health-dashboard.json)).*

1. Vào menu **Dashboards** $\rightarrow$ nhấn **New** $\rightarrow$ **New dashboard**.
2. Chọn **Add visualization** $\rightarrow$ chọn Data Source là **Prometheus**.

---

## 2. Biểu đồ 1: Time series — Phần trăm sử dụng CPU của máy chủ

* **Visualization (góc trên bên phải):** Chọn **`Time series`**.
* **Câu truy vấn PromQL:**
  ```promql
  100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
  ```
* **Giải thích PromQL:**
  - `node_cpu_seconds_total{mode="idle"}`: Tổng thời gian CPU ở trạng thái rảnh (idle) trên từng core.
  - `rate(...[5m])`: Tính tốc độ tăng trung bình mỗi giây trong 5 phút gần nhất (ra tỉ lệ từ `0` đến `1`).
  - `avg by (instance) (...) * 100`: Tính trung bình trên tất cả các CPU core của từng máy chủ `instance` và nhân `100` để ra phần trăm rảnh (%).
  - `100 - ...`: Lấy `100%` trừ đi phần trăm rảnh $\rightarrow$ ra **phần trăm CPU đang sử dụng**.
* **Chỉnh Unit:** Ở thanh bên phải, mục **Standard options $\rightarrow$ Unit**, chọn **Misc $\rightarrow$ `Percent (0-100)`**.

---

## 3. Biểu đồ 2: Stat — Lượng RAM còn trống (tính bằng Megabytes)

* **Visualization (góc trên bên phải):** Chọn **`Stat`**.
* **Câu truy vấn PromQL:**
  ```promql
  node_memory_MemFree_bytes
  ```
  *(Mở rộng: Nếu muốn tính cả bộ nhớ cache/buffers có thể giải phóng ngay cho ứng dụng trên Linux, có thể dùng `node_memory_MemAvailable_bytes`).*

---

## 4. Trả lời câu hỏi bẫy: Cách hiển thị Bytes đẹp dưới dạng MB hoặc GB trên Grafana mà không cần nhân chia trong PromQL

* **Không cần** phải viết phép chia thủ công (`/ 1024 / 1024`) trong PromQL; giữ nguyên metric gốc `node_memory_MemFree_bytes` để đảm bảo độ chính xác dữ liệu.
* **Cách chỉnh ở thanh bên phải của Grafana:**
  1. Tại khung chỉnh sửa Panel, nhìn sang thanh cấu hình bên phải $\rightarrow$ tìm mục **Standard options** $\rightarrow$ chọn **Unit**.
  2. Chọn nhóm **Data**:
     - Chọn **`bytes(IEC)`** *(chia theo hệ nhị phân $1024$: tự động hiển thị thành `MiB` / `GiB` rất đẹp)* hoặc **`bytes(SI)`** *(chia theo hệ thập phân $1000$: tự động hiển thị thành `MB` / `GB`)*.
     - Nếu muốn cố định hiển thị chính xác theo đơn vị **Megabytes**, chọn **`megabytes (MB)`** hoặc **`mebibytes (MiB)`** trong nhóm Data, hoặc giữ `bytes(IEC)` để Grafana tự động quy đổi linh hoạt khi giá trị lên tới GB.
  3. *(Tùy chọn)* Chỉnh mục **Decimals** = `1` hoặc `2` để số hiển thị gọn gàng trên Stat panel.
