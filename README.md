# Digital-Banking-System
How Banks Detect Fraud 
# 🏦 Digital Banking System – Microservices Architecture



## 📌 Project Overview

The **Digital Banking System** is a microservices-based banking application designed to simulate real-world digital banking operations, including account management, money transfers, transaction processing, fraud detection, OTP verification, payment processing, and customer notifications.

The project demonstrates how distributed microservices communicate with each other, maintain transaction consistency, handle failures, and process financial transactions reliably using event-driven architecture and the Saga Design Pattern.

The primary objective is to understand how a scalable banking application is designed, developed, integrated, tested, and prepared for production deployment.

## 🎯 Business Requirements

The banking system addresses the following business requirements:

- Create and manage customer bank accounts.
- Generate unique bank account numbers.
- Check account balances.
- Transfer money between bank accounts.
- Debit money from the sender's account.
- Credit money to the receiver's account.
- Maintain transaction history.
- Detect potentially fraudulent transactions.
- Trigger OTP verification for suspicious transactions.
- Process payments through an external payment gateway.
- Handle successful and failed payment callbacks.
- Send transaction notifications.
- Maintain consistency across distributed services.
- Compensate failed transactions to prevent inconsistent financial records.

## 🏗️ High-Level Architecture

The application follows a Microservices Architecture where each service handles a specific business responsibility.

### Microservices

| Service | Responsibility |
|---|---|
| API Gateway | Single entry point for client requests, routing and rate limiting |
| Account Service | Account creation, account number generation, balance management, debit and credit operations |
| Transaction Service | Initiates and manages financial transactions |
| Fraud Detection Service | Detects suspicious transactions and applies fraud-checking rules |
| Notification Service | Sends transaction notifications and OTPs |
| Payment Service | Creates payment orders and integrates with external payment gateways |

### Infrastructure Components

| Technology | Purpose |

| Java | Backend programming language |
| Spring Boot | Microservices development |
| Apache Kafka | Asynchronous communication between services |
| Zookeeper | Kafka coordination in the demonstrated setup |
| Redis | Caching and fast data access |
| Database | Persistent storage for service data |
| Docker | Containerization and local infrastructure setup |
| Payment Gateway | External payment processing |
| API Gateway | Request routing and rate limiting |

*Note: Confirm exact framework, database, Java version and payment gateway versions against the implementation before publishing.*

## 🔄 Complete Money Transfer Flow

A typical money transfer involves the following steps:

1. Customer initiates a money transfer request.
2. API Gateway receives and routes the request.
3. Transaction Service creates a transaction with an initial status.
4. Fraud Detection Service evaluates the transaction.
5. If suspicious activity is detected, OTP verification is triggered.
6. Once verification succeeds, the transaction proceeds.
7. Account Service deducts money from the sender's account.
8. The transaction workflow continues with crediting the receiver's account.
9. Transaction status is updated after successful processing.
10. Notification Service sends transaction confirmation.
11. If any critical step fails, the Saga compensation workflow is triggered.

## 🔁 Saga Design Pattern

The project implements the **Saga Design Pattern** to manage distributed transactions across multiple microservices.

Since each microservice maintains its own database, a traditional database transaction cannot guarantee atomicity across all services.

Saga handles this by dividing a business transaction into multiple local transactions.

### Example: Money Transfer

**Successful transaction:**

1. Initiate transaction.
2. Perform fraud verification.
3. Debit sender account.
4. Credit receiver account.
5. Mark transaction as COMPLETED.
6. Send notification.

**Failed transaction:**

If the receiver account credit operation fails after the sender has been debited:

1. Detect the failure.
2. Trigger the compensation workflow.
3. Refund the debited amount to the sender.
4. Update transaction status to FAILED or COMPENSATED.
5. Notify the customer.

This approach helps maintain business consistency across distributed services.

## 🛡️ Fraud Detection and OTP Verification

The Fraud Detection Service evaluates transactions to identify potentially suspicious activities.

Key capabilities:

- Apply fraud detection rules.
- Check suspicious transaction patterns.
- Identify transactions requiring additional verification.
- Trigger OTP-based verification.
- Allow or reject transactions based on verification results.

## 💳 Payment Service

The Payment Service integrates with an external payment gateway to support payment operations.

Key functionalities:

- Create payment orders.
- Integrate with the payment gateway.
- Process payment requests.
- Handle successful payment webhooks.
- Handle failed payment webhooks.
- Update payment and transaction statuses.
- Trigger appropriate downstream workflows.

## 📩 Notification Service

The Notification Service handles customer communication.

Examples:

- Account creation confirmation.
- Successful money transfer notification.
- Failed transaction notification.
- OTP verification messages.
- Payment success and failure notifications.

## ⚡ Event-Driven Communication

Apache Kafka is used for asynchronous communication between microservices.

Benefits:

- Loose coupling between services.
- Asynchronous event processing.
- Improved scalability.
- Independent service execution.
- Better handling of distributed workflows.

Redis is used for caching and fast data access where required.

## 🚀 Key Technical Concepts Demonstrated

This project provides practical exposure to:

- Microservices Architecture
- High-Level System Design (HLD)
- REST API Development
- Event-Driven Architecture
- Apache Kafka Messaging
- Saga Design Pattern
- Distributed Transactions
- Compensation Transactions
- Fraud Detection
- OTP Verification
- Payment Gateway Integration
- Webhook Handling
- API Gateway
- Rate Limiting
- Redis Caching
- Docker-Based Infrastructure
- Service-to-Service Communication
- Failure Handling
- Transaction Lifecycle Management

## 📂 Microservices Project Structure

A conceptual project structure:

```text
digital-banking-system/
│
├── api-gateway/
│
├── account-service/
│
├── transaction-service/
│
├── fraud-detection-service/
│
├── notification-service/
│
├── payment-service/
│
├── infrastructure/
│   ├── docker-compose.yml
│   ├── kafka/
│   ├── redis/
│   └── zookeeper/
│
├── docs/
│   ├── architecture/
│   ├── api-documentation/
│   └── database-design/
│
└── README.md
```

*The structure above is a suggested repository organization. Adjust it to match the actual source code.*

## ⚙️ Local Setup and Execution

### Prerequisites

Install the following tools before running the project:

- Java JDK
- Maven
- Docker and Docker Compose
- Git
- IDE (IntelliJ IDEA recommended)
- Postman (for API testing)

### Step 1: Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>

cd digital-banking-system
```

### Step 2: Start infrastructure services

```bash
docker compose up -d
```

This starts the infrastructure containers configured in Docker Compose.

### Step 3: Build the microservices

Navigate to each service and build it:

```bash
mvn clean install
```

### Step 4: Start the microservices

Start the services according to their dependencies and configured ports.

Example:

```bash
java -jar account-service.jar
java -jar transaction-service.jar
java -jar fraud-detection-service.jar
java -jar notification-service.jar
java -jar payment-service.jar
java -jar api-gateway.jar
```

### Step 5: Test the APIs

Use Postman or curl to test the following operations:

- Create bank account.
- Fetch account details.
- Check account balance.
- Initiate money transfer.
- Verify OTP.
- Check transaction status.
- Initiate payment.
- Validate payment webhook handling.

*Commands and ports must be adjusted to match the actual project configuration.*

## 🧪 Testing Scenarios

| Test Case | Expected Result |
|---|---|
| Create new account | Account created successfully |
| Generate account number | Unique account number generated |
| Transfer valid amount | Money transferred successfully |
| Insufficient balance | Transaction rejected |
| Suspicious transaction | Fraud verification triggered |
| Invalid OTP | Verification rejected |
| Valid OTP | Transaction allowed to proceed |
| Receiver credit failure | Compensation workflow triggered |
| Payment success webhook | Payment marked successful |
| Payment failure webhook | Payment marked failed |
| Notification event | Customer notification triggered |



## 📚 Learning Outcomes

After completing this project, you should be able to:

1. Understand how to design a real-world banking system using microservices.
2. Break down business requirements into independent microservices.
3. Design high-level architecture for distributed applications.
4. Implement money transfer workflows.
5. Understand distributed transaction management using Saga.
6. Handle failures using compensation transactions.
7. Implement asynchronous communication using Kafka.
8. Build fraud detection and OTP verification workflows.
9. Integrate external payment gateways and process webhooks.
10. Implement API Gateway and rate limiting.
11. Understand service communication and transaction consistency.
12. Deploy and test a containerized microservices application.

## 🔮 Future Enhancements

Potential improvements for taking the project closer to production-grade architecture:

- Spring Security with JWT and OAuth2.
- Role-Based Access Control (RBAC).
- Centralized configuration using Spring Cloud Config.
- Service discovery using Eureka or Consul.
- Distributed tracing using OpenTelemetry and Zipkin.
- Centralized logging using ELK Stack.
- Metrics and monitoring using Prometheus and Grafana.
- Kubernetes deployment.
- CI/CD using Jenkins or GitHub Actions.
- Database migrations using Flyway or Liquibase.
- Idempotency and duplicate transaction protection.
- Transaction reconciliation and audit trails.
- Automated integration and performance testing.



⭐ If you find this project useful, consider giving the repository a star!

**Happy Learning & Building! 🚀**
