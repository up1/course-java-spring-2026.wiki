# Project Structure
* [Spring Boot :: Structuring Your Code](https://docs.spring.io/spring-boot/reference/using/structuring-your-code.html)


## Verify Structure with [ArchUnit](https://www.archunit.org/)

File `pom.xml`
```
<dependency>
	<groupId>com.tngtech.archunit</groupId>
	<!-- <artifactId>archunit-junit5</artifactId> --> <!-- for JUnit 5 -->
	<artifactId>archunit-junit6</artifactId>
	<version>1.5.0</version>
	<scope>test</scope>
</dependency>
```

Create Test case
```
@AnalyzeClasses(packages = "com.example.demo01")
public class ArchitectureTest {

    @ArchTest
    static final ArchRule layer_dependencies = layeredArchitecture()
            .consideringAllDependencies()
            .layer("Controller").definedBy("..controller..")
            .layer("Service").definedBy("..service..")
            .layer("Repository").definedBy("..repository..")

            // Define allowed dependencies
            .whereLayer("Controller").mayNotBeAccessedByAnyLayer()
            .whereLayer("Service").mayOnlyBeAccessedByLayers("Controller")
            .whereLayer("Repository").mayOnlyBeAccessedByLayers("Service");

    @ArchTest
    static final ArchRule controller_naming = classes()
            .that().resideInAPackage("..controller..")
            .should().haveSimpleNameEndingWith("Controller")
            .andShould().beAnnotatedWith(RestController.class)
            .andShould().onlyDependOnClassesThat().resideInAnyPackage("java..", "org..", "..service..");

    @ArchTest
    static final ArchRule service_classes = classes()
            .that().resideInAPackage("..service..")
            .should().haveSimpleNameEndingWith("Service")
            .andShould().beAnnotatedWith(Service.class)
            .andShould().onlyDependOnClassesThat().resideInAnyPackage("java..", "org..", "..repository..");


}
```