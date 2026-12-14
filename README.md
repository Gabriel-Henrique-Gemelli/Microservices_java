# Microservices_java

A personal study project in Java microservices with Spring Boot and Spring Cloud. A gateway routes requests to domain services that find each other through service discovery and call each other with OpenFeign.

## Stack

- Java 21, Spring Boot 3.5 (the auth service uses 3.4), Spring Cloud 2025.0 (auth: 2024.0), Maven
- Spring Cloud Gateway with a JWT filter, Eureka for service discovery, Spring Cloud Config Server
- Spring Cloud OpenFeign for calls between services
- Resilience4j circuit breaker with a fallback (currency service)
- Spring Security and JWT (auth service), password reset by e-mail (auth + email services)
- PostgreSQL with Flyway migrations, one database per service
- Caffeine cache (product and cart services)
- Docker and Docker Compose, one Dockerfile per service

## Services

12 services, each one its own Maven project with its own `pom.xml` and Dockerfile (there is no parent POM).

| Service | Port | Role |
|---|---|---|
| `discovery-service` | 8761 | Eureka server |
| `config-service` | 8888 | Config server, reads `Config/Greeting-service` from this repository |
| `gateway-service` | 8765 | Single entry point, routes by service name |
| `auth-service` | 8900 | Sign up, sign in (JWT), admin sign up, reset token |
| `product-service` | 8000 | Product catalog, price conversion through the currency service |
| `currency-service` | 8100 | Currency conversion, circuit breaker and fallback |
| `cart-service` | 5000 | Shopping cart |
| `order-service` | 8200 | Orders; calls cart, product, currency and maps |
| `email-service` | 1000 | Sends e-mail through SMTP |
| `maps-service` | 9999 | Address lookup by Brazilian postal code (ViaCEP) |
| `greeting-service` | 8080 | Greeting text from the config server, profiles `pt`, `es`, `it` |
| `saudacao-service` | - | Early greeting example, not part of the compose file |

The gateway routes `/auth`, `/product`, `/ws/products`, `/currency`, `/orders`, `/ws/orders`, `/ws/cart`, `/email`, `/enderecos` and `/greeting` to the matching service.

`docker-compose.yml` starts 11 services (all except `saudacao-service`) and 5 PostgreSQL 16 databases (product, currency, user, order, cart). Only Eureka (8761) and the gateway (8765) are published to the host.

## How to run

You need Java 21 and Docker.

```bash
git clone https://github.com/Gabriel-Henrique-Gemelli/Microservices_java.git
cd Microservices_java
cp .env.example .env     # then edit .env
docker compose up --build
```

Settings come from environment variables, set in `.env` (see `.env.example`):

| Variable | Used by | Notes |
|---|---|---|
| `JWT_SECRET` | `auth-service`, `gateway-service` | Required. Both must share the same long random string (32+ characters). Compose stops if it is missing. |
| `DB_PASSWORD` | all PostgreSQL databases and the services that use them | Optional. Without it, compose uses a development-only default. Set your own for anything beyond a local demo. |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | `email-service` | Optional. E-mail sending fails without a real SMTP account. |

Never commit `.env`; it is in `.gitignore`.

Then open the Eureka dashboard at http://localhost:8761 and call the services through the gateway at http://localhost:8765. For example: `GET /currency/{value}/{source}/{target}` or `GET /product/{idProduct}/{targetCurrency}`.

Notes:
- `config-service` reads its files from this repository on GitHub, so it needs internet access.
- To run a service outside Docker, start `discovery-service` first, then `config-service`, then the others, each with `./mvnw spring-boot:run`. Export the same variables first. Each service has its own `application.properties` with a local PostgreSQL URL.

## Structure

```
Microservices_java/
  Cart-service/  auth-service/auth-service/  config-service/  currency-service/
  discovery-service/  email-service/  gateway-service/  greeting-service/
  maps-service/  order-service/  product-service/  saudacao-service/
  Config/Greeting-service/     (files served by the config server)
  docker-compose.yml
```

## Author

Gabriel Henrique Gemelli. [LinkedIn](https://www.linkedin.com/in/gabriel-henrique-gemelli)
