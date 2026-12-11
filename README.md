# Digital Banking System

A Java 17 and Spring Boot microservices project that models core digital-banking workflows: account management, money transfers, transaction state management, rule-based fraud checks, OTP step-up verification, payment order creation, and event-driven notifications.

> **Implementation branch:** `digi`  
> The service source code and current Docker Compose configuration are on this branch. The repository's `main` branch is not the service implementation branch.

## Architecture at a glance

The system uses an API Gateway for client routing, independently packaged Spring Boot services for business capabilities, REST calls for selected synchronous operations, and Kafka events for asynchronous workflow steps.

**Architecture documentation:** [Service architecture and money-transfer sequence](docs/architecture.md)

## Services

| Service | Port | Main responsibility |
|---|---:|---|
| API Gateway | 8080 | Routes account, transaction, and payment requests; Redis-backed rate limiting |
| Account Service | 8081 | Account creation, account lookup, balance lookup, debit, credit, and account blocking |
| Transaction Service | 8082 | Transfer initiation, transaction history/status, OTP verification, and compensation |
| Payment Service | 8083 | Razorpay order creation and payment webhook processing |
| Fraud Detection Service | 8084 | Velocity, unusual-amount, and balance-percentage checks |
| Notification Service | 8085 | Consumes business events and currently writes notification messages to logs |

## Key workflows and features

### Account management
- Create an account with validated request data.
- Generate a 12-digit account number.
- Retrieve account details and current balance.
- Block an account.
- Debit and credit balances with account-status and insufficient-balance checks on debit.

### Money transfers
- Initiate a transfer through the Transaction Service.
- Debit the sender through an Account Service REST call.
- Persist the transaction in a `PROCESSING` state.
- Publish `transaction.initiated` for asynchronous fraud evaluation.
- Complete the transaction after a clean fraud result.
- Credit the receiver when the `transaction.completed` event is consumed.

### Fraud checks and OTP verification
- Track transaction velocity using Redis counters with a 60-second expiry.
- Compare transaction amounts against a stored account-level average and configured multiplier.
- Flag transactions above a configured percentage of the sender balance.
- Request OTP verification for flagged transactions.
- Store OTP values in Redis with a five-minute TTL.
- Refund the sender when verification expires or fails; invalid OTP also publishes a fraud event that triggers account blocking.

### Payment processing
- Create Razorpay payment orders in INR.
- Persist payment order details and status.
- Handle `payment.captured` and `payment.failed` webhook event types.
- Publish payment completion/failure events for downstream consumers.

### Event-driven notifications
- Consume transaction completion, fraud, OTP, refund, and payment events.
- Notification consumers currently write non-secret messages to application logs; external email/SMS delivery is not implemented. OTP values are deliberately not written to logs until a secure delivery provider is integrated.

## Technology stack

- **Language:** Java 17
- **Application framework:** Spring Boot 3.2.0
- **API layer:** Spring Web, Spring Cloud Gateway
- **Service communication:** REST / Spring Cloud OpenFeign, Apache Kafka
- **Persistence:** Spring Data JPA, MySQL
- **Caching and short-lived state:** Redis
- **Payment integration:** Razorpay Java SDK
- **Build:** Maven
- **Local infrastructure:** Docker Compose, Kafka, Zookeeper, Redis, MySQL

## Repository structure

```text
Digital-Banking-System/
├── account-service/
├── api-gateway/
├── transaction-service/
├── fraud-detection-service/
├── notification-service/
├── payment-service/
├── docker-compose.yml
└── docs/
    └── architecture.md
```

Each service is a separate Maven/Spring Boot application with its own `pom.xml` and application configuration.

## Local development

### Prerequisites
- JDK 17
- Maven
- Docker Desktop with Docker Compose
- Git
- Postman or another HTTP client

### Clone the implementation branch

```bash
git clone --branch digi https://github.com/ShubhamTechie/Digital-Banking-System.git
cd Digital-Banking-System
```

### Configure environment variables

Copy the safe template to a local `.env` file, then replace the placeholders with your own credentials. The `.env` file is ignored by Git; never commit real passwords or payment-gateway secrets.

```bash
cp .env.example .env
```

Expected variables in the Compose configuration include:

```dotenv
MYSQL_ROOT_PASSWORD=change-me-locally
RAZORPAY_KEY_ID=your-test-key-id
RAZORPAY_KEY_SECRET=your-test-key-secret
```

### Build individual services

Run Maven from each service directory:

```bash
cd account-service
mvn clean package
```

Repeat for `api-gateway`, `transaction-service`, `fraud-detection-service`, `notification-service`, and `payment-service`.

### Infrastructure note

The current Compose file defines Redis, MySQL, Zookeeper, and Kafka, but application services reference placeholder images (`YOUR_IMAGE/...`). Replace those placeholders with images you have built/published or add Docker Compose build contexts before expecting the full stack to start with one command. Check each service's `application.yml` for local-versus-container host settings before running.

## API entry points

The configured Gateway routes are:

| Route prefix | Destination |
|---|---|
| `/api/v1/accounts/**` | Account Service |
| `/api/v1/transactions/**` | Transaction Service |
| `/api/v1/payments/**` | Payment Service |

Account endpoints visible in the controller include:
- `POST /api/v1/accounts`
- `GET /api/v1/accounts/{accountNumber}`
- `GET /api/v1/accounts/{accountNumber}/balance`
- `PUT /api/v1/accounts/{accountNumber}/block`
- `PUT /api/v1/accounts/{accountNumber}/deduct`
- `PUT /api/v1/accounts/{accountNumber}/credit`

Payment endpoints visible in the controller include:
- `POST /api/v1/payments/create-order`
- `POST /api/v1/payments/webhook`

Consult the controllers and service configuration for request schemas and the current transaction endpoints.

## Engineering considerations

This is a learning/demo project, not a production-ready banking platform. Before production use, it needs security controls, webhook signature verification, idempotency, durable event processing, stronger transaction consistency guarantees, real notification delivery, integration testing, and operational monitoring. See the hardening checklist in [docs/architecture.md](docs/architecture.md).

## Learning outcomes

The project provides a practical space to study Java/Spring Boot service boundaries, REST-based service communication, Kafka event choreography, Redis-backed short-lived state, payment webhooks, and compensation workflows.

---

**Author:** [Shubham Sahu](https://github.com/ShubhamTechie)
