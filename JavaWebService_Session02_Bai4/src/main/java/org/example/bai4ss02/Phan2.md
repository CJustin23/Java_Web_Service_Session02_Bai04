# Phần 2 - Báo cáo phân tích toàn diện

# Khuyến nghị kiến trúc cho công ty

## Kiến trúc đề xuất

- Legacy Core Banking: Giữ và phát triển trên SOAP Web Service.
- Microservices mới: Xây dựng bằng REST API (`Spring Boot`).
- Tích hợp 2 hệ thống:
  Sử dụng API Gateway (`Spring Cloud Gateway`) hoặc `MuleSoft/ESB` để làm trung gian chuyển đổi `SOAP ↔ REST`.

---

# Lý do cụ thể cho từng lựa chọn

## Hiệu suất

- REST vượt trội nhờ `JSON` nhẹ và `stateless`.
- SOAP dùng `XML` nặng nên phù hợp hơn với hệ thống legacy ít thay đổi.

---

## Bảo mật

- SOAP có `WS-Security` sẵn và mạnh mẽ hơn → phù hợp với core banking.
- REST dùng `OAuth2 + JWT + HTTPS` cho microservices.

---

## Độ phức tạp

- SOAP phức tạp hơn → hệ thống legacy đã quen với mô hình này.
- REST đơn giản → phù hợp với team phát triển nhanh.

---

## Khả năng phát triển

- REST cho phép release feature nhanh (`microservices`).
- SOAP phù hợp với hệ thống ổn định, thay đổi ít.

---

## Khả năng tích hợp

- SOAP dễ tích hợp với hệ thống ngân hàng khác (`legacy systems`).
- REST dễ tích hợp với các dịch vụ cloud hiện đại.

---

# Glossary (Từ điển khái niệm cốt lõi)

## SOAP

Giao thức dựa trên `XML`, có `WSDL` định nghĩa contract chặt chẽ, hỗ trợ `WS-Security` và transaction phân tán.

---

## REST

Kiến trúc dựa trên HTTP, `stateless`, thường dùng `JSON`, tập trung vào tài nguyên (`resource`) và các HTTP method (`GET`, `POST`, `PUT`, `DELETE`).

---

## Idempotent

Thao tác cho kết quả giống nhau dù gọi nhiều lần (`PUT`, `DELETE`).

---

## Content Negotiation

Cơ chế client và server thỏa thuận định dạng dữ liệu (`JSON/XML`).

---

## WS-Security

Tiêu chuẩn bảo mật cho SOAP (`encryption`, `signature`, `authentication`).

---

## Stateless

Mỗi request chứa đầy đủ thông tin, server không lưu trạng thái phiên → dễ scale.

---

# Khuyến nghị cuối cùng cho Ban Giám đốc

Nên áp dụng kiến trúc **Hybrid (SOAP + REST)** để tận dụng tối đa điểm mạnh của từng công nghệ, giảm rủi ro trong quá trình chuyển đổi số.

Đây là cách tiếp cận thực tế và được nhiều ngân hàng lớn trên thế giới áp dụng.