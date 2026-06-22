# Service Registry - Eureka Server

## Overview
Service Registry is a Spring Boot application that acts as a centralized service discovery server using Netflix Eureka. It enables microservices to register themselves and discover other services dynamically without requiring hardcoded URLs.

This project is a core component of the FleetHub Microservices Architecture, allowing seamless communication between services such as ConsumerFleetHub and FleetHub.

## Features

- Service registration and discovery using Eureka
- Dynamic service lookup
- Centralized microservice registry
- Integration with Spring Cloud Netflix Eureka
- Supports load balancing through service discovery
- Enables fault-tolerant microservice communication

## Technologies Used

- Java 17/18
- Spring Boot 3.x
- Spring Cloud Netflix Eureka Server
- Maven

## Project Structure

```
ServiceRegistry
│
├── src/main/java
│   └── com.abhinav.serviceregistry
│       └── ServiceRegistryApplication.java
│
├── src/main/resources
│   └── application.yml
│
└── pom.xml
```

## Dependencies

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

## Configuration

### application.yml

```yaml
server:
  port: 8761

spring:
  application:
    name: SERVICE-REGISTRY

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

## Running the Application

### Clone the Repository

```bash
git clone https://github.com/your-username/ServiceRegistry.git
```

### Navigate to Project

```bash
cd ServiceRegistry
```

### Run Application

```bash
mvn spring-boot:run
```

or

```bash
Run ServiceRegistryApplication.java
```

## Eureka Dashboard

After starting the application, access the Eureka Dashboard:

```
http://localhost:8761
```

## Registered Services

Microservices configured with Eureka Client will automatically register themselves with the Service Registry.

Example:

- CONSUMER-SERVICES
- GOOD-CARRIER
- API-GATEWAY

## Architecture

```
                +----------------+
                | Eureka Server  |
                | Port : 8761    |
                +--------+-------+
                         |
        -----------------------------------
        |                |               |
        |                |               |
+---------------+ +---------------+ +---------------+
| Consumer Hub  | | Good Carrier  | | API Gateway   |
+---------------+ +---------------+ +---------------+
```

## Future Enhancements

- Docker Containerization
- Kubernetes Deployment
- Monitoring with Spring Boot Actuator
- Distributed Tracing
- Centralized Logging
- High Availability Eureka Cluster

## Author

**Abhinav Chandel**

Spring Boot | Microservices | Java Developer
