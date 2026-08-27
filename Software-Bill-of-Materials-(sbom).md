# Software Bill of Materials (sbom)
* [Spring Actualtor](https://docs.spring.io/spring-boot/api/rest/actuator/sbom.html)

## Enable web endpoint of sbom in file `application.properties`
```
management.endpoints.web.exposure.include=*
```

## Install plugin
```
<plugin>
	<groupId>org.cyclonedx</groupId>
	<artifactId>cyclonedx-maven-plugin</artifactId>
</plugin>
```

## Run
```
$mvnw clean package
```
## Access to sbom
* http://localhost:8080/actuator/sbom
* http://localhost:8080/actuator/sbom/application

## Install [Dependency Track server](https://dependencytrack.org/)
* Web
* API
* Database with PostgreSQL

```
$curl -LO https://dependencytrack.org/docker-compose.yml
$docker compose up -d
$docker compose ps
```

Then open http://localhost:8081 and sign in with admin / admin

