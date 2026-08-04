# Lending Platform

A production-grade, event-driven lending platform built as a portfolio/learning project to demonstrate real-world fintech engineering — from loan origination to repayment and risk monitoring.

## Business Overview

The platform automates the full lifecycle of a consumer loan, targeted at the **Vietnamese market** (VND currency handling built in from the start):

1. **Apply** – Borrower submits a loan application (amount, term) and uploads KYC documents.
2. **Score** – The system pulls a credit report from an external bureau, computes an internal credit score, and assigns a risk tier (Excellent / Good / Fair / Poor).
3. **Approve** – A decision engine approves or rejects the loan based on KYC status and risk tier, then prices the loan (interest rate + max term) according to risk.
4. **Schedule** – An amortization schedule is generated (PMT formula) covering every monthly principal/interest payment.
5. **Pay** – Borrowers make payments against the schedule; balances update and payments reconcile against a payment gateway.
6. **Monitor** – Risk management tracks late payments and defaults (30+ days), applies late fees, and escalates to collections.

Supporting business capabilities include payment reminders (daily scheduled job), email notifications, compliance audit logging, and dashboards for loan pipeline, risk, and financial health — giving the business visibility into its loan portfolio (outstanding balance, default rate, interest income).

## Core Services (Microservices)

| Service | Responsibility |
|---|---|
| **Application Service** | Accepts loan applications, KYC document upload, initial validation |
| **Credit Scoring Service** | Calls external credit bureau, computes internal score & risk tier, verifies KYC |
| **Loan Decision Service** | Approves/rejects loans, prices interest rate, sets term limits |
| **Loan Management Service** | Generates amortization schedules, tracks loan lifecycle & balances, sends payment reminders |
| **Payment Service** | Processes payments via a payment gateway, updates balances, reconciles accounts |
| **Risk Management Service** | Detects late payments/defaults, applies late fees, raises risk alerts |
| **Notification Service** | Email/SMS reminders and status updates |

Services communicate asynchronously via **Kafka events** (e.g. `LoanApplicationSubmitted` → `CreditScoreReady` → `LoanApproved/Rejected` → `SCHEDULE_GENERATED` → `PaymentReceived`), following an event-driven, choreography-style architecture with dead-letter queues for failure handling.

## Technical Stack

- **Language / Framework:** Java 21, Spring Boot, Spring Security (JWT + OAuth2, RBAC)
- **Messaging:** Apache Kafka (event-driven communication, DLQs, outbox pattern)
- **Database:** PostgreSQL with Flyway migrations; BigDecimal/BIGINT-based storage for accurate VND (no-decimal currency) handling
- **Caching:** Redis
- **Testing:** JUnit 5, Mockito (unit), Testcontainers (integration), Pact (contract testing), Gatling (load testing)
- **Observability:** Prometheus (metrics), Grafana (dashboards), Spring Actuator health/readiness probes
- **API Docs:** springdoc-openapi / Swagger UI
- **Containerization & Orchestration:** Docker, Docker Compose, Kubernetes (Deployments, health probes, resource limits)
- **CI/CD & Deployment:** GitHub Actions, deployed to Render (app + PostgreSQL) and Upstash (Kafka)

## Architecture Highlights

- **Domain-Driven Design** with clear bounded contexts per service and aggregate roots (Loan, LoanApplication, Payment)
- **Enterprise patterns:** Outbox pattern for reliable event publishing, eventual CQRS, Saga-style orchestration across services, Circuit breaker for external bureau calls
- **Security:** Role-based access control (Borrower / Lender / Admin), BCrypt password hashing, TLS, CORS, rate limiting
- **Financial correctness:** BigDecimal everywhere for money; amortization schedules validated so the sum of principal payments equals the original loan amount

## Status / Roadmap

Built out as a 6-week, phased implementation:
- **Phase 1 (MVP):** Application → credit scoring → decision → amortization → payments, RBAC/JWT
- **Phase 2:** Event sourcing & audit logs, risk monitoring, payment gateway integration, notifications, analytics
- **Phase 3:** Mobile app (React Native), admin dashboard, API rate limiting, webhooks, document OCR/storage

Target quality bar: 100+ unit tests, 20+ integration tests, 80%+ code coverage, full Prometheus/Grafana monitoring, and a production deployment checklist covering backups, TLS, audit logging, and GDPR/PCI-DSS compliance review.