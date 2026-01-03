# Microservices Architecture with Spring Cloud

A demonstration of microservices architecture using Spring Boot, Spring Cloud, and Docker with CI/CD integration via Jenkins.

## Architecture

This project implements a car rental management system using microservices:

- **Eureka Server** (Port 8761) - Service discovery and registration
- **Gateway Service** (Port 8888) - API Gateway for routing requests
- **Client Service** (Port 8088) - Manages client information
- **Car Service** (Port 8089) - Manages car inventory
- **Consul** (Port 8500) - Configuration management
- **MySQL** (Port 3306) - Database
- **phpMyAdmin** (Port 8081) - Database administration

## Tech Stack

- Spring Boot 3.2.0
- Spring Cloud 2023.0.0
- Netflix Eureka
- MySQL
- Docker & Docker Compose
- Jenkins (CI/CD)
- Maven

## Quick Start

```bash
cd jenkins2/deploy
docker-compose up -d
```

Access the services:
- Eureka Dashboard: http://localhost:8761
- API Gateway: http://localhost:8888
- Consul UI: http://localhost:8500
- phpMyAdmin: http://localhost:8081

## Screenshots

<img width="1605" height="438" alt="image" src="https://github.com/user-attachments/assets/e09af049-6563-4f47-82f9-801afdab125e" />
<img width="1358" height="798" alt="image" src="https://github.com/user-attachments/assets/899be026-03de-4241-9f5c-7faa0c50427b" />
<img width="1555" height="794" alt="image" src="https://github.com/user-attachments/assets/ee461384-db15-40bd-ad2d-9ad38b36299b" />
<img width="1663" height="758" alt="image" src="https://github.com/user-attachments/assets/95b5eba5-0842-4e6c-a708-1e120d241d26" />
<img width="602" height="225" alt="image" src="https://github.com/user-attachments/assets/789215b3-3f3d-4077-a693-b1b36467df03" />
<img width="626" height="173" alt="image" src="https://github.com/user-attachments/assets/1d54939a-51dc-41d2-8917-fe4ada8836a1" />
<img width="1350" height="772" alt="image" src="https://github.com/user-attachments/assets/423ab15b-43d4-406b-bb29-39c82b0f1d66" />
