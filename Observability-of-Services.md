# Observability of Services
* Structured Logging
* Application Metrics

## Dependencies
* Spring Boot Actuator 
* Prometheus

## 1. Structured Logging
* Config file `application.properties`

### 1.1 Enable structured logging on the console using the Logstash JSON format
```
logging.structured.format.console=logstash

# Set the log level for the specific package to DEBUG/INFO
logging.level.com.example.demo=INFO
```

Check result in console and performance testing !!

### Write log in controller
```
private static final Logger log = LoggerFactory.getLogger(OrderController.class);

// Simple log
log.info("Received request to create a new order");

// Fluent API for structured, local key-value parameters
log.atInfo()
    .setMessage("Order processed successfully")
    .addKeyValue("orderId", orderId)
    .addKeyValue("amount", orderPayload.get("amount"))
    .log();
```

### 1.2 Write logs to a file asynchronously (see logback-spring.xml ASYNC_FILE appender), same Logstash JSON format
```
logging.file.name=logs/product.log
logging.structured.format.file=logstash
```

File `logback-spring.xml`
```
<configuration>
    <!-- Console Appender -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Async Appender wrapping the console -->
    <appender name="ASYNC_CONSOLE" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="CONSOLE"/>
        <!-- Optional: drop logs if queue is full to avoid blocking -->
        <discardingThreshold>0</discardingThreshold>
        <queueSize>5000</queueSize>
        <includeCallerData>false</includeCallerData>
    </appender>

    <root level="INFO">
        <appender-ref ref="ASYNC_CONSOLE"/>
    </root>
</configuration>
```


```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>
    <include resource="org/springframework/boot/logging/logback/structured-file-appender.xml"/>

    <!-- Wraps FILE so log writes happen on a background thread instead of blocking the caller -->
    <appender name="ASYNC_FILE" class="ch.qos.logback.classic.AsyncAppender">
        <queueSize>512</queueSize>
        <discardingThreshold>0</discardingThreshold>
        <includeCallerData>false</includeCallerData>
        <neverBlock>true</neverBlock>
        <appender-ref ref="FILE"/>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="ASYNC_FILE"/>
    </root>
</configuration>
```

### 1.3 Log all requests !!
* Working with Servlet filter in Spring Boot


File `AsyncRequestLoggingFilter.java`
```
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.slf4j.MDC;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;
import org.springframework.web.util.ContentCachingRequestWrapper;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.ExecutorService;

@Component
@Order(Ordered.HIGHEST_PRECEDENCE) // Ensures this runs first to catch the request early
public class AsyncRequestLoggingFilter extends OncePerRequestFilter {

    private static final Logger log = LoggerFactory.getLogger(AsyncRequestLoggingFilter.class);
    private static final byte[] EMPTY_BYTES = new byte[0];
    // Bounds memory used for caching a request body; methods without a typical body skip wrapping entirely
    private static final int MAX_PAYLOAD_LENGTH = 64 * 1024;
    private static final Set<String> BODY_METHODS = Set.of("POST", "PUT", "PATCH");

    private final ExecutorService logExecutor;

    // Inject the virtual-thread executor to keep logging asynchronous
    public AsyncRequestLoggingFilter(@Qualifier("logExecutor") ExecutorService logExecutor) {
        this.logExecutor = logExecutor;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {

        // 1. Only wrap when the method typically carries a body; avoids allocation/copy overhead for GET/HEAD/DELETE/etc.
        boolean captureBody = BODY_METHODS.contains(request.getMethod());
        ContentCachingRequestWrapper wrappedRequest = captureBody
                ? new ContentCachingRequestWrapper(request, MAX_PAYLOAD_LENGTH)
                : null;

        // 2. Generate and track a correlation ID for the request lifecycle
        String requestId = request.getHeader("X-Request-ID");
        if (requestId == null || requestId.isBlank()) {
            requestId = UUID.randomUUID().toString();
        }
        MDC.put("requestId", requestId);
        String currentRequestId = requestId;

        try {
            // 3. Continue processing down the chain so the controller runs
            filterChain.doFilter(wrappedRequest != null ? wrappedRequest : request, response);
        } finally {
            // 4. Capture raw bytes only; defer the UTF-8 decode to the background thread
            byte[] buf = wrappedRequest != null ? wrappedRequest.getContentAsByteArray() : EMPTY_BYTES;

            if (buf.length > 0) {
                String method = request.getMethod();
                String uri = request.getRequestURI();
                String query = request.getQueryString();

                // Dispatch logging to background thread to clear HTTP thread quickly
                logExecutor.submit(() -> {
                    try {
                        // Re-apply MDC context to the background thread
                        MDC.put("requestId", currentRequestId);

                        String payload = new String(buf, StandardCharsets.UTF_8);
                        log.atInfo().setMessage("Incoming HTTP Request Payload Captured").addKeyValue("http_method", method).addKeyValue("url_path", uri).addKeyValue("query_string", query != null ? query : "").addKeyValue("payload", payload).log();
                    } finally {
                        MDC.clear();
                    }
                });
            }

            // Clean up the main Tomcat worker thread MDC
            MDC.clear();
        }
    }
}
```

Config asyc log in file `AsyncLoggingConfig.java`
```
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ThreadFactory;

@Configuration
public class AsyncLoggingConfig {

    // Virtual threads scale to spike traffic without pool sizing/queueing tradeoffs
    @Bean(name = "logExecutor", destroyMethod = "close")
    public ExecutorService logExecutor() {
        ThreadFactory factory = Thread.ofVirtual().name("AsyncLog-Thread-", 0).factory();
        return Executors.newThreadPerTaskExecutor(factory);
    }
}
```

## 2. Application Metrics
* [Actuator and Prometheus](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
* OpenTelemetry


### 2.1 Working with Actuator
* Working with custom metrics
  * Counter
  * Timer
  * Gauge

```
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Timer;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.concurrent.atomic.AtomicInteger;

@RestController
public class PaymentController {

    private final Counter paymentCounter;
    private final Timer paymentTimer;
    private final AtomicInteger activeTransactions;

    public PaymentController(MeterRegistry registry) {
        // 1. Counter: Tracks cumulative events (Only goes up)
        this.paymentCounter = Counter.builder("payment_received_total")
                .description("Total number of processed payments")
                .tag("region", "US")
                .register(registry);

        // 2. Timer: Measures short-duration short tasks and latencies
        this.paymentTimer = Timer.builder("payment_processing_duration")
                .description("Time taken to clear payment")
                .register(registry);

        // 3. Gauge: Tracks a fluctuating instantaneous value
        this.activeTransactions = registry.gauge("payment_active_transactions", new AtomicInteger(0));
    }

    @GetMapping("/payment")
    public String handlePayment() {
        paymentCounter.increment(); // Track count
        activeTransactions.incrementAndGet(); // Adjust gauge up

        String result = paymentTimer.record(() -> {
            // Simulate payment processing execution
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
            return "Payment successful";
        });

        activeTransactions.decrementAndGet(); // Adjust gauge down
        return result;
    }
}
```

### 2.2 Working with [Opentelemetry](https://opentelemetry.io/)
* https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/

```
@Service
public class OrderService {

    // Automatically records execution time and execution count metrics
    @Observed(name = "order.processing")
    public void processOrder(String orderId) {
        // Business logic here
    }
}
```

Export metric data to [OTEL collector](https://opentelemetry.io/docs/collector/)
```
management.otlp.metrics.export.url=http://localhost:4318/v1/metrics

management.otlp.metrics.export.step=5s
```

Start [LGTM stack](https://grafana.com/about/grafana-stack/)
* https://hub.docker.com/r/grafana/otel-lgtm
```
$docker pull grafana/otel-lgtm:latest
$docker run -p 3000:3000 -p 4317:4317 -p 4318:4318 --rm -ti grafana/otel-lgtm
```

