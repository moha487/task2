# First REST API with Spring Boot

This is a simple REST API built with **Java** and **Spring Boot**.\
It shows how to create basic **CRUD operations** (Create, Read, Update,
Delete) for products.

This project is ideal for **beginners learning Spring Boot and REST
APIs**.

------------------------------------------------------------------------

## Features

-   Create a product
-   Get all products
-   Get a product by ID
-   Update a product
-   Delete a product
-   Uses H2 in-memory database

------------------------------------------------------------------------

## Technologies

-   Java 17+
-   Spring Boot
-   Spring Web
-   Maven
-   H2 Database

------------------------------------------------------------------------

## How to Run

1.  Clone the project

``` bash
git clone <repository-url>
```

2.  Open the project folder

``` bash
cd first-rest-api-java-master
```

3.  Run the application

``` bash
./mvnw spring-boot:run
```

The app runs at:

    http://localhost:8080

------------------------------------------------------------------------

## API Endpoints

-   `GET /products` → Get all products\
-   `GET /products/{id}` → Get product by ID\
-   `POST /products` → Create product\
-   `PUT /products/{id}` → Update product\
-   `DELETE /products/{id}` → Delete product

------------------------------------------------------------------------

## H2 Database

H2 Console:

    http://localhost:8080/h2-console

Login details: - JDBC URL: `jdbc:h2:mem:testdb` - Username: `sa` -
Password: empty

------------------------------------------------------------------------

## License

MIT License
