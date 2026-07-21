## POJO
* Maximum flexibility with full control over custom business logic, field mutations, and visibility
```
public class UserEntity {
    private Long id;
    private String email;

    public UserEntity() {}
    
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    // Manual equals, hashCode, toString...
}
```

## Lombok
* Reduce boilerplate code
* Works seamlessly on legacy codebases (Java 8 or 11)
* Best for database models or complex configurations where objects need to be continuously updated or created through step-by-step builders
```
import lombok.Data;
import lombok.Builder;

@Data
@Builder
public class OrderModel {
    private final String orderId; // Immutable
    private String status;        // Mutable via generated setter
}
```

## Java Record
* Java 17+
* REST API request/response payloads
* Message queues (Kafka, RabbitMQ)
* Data processing streams where data is read-only
```
// Automatically creates final fields, constructor, equals, hashCode, toString, and accessors
public record UserResponse(Long id, String email) {} 
```

## POJO vs Lombok vs Java Record

Feature | Plain Old Java Object (POJO) | Project Lombok | Java Record
-- | -- | -- | --
Primary Intent | Unrestricted Java Class | Boilerplate Reduction Library | Immutable Data Carrier
Mutability | Mutable by default | Fully configurable | Strictly Immutable
Inheritance | Supports extends/implements | Supports extends/implements | Interfaces only (implicitly final)
Dependencies | None (Native) | Third-party plugin | None (Native Java 16+)
Methods Generated | Manual / IDE Generated | Hidden via Annotations | Native implicit Accessors



