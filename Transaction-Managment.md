# [Transaction management in Spring framework 7](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
* Propagation
* Isolation levels


## Enable logging in file `application.properties`
```
spring.jpa.show-sql=true
logging.level.org.hibernate.engine.transaction.internal.TransactionImpl=DEBUG
logging.level.org.springframework.transaction=DEBUG
logging.level.org.springframework.orm.jpa=DEBUG
logging.level.org.hibernate.transaction=DEBUG
```