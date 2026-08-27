# Observability of Services
* Structured Logging
* Application Metrics

## Dependencies
* Spring Boot Actuator 
* Prometheus

## Structured Logging
* Config file `application.properties`

Enable structured logging on the console using the Logstash JSON format
```
logging.structured.format.console=logstash

# Set the log level for the specific package to DEBUG/INFO
logging.level.com.example.demo=INFO
```
