II. Minh chứng phản hồi AI (mô phỏng)
Phần 1 - Level-based Explanation
Cấp độ 1 (Người mới bắt đầu)
RestTemplate (Blocking)

Ví dụ nhà hàng:

Khách gọi món
↓
Nhân viên đứng chờ món hoàn thành
↓
Mới phục vụ khách tiếp theo

Mỗi khách:

1 Thread

Nếu:

10.000 khách

thì cần:

10.000 Thread

=> Tốn RAM.

WebClient (Non-blocking)

Ví dụ:

Khách gọi món
↓
Nhân viên ghi nhận
↓
Tiếp tục phục vụ khách khác
↓
Khi món xong thì nhận thông báo

=> Không đứng chờ.

Cấp độ 2 (Senior Developer)
Event Loop
Request
↓
Event Loop
/   |    \
/    |     \
API1   API2   API3

Một số ít Thread có thể xử lý rất nhiều kết nối.

Reactive Streams
Publisher
↓
Subscriber

Dữ liệu được đẩy bất đồng bộ.

Mono
Mono<OrderResponse>

0 hoặc 1 kết quả.

Flux
Flux<OrderResponse>

Nhiều kết quả.

Phần 2 - So sánh
+----------------------+--------------+--------------+
| Tiêu chí             | RestTemplate | WebClient    |
+----------------------+--------------+--------------+
| Kiểu xử lý           | Blocking     | Non-blocking |
| Thread sử dụng       | Cao          | Thấp         |
| RAM                  | Cao          | Thấp         |
| Throughput           | TB           | Cao          |
| 10.000 request       | Rất khó      | Tốt          |
| Reactive             | Không        | Có           |
| Spring Future        | Deprecated   | Khuyến nghị  |
+----------------------+--------------+--------------+
Kết luận
RestTemplate:
- Hệ thống nhỏ
- API nội bộ

WebClient:
- High Concurrency
- Microservices
- Cloud Native
  Phần 3 - DeliveryIntegrationService
  @Service
  @Slf4j
  public class DeliveryIntegrationService {

  private final WebClient webClient;

  public DeliveryIntegrationService(WebClient.Builder builder) {

        HttpClient httpClient =
                HttpClient.create()
                        .responseTimeout(
                                Duration.ofSeconds(5));

        this.webClient =
                builder.clientConnector(
                        new ReactorClientHttpConnector(
                                httpClient))
                        .baseUrl(
                                "https://api.shipping-partner.com")
                        .build();
  }

  public Mono<DeliveryResponse> createShipment(
  DeliveryRequest request) {

        return webClient.post()
                .uri("/shipments")
                .bodyValue(request)
                .retrieve()
                .bodyToMono(
                        DeliveryResponse.class)

                .retryWhen(
                        Retry.fixedDelay(
                                        3,
                                        Duration.ofSeconds(2))
                                .filter(this::isRetryableError)
                )

                .doOnSuccess(response ->
                        log.info(
                                "Shipment created successfully"))

                .doOnError(error ->
                        log.error(
                                "Delivery integration failed",
                                error))

                .onErrorMap(error ->
                        new DeliveryIntegrationException(
                                "Cannot create shipment",
                                error));
  }

  private boolean isRetryableError(
  Throwable throwable) {

        return throwable instanceof IOException
                || throwable instanceof TimeoutException
                || throwable instanceof WebClientRequestException;
  }
  }
  DeliveryIntegrationException
  public class DeliveryIntegrationException
  extends RuntimeException {

  public DeliveryIntegrationException(
  String message,
  Throwable cause) {

        super(message, cause);
  }
  }
  Best Practices
  ✓ Luôn cấu hình Timeout
  ✓ Luôn Retry có giới hạn
  ✓ Không block() trong Reactive Flow
  ✓ Dùng Mono cho single result
  ✓ Dùng Flux cho stream result
  ✓ Log đầy đủ request thất bại
  ✓ Tách DeliveryIntegrationException riêng
  ✓ Kết hợp Kafka/RabbitMQ cho retry nâng cao
  ✓ Giám sát bằng Micrometer + Prometheus
  Bố cục nộp bài chuẩn
  I. Prompt học tập kỹ thuật nâng cao

II. Minh chứng phản hồi AI

1. Level-based Explanation
    - Beginner
    - Senior

2. Comparative Analysis
    - RestTemplate vs WebClient

3. Practical Example
    - DeliveryIntegrationService
    - DeliveryIntegrationException

4. Best Practices

Bố cục này bám sát đầy đủ yêu cầu đề bài và thể hiện rõ 4 kỹ năng học kỹ thuật: Level-based Explanation + Comparative Analysis + Practical Examples + Best Practices.