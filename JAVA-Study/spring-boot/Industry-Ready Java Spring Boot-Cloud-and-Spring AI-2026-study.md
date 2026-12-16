
[Industry-Ready Java Spring Boot: Cloud, and Spring AI](#top)

- [Spring vs Spring Boot](#spring-vs-spring-boot)
- [DI Using Spring Boot](#di-using-spring-boot)
- [Spring](#spring)
  - [XML-config configuration](#xml-config-configuration)
  - [Java-based configuration](#java-based-configuration)
    - [Component Stereotype Annotations:](#component-stereotype-annotations)
    - [Autowire field, constructor, Setter](#autowire-field-constructor-setter)
  - [Primary and  Qualifier](#primary-and--qualifier)
  - [Scope and Value Annotations](#scope-and-value-annotations)
- [Spring boot](#spring-boot)
  - [Annotations in SpringBoot](#annotations-in-springboot)
  - [Different Layers](#different-layers)
  - [Service Class](#service-class)
  - [Repository Layer](#repository-layer)
- [Spring JDBC](#spring-jdbc)
  - [Spring JDBC Introduction](#spring-jdbc-introduction)
  - [JdbcTemplate](#jdbctemplate)
  - [Schema and Data Files](#schema-and-data-files)
  - [RowMapper](#rowmapper)
  - [Spring JDBC Postgres](#spring-jdbc-postgres)
- [Spring Boot Web](#spring-boot-web)
  - [Web App](#web-app)
- [REST using Spring Boot](#rest-using-spring-boot)
  - [Working with Postman](#working-with-postman)
  - [Rest Controller - @RestController](#rest-controller---restcontroller)
  - [CRUD - @GetMapping, @PutMapping, @DeleteMapping, @PathVariable](#crud---getmapping-putmapping-deletemapping-pathvariable)
  - [Content Negotiation](#content-negotiation)
- [Spring Data JPA](#spring-data-jpa)
  - [Table and Entity](#table-and-entity)
  - [Search By Keyword](#search-by-keyword)


- [Spring vs Spring Boot](#spring-vs-spring-boot)
- [DI Using Spring Boot](#di-using-spring-boot)
- [Spring](#spring)
  - [XML-config configuration](#xml-config-configuration)
  - [Java-based configuration](#java-based-configuration)
    - [Component Stereotype Annotations:](#component-stereotype-annotations)
    - [Autowire field, constructor, Setter](#autowire-field-constructor-setter)
  - [Primary and  Qualifier](#primary-and--qualifier)
  - [Scope and Value Annotations](#scope-and-value-annotations)
- [Spring boot](#spring-boot)
  - [Annotations in SpringBoot](#annotations-in-springboot)
  - [Different Layers](#different-layers)
  - [Service Class](#service-class)
  - [Repository Layer](#repository-layer)
- [Spring JDBC](#spring-jdbc)
  - [Spring JDBC Introduction](#spring-jdbc-introduction)
  - [JdbcTemplate](#jdbctemplate)
  - [Schema and Data Files](#schema-and-data-files)
  - [RowMapper](#rowmapper)
  - [Spring JDBC Postgres](#spring-jdbc-postgres)
- [Spring Boot Web](#spring-boot-web)
  - [Web App](#web-app)
- [REST using Spring Boot](#rest-using-spring-boot)
  - [Working with Postman](#working-with-postman)
  - [Rest Controller - @RestController](#rest-controller---restcontroller)
  - [CRUD - @GetMapping, @PutMapping, @DeleteMapping, @PathVariable](#crud---getmapping-putmapping-deletemapping-pathvariable)
  - [Content Negotiation](#content-negotiation)
- [Spring Data JPA](#spring-data-jpa)
  - [Table and Entity](#table-and-entity)
  - [Search By Keyword](#search-by-keyword)

-------------------------------

## Spring vs Spring Boot

|#|Spring|Spring Boot|
|---|---|---|
|Definition|**Spring** is a comprehensive framework for enterprise Java development. It provides support for building Java applications with features such as dependency injection (DI), aspect-oriented programming (AOP), transaction management, and more|**Spring Boot** is an extension of the Spring framework that simplifies the process of building Spring-based applications. It offers a set of conventions and defaults that help developers get started quickly without extensive configuration|
||**Inversion of Control (IoC)**: Manages the creation and lifecycle of application objects|**Convention Over Configuration**: Reduces the need for boilerplate code and configuration|
||**Dependency Injection (DI)**: Promotes loose coupling by allowing dependencies to be injected rather than hard-coded|Embedded Servers: Supports embedded servers (e.g., Tomcat, Jetty) for easy deployment and testing|
|Key Features|**Aspect-Oriented Programming (AOP)**: Supports cross-cutting concerns like logging and security|**Auto-Configuration**: Automatically configures Spring components based on the dependencies present in the project|
||**Web Application Development**: Provides support for building web applications using the MVC (Model-View-Controller) architecture|**Standalone Applications**: Simplifies the deployment of applications as standalone JAR files|

**Spring provides** a powerful framework for building enterprise applications, while
**Spring Boot** simplifies and accelerates the development process, especially for
microservices and modern cloud-based applications. Transitioning from servlets to
Spring enhances code maintainability, and Spring Boot further streamlines this by
offering rapid development and deployment capabilities.

[🚀back to top](#top)

## DI Using Spring Boot

|Inversion of Control (IoC)|Dependency Injection (DI)|
|---|---|
|**Inversion of Control (IoC)** is a design principle where the control of object creation and management is transferred from the application code to a framework or container, allowing developers to focus on business logic rather than dependency management|**Dependency Injection (DI)** is a specific implementation of IoC that provides an object's dependencies from an external source, rather than having the object create them internally. This promotes loose coupling, making code more modular, testable, and maintainable. |
|**DI Using Spring Boot**|######|
|Annotate the Alien class with `@Component` to let Spring manage it as a **bean**| use Spring’s `ApplicationContext` to get the **bean**|

[🚀back to top](#top)

## Spring

- Spring bean xml config: Spring Framework provides three main methods to create and manage objects within the application context(`ApplicationContext`)
  1. XML Configuration          - `resources\spring.xml`  - `ClassPathXmlApplicationContext`
  2. Java-Based Configuration   - ``AppConfig.java`       - `AnnotationConfigApplicationContext`
  3. Annotations

### XML-config configuration

- Object creation
  - `ApplicationContext` is the central interface to the **Spring IoC container**
  - When the ApplicationContext is **instantiated**, it **automatically** reads the XML configuration file, creates the container, and instantiates all the beans defined in it
  - Every time a **bean is created**, the Spring container calls the constructor of the corresponding class, initializing the object
- Bean Scopes:
  - **Singleton (Default Scope)**:
    - In the Singleton scope, only one instance of the bean is created, even if there are multiple references to it
    - Every time we retrieve the bean from the Spring container, we will get the same instance
  - **Prototype**
    - In the Prototype scope, a new object is created each time when we call the `getBean()` method
    - `<bean id="alien1" class="com.telusko.Alien" scope="Prototype"></bean>`
    - Each reference will point to a distinct instance of the bean
  - **Request** (for Spring Web)
    - In the Request scope, a new bean instance is created for every HTTP request. This scope is available in web applications
  - **Session** (for Spring Web)
    - In the Session scope, a new bean instance is created for every HTTP session. This scope is specific to web applications
- Setter injection
  - `property` in 'Spring.xml'  <--- `<bean id="alien1" class="com.telusko.Alien" ><property name="age" value="21"> </property></bean>`
  - The setter method setAge(int age) is called, and the value 21 is passed as an argument  <---  `public void setAge(int age) {  System.out.println("Setter called");  this.age = age; }`
- Ref attribute
  -  the ref attribute is used in the `<property>` tag to assign reference-type values: `<property name="lap" ref="lap1"></property> `
- Constructor injection
  - inject values or dependencies into a bean during its creation
- **Interface**: loose coupling between components
  - An interface defines a set of methods that implementing classes must provide
  - Different classes can implement the same interface
  - Spring can inject different implementations of the same interface based on the configuration
- Autowiring
  - a mechanism used by Spring to inject dependencies into beans automatically, allows Spring to automatically inject dependencies by analyzing the bean's name or type, without requiring explicit ref properties in the XML configuration
  - manually specifying references using the ref attribute in XML
    - **byName**: Autowires the bean by matching the property name with the bean id  -->  `<bean id="alien1" class="com.telusko.Alien" autowire="byName">`
    - **byType**: Autowires the bean by matching the property type with the bean type   -->  `<bean id="alien1" class="com.telusko.Alien" autowire="byType">`
    - **constructor**: Autowires the bean via constructor injection   -->
    - **autodetect**: Tries constructor first, then falls back to byType
- Primary bean
  - Spring allows marking one of the beans as primary: `<bean id="comp" class="com.telusko.Laptop" primary="true"></bean>`
  -  primary bean is injected automatically unless we explicitly specify a different bean using the ref attribute in the XML configuration
- Lazy init bean(Lazy loading, or lazy initialization)
  - By default, when the Spring container is initialized, all beans are created(container will create and manage all beans when the application context is loaded)
  - `<bean id="comp1" class="com.telusko.Desktop" lazy-init="true"></bean>`
  - `Desktop obj = (Desktop) context.getBean("com");
- getBean() by Type:
  - `getBean(String id)`                  -->  Returns an object that requires type-casting
    - `Alien obj1 = (Alien) context.getBean("alien1");`
  - `getBean(String id, Class<T> type)`   --> Returns an object of the specified type
    - `Alien obj1 = context.getBean("alien1", Alien.class);`
  - `getBean(Class<T> type)`              -->  Retrieves a bean by class type, but works only if there is a single bean of that type in the container
    - `Alien obj1 = context.getBean(Alien.class); `
- inner Bean
  - **inner beans** are beans defined inside another bean
  - generally used when the object is private to the outer bean and is not reused anywhere else in the application context
  - Key Features of Inner Beans
    -  **Scoped within the outer bean**: The inner bean is available only to the outer bean and can't be accessed or injected into any other beans
    -  **No need for an id**: While defining the inner bean, the id is not mandatory as it cannot be accessed outside the outer bean
    -  **Lifecycle**: The inner bean will be created and destroyed along with the outer bean. It will have the same lifecycle as the outer bean

[🚀back to top](#top)

### Java-based configuration

-  Bean Name
   - Default Bean Name  -  `@Bean`
   - Custom Bean Name   -  `@Bean(name = {"com2", "desktop1", "beast"})`
- Scope
  - **Singleton**: (Default) Only one instance of the bean is created and **shared** across the application
  - **Prototype**: A new instance of the bean is created **every** time it is requested  - `@Scope("prototype") `
- Autowire(`@Autowired`)
  - **Field-Level Autowiring**
    - `@Autowired` is placed directly on the field
    - Spring will automatically inject the appropriate bean by matching the type of the field with the bean
  - **Setter-Based Autowiring**
    - `@Autowired` is placed on the setter method
    - Spring calls the setter method to inject the dependency
  -  **Constructor-Based Autowiring**
     - `@Autowired` is placed directly on the Constructor
     - Spring automatically injects the necessary dependencies into the constructor.
- Primary and Qualifier
  - Autowiring with `@Qualifier`
  - Autowiring with `@Primary`

[🚀back to top](#top)

#### Component Stereotype Annotations:

- specialized annotations that define and manage Spring Beans in the application context
  - `@Component`
  - `@Service`
  - `@Repository`
  - `@Controller`
  - `@ComponentScan` with `@Configuration`

|type|#|
|---|---|
|`@Component`|○ General-purpose annotation to mark a class as a Spring-managed component<br>○ Automatically registers the class as a bean when component scanning is enabled|
|`@Service`|○ Specialization of `@Component` for the service layer<br> ○ Indicates a class containing business logic|
|`@Repository`|○ Specialization of @Component for the data access layer<br>○ Indicates a class interacting with the database|
| `@Controller`|○ Specialization of @Component for the presentation layer.<br>○ Handles HTTP requests in a Spring MVC application. |
|`@ComponentScan` with `@Configuration`||
|`@ComponentScan`|○ Specifies which packages Spring should scan for components, services, repositories, and controllers. <br>○ Detects and registers classes annotated with `@Component`, `@Service`,
`@Repository`, and `@Controller`|
|`@ComponentScan` with `@Configuration`|Often used alongside `@Configuration` to specify the base packages for scanning<br>`@Configuration` <br>`@ComponentScan("com.telusko")` |

#### Autowire field, constructor, Setter

|type|#|Pros|Cons|Use case|
|---|---|---|---|---|
| Field-Level Autowiring|Spring will automatically inject the appropriate bean by matching the type of the field with the bean|Easy to use and clean code| Less testable since the field is private, and you cannot pass dependencies through the constructor easily for testing| Quick injection where testing flexibility is not a concern|
| Setter-Based Autowiring|Spring calls the setter method to inject the dependency|More flexibility and better for testing (you can inject mocks/stubs later)|Slightly more verbose than field injection|When you need to perform additional logic before setting the dependency or if you want to make the dependency optional|
|Constructor-Based Autowiring|Spring automatically injects the necessary dependencies into the constructor|○ Enforces dependency injection at the time of object creation, making the object immutable<br>○ Makes the class easier to test by passing mock objects in the constructor<br>○ In newer versions of Spring, @Autowired can be omitted if the class has a single constructor|Slightly more code to write, but it is the preferred method in many cases| When you want to ensure immutability and the dependency is mandatory|

### Primary and  Qualifier

- `@Qualifier`: Used to resolve ambiguity when multiple beans of the same type exist
- `@Primary`:  for Default Bean Injection


|Autowiring type|#|
|---|---|
|Field-Level Autowiring|The simplest, but can be harder to test due to private fields|
|Setter-Based Autowiring|More flexible and allows optional dependencies or pre-injection logic|
|Constructor-Based Autowiring|The most robust and preferred method for mandatory dependencies, enforcing immutability|
|Autowiring with @Qualifier|Used when multiple beans of the same type exist, to explicitly specify which one to inject|
|Autowiring with @Primary|Used to mark one bean as the default if multiple beans of the same type are present|

### Scope and Value Annotations

- `@Scope`: specifies the lifecycle and scope of a bean in a Spring application
  - prototype:  creates a new instance of the bean every time it is requested
  - singleton (default):
  - request:
  - session:
  - application:
- `@Value`: Used to inject a specific value into a field, method parameter, or constructor. It can be used to set default values, read values from property files, or inject constant values
  - can inject literals, expressions, or property values

[🚀back to top](#top)

## Spring boot

Spring Boot is an opinionated framework that simplifies the development with Spring by providing defaults and reducing configuration efforts.

- **Simplified Configuration**: It auto-configures Spring applications based on the dependencies present on the classpath
- **Embedded Servers**: It includes embedded servers like Tomcat, making it easy to run applications without needing to deploy to an external server.
- **Production-Ready Features**: It provides production-ready features such as metrics, health checks and externalize configuration.
- **Spring Boot Starter Projects**: It creates stand-alone Spring Application that can be started using Java-jar
- **`@SpringBootApplication`**: effectively perform
  - Declaring configuration files   <---  `@Configuration`
  - Automatic configuration   <---  `@EnableAutoConfiguration`
  - Component scanning        <---  `@ComponentScan`

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MySpringBootApplication {
  public static void main(String[] args) {
    SpringApplication.run(MySpringBootApplication.class, args);
  }
}
````

### Annotations in SpringBoot

|Key Annotations|#|
|---|---|
|`@Component`| marks a Java class as a Springmanaged component, allowing Spring to auto-detect and register the bean through classpath scanning|
|`@Value`|inject values directly from properties files or environment variables into Spring-managed beans. It reduces the need for manual configuration in XML or Java code|
|`@Autowired`|dependency injection in Spring. It tells Spring to automatically inject the required beans into the class's fields, constructor, or methods|
|`@Qualifier`|disambiguating which bean should be injected when there are multiple beans of the same type|
|`@Primary`| to specify which bean should be given preference when multiple beans of the same type exist. If no `@Qualifier` is provided, Spring will inject the bean annotated with `@Primar`y|
|`@Bean`| indicates that a method will return a Spring bean to be managed by the Spring container|

### Different Layers

Spring Boot applications are built on the **MVC (Model-View-Controller)** architectural pattern

```mermaid
flowchart LR
    Client((Client))

    subgraph Server
        direction TB

        Controller[Controller]
        Service[Service]
        Repository[Repository]

        Controller --> Service
        Service --> Repository

        Service --> Controller
        Repository --> Service
    end

    Database[(Database)]

    Client --> Controller
    Controller --> Client

    Repository --> Database
    Database --> Repository

    style Client fill:#b7e3b1,stroke:#333
    style Database fill:#b7e3b1,stroke:#333
    style Controller fill:#e9c6c6,stroke:#333
    style Service fill:#e9c6c6,stroke:#333
    style Repository fill:#e9c6c6,stroke:#333
    style Server fill:#999999,stroke:#333
```

|Layer|Annotation||
|---|---|---|
|Controller|`@RestController` or `@Controller`|- accepts incoming HTTP requests, processes the data, and returns the response to the client <br />- handling user interactions and delegating the necessary business logic to the Service Layer|
|Service|`@Service`|- contains the business logic of the application<br /> - performs the necessary processing of the data received from the Controller Layer and often interacts with the Repository Layer to retrieve or store data in the database<br /> -  also responsible for applying validation, calculations, and complex operations before returning the processed data back to the controller|
|Repository<br />(Data Access Object layer)|`@Repository`|- responsible for interacting with the database <br /> -  contains methods that perform CRUD (Create, Read, Update, Delete) operations on the data<br /> -  decoupled from the business logic that allows for easier testing and maintenance of the codebase |

[🚀back to top](#top)

###  Service Class

-  `**@Service**` annotation is used to denote a class as a service provider, that allows Spring to detect and manage it as a bean in the application context
-  Service Class is responsible for
   -  Containing the business logic of the application
   -  Processing and handling data
   -  Acting as an intermediary between the Controller and Repository layer

```java
//LaptopService.class
package com.telusko.app.service;

@Service
public class LaptopService {
  public void add(Laptop laptop) {
    System.out.println("method called");
  }
  public boolean isGoodForProg(Laptop lap) {
    return true;
  }
}
//SpringBootDemoApplication.class
package com.telusko.app;

@SpringBootApplication
public class SpringBootDemoApplication {
    public static void main(String[] args) {
      ApplicationContext context = SpringApplication.run(SpringBootDemoApplication.class, args);
      LaptopService service = context.getBean(LaptopService.class);
      Laptop laptop = context.getBean(Laptop.class);
      service.add(laptop);
    }
}
```

[🚀back to top](#top)

### Repository Layer

-  responsible for interacting with the database in a Spring Boot application
-  abstracts all the data-related operations such as saving, fetching, updating, and deleting records from the database

```java
//LaptopRepository.java
package com.telusko.app.repo;
@Repository
public class LaptopRepository {
  public void save(Laptop lap) {
    // simulates saving a Laptop object to the database by printing a message
    System.out.println("Saved in Database..");
  }
}
//LaptopService.java
package com.telusko.app.service;

@Service
public class LaptopService {
  @Autowired
  private LaptopRepository repo;

  public void add(Laptop laptop) {
    repo.save(laptop);
  }
  public boolean isGoodForProg(Laptop lap) {
    return true;
  }
}
//SpringBootDemoApplication.class
package com.telusko.app;

@SpringBootApplication
public class SpringBootDemoApplication {
    public static void main(String[] args) {
      ApplicationContext context = SpringApplication.run(SpringBootDemoApplication.class, args);
      LaptopService service = context.getBean(LaptopService.class);
      Laptop laptop = context.getBean(Laptop.class);
      service.add(laptop);
    }
}
```

[🚀back to top](#top)

## Spring JDBC

### Spring JDBC Introduction

- Spring JDBC simplifies the use of JDBC **(Java Database Connectivity**) by providing an abstraction through the JDBC Template class
- **Template** in Spring JDBC simplifies the process of working with databases by reducing boilerplate code
  - **Connection with database**: It manages connection to the database using a DataSource
  - **Query Execution**: SQL queries can be executed directly using provided methods (queryForObject, query, update, etc.)
  - **Output Retrieval**: Retrieve results from the query in the form of objects, lists, or directly as primitive data types
- **Datasource** in Spring JDBC
  - DataSource is used by Spring JDBC to provide a **connection** to the database. It acts as a factory for Connection objects
  - Spring can manage the DataSource using **connection pooling**, improving the application's performance by reusing connections
- In-Memory Database (H2)
  - Spring Boot provides **built-in** support for the H2 database, which is an inmemory database
  - By default in H2, the data is stored temporarily in memory, and it is lost when the application is stopped or restarted
  - H2 is ideal for development and testing environments where persistent storage is not required

### JdbcTemplate

- JdbcTemplate is the core component that simplifies the interaction with the database in a Spring-based application. It provides various methods for executing SQL operations like **insert, update, delete, and retrieving** data
  -  update() method:  to execute **insert**, **delete**, and **update** queries in the database. It accepts two parameters:
    - SQL Query: The SQL statement to execute
    - Values: The values to pass into the SQL query

```java
package com.telusko.SpringJDBCEx.repo;
@Repository
public class StudentRepo {
    private JdbcTemplate jdbc;
    public JdbcTemplate getJdbc() {
        return jdbc;
    }
    // injected into the StudentRepo class using Spring’s @Autowired annotation
    @Autowired
    public void setJdbc(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }
    // Save method using JdbcTemplate
    public void save(Student s) {
      // SQL INSERT query
      String sql = "INSERT INTO student (rollno, name, marks) VALUES (?, ?, ?)";
      // inserts the data into the database and returns the number of rows affected
      int rows = jdbc.update(sql, s.getRollNo(), s.getName(), s.getMarks());
      System.out.println(rows + " row’s affected.");
  }
  // Method to retrieve all students
  public List<Student> findAll() {
    List<Student> students = new ArrayList<>();
    return students;
  }
}
```

[🚀back to top](#top)

### Schema and Data Files

- **Schema and Data Files**: define the schema and seed data for the database using SQL files that Spring Boot automatically detects and executes during application startup
  - need put in 'src/main/resources'
- use **custom Schema and Data Files names** like 'my_custom_schema.sql': need set up in 'application.properties'(the Spring Boot configuration)

```sql
-- src/main/resources/schema.sql
CREATE TABLE student (
  rollno INT PRIMARY KEY,
  name VARCHAR(50),
  marks INT
);
-- src/main/resources/data.sql
INSERT INTO student (rollno, name, marks) VALUES (101, 'Kiran', 79);
INSERT INTO student (rollno, name, marks) VALUES (102, 'Harsh', 68);
INSERT INTO student (rollno, name, marks) VALUES (103, 'Sushil', 82);
-- application.properties
spring.sql.init.schema-locations=classpath:my_custom_schema.sql
spring.sql.init.data-locations=classpath:my_custom_data.sql
```

[🚀back to top](#top)

### RowMapper

- a functional **interface** in Spring JDBC used to map rows of the ResultSet to objects
  - simplifies the handling of **`SELECT` queries**, allowing data from the database to be seamlessly converted into objects
  - provides the method mapRow() that needs to be implemented to map each row
- `mapRow(ResultSet rs, int rowNum)`:
  - `ResultSet rs`: The result of the SQL query containing the data
  - `int rowNum`: The current row number in the ResultSet
  - returns a **Java object** representing the current row, populated with data from the `ResultSet`
- `jdbcTemplate.query(SQL-Query, RowMapper)`: to perform SELECT operations in Spring JDBC
  - `SQL Query`: The SQL query that need to be executed.
  - `RowMapper`: The object responsible for mapping each row of the ResultSet to a Java object

```java
// StudentRepo.java
package com.telusko.SpringJDBCEx.repo;
@Repository
public class StudentRepo {
    private JdbcTemplate jdbc;
    @Autowired
    public void setJdbc(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }
    public void save(Student s) {
        String sql = "INSERT INTO student(rollno, name, marks) VALUES(?, ?, ?)";
        int rows = jdbc.update(sql, s.getRollNo(), s.getName(), s.getMarks());
        System.out.println(rows + " rows affected");
    }
    // Find all students (using lambda expression)
    public List<Student> findAll() {
        String sql = "SELECT * FROM student";
        RowMapper<Student> mapper = (rs, rowNum) -> {
            Student s = new Student();
            s.setRollNo(rs.getInt("rollno"));
            s.setName(rs.getString("name"));
            s.setMarks(rs.getInt("marks"));
            return s;
        };
        return jdbc.query(sql, mapper);
    }

    // Find all students (without lambda expression)
    /*
    public List<Student> findAll() {
        String sql = "SELECT * FROM student";
        RowMapper<Student> mapper = new RowMapper<Student>() {
           @Override
            public Student mapRow(ResultSet rs, int rowNum) throws SQLException {
                Student s = new Student();
                s.setRollNo(rs.getInt("rollno"));
                s.setName(rs.getString("name"));
                s.setMarks(rs.getInt("marks"));
                return s;
            }
        };
        return jdbc.query(sql, mapper);
    }    */
}
```

[🚀back to top](#top)

### Spring JDBC Postgres

- PostgreSQL is an open-source, powerful, and highly extensible relational database management system (RDBMS).
  - It supports SQL (Structured Query Language) for querying and interacting with the database and is known for its reliability, robustness, and performance
  - In addition to using H2 for in-memory database operations
- Steps to Use PostgreSQL
  1. Add PostgreSQL Dependency in the pom.xml
  2. Configure PostgreSQL in 'application.properties'
     1. default port for PostgreSQL is `5432`

```xml
<!-- pom.xml  -->
<dependency>
  <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
  <scope>runtime</scope>
</dependency>
```

```shell
# Application.properties
# PostgreSQL database connection URL
spring.datasource.url=jdbc:postgresql://localhost:5432/telusko
# Database username
spring.datasource.username=postgres
# Database password
spring.datasource.password=root
# PostgreSQL JDBC Driver
spring.datasource.driver-class-name=org.postgresql.Driver
```

[🚀back to top](#top)

## Spring Boot Web

### Web App

- Archive
  - **.jar (Java ARchive)**: A package of Java classes, libraries, and metadata bundled together for use in applications
  - **.war (Web Application Archive)**: A specialized archive format for web applications that includes servlets, JSP files, and resources
- **Tomcat Server**:
  - Standalone Tomcat: Requires manual deployment of `.war` files in the webapps directory
  - Embedded Tomcat: Integrated into your application via Maven dependencies, making it easier to manage
- **Java Servlet API**: Provides the standard interface for building servlets that handle HTTP requests and responses
- Running an Embedded Tomcat Server
  -


[🚀back to top](#top)

## REST using Spring Boot

```
Traditional                                  |      REST
---------------------------------------------|------------------------------------------------------
Client Request → Server → JSP Page Response  |  Client Request → Server → JSON Data Response
Traditional URL (verb-based)                 |  REST URL (noun-based)
state                                        |  Statelessness
```

### Working with Postman

### Rest Controller - @RestController

- **@RestController** is a special annotation in Spring that combines two other annotations:
  - `@Controller` - Marks the class as a web controller, capable of handling HTTP requests
  - `@ResponseBody` - Tells Spring to convert the return value directly to JSON/XML response
- The key difference between a regular` @Controller` and a `@RestController` is:
  - Regular controllers typically return view names (like JSP pages)
  - **REST controllers return data objects** directly, which Spring automatically converts to JSON
- Creating the REST Controller
  - Create a new class called `JobRestController` in the **controller package**
  - Annotate it with `@RestController`
  - Inject the JobService using `@Autowired`
  - Create a method called `getAllJobs()` that returns a list of job posts
  - Annotate the method with `@GetMapping("jobPosts")`

```java
package com.telusko.springbootrest.controller;
import java.util.List;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import com.telusko.springbootrest.model.JobPost;
import com.telusko.springbootrest.service.JobService;

@RestController
public class JobRestController {
	@Autowired
	private JobService service;
	@GetMapping("jobPosts")
	public List<JobPost> getAllJobs() {
		return service.getAllJobs();
	}
}
```

[🚀back to top](#top)

### CRUD - @GetMapping, @PutMapping, @DeleteMapping, @PathVariable

-  to fetch just one specific job post by its ID

||#|
|---|---|
|`@GetMapping`|`@GetMapping("jobPosts")`<br>`@GetMapping("jobPosts/{postId}")`|
|`@PutMapping`|`@PutMapping("jobPosts")`|
|`@DeleteMapping`|`@DeleteMapping("jobPost/{postId}")`|
|`@PathVariable`|`public String deleteJob(@PathVariable int postId)`|
|`@RequestBody`|`public JobPost updateJobs(@RequestBody JobPost jobPost)`|

```java
    @GetMapping("jobPosts")
    public List<JobPost> getAllJobs() {
        return service.getAllJobs();
    }

    @GetMapping("jobPosts/{postId}")
    public JobPost getJob(@PathVariable("postId") int postId) {
        return service.getJob(postId);
    }

    @PutMapping("jobPosts")
    public JobPost updateJobs(@RequestBody JobPost jobPost) {
        service.updateJob(jobPost);
        return service.getJob(jobPost.getPostId());
    }

    @DeleteMapping("jobPost/{postId}")
    public String deleteJob(@PathVariable int postId) {
        service.deleteJob(postId);
        return "Deleted";
    }
```

[🚀back to top](#top)

### Content Negotiation

- Content negotiation allows clients and servers to communicate in different formats like
JSON or XML based on what they prefer or support
- By default, Spring Boot returns data in **JSON** format
- request XML format instead
  -

[🚀back to top](#top)

## Spring Data JPA

- ORM (Object-Relational Mapping):
  - to map objects in object-oriented programming languages to relational databases
  - Key ORM Tools: Hibernate, TopLink, EclipseLink
- Spring Data JPA integrates with Spring Framework and provides a consistent programming model for interacting with databases using **Java Persistence API (JPA)**
  - It standardizes the mapping of objects to relational databases and provides a
common interface for ORM tools like Hibernate
  - Spring Data JPA further simplifies working with Hibernate and Spring ORM
by abstracting and automating database operations
  - **Simplified Data Access**: It abstracts common database operations, eliminating the need to write complex SQL queries or implement repetitive boilerplate code for basic CRUD operations.
  - **Repository Pattern**: It follows the Repository pattern, providing an interfacebased approach where we can define interfaces for data operations, and Spring Data JPA automatically generates the necessary implementation at runtime.
  - **Automatic Query Generation**: By following simple naming conventions in repository method names (e.g., findByName), Spring Data JPA can automatically generate and execute SQL queries without the need for explicit JPQL.
  - **Pagination and Sorting**: Spring Data JPA supports pagination and sorting, enabling efficient handling of large datasets by slicing results into pages and sorting them based on defined criteria.
  - **Custom Queries**: In cases where automatic query generation is not enough, we can still define custom JPQL, and native SQL queries, or use the @Query annotation directly on repository methods.
  - **Integration with Spring Boot**: When used with Spring Boot, Spring Data JPA can automatically configure itself based on the application’s properties, making setup quick and easy.
  - **Support for Various Databases**: Spring Data JPA works with a wide variety of databases, including relational databases like MySQL, PostgreSQL, Oracle, etc., through JPA-compliant ORM frameworks such as Hibernate.

```
├── 📂src/
│     ├── 📂main/
│     │    ├──  📂java\com\study5jpa\demo/
│     │    │      ├── 📂controller
│     │    │      │    └── 📄JobRestController.java
│     │    │      ├── 📂model
│     │    │      │    └── 📄JobPost.java
│     │    │      ├── 📂repo
│     │    │      │    └── 📄JobRepo.java
│     │    │      └── 📂service
│     │    │           └── 📄JobService.java
│     │    └── 📄DemoApplication.java
│     └── 📂resources/
│          └── 📄application.properties
├── 📄pom.xml
```

### Table and Entity

- add database in 'pom.xml'
- Create a repository interface that extends **`JpaRepository` interface**
  - this interface automatically provides methods like `save()`, `findAll()`, `findById()`, `deleteById()`, etc
- Definition **Entity** by using
  - `@Entity`  <---  this class is linked to a database table
  - `@Id`  <--- primary key
  - `@Data`
  - `@NoArgsConstructor`/`@AllArgsConstructor`
- Database Configuration:
  - 'resources/application.properties'
  -  the connection to the database so that Spring Data JPA can automatically create and manage tables, and perform operations

|annotation|#|
|---|---|
|`@Entity`| Specifies that the class is an entity mapped to a database table|
|`@Id`| Identifies the primary key of the entity, which in this case is the postId field|
|`@Data`| Generates `getters`, `setters`, `equals()`, `hashCode()`, `toString()`, and other methods automatically|
|`@NoArgsConstructor`/`@AllArgsConstructor`| Provide a default constructor and an all-arguments constructor, simplifying object creation and injectio|

```xml
<dependency>
			<groupId>org.postgresql</groupId>
			<artifactId>postgresql</artifactId>
			<scope>runtime</scope>
</dependency>
```

```shell
spring.datasource.url=jdbc:postgresql://localhost:5432/telusko
spring.datasource.username=postgres
spring.datasource.password=root
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Search By Keyword

[🚀back to top](#top)

> references
- [Build and run your first Spring Boot app in Visual Studio Code](https://code.visualstudio.com/learn/java-spring-boot/1-build-and-run)
- https://github.com/navinreddy20/spring6-course
