# Modern Java Features
* Java Generic
* Seal class

## JDK Enhancement Proposals (JEPs)
* https://openjdk.org/jeps

Category | JEP | Recommended for
-- | -- | --
Biggest scalability improvement | 444 Virtual Threads | Spring Boot, REST APIs, Microservices
Best language improvement | 441 Pattern Matching for switch | Everyday Java development
Better domain modeling | 409 Sealed Classes | DDD, Clean Architecture
Better immutable data | 440 Record Patterns | DTOs, Events
Better collections | 431 Sequenced Collections | Collection APIs
Lower latency GC | 439 Generational ZGC | Large-memory applications
Easier Java learning | 512 Compact Source Files | Beginners, scripting
Native interop | Foreign Function & Memory API | JNI replacement
High-performance computing | Vector API | AI, ML, image processing


## 1. Java Generic
* Remove duplicate code

Before code
```
class UserRepository {
    public User findById(Long id) {
        // query user
        return new User(id, "Somkiat");
    }
}

class ProductRepository {
    public Product findById(Long id) {
        // query product
        return new Product(id, "Laptop");
    }
}
```

After with Generic
```
interface Repository<T, ID> {
    T findById(ID id);
    void save(T data);
}
```

Implementation class
```
class UserRepository implements Repository<User, Long> {
    public User findById(Long id) {
        return new User(id, "Somkiat");
    }

    public void save(User user) {
        System.out.println("Save user: " + user.name());
    }
}
```

**Example with API Response**
```
// Before
class UserResponse {
    public boolean success;
    public User data;
}

class ProductResponse {
    public boolean success;
    public Product data;
}

// After
class ApiResponse<T> {
    private boolean success;
    private T data;
    private String message;

    public ApiResponse(boolean success, T data, String message) {
        this.success = success;
        this.data = data;
        this.message = message;
    }

    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, data, "success");
    }

    public static <T> ApiResponse<T> error(String message) {
        return new ApiResponse<>(false, null, message);
    }
}

// Use
ApiResponse<User> userResponse = ApiResponse.ok(new User(1L, "Somkiat"));
ApiResponse<Product> productResponse = ApiResponse.ok(new Product(10L, "Laptop"));
```


## 2. Seal class
* Sealed classes in Java solve the problem of uncontrolled inheritance by restricting which subclasses can extend or implement a given class or interface.
* Sealed classes always have sub-class !!

**Problem 1 Unpredictable Domain Data (Domain Modeling)**
```
public sealed interface Transaction permits Deposit, Withdrawal, Transfer {}

public record Deposit(String accountId, double amount) implements Transaction {}
public record Withdrawal(String accountId, double amount) implements Transaction {}
public record Transfer(String fromAccount, String toAccount, double amount) implements Transaction {}
```

**Problem 2: Missing Default Fallbacks (Exhaustive Pattern Matching)**
```
public double processTransaction(Transaction tx) {
    // No default case needed! The compiler validates all paths.
    return switch (tx) {
        case Deposit d -> d.amount();
        case Withdrawal w -> -w.amount();
        case Transfer t -> t.amount();
    };
}
```

**Problem 3: API Vulnerability (Library Security)**
```
package com.framework.crypto;

// Publicly readable, but client applications cannot extend it
public sealed class CipherEngine permits AESEngine, DESEngine {
    // Core engine logic remains secure from outside tampering
}
```

**Problem 4: Messy State Machine Tracking (UI & API States)**
```
public sealed interface ApiResponse<T> permits Loading, Success, Failure {}

public record Loading<T>() implements ApiResponse<T> {}
public record Success<T>(T data) implements ApiResponse<T> {}
public record Failure<T>(String errorMessage, Throwable cause) implements ApiResponse<T> {}
```