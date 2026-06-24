Bạn là một Senior Java Architect đồng thời là giảng viên Spring Boot có nhiều năm kinh nghiệm đào tạo lập trình viên Backend.

## Bối cảnh

Tôi đang phát triển hệ thống thương mại điện tử SpeedyCart.

Sau khi đơn hàng được tạo thành công, hệ thống cần gửi dữ liệu sang API của đối tác vận chuyển (GHN, Viettel Post, GHTK...).

Tech Lead yêu cầu:

* Không được gọi API đồng bộ.
* Không được làm chậm luồng xử lý chính.
* Phải sử dụng Spring WebClient.
* Có khả năng Retry khi lỗi mạng.
* Có Timeout để tránh treo hệ thống.

Tôi chưa hiểu WebClient hoạt động như thế nào.

---

## Nhiệm vụ

### Phần 1 - Level-based Explanation

Giải thích WebClient theo 2 cấp độ:

#### Cấp độ 1 - Beginner

Sử dụng ví dụ đời thực như:

* Đặt món ăn ở nhà hàng
* Gửi bưu phẩm
* Quầy phục vụ khách hàng

Giải thích:

* Blocking là gì?
* Non-blocking là gì?
* Tại sao WebClient nhanh hơn trong hệ thống tải lớn?

#### Cấp độ 2 - Senior Developer

Giải thích các khái niệm:

* Event Loop
* Reactive Streams
* Backpressure
* Mono
* Flux
* Netty
* Thread Utilization

Minh họa luồng xử lý bằng sơ đồ ASCII.

---

### Phần 2 - Comparative Analysis

Lập bảng so sánh:

RestTemplate vs WebClient

Theo các tiêu chí:

* Blocking / Non-blocking
* Số lượng Thread tiêu thụ
* RAM tiêu thụ
* Throughput
* Khả năng mở rộng
* Độ phù hợp khi xử lý 10.000 request đồng thời

Đưa ra kết luận khi nào nên dùng mỗi công nghệ.

---

### Phần 3 - Practical Example

Viết class:

DeliveryIntegrationService

Yêu cầu:

* Spring Boot 3.x
* Java 17
* WebClient
* POST request gửi đơn hàng

Ràng buộc:

* Connection Timeout = 5 giây

* Retry tối đa 3 lần

* Retry khi:

    * Timeout
    * IOException
    * Network Error

* Sau 3 lần thất bại:

    * Ghi log ERROR
    * Ném ngoại lệ DeliveryIntegrationException

* Sử dụng Lombok @Slf4j

* Clean Code

* Production Ready

---

### Phần 4 - Best Practices

Liệt kê:

* Những lỗi phổ biến khi dùng WebClient
* Cách cấu hình Timeout
* Cách tránh Memory Leak
* Cách tích hợp với Kafka hoặc RabbitMQ trong tương lai

Không viết code ngay.

Giải thích lý thuyết trước rồi mới sinh mã nguồn.
