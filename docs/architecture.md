# Digital Banking System — Architecture

This document describes the service boundaries and message flow visible in the `digi` branch. It is an implementation-oriented overview, not a claim that the system has been production hardened.

## 1. Service topology

```mermaid
flowchart TB
    C[Client / Postman] --> GW[API Gateway :8080]

    GW -->|/api/v1/accounts/**| A[Account Service :8081]
    GW -->|/api/v1/transactions/**| T[Transaction Service :8082]
    GW -->|/api/v1/payments/**| P[Payment Service :8083]

    T <-->|OpenFeign REST calls| A
    T -->|OTP + velocity state| R[(Redis)]
    F[Fraud Detection :8084] -->|Balance lookup| A
    F <--> R

    T -->|transaction.initiated| K[(Apache Kafka)]
    K --> F
    F -->|verification.required / fraud.check.clean| K
    K --> T

    T -->|transaction.completed / transaction.refunded| K
    K --> A
    K --> N[Notification Service :8085]

    P -->|payment.completed / payment.failed| K
    P -->|Create order + webhook| RP[Razorpay]

    A --> DA[(MySQL account_db)]
    T --> DT[(MySQL transaction_db)]
    P --> DP[(MySQL payment_db)]
    GW -. rate-limit state .-> R
```

## 2. Component responsibilities

| Component | Responsibility visible in source |
|---|---|
| API Gateway | Routes account, transaction, and payment API paths; applies Redis-backed request rate limiting. |
| Account Service | Creates accounts, retrieves account/balance details, blocks accounts, debits/credits balances, and consumes transaction/fraud events. |
| Transaction Service | Initiates transfers, records transaction state, calls Account Service, publishes events, verifies OTP, and performs refund/compensation actions. |
| Fraud Detection Service | Consumes initiated transactions and checks transaction velocity, amount deviation, and amount relative to balance. |
| Payment Service | Creates Razorpay orders, persists payment state, handles captured/failed webhook events, and publishes payment events. |
| Notification Service | Consumes transaction, fraud, OTP, refund, and payment events. The current implementation writes non-secret notification content to application logs. OTP events are consumed without printing the OTP; no secure SMS/email provider is configured yet. |
| Kafka | Carries asynchronous business events between services. |
| Redis | Stores OTP values with a five-minute expiry and fraud velocity/average-amount counters; also backs gateway rate limiting. |
| MySQL | Stores account, transaction, and payment data in separate schemas configured by the services. |

## 3. Money-transfer sequence

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Gateway
    participant Tx as Transaction Service
    participant Account as Account Service
    participant Kafka
    participant Fraud as Fraud Detection
    participant Redis
    participant Notify as Notification Service

    Client->>Gateway: POST /api/v1/transactions/...
    Gateway->>Tx: Route transfer request
    Tx->>Account: Debit sender balance (REST)
    Account-->>Tx: Debit result
    Tx->>Tx: Save transaction as PROCESSING
    Tx->>Kafka: transaction.initiated
    Kafka-->>Fraud: Consume initiated event
    Fraud->>Account: Read sender balance
    Fraud->>Redis: Read/update fraud counters
    alt Fraud checks pass
        Fraud->>Kafka: fraud.check.clean
        Kafka-->>Tx: Clean result
        Tx->>Tx: Mark transaction COMPLETED
        Tx->>Kafka: transaction.completed
        Kafka-->>Account: Credit receiver balance
        Kafka-->>Notify: Consume completion event
    else Additional verification required
        Fraud->>Kafka: verification.required
        Kafka-->>Tx: Verification request
        Tx->>Redis: Store OTP (5 minute TTL)
        Tx->>Kafka: transaction.otp.generated
        Kafka-->>Notify: Consume OTP event
        Client->>Gateway: Submit OTP
        Gateway->>Tx: Verify OTP
        Tx->>Redis: Validate and delete OTP
        alt OTP valid
            Tx->>Tx: Mark transaction COMPLETED
            Tx->>Kafka: transaction.completed
            Kafka-->>Account: Credit receiver balance
        else OTP invalid or expired
            Tx->>Account: Credit sender (compensation)
            Tx->>Kafka: transaction.refunded / fraud.detected
            Kafka-->>Notify: Consume refund/fraud event
        end
    end
```

## 4. Fraud rules visible in code

- **Velocity rule:** Redis counter tracks transactions per account over a 60-second window.
- **Amount deviation rule:** compares a transaction amount against a Redis-stored running average and configured multiplier.
- **Balance percentage rule:** flags transactions exceeding a configured percentage of the sender balance.
- A flagged transaction requests OTP verification. The OTP is stored in Redis with a five-minute TTL.

These are demonstration rules, not a production fraud model. The current average calculation is a simple rolling update, not a statistically weighted historical average.

## 5. Event topics observed in source

| Topic | Producer / consumer role |
|---|---|
| `transaction.initiated` | Transaction Service publishes; Fraud Detection consumes. |
| `fraud.check.clean` | Fraud Detection publishes; Transaction Service consumes. |
| `verification.required` | Fraud Detection publishes; Transaction Service consumes. |
| `transaction.otp.generated` | Transaction Service publishes; Notification Service consumes. |
| `transaction.completed` | Transaction Service publishes; Account and Notification services consume. |
| `transaction.refunded` | Transaction Service publishes; Notification Service consumes. |
| `fraud.detected` | Transaction flow publishes; Account and Notification services consume. |
| `payment.completed` | Payment Service publishes; Notification Service consumes. |
| `payment.failed` | Payment Service publishes; Notification Service consumes. |

## 6. Important implementation notes

- The transaction flow debits the sender synchronously through Account Service, then continues through Kafka-driven fraud evaluation and completion.
- Receiver credit is triggered by the Account Service consumer of `transaction.completed`.
- Refund/compensation credits the sender through a synchronous Account Service call.
- The Notification Service currently logs messages; it is not yet an email/SMS provider integration.
- The Razorpay webhook controller is present. Verify webhook signature validation and idempotency before using this for real payments.
- The Compose file currently uses placeholder application image names (`YOUR_IMAGE/...`). Build/publish real service images or configure build contexts before expecting `docker compose up` to start the application services.
- The repository contains generated `target/` build output in the `digi` branch. These artifacts should be removed from version control and ignored.

## 7. Recommended hardening backlog

1. Add idempotency keys for transfer and payment creation.
2. Add Kafka retry topics, dead-letter handling, and explicit event schemas.
3. Make transfer state transitions and compensation idempotent.
4. Validate Razorpay webhook signatures and reject replayed events.
5. OTP values are no longer written to application logs. Integrate a secure SMS/email provider before enabling customer delivery; protect the OTP Kafka topic with TLS, ACLs, and restricted consumer access.
6. Add authentication/authorization and account ownership checks at API boundaries.
7. Add integration tests for duplicate events, insufficient balance, fraud decisions, OTP expiry, and compensation failures.
8. Add observability with correlation IDs, structured logs, metrics, and distributed tracing.
9. Add CI checks and remove committed build output. `.env` has been removed from the current branches and rewritten Git history; continue using `.env.example` as a placeholder template only.
