# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng (NFR)

## Prompt thiết kế

```text
Vai trò:
Bạn là một Senior Solution Architect kiêm System Analyst có kinh nghiệm xây dựng tài liệu SRS và thiết kế kiến trúc cho các hệ thống Java Spring Boot sử dụng MySQL, JWT và RESTful API.

Mục tiêu:
Hãy xây dựng phần Non-Functional Requirements (NFR) cho hệ thống Guai-api của dự án Shop AI nhằm đáp ứng các yêu cầu về hiệu năng, khả năng mở rộng và bảo mật.

Ngữ cảnh:
Guai-api là hệ thống thương mại điện tử sử dụng:
- Java Spring Boot
- Spring Security
- JWT Authentication
- MySQL
- RESTful API

Hệ thống cần sẵn sàng phục vụ các đợt khuyến mại với lưu lượng truy cập lớn.

Ràng buộc:
- Chỉ mô tả các yêu cầu phi chức năng, không viết mã nguồn.
- Đưa ra các chỉ tiêu kỹ thuật cụ thể, có thể đo lường được.
- Bắt buộc phân tích đầy đủ 3 nhóm yêu cầu:
  1. Response Time của các API tra cứu sản phẩm.
  2. Hiệu suất MySQL và chiến lược Indexing.
  3. Hiệu năng và bảo mật của quá trình cấp phát và xác thực JWT.
- Mỗi yêu cầu phải có mô tả, chỉ tiêu kỹ thuật và lý do áp dụng.

Định dạng:
Xuất kết quả dưới dạng bảng Markdown gồm các cột:
- ID
- Hạng mục
- Yêu cầu phi chức năng
- Chỉ tiêu kỹ thuật
- Ghi chú
```

---

## Bảng NFR do AI sinh ra

```markdown
| ID | Hạng mục | Yêu cầu phi chức năng | Chỉ tiêu kỹ thuật | Ghi chú |
|----|----------|-----------------------|-------------------|----------|
| NFR-01 | Response Time | API tra cứu sản phẩm phải phản hồi nhanh trong điều kiện tải thông thường. | Thời gian phản hồi trung bình ≤ 300 ms, tối đa ≤ 500 ms với 95% request. | Áp dụng cho các API GET sản phẩm. |
| NFR-02 | Response Time | Hệ thống phải duy trì hiệu năng khi có nhiều người dùng đồng thời. | Hỗ trợ tối thiểu 1.000 request/giây mà không vượt quá ngưỡng phản hồi quy định. | Phục vụ các đợt khuyến mại lớn. |
| NFR-03 | Database Performance | MySQL phải được tối ưu truy vấn bằng Index. | Tạo Index cho các cột thường xuyên tìm kiếm như product_name, category_id, brand_id, price và status. | Giảm thời gian truy vấn và hạn chế Full Table Scan. |
| NFR-04 | Database Performance | Các truy vấn phức tạp phải được tối ưu. | Kiểm tra Execution Plan định kỳ, tối ưu JOIN và bổ sung Composite Index khi cần. | Đảm bảo khả năng mở rộng dữ liệu. |
| NFR-05 | JWT Security | JWT chỉ được cấp cho người dùng đã xác thực hợp lệ. | Access Token có thời gian sống từ 15–30 phút. | Giảm rủi ro khi token bị đánh cắp. |
| NFR-06 | JWT Validation | Quá trình xác thực JWT phải có độ trễ thấp. | Thời gian xác thực token ≤ 50 ms cho mỗi request. | Không ảnh hưởng hiệu năng hệ thống. |
| NFR-07 | Security | Toàn bộ dữ liệu xác thực phải truyền qua HTTPS. | 100% API Authentication sử dụng TLS 1.2 trở lên. | Bảo vệ dữ liệu khi truyền trên mạng. |
| NFR-08 | Availability | Hệ thống phải đảm bảo tính sẵn sàng cao. | Uptime tối thiểu 99.9% mỗi tháng. | Đáp ứng yêu cầu vận hành thực tế. |
```