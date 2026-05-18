# Working with [Spring Cloud OpenFeign](https://spring.io/projects/spring-cloud-openfeign)


## 1. Add `OpenFeign` into project
```
<dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>

<dependency>
      <groupId>org.wiremock.integrations</groupId>
      <artifactId>wiremock-spring-boot</artifactId>
      <version>4.0.9</version>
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

## 3. Create Gateway interface to call External API
* https://jsonplaceholder.typicode.com/users/1

```
@FeignClient(value = "jplaceholder", url = "https://jsonplaceholder.typicode.com")
public interface UserGateway {

    @RequestMapping(method = RequestMethod.GET, value = "/users")
    List<User> getUsers();

    @RequestMapping(method = RequestMethod.GET, value = "/users/{userId}", produces = "application/json")
    User getUserById(@PathVariable("userId") Long postId);

}
```

## 4. Create Testing with Wiremock
```
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@EnableWireMock({
        @ConfigureWireMock(
                name = "my-mock",
                port = 8888)
})
class UserGatewayTest {

    @InjectWireMock("my-mock")
    WireMockServer mockUserService;

    @Test
    void getUserById() {
    }
}
```
