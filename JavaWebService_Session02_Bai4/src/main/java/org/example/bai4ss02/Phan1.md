# Phần 1 - Phân tích logic

# Ưu và nhược điểm của SOAP và REST

## SOAP (Simple Object Access Protocol)

### Ưu điểm

- Hỗ trợ WS-Security mạnh mẽ, rất phù hợp với ngành tài chính.
- Hỗ trợ distributed transactions (`WS-AtomicTransaction`).
- Contract-first (`WSDL`) → rõ ràng, dễ validate.
- Built-in error handling chuẩn.
- Hỗ trợ nhiều giao thức truyền tải (`HTTP`, `SMTP`, `JMS`…).

### Nhược điểm

- Overhead lớn (`XML` nặng) → hiệu suất thấp.
- Phức tạp, khó debug, tốc độ phát triển chậm.
- Ít linh hoạt khi thay đổi.

---

## REST (Representational State Transfer)

### Ưu điểm

- Nhẹ, tốc độ cao, sử dụng `JSON`.
- Stateless → dễ scale ngang (`horizontal scaling`).
- Tốc độ phát triển nhanh, dễ hiểu.
- Hỗ trợ tốt cho mobile/web (`JSON` dễ parse).
- Linh hoạt, dễ tích hợp với các hệ thống hiện đại.

### Nhược điểm

- Bảo mật phải tự implement (`JWT`, `OAuth2`…).
- Không hỗ trợ transaction phân tán tốt bằng SOAP.
- Không có contract chặt chẽ như `WSDL`.

---

# Đề xuất kiến trúc

## 1. Hệ thống Legacy (Core Banking) → Sử dụng SOAP

### Lý do

- Yêu cầu bảo mật cực cao và tính toàn vẹn giao dịch (`ACID`) → `WS-Security` và `WS-AtomicTransaction` là lợi thế lớn.
- Hệ thống cũ thường đã dùng SOAP, việc thay đổi sẽ rất tốn kém và rủi ro.
- Tuân thủ nghiêm ngặt các quy định tài chính (`compliance`).
- Hiệu suất không phải là ưu tiên hàng đầu so với độ tin cậy.

---

## 2. Hệ thống Microservices (Mobile/Web) → Sử dụng REST

### Lý do

- Cần tốc độ cao và scale linh hoạt → `REST + JSON` rất phù hợp.
- Tốc độ phát triển nhanh, đội ngũ dễ làm việc.
- Dễ tích hợp với frontend (`React`, `Flutter`…).
- Dễ triển khai `CI/CD`, Container (`Docker/Kubernetes`).
- Hiệu suất tốt, tiết kiệm tài nguyên server.

---

# Kết luận

Sử dụng **Hybrid Architecture**:

- SOAP cho hệ thống Legacy.
- REST cho hệ thống Microservices.

Hai hệ thống được tích hợp thông qua:

- API Gateway
- hoặc Enterprise Service Bus (`ESB`)