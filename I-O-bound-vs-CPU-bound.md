# I/O bound vs CPU bound

|Feature |CPU-Bound Tasks | I/O-Bound Tasks |
|--------|----------------|-----------------|
|Primary Bottleneck |CPU processing speed and available cores | Network, database, <br>disk read/writes, or external APIs |
|Spring Boot Examples |JWT generation/parsing, <br>JSON payload serialization, <br>cryptographic hashing, <br>image processing, <br> heavy mathematical sorting | REST API calls via RestTemplate/WebClient, <br>standard relational database queries, <br>file uploads/downloads, <br> fetching Kafka events |
|Ideal Threading Strategy |Keep thread pool size tightly capped near the number of CPU cores to avoid resource-wasting context switching | Scale the thread pool larger than the CPU core count <br>(or migrate to non-blocking stacks like WebFlux or Virtual thread) |


## How to detect ?

### 1. Analyze Infrastructure Metrics
* top/htop

### 2. Monitor Micrometer & Spring Boot Actuator Metrics
* jvm.threads.states
  * RUNNABLE => CPU task
  * TIMED_WAITING or BLOCKED => I/O bound
* tomcat.threads.busy. (max default = 200)

## Example code of I/O bound
```
@Service
public class OrderProcessingService {

    private final UserRepository userRepository;
    private final RestTemplate restTemplate;

    public OrderProcessingService(UserRepository userRepository, RestTemplate restTemplate) {
        this.userRepository = userRepository;
        this.restTemplate = restTemplate;
    }

    public OrderResult processUserOrder(Long userId, OrderRequest orderRequest) {
        // 1. Database I/O: Thread blocks waiting for the database server to return user data
        UserData user = userRepository.findById(userId)
                .orElseThrow(() -> new UserNotFoundException(userId));

        // 2. Network I/O: Thread blocks waiting for a third-party payment gateway response
        String paymentUrl = "https://paymentgateway.com";
        PaymentStatus payment = restTemplate.postForObject(paymentUrl, orderRequest, PaymentStatus.class);

        // 3. Database I/O: Thread blocks again while writing the new order record to disk
        Order savedOrder = orderRepository.save(new Order(user, payment));

        return new OrderResult(savedOrder);
    }
}
```