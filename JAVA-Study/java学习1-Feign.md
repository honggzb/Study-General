
[Feign-the Declarative Web Service Client for Microservices](#top)

- [Introduction](#introduction)
- [Feign Implementation with Spring Boot](#feign-implementation-with-spring-boot)
  - [Add Dependencies in pom.xml](#add-dependencies-in-pomxml)
  - [Enable Eureka Server in the Application](#enable-eureka-server-in-the-application)
  - [Configure application.properties or application.yml](#configure-applicationproperties-or-applicationyml)
- [Feign Client Interface](#feign-client-interface)
  - [Add Dependencies](#add-dependencies)
  - [Enable Feign Clients -@EnableFeignClients](#enable-feign-clients--enablefeignclients)
  - [Define the Feign Client Interface](#define-the-feign-client-interface)
  - [Model Class \& REST Controller](#model-class--rest-controller)
  - [Configure Application Properties](#configure-application-properties)

--------------------------------------------------------------------------------------

## Introduction

- Feign是一个声明式的伪Http 客户端，它采用基于接口的注解方式，将HTTP请求模板化，通过简单的接口和注解定义HTTP请求
- **Declarative** REST Client: Allows defining REST endpoints using annotated interfaces, Feign通过定义接口和注解来声明需要调用的HTTP服务，让调用远程服务就像调用本地方法一样简单
- **Integration with Ribbon**: Provides client-side load balancing when used with Spring Cloud
- **Simplified HTTP Communication**: Reduces boilerplate code for making HTTP requests
- **支持多种注解**：Feign支持Feign注解和JAX-RS注解，同时也支持Spring MVC标准注解。
- Support for **Hystrix**: Provides resilience via circuit breakers
- **Customizable Encoder/Decoder**: Easily handles serialization and deserialization of requests and responses
- **Integration with Spring Boot**: Works with Spring Boot properties for configuration and integrates with Spring’s ecosystem
- 主要功能
  - 服务调用：Feign使得微服务之间的HTTP调用变得更加简单和方便，通过定义Feign客户端接口，可以像调用本地方法一样调用远程服务
  - 负载均衡：Feign与Ribbon结合使用，可以实现客户端负载均衡，提高系统的可用性和伸缩性
  - 服务发现：Feign可以与服务发现组件（如Eureka ）结合使用，自动发现服务实例并进行调用
  - 熔断降级：Feign可以与Hystrix结合使用，实现熔断降级机制，提高系统的容错能力

| Feign | OpenFeign |
|---|---|
| Feign 是 Spring Cloud 组件中的一个轻量级 RESTful HTTP 服务客户端。<br><br>Feign 内置了 Ribbon，用来做客户端负载均衡，去调用服务注册中心的服务。<br><br>Feign 的使用方式是：使用 Feign 的注解定义接口，调用这个接口，就可以调用服务注册中心的服务。 | OpenFeign 是 Spring Cloud 在 Feign 的基础上支持了 Spring MVC 的注解，如 `@RequestMapping` 等。<br><br>OpenFeign 的 `@FeignClient` 可以解析 Spring MVC 的 `@RequestMapping` 注解下的接口，并通过动态代理的方式产生实现类，实现类中做负载均衡并调用其他服务。 |
| **Maven Dependency** | **Maven Dependency** |
| <pre lang="xml">&lt;dependency&gt;<br>    &lt;groupId&gt;org.springframework.cloud&lt;/groupId&gt;<br>    &lt;artifactId&gt;spring-cloud-starter-feign&lt;/artifactId&gt;<br>&lt;/dependency&gt;</pre> | <pre lang="xml">&lt;dependency&gt;<br>    &lt;groupId&gt;org.springframework.cloud&lt;/groupId&gt;<br>    &lt;artifactId&gt;spring-cloud-starter-openfeign&lt;/artifactId&gt;<br>&lt;/dependency&gt;</pre> |

## Feign Implementation with Spring Boot

- ‌加依赖‌：引入 spring-cloud-starter-openfeign
- ‌开启功能‌：启动类加 `@EnableFeignClients`
- ‌定义接口‌：写一个接口，加 `@FeignClient(name = "服务名")`，方法上用 `@GetMapping`、`@PostMapping` 等 Spring MVC 注解声明请求
- ‌注入调用‌：在业务代码里注入接口，直接调方法。‌

### Add Dependencies in pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
 <modelVersion>4.0.0</modelVersion>
 <parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.4.0</version>
  <relativePath/> <!-- lookup parent from repository -->
 </parent>
 <groupId>com.ucgorai</groupId>
 <artifactId>feign-eureka-server</artifactId>
 <version>0.0.1-SNAPSHOT</version>
 <name>feign-eureka-server</name>
 <description>Demo project for Spring Boot</description>
 <properties>
  <java.version>21</java.version>
  <spring-cloud.version>2024.0.0-RC1</spring-cloud.version>
 </properties>
 <dependencies>
  <dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-web</artifactId>
  </dependency> 
  <!-- spring-cloud-starter-openfeigh依赖 -->
  <dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
  </dependency>

  <dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-test</artifactId>
   <scope>test</scope>
  </dependency>
 </dependencies>
 <dependencyManagement>
  <dependencies>
   <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-dependencies</artifactId>
    <version>${spring-cloud.version}</version>
    <type>pom</type>
    <scope>import</scope>
   </dependency>
  </dependencies>
 </dependencyManagement>

 <build>
  <plugins>
   <plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
   </plugin>
  </plugins>
 </build>
 <repositories>
  <repository>
   <id>spring-milestones</id>
   <name>Spring Milestones</name>
   <url>https://repo.spring.io/milestone</url>
   <snapshots>
    <enabled>false</enabled>
   </snapshots>
  </repository>
 </repositories>
</project>
```

### Enable Eureka Server in the Application

- Add the `@EnableEurekaServer` annotation to your main application class

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@EnableEurekaServer
@SpringBootApplication
public class FeignEurekaServerApplication {
 public static void main(String[] args) {
  SpringApplication.run(FeignEurekaServerApplication.class, args);
 }
}
```

### Configure application.properties or application.yml

- `src/main/resources/application.properties` or `application.yml`

```yml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false  # The server does not register itself
    fetch-registry: false        # The server does not query the registry
  server:
    enable-self-preservation: false  # Optional: Disable self-preservation during testing
spring:
  application:
    name: feign-eureka-server  # Logical name of the service (appears in Eureka)
```

[🚀back to top](#top)

## Feign Client Interface

- use the `@RequestLine` annotation to specify the HTTP verb and a path part as an argument
- `@Param` annotation
- use the `Feign.builder()` to configure interface-based client
- NoteL Feign clients can be used to consume **text-based HTTP APIs only**, which means that they cannot handle binary data, e.g., file uploads or downloads
- Feign supports various plugins such as JSON/XML encoders and decoders or an underlying HTTP client for making the requests

### Add Dependencies

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
 <modelVersion>4.0.0</modelVersion>
 <parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.4.0</version>
  <relativePath/> <!-- lookup parent from repository -->
 </parent>
 <groupId>com.ucgorai</groupId>
 <artifactId>client-service</artifactId>
 <version>0.0.1-SNAPSHOT</version>
 <name>client-service</name>
 <description>Demo project for Spring Boot</description>
 <properties>
  <java.version>21</java.version>
  <spring-cloud.version>2024.0.0-RC1</spring-cloud.version>
 </properties>
 <dependencies>
  <dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  <dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
  </dependency>
  <!-- spring-cloud-starter-openfeigh依赖 -->
  <dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-openfeign</artifactId>
  </dependency>

  <dependency>
   <groupId>org.projectlombok</groupId>
   <artifactId>lombok</artifactId>
   <optional>true</optional>
  </dependency>

  <dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-test</artifactId>
   <scope>test</scope>
  </dependency>
 </dependencies>
 <dependencyManagement>
  <dependencies>
   <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-dependencies</artifactId>
    <version>${spring-cloud.version}</version>
    <type>pom</type>
    <scope>import</scope>
   </dependency>
  </dependencies>
 </dependencyManagement>

 <build>
  <plugins>
   <plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
   </plugin>
  </plugins>
 </build>
 <repositories>
  <repository>
   <id>spring-milestones</id>
   <name>Spring Milestones</name>
   <url>https://repo.spring.io/milestone</url>
   <snapshots>
    <enabled>false</enabled>
   </snapshots>
  </repository>
 </repositories>

</project>
```

[🚀back to top](#top)

### Enable Feign Clients -@EnableFeignClients

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.openfeign.EnableFeignClients;

@SpringBootApplication
@EnableEurekaClient //如果你正在使用Eureka作为你注册中心
@EnableFeignClients          //启动Fegin功能
public class ClientServiceApplication {
 public static void main(String[] args) {
  SpringApplication.run(ClientServiceApplication.class, args);
 }
}
```

[🚀back to top](#top)

### Define the Feign Client Interface
- Create a Feign client interface to communicate with the desired service. Use Spring annotations like `@GetMapping`, `@PostMapping`
- 创建Fegin接口并通过注解指定所需调用的远程微服务

```java
import com.ucgorai.model.User;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;

//定义了一个名为UserServiceClient的Feign客户端，该客户端会调用名为"user-service"的服务
@FeignClient("USER-SERVICE")
public interface UserService {
    @GetMapping("/getuser")
    User getUser();
    // or 定义了一个getUser方法，该方法通过GET请求调用/user/{id}接口
    @RequestMapping(method = RequestMethod.GET, value = "/user/{id}")
    User getUser(@PathVariable("id") long id);
}
```

- use the `@RequestLine` annotation to specify the HTTP verb and a path part as an argument

```java
public interface BookClient {
    @RequestLine("GET /{isbn}")
    BookResource findByIsbn(@Param("isbn") String isbn);
    @RequestLine("GET")
    List<BookResource> findAll();
    @RequestLine("POST")
    @Headers("Content-Type: application/json")
    void create(Book book);
}

BookClient bookClient = Feign.builder()
  .client(new OkHttpClient())
  .encoder(new GsonEncoder())
  .decoder(new GsonDecoder())
  .logger(new Slf4jLogger(BookClient.class))
  .logLevel(Logger.Level.FULL)
  .target(BookClient.class, "http://localhost:8081/api/books");
```

### Model Class & REST Controller

```java
//
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class User {
    private int Id;
    private String name;
    private int age;
}
//  只需要像普通Spring Bean一样注入UserServiceClient
import com.ucgorai.service.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.env.Environment;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
@RestController
public class ClientController {
    @Autowired
    private UserService userService;
    @Autowired
    private Environment environment;
    @GetMapping("/get-rank-by-user-id")
    public String getUserRankById () {
        return userService.getUser().getName();
    }
}
```

### Configure Application Properties

```
feign.client.config.default.connectTimeout=5000
feign.client.config.default.readTimeout=5000
```

[🚀back to top](#top)

> reference
- [Understanding Feign: The Declarative Web Service Client for Microservices](https://medium.com/@ucgorai/understanding-feign-the-declarative-web-service-client-for-microservices-7800d9d1e4d2)
- https://github.com/goraistudies/springboot-microservice/
