# Microservice Observable Resilient

This project is a microservices-based application demonstrating observable and resilient architecture. It consists of a Book Service, a Pricing Service, and a MySQL database, all orchestrated using Docker Compose.

## Architecture

The system is composed of the following services:

- **Book Service**: Manages book data.
    - Instances available on ports: `8081`, `8083`, `8084`
- **Pricing Service**: Provides pricing information for books.
    - Port: `8082`
- **MySQL Database**: Stores persistent data for the Book Service.
    - Port: `3306`

## Prerequisites

- Java 17 or higher
- Maven
- Docker & Docker Compose

## Getting Started

### Using Docker Compose (Recommended)

To run the entire system with all services and replicas:

```bash
docker-compose up --build
```

This will build the images and start the containers defined in `docker-compose.yml`.

### Manual Setup

1.  **Build the projects:**

    ```bash
    mvn clean install
    ```

2.  **Run the services:**

    You can run each service individually using Maven or by running the JAR files. Ensure a MySQL database is available if running locally without Docker.

## API Endpoints

### Book Service
- **GET** `/api/books`: List all books
- **POST** `/api/books`: Create a new book
- **POST** `/api/books/{id}/borrow`: Borrow a book

### Pricing Service
- **GET** `/api/prices`: Get pricing information

## Health Checks

Services expose health checks via Actuator:
- Book Service: `http://localhost:8081/actuator/health`
- Pricing Service: `http://localhost:8082/actuator/health`
