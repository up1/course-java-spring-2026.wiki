# Workshop with Modern Java Features
* Java Generic
* Seal class

## 1. Java Generic
* Remove duplicate code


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