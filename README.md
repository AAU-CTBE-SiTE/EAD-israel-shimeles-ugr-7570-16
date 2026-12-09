
name - ISRAEL SHIMEELS
ID - UGR/7570/16
# Customer and Order Management – Spring Boot Microservices

## 1. Project Overview

This project is a Java Spring Boot microservices application consisting of four independent services:

1. Eureka Server
2. Customer Service
3. Order Service
4. API Gateway

The application demonstrates how multiple microservices communicate with each other using REST APIs, service discovery, and API Gateway routing.

Each microservice has its own responsibility and can run independently.

The project uses:
- Java
- Spring Boot
- Spring Cloud
- Spring Cloud Netflix Eureka
- Spring Cloud Gateway
- Spring Data JPA
- Spring Data MongoDB
- H2 Database
- MongoDB
- Maven

The applications are designed to run locally using IntelliJ IDEA. Docker is not required.

---

## 2. Project Architecture

The project consists of four main components.

### 2.1 Eureka Server

Eureka Server acts as the service registry.

Its responsibility is to allow microservices to register themselves and discover other registered services.

Port: 8761

Dashboard:
http://localhost:8761

### 2.2 Customer Service

Customer Service manages customer information.

Its responsibilities include:
- Creating customers.
- Retrieving all customers.
- Retrieving customers by ID.
- Updating customer information.
- Deleting customers.
- Retrieving orders belonging to a customer.

Customer Service uses Spring Data JPA and an H2 in-memory database.

Port: 8080

### 2.3 Order Service

Order Service manages customer orders.

Its responsibilities include:
- Creating orders.
- Retrieving all orders.
- Retrieving orders by customer ID.
- Deleting orders.

Order Service uses Spring Data MongoDB and MongoDB for data storage.

Port: 8081

### 2.4 API Gateway

API Gateway acts as the single entry point for external API requests.

Instead of communicating directly with each microservice, clients send requests through the Gateway.

The Gateway uses Eureka service discovery and Spring Cloud LoadBalancer to locate the appropriate service.

Port: 9090

---

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Programming language |
| Spring Boot 4.2.0 | Application framework |
| Spring Cloud 2026.0.0 | Microservices infrastructure |
| Spring Cloud Netflix Eureka | Service discovery |
| Spring Cloud Gateway | API routing |
| Spring Cloud LoadBalancer | Client-side load balancing |
| Spring Data JPA | Customer database operations |
| H2 Database | Customer data storage |
| Spring Data MongoDB | Order database operations |
| MongoDB | Order data storage |
| Maven | Dependency management and building |
| IntelliJ IDEA | Development environment |

---

## 4. Project Structure

The project contains four independent Maven applications.

```text
microservice_projects/
│
├── api-gateway-service/
│   ├── pom.xml
│   └── src/
│
├── customer_service/
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/site/customer_service/
│           │       ├── config/
│           │       ├── controller/
│           │       ├── entity/
│           │       ├── repo/
│           │       └── service/
│           └── resources/
│               └── application.properties
│
├── eureka-server/
│   ├── pom.xml
│   └── src/
│
└── order_service/
    ├── pom.xml
    └── src/
        └── main/
            ├── java/
            │   └── com/site/order_service/
            │       ├── controller/
            │       ├── model/
            │       ├── repo/
            │       └── service/
            └── resources/
                └── application.properties
```

Each service has its own Maven configuration and Spring Boot main application class.

---

## 5. Database Configuration

### 5.1 H2 Database – Customer Service

Customer Service uses an H2 in-memory database.

Configuration:

```properties
spring.datasource.url=jdbc:h2:mem:customerdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

H2 Console:

http://localhost:8080/h2-console

Database connection details:

- JDBC URL: jdbc:h2:mem:customerdb
- Username: sa
- Password: Leave empty

H2 stores customer information in memory. Data is cleared when the Customer Service application stops.

### 5.2 MongoDB – Order Service

Order Service uses MongoDB to store order information.

Configuration:

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/orderdb
```

MongoDB must be installed and running locally.

Database name: orderdb

MongoDB stores order information separately from the customer database.

---

## 6. Service Discovery with Eureka

Eureka Server allows microservices to register themselves.

Customer Service and Order Service register with Eureka when they start.

The Eureka server runs at:

http://localhost:8761

The client services use the following Eureka server URL:

```text
http://localhost:8761/eureka/
```

Once registered, the services can be discovered by their application names.

This avoids requiring the API Gateway to use hard-coded service addresses.

---

## 7. API Gateway Routing

API Gateway routes requests to the appropriate microservice.

The configured routes are:

| Gateway Route | Destination |
|---|---|
| /customer-service/** | Customer Service |
| /order-service/** | Order Service |

The Gateway uses the following service identifiers:

```text
lb://customer-service
lb://order-service
```

The `StripPrefix=1` filter removes the first path segment before forwarding the request.

Example:

External request:

```text
http://localhost:9090/customer-service/api/customers
```

Forwarded request:

```text
/api/customers
```

The request is forwarded to Customer Service through Eureka discovery.

---

## 8. Microservice Communication

The project demonstrates communication between independent microservices.

For example, when a client requests orders belonging to a particular customer:

1. The client sends a request to API Gateway.
2. API Gateway forwards the request to Customer Service.
3. Customer Service receives the request.
4. Customer Service calls API Gateway using RestClient.
5. API Gateway routes the request to Order Service.
6. Order Service retrieves the customer's orders from MongoDB.
7. Order Service returns the results.
8. Customer Service returns the response to the original client.

Communication flow:

```text
Client
  |
  v
API Gateway
  |
  v
Customer Service
  |
  v
API Gateway
  |
  v
Order Service
  |
  v
MongoDB
```

This demonstrates REST-based communication between microservices.

---

## 9. REST API Endpoints

All API examples below use API Gateway as the entry point.

Base URL:

```text
http://localhost:9090
```

### 9.1 Customer Service Endpoints

#### Create Customer

Method: POST

Endpoint:

```text
/customer-service/api/customers
```

Example request:

```json
{
  "name": "Amina",
  "email": "amina@example.com"
}
```

#### Get All Customers

Method: GET

```text
/customer-service/api/customers
```

#### Get Customer by ID

Method: GET

```text
/customer-service/api/customers/{id}
```

Example:

```text
/customer-service/api/customers/1
```

#### Update Customer

Method: PUT

```text
/customer-service/api/customers/{id}
```

Example request:

```json
{
  "name": "Amina Updated",
  "email": "amina.updated@example.com"
}
```

#### Delete Customer

Method: DELETE

```text
/customer-service/api/customers/{id}
```

#### Get Customer Orders

Method: GET

```text
/customer-service/api/customers/{id}/orders
```

Example:

```text
/customer-service/api/customers/1/orders
```

This endpoint demonstrates communication between Customer Service and Order Service.

### 9.2 Order Service Endpoints

#### Create Order

Method: POST

```text
/order-service/api/orders
```

Example request:

```json
{
  "customerId": "1",
  "product": "Keyboard",
  "quantity": 1,
  "price": 45.50
}
```

Use an actual customer ID returned by Customer Service.

#### Get All Orders

Method: GET

```text
/order-service/api/orders
```

#### Get Orders by Customer ID

Method: GET

```text
/order-service/api/orders/customer/{customerId}
```

Example:

```text
/order-service/api/orders/customer/1
```

#### Delete Order

Method: DELETE

```text
/order-service/api/orders/{id}
```

The ID is the MongoDB document ID.

---

## 10. Running the Project in IntelliJ IDEA

### Requirements

Before running the project, make sure you have:

- IntelliJ IDEA.
- JDK 17.
- Maven support.
- MongoDB installed and running.
- Internet access for the initial Maven dependency download.

### Step 1: Open the Project

1. .
2. Open IntelliJ IDEA.
3. Select File → Open.
4. Select the extracted microservice_projects directory.
5. Import all four Maven projects.
6. Wait for Maven to download the required dependencies.

### Step 2: Configure Java

Open:

File → Project Structure → Project

Set the Project SDK to JDK 17.

Also check the Maven importer JDK setting.

### Step 3: Start MongoDB

Make sure MongoDB is running on:

```text
localhost:27017
```

### Step 4: Start Eureka Server

Run:

```text
EurekaServerApplication
```

Wait until it starts successfully.

Open:

http://localhost:8761

### Step 5: Start Order Service

Run:

```text
OrderServiceApplication
```

Make sure it connects to MongoDB and registers with Eureka.

### Step 6: Start Customer Service

Run:

```text
CustomerServiceApplication
```

Make sure it starts successfully and registers with Eureka.

### Step 7: Start API Gateway

Run:

```text
ApiGatewayServiceApplication
```

The Gateway should now be available at:

```text
http://localhost:9090
```

Keep all four applications running while testing.

---

## 11. Complete Application Testing

The following test sequence checks the main customer and order workflow.

### Test 1: Create a Customer

Send:

```http
POST http://localhost:9090/customer-service/api/customers
Content-Type: application/json
```

Request body:

```json
{
  "name": "Amina",
  "email": "amina@example.com"
}
```

Copy the generated customer ID from the response.

### Test 2: Retrieve All Customers

```http
GET http://localhost:9090/customer-service/api/customers
```

Verify that the customer appears in the response.

### Test 3: Create an Order

Use the customer ID returned from Test 1.

```http
POST http://localhost:9090/order-service/api/orders
Content-Type: application/json
```

Request body:

```json
{
  "customerId": "1",
  "product": "Keyboard",
  "quantity": 1,
  "price": 45.50
}
```

Replace `1` with the actual customer ID.

### Test 4: Retrieve All Orders

```http
GET http://localhost:9090/order-service/api/orders
```

Verify that the newly created order appears.

### Test 5: Retrieve Orders for a Customer

```http
GET http://localhost:9090/customer-service/api/customers/1/orders
```

Replace `1` with the actual customer ID.

Verify that the order associated with that customer is returned.

This is the most important integration test because it demonstrates communication between Customer Service and Order Service through API Gateway.

---

## 12. Maven Build and Testing

Each service is an independent Maven project.

To build and test a service, open its directory in the terminal and execute:

```bash
mvn clean test
```

Repeat for:

```text
eureka-server
customer_service
order_service
api-gateway-service
```

In IntelliJ, you can also use the Maven tool window to execute the clean and test lifecycle goals.

The included context-load tests check whether the Spring application context starts. They do not replace full integration testing.

---

## 13. Troubleshooting

### Maven Dependencies Are Not Downloading

- Check your internet connection.
- Make sure Maven is not in offline mode.
- Reload all Maven projects.
- Check the Maven output for dependency errors.

### MongoDB Connection Error

- Make sure MongoDB is installed.
- Start the MongoDB server.
- Confirm that port 27017 is available.
- Verify the MongoDB connection URI.

### Eureka Does Not Show Services

- Start Eureka Server first.
- Confirm that it is available at port 8761.
- Check the Eureka client configuration.
- Restart Customer Service and Order Service if necessary.

### API Gateway Cannot Find a Service

- Make sure the destination service is running.
- Confirm that the service registered with Eureka.
- Check the Gateway route configuration.
- Verify the service names.

### Port Already in Use

Make sure ports 8761, 8080, 8081, and 9090 are available.

If another application uses one of these ports, stop it or update the corresponding server port configuration.

### Customer Orders Endpoint Does Not Work

Check:

1. Customer Service is running.
2. Order Service is running.
3. Eureka Server is running.
4. API Gateway is running.
5. Customer Service uses the correct Gateway URL.
6. The Gateway has the Order Service route configured.
7. MongoDB is available.

---

## 14. Important Project Notes

- Each microservice is an independent Spring Boot application.
- Eureka Server handles service registration and discovery.
- API Gateway handles external request routing.
- Customer Service uses H2.
- Order Service uses MongoDB.
- Customer Service communicates with Order Service through REST APIs.
- The customer ID is stored in the Order document as a String.
- Customer and Order data are stored in separate databases.
- Customer records are stored in memory and are cleared after restart.
- Order records are stored in MongoDB.

---

## 15. Conclusion

This project demonstrates the implementation of a Spring Boot microservices architecture using Eureka Server, Customer Service, Order Service, and API Gateway.

It demonstrates independent service execution, service registration and discovery, REST API development, Gateway routing, database integration, and communication between microservices.

The architecture separates customer management and order management into independent services, allowing each service to handle its own responsibilities and data storage.

The complete application should be verified by running all four services and testing the customer-to-order workflow in IntelliJ IDEA.

**Verification note:** This documentation describes the project structure and configuration. Successful runtime execution must be confirmed by building and running the applications and completing the integration tests.
