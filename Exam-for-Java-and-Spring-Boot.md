# Exam for Java and Spring Boot


### 1. Project Loom and Virtual Threads, how does the JVM handle a virtual thread that performs a blocking I/O operation ?
* A. The JVM creates a new platform thread specifically to handle the blocked state
* B. Virtual threads cannot perform blocking I/O; they must use non-blocking NIO APIs
* C. The underlying platform thread is blocked until the I/O operation completes
* **D. The virtual thread is unmounted from the platform thread, allowing the platform thread to execute other virtual threads**
