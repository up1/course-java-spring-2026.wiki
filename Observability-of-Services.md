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
