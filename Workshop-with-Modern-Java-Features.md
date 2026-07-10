# Workshop with Modern Java Features
* Java Generic
* Seal class

## 1. Java Generic
* Remove duplicate code


## 2. Seal class
* Sealed classes in Java solve the problem of uncontrolled inheritance by restricting which subclasses can extend or implement a given class or interface.
* Sealed classes always have sub-class !!

Example
```
public sealed interface Transaction permits Deposit, Withdrawal, Transfer {}

public record Deposit(String accountId, double amount) implements Transaction {}
public record Withdrawal(String accountId, double amount) implements Transaction {}
public record Transfer(String fromAccount, String toAccount, double amount) implements Transaction {}
```