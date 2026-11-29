# Homework Session 14 - Trực quan hóa với Grafana, PromQL, Template 4701 & Variables

Kho lưu trữ bài tập thực hành **Session 14 - DevOps** (triển khai Grafana với Prometheus Data Source, truy vấn PromQL cho CPU/RAM, Import Dashboard JVM ID 4701 và cấu hình biến động `$instance`).

---

## Danh Mục Bài Tập

| Bài tập | Nội dung chính | Thư mục | Tệp nộp chính | Trạng thái |
| :--- | :--- | :--- | :--- | :---: |
| **Bài 1** | Docker Compose Prometheus + Grafana & kết nối Data Source `http://prometheus:9090` | [`ex_01/`](ex_01/) | [`docker-compose.yml`](ex_01/docker-compose.yml), [`prometheus.yml`](ex_01/prometheus.yml), [`README.md`](ex_01/README.md) | Hoàn thành |
| **Bài 2** | PromQL CPU (`node_cpu_seconds_total`), RAM (`node_memory_MemFree_bytes`) & chỉnh Unit | [`ex_02/`](ex_02/) | [`vps-health-dashboard.json`](ex_02/vps-health-dashboard.json), [`README.md`](ex_02/README.md) | Hoàn thành |
| **Bài 3** | Import Template JVM ID `4701` & sửa lỗi "No data" với `management.metrics.tags` | [`ex_03/`](ex_03/) | [`application.yml`](ex_03/application.yml), [`README.md`](ex_03/README.md) | Hoàn thành |
| **Bài 4** | Tạo biến động `instance` (`label_values(node_uname_info, instance)`) & áp dụng vào PromQL | [`ex_04/`](ex_04/) | [`dynamic-node-dashboard.json`](ex_04/dynamic-node-dashboard.json), [`README.md`](ex_04/README.md) | Hoàn thành |
