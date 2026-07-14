## Java Thread
```
public class MainThread {
    static void main() {
        System.out.println("Main thread started: " + Thread.currentThread().getName());

        for (int i = 1; i <= 3; i++) {
            Thread platformThread = new Thread(() -> {
                System.out.println("Platform thread " + Thread.currentThread().getName() + " is running.");
                try {
                    Thread.sleep(2000); // Simulate some work
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
                System.out.println("Platform thread " + Thread.currentThread().getName() + " finished.");
            }, "Platform-Thread-" + i);
            platformThread.start();
        }

        System.out.println("Main thread finished.");
    }
}
```

## Virtual Thread
```
public class MainVT {
    static void main() throws InterruptedException {
        System.out.println("Main thread started: " + Thread.currentThread().getName());

        for (int i = 1; i <= 100; i++) { // Creating many more threads!
            Thread.startVirtualThread(() -> {
                System.out.println("Virtual thread " + Thread.currentThread().getName() + "ID=" + Thread.currentThread().threadId() + " is running.");
                try {
                    Thread.sleep(2000); // Simulate blocking I/O
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
                System.out.println("Virtual thread " + Thread.currentThread().getName() + "ID=" + Thread.currentThread().threadId() + "  finished.");
            });
        }

        // Give some time for virtual threads to run
        Thread.sleep(3000);
        System.out.println("Main thread finished: " + Thread.currentThread().getName());
    }
}
```