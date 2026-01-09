# 🚀 First REST API with Spring Boot

This project is a **beginner-friendly RESTful API** built using **Java**
and **Spring Boot**. It demonstrates the core principles of REST
architecture and implements basic **CRUD (Create, Read, Update,
Delete)** operations on a simple **Product Catalog**.

The main goal of this project is to help newcomers understand how to
design, build, and test REST APIs in a **clean and structured way**
using Spring Boot.

------------------------------------------------------------------------

## 📦 Features

-   ✅ Create new products\
-   🔍 Retrieve all products or a single product by ID\
-   ✏️ Update existing products\
-   ❌ Delete products\
-   💾 Uses H2 in-memory database\
-   🧪 Easy to test using Postman or `curl`

------------------------------------------------------------------------

## 🛠 Technologies Used

-   Java 17+
-   Spring Boot
-   Spring Web
-   Maven
-   H2 In-Memory Database

------------------------------------------------------------------------

## 📁 Project Structure

    src/
    └── main/
        └── java/com/springstarter/first_rest_api/
            ├── FirstRestApiApplication.java
            └── product/
                ├── api/
                │   ├── ProductController.java
                │   ├── request/
                │   │   ├── ProductRequest.java
                │   │   └── UpdateProductRequest.java
                │   └── response/
                │       └── ProductResponse.java
                ├── domain/
                │   └── Product.java
                └── repository/
                    └── ProductRepository.java

------------------------------------------------------------------------

## 🚀 Getting Started

### Prerequisites

-   Java 17 or higher
-   Maven

### Running the Application

``` bash
git clone <repository-url>
cd first-rest-api-java-master
./mvnw spring-boot:run
```

The application will start at:

    http://localhost:8080

------------------------------------------------------------------------

## 🔗 API Endpoints

  HTTP Method   Endpoint           Description
  ------------- ------------------ ----------------------------
  GET           `/products`        Retrieve all products
  GET           `/products/{id}`   Retrieve product by ID
  POST          `/products`        Create a new product
  PUT           `/products/{id}`   Update an existing product
  DELETE        `/products/{id}`   Delete a product

------------------------------------------------------------------------

## 🗃 Database Access (H2 Console)

Access the H2 console at:

    http://localhost:8080/h2-console

**JDBC URL:** `jdbc:h2:mem:testdb`\
**Username:** `sa`\
**Password:** *(leave empty)*

------------------------------------------------------------------------

## 📄 License

This project is licensed under the **MIT License**.

------------------------------------------------------------------------

🎉 Happy Coding!
