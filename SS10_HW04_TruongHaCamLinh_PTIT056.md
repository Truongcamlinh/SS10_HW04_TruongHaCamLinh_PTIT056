# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR

## 1. Nội dung Prompt

```text
Hãy đóng vai trò là Solution Architect kiêm System Analyst cho hệ thống Shop AI / Guai-api.

Bối cảnh:
Hệ thống Guai-api là backend API cho nền tảng thương mại điện tử Shop AI. Hệ thống cần chuẩn bị cho các sự kiện traffic lớn như flash sale, chiến dịch khuyến mãi, livestream bán hàng hoặc ngày sale lớn.

Nhiệm vụ:
Hãy sinh phần tài liệu Non-Functional Requirements (NFR) cho Guai-api, tập trung vào hiệu năng, cơ sở dữ liệu và bảo mật xác thực.

Phạm vi bắt buộc:
1. Thời gian phản hồi cho các endpoint tra cứu sản phẩm.
2. Hiệu suất cơ sở dữ liệu MySQL, bao gồm chiến lược indexing.
3. Độ trễ và an toàn bảo mật của luồng cấp phát/xác thực JWT.

Ràng buộc nội dung:
- Mỗi NFR phải có mã định danh NFR-ID.
- Mỗi NFR phải có tên yêu cầu.
- Mỗi NFR phải có mô tả rõ ràng.
- Phải có chỉ tiêu kỹ thuật đo được.
- Phải có phương pháp đo kiểm hoặc xác minh.
- Phải có mức ưu tiên.
- Không viết chung chung kiểu “hệ thống phải nhanh”.
- Các chỉ tiêu cần phù hợp với hệ thống Spring Boot + MySQL + JWT.
- Đề xuất rõ chiến lược Indexing cho MySQL ở các truy vấn sản phẩm.
- Đề xuất rõ giới hạn latency cho việc phát hành JWT và xác thực JWT.
- Đưa ra khuyến nghị về bảo mật JWT như thời gian sống token, refresh token, blacklist/revocation, HTTPS và không log token.

Định dạng đầu ra:
Xuất kết quả dưới dạng Markdown Table gồm các cột:
NFR-ID | Nhóm NFR | Yêu cầu phi chức năng | Chỉ tiêu kỹ thuật | Phương pháp đo kiểm | Mức ưu tiên
```

---

## 2. Bảng tài liệu NFR do AI sinh ra

| NFR-ID | Nhóm NFR      | Yêu cầu phi chức năng                                                                    | Chỉ tiêu kỹ thuật                                                                                              | Phương pháp đo kiểm                                                      | Mức ưu tiên |
| ------ | ------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ----------- |
| NFR-01 | Performance   | Endpoint tra cứu danh sách sản phẩm phải phản hồi nhanh trong điều kiện tải bình thường. | P95 response time ≤ 300ms với endpoint `GET /api/v1/products`.                                                 | Dùng JMeter/K6 giả lập tải, đo P95 latency.                              | High        |
| NFR-02 | Performance   | Endpoint xem chi tiết sản phẩm phải có độ trễ thấp.                                      | P95 response time ≤ 200ms với endpoint `GET /api/v1/products/{id}`.                                            | Test API bằng Postman/Newman hoặc K6, ghi nhận P95 response time.        | High        |
| NFR-03 | Performance   | Endpoint tìm kiếm sản phẩm theo từ khóa không được gây nghẽn hệ thống.                   | P95 response time ≤ 500ms khi tìm kiếm theo keyword, category, price range.                                    | Load test 1.000 concurrent users với dữ liệu tối thiểu 1 triệu sản phẩm. | High        |
| NFR-04 | Scalability   | Hệ thống phải chịu được traffic tăng cao trong sự kiện sale.                             | Hỗ trợ tối thiểu 1.000 request/giây cho nhóm API tra cứu sản phẩm trong 30 phút liên tục.                      | Stress test bằng K6/JMeter trong môi trường staging.                     | High        |
| NFR-05 | Database      | MySQL phải có index cho truy vấn tìm sản phẩm theo category.                             | Tạo index trên cột `category_id` của bảng `products`.                                                          | Dùng `EXPLAIN ANALYZE` để kiểm tra query dùng index.                     | High        |
| NFR-06 | Database      | MySQL phải tối ưu truy vấn lọc sản phẩm theo trạng thái bán.                             | Tạo composite index `(status, category_id)` cho truy vấn sản phẩm đang bán theo danh mục.                      | So sánh query plan trước/sau khi tạo index.                              | High        |
| NFR-07 | Database      | MySQL phải tối ưu truy vấn tìm kiếm theo khoảng giá.                                     | Tạo index trên cột `price` hoặc composite index `(category_id, price)` nếu thường lọc theo cả danh mục và giá. | Dùng `EXPLAIN` để đảm bảo giảm full table scan.                          | Medium      |
| NFR-08 | Database      | Các truy vấn sản phẩm phân trang phải ổn định khi dữ liệu lớn.                           | API phân trang không được scan toàn bảng; ưu tiên sort theo cột có index như `id`, `created_at`.               | Kiểm tra query plan và thời gian phản hồi với dữ liệu ≥ 1 triệu bản ghi. | High        |
| NFR-09 | Database      | Truy vấn sản phẩm phổ biến phải tránh N+1 query.                                         | Số lượng query SQL cho một request danh sách sản phẩm không vượt quá 3 query chính.                            | Bật SQL log ở staging và kiểm tra số query/request.                      | High        |
| NFR-10 | JWT Security  | Cấp phát JWT khi đăng nhập phải có độ trễ thấp.                                          | P95 latency của API login và sinh JWT ≤ 300ms.                                                                 | Đo latency endpoint login bằng K6/Postman trong môi trường staging.      | High        |
| NFR-11 | JWT Security  | Xác thực JWT trên mỗi request phải nhanh và không gây bottleneck.                        | Thời gian verify JWT trung bình ≤ 20ms/request.                                                                | Dùng APM hoặc custom metric đo thời gian filter xác thực JWT.            | High        |
| NFR-12 | JWT Security  | Access Token phải có thời gian sống giới hạn.                                            | Access Token TTL từ 15 đến 30 phút.                                                                            | Review cấu hình bảo mật và test token hết hạn.                           | High        |
| NFR-13 | JWT Security  | Refresh Token phải được quản lý an toàn.                                                 | Refresh Token TTL từ 7 đến 30 ngày, lưu dạng hash hoặc có cơ chế revoke.                                       | Kiểm tra database/token store và test revoke token.                      | High        |
| NFR-14 | JWT Security  | Hệ thống phải hỗ trợ thu hồi token khi logout hoặc nghi ngờ rò rỉ.                       | Token bị logout phải bị blacklist/revoked và không thể dùng lại.                                               | Test gọi API sau logout với token cũ, kỳ vọng HTTP 401.                  | High        |
| NFR-15 | JWT Security  | Không được log thông tin nhạy cảm của JWT.                                               | Không ghi access token, refresh token hoặc password vào application log.                                       | Review log format và kiểm thử đăng nhập thất bại/thành công.             | High        |
| NFR-16 | Security      | Toàn bộ luồng xác thực phải chạy qua HTTPS.                                              | 100% request authentication phải sử dụng HTTPS ở production.                                                   | Kiểm tra cấu hình reverse proxy/API gateway.                             | Critical    |
| NFR-17 | Reliability   | Khi MySQL chậm hoặc quá tải, hệ thống phải phản hồi có kiểm soát.                        | Request timeout ≤ 3 giây, trả lỗi chuẩn thay vì treo request.                                                  | Chaos test hoặc giả lập slow query.                                      | Medium      |
| NFR-18 | Observability | Hệ thống phải có metric theo dõi hiệu năng API sản phẩm và JWT.                          | Ghi nhận latency, error rate, throughput cho product APIs và auth APIs.                                        | Tích hợp Micrometer/Prometheus/Grafana hoặc APM.                         | Medium      |

## 3. Kết luận

Prompt trên ràng buộc AI tạo NFR có chỉ tiêu đo được, không viết chung chung. Bảng NFR tập trung đúng 3 trọng tâm của đề bài: response time cho endpoint sản phẩm, indexing MySQL và độ trễ/bảo mật của JWT.
