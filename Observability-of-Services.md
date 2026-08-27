# Observability of Services
* Structured Logging
* Application Metrics

## Dependencies
* Spring Boot Actuator 
* Prometheus

## Structured Logging
* Config file `application.properties`

### Enable structured logging on the console using the Logstash JSON format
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
