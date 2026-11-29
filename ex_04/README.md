# Bài 4 (SS14): Bảng điều khiển động (Grafana Variables)

## 1. Hướng dẫn tạo biến `instance` loại `Query` trong Grafana Dashboard

*(File Dashboard JSON hoàn chỉnh có thể import trực tiếp đã lưu tại: [`dynamic-node-dashboard.json`](./dynamic-node-dashboard.json)).*

1. Mở Dashboard cần cấu hình $\rightarrow$ nhấn biểu tượng **Dashboard settings** (hình bánh răng ở góc trên bên phải).
2. Ở menu bên trái, chọn mục **Variables** $\rightarrow$ nhấn **Add variable** (hoặc **New variable**).
3. Cấu hình các thông số biến như sau:
   - **Select variable type:** Chọn **`Query`**.
   - **Name:** `instance` *(tên biến để gọi trong PromQL là `$instance`)*.
   - **Label:** `Server` *(tên hiển thị trên menu thả xuống)*.
   - **Data source:** Chọn **Prometheus**.
   - **Query type:** `Label values` (hoặc nhập trực tiếp biểu thức Query).
   - **Query:**
     ```promql
     label_values(node_uname_info, instance)
     ```
     *(Hoặc dùng `label_values(up{job="node"}, instance)` để lấy tất cả các target đang chạy Node Exporter)*.
   - **Refresh:** Chọn `On dashboard load` (tự động cập nhật danh sách server mỗi khi mở dashboard).
4. Cuộn xuống xem mục **Preview of values** để kiểm tra đã liệt kê đủ 3 server (`app-server-1`, `db-server-1`, `cache-server-1`) $\rightarrow$ nhấn **Apply** $\rightarrow$ **Save dashboard**.

---

## 2. Câu truy vấn PromQL cho biến `instance`

```promql
label_values(node_uname_info, instance)
```
* **Giải thích:** Hàm `label_values(metric, label)` của Grafana yêu cầu Prometheus trích xuất toàn bộ giá trị duy nhất của nhãn `instance` từ metric `node_uname_info` (metric thông tin hệ điều hành do Node Exporter sinh ra) để đưa vào menu Dropdown ở góc trên Dashboard.

---

## 3. Sửa biểu đồ RAM & câu hỏi bẫy: Thay thế giá trị viết cứng bằng biến `$instance`

### Câu gốc (viết cứng):
```promql
node_memory_MemFree_bytes{instance="192.168.1.10:9100"}
```

### Câu đã sửa để tự động nhận biến `$instance`:
```promql
node_memory_MemFree_bytes{instance="$instance"}
```

* *(Trường hợp nâng cao: Nếu ở bước tạo biến bạn bật thêm tùy chọn **Multi-value** hoặc **Include All option** để xem nhiều server cùng lúc, hãy đổi dấu `=` thành toán tử khớp regex `=~`:)*
  ```promql
  node_memory_MemFree_bytes{instance=~"$instance"}
  ```
* Tương tự với biểu đồ CPU:
  ```promql
  100 - (avg by (instance) (rate(node_cpu_seconds_total{instance="$instance", mode="idle"}[5m])) * 100)
  ```
Khi chọn `app-server-1`, `db-server-1` hoặc `cache-server-1` từ menu sổ xuống ở đầu trang, toàn bộ biểu đồ trên Dashboard sẽ tự động cập nhật theo đúng server được chọn.
