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





<img width="1886" height="1069" alt="get" src="https://github.com/user-attachments/assets/70548e5d-74e5-493a-b363-40a22ac60741" />
<img width="1919" height="850" alt="delete" src="https://github.com/user-attachments/assets/08da7025-9385-457e-b88b-2d2ed8f24634" />
<img width="1908" height="1068" alt="database" src="https://github.com/user-attachments/assets/7d1d465a-75a2-4069-b321-88f13ad97915" />
<img width="1894" height="1062" alt="get-all" src="https://github.com/user-attachments/assets/8c5c241a-9c61-4f48-a10a-470c30501bba" />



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


