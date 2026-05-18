# Working with TestContainers
* Database with PostgreSQL

## 1. Add dependencies to project
```
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-testcontainers</artifactId>
	<scope>test</scope>
</dependency>
<dependency>
	<groupId>org.testcontainers</groupId>
	<artifactId>testcontainers-junit-jupiter</artifactId>
	<scope>test</scope>
</dependency>
<dependency>
	<groupId>org.testcontainers</groupId>
	<artifactId>testcontainers-postgresql</artifactId>
	<scope>test</scope>
</dependency>
```

## 2. Config database in file `application.properties`
```
# Driver spy tells Testcontainers to boot a Postgres container on demand
spring.datasource.url=jdbc:tc:postgresql:16-alpine:///demodb
spring.datasource.driver-class-name=org.testcontainers.jdbc.ContainerDatabaseDriver

# Credentials can be anything (Testcontainers bypasses authentication by default here)
spring.datasource.username=user
spring.datasource.password=test

# Standard JPA setup
spring.jpa.hibernate.ddl-auto=update
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
```