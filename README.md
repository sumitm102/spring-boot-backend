Spring Boot Personnel API

A modern RESTful API built using Spring Boot and Java (JDK 25) for managing personnel records. This project demonstrates a backend architecture, including create and read operations, database persistence, Dockerized PostgreSQL integration, and layered design principles.

🚀 Features

Fully functional REST API for managing personnel

Create and Read operations

PostgreSQL database integration with Spring Data JPA

Docker & Docker Compose setup for containerized DB

Layered architecture:

Controller – handles HTTP requests

Service – implements business logic

Repository – manages data access using JPA

Built and tested in IntelliJ IDEA using its integrated HTTP Client

Runs on embedded Apache Tomcat (port 8080)

📚 Tech Stack
Category	Technology
Language	Java (JDK 25)
Framework	Spring Boot
Build Tool	Maven
Database	PostgreSQL
ORM/Persistence	Spring Data JPA / Hibernate
Containerization	Docker & Docker Compose
Server	Embedded Apache Tomcat
IDE	IntelliJ IDEA

🗄️ Database Setup (Docker)

This project uses Docker to spin up a PostgreSQL instance.

1. Start PostgreSQL container
docker-compose up -d

2. Stop containers
docker-compose down

🔗 API Endpoints
Base URL
/api/v1/software

GET all personnel
GET /api/v1/software-engineers

GET personnel by ID
GET /api/v1/software-engineers/{id}

Create new personnel
POST /api/v1/software-engineers
Content-Type: application/json

🧪 Testing

You can test endpoints using:

IntelliJ HTTP Client (.http file)

cURL

Postman (optional)

Example IntelliJ request:

### Get all personnel
GET http://localhost:8080/api/v1/software-engineers

🧱 How It Works

Controller handles the HTTP request

Service processes logic and validation

Repository interacts with the PostgreSQL DB via JPA

Entities are mapped using Hibernate

Data returned as JSON

Embedded Tomcat serves the API on port 8080
