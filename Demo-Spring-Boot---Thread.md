# Demo Code of Spring Boot + Thread

## 1. Java Platform Thread
```
try (var executor = Executors.newCachedThreadPool()) {
        var futureUser = executor.submit(this::fetchUser);
        var futureOrders = executor.submit(this::fetchOrders);
        var futurePay = executor.submit(this::fetchPayments);

        String user = futureUser.get();   // platform thread blocks, carrier thread occupied
        String orders = futureOrders.get();
        String payment = futurePay.get();

        return new AggregatedResponse(user, orders, payment);
}
```

## 2. Virtual Thread
```
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    var futureUser = executor.submit(this::fetchUser);
    var futureOrders = executor.submit(this::fetchOrders);
    var futurePay = executor.submit(this::fetchPayments);

    String user = futureUser.get();   // virtual thread blocks, carrier freed
    String orders = futureOrders.get();
    String payment = futurePay.get();

    return new AggregatedResponse(user, orders, payment);
}
```

## 3. Structured Concurrency API in Java 25
*  StructuredTaskScope uses virtual threads by default

```
try (var scope = StructuredTaskScope.open()) {
    Subtask<String> userTask    = scope.fork(this::fetchUser);
    Subtask<String> ordersTask  = scope.fork(this::fetchOrders);
    Subtask<String> paymentTask = scope.fork(this::fetchPayments);

    // Wait for all forks; if any fails, others are cancelled and the exception is thrown
    scope.join();

    return new AggregatedResponse(
            userTask.get(),
            ordersTask.get(),
            paymentTask.get()
    );
}
```

