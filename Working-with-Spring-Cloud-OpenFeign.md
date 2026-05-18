# Working with [Spring Cloud OpenFeign](https://spring.io/projects/spring-cloud-openfeign)


## 1. Add `OpenFeign` into project
```
<dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

## 2. Enable Feign Clients in Main class
```
@SpringBootApplication
@EnableFeignClients
public class Demoday1Application {

	public static void main(String[] args) {
...
```
