# 👋 Hi, I'm Tarun Rao

I build production-grade applications using Java, Spring Boot, and React, with a strong focus on cloud-native architecture, security, and real-world integrations (APIs, messaging, databases).

---

# 📌 Portfolio Projects

## 1) Autonomous Global Event & Travel Concierge
Repository: https://github.com/tarun56785/ai-travel-agent

### What it is
An enterprise-grade, event-driven AI travel concierge built with Spring Boot and React, designed around an AI Agent architecture with secure authentication, streaming responses, and autonomous tool-calling to live external APIs.

### Key capabilities
- Secure login using Keycloak (OAuth2 Authorization Code flow) and JWT-based access
- Real-time streaming responses to the UI using Server-Sent Events (SSE)
- AI agent memory pattern using Spring AI (chat memory advisor concept)
- Live integrations to external APIs for real-world travel data
- Async fulfillment using Kafka and persistence to PostgreSQL
- GraphQL used for “Saved Itineraries” to avoid over-fetching

### Tech stack
- Frontend: React, Vite, Material UI (Glassmorphism), React-Leaflet, Zustand
- Backend: Java 21, Spring Boot 3, Spring AI, Spring Security, Spring Data JPA, GraphQL
- Infrastructure: Docker Compose, PostgreSQL, Apache Kafka, Keycloak
- External APIs: Google Vertex AI, OpenWeatherMap, Amadeus Flight Search

---

## 2) Car Collision Center – Enterprise Architecture
Repository: https://github.com/tarun56785/Car-Collision-Center

### What it is
A highly available, enterprise-style SaaS platform to manage the end-to-end lifecycle of vehicle repairs, modeled around workflow/state transitions and built as a microservices ecosystem with a React frontend.

### Key capabilities
- Microservices backbone with Config Server, Eureka service discovery, and API Gateway
- Auth service issues JWTs and uses BCrypt for secure credential handling
- Repair domain service modeled with audit history and optimized JPA access patterns
- Event-driven communication using Kafka
- Resilience patterns using circuit breakers (Resilience4j) for inter-service calls
- Observability using Micrometer tracing + Zipkin

### Tech stack
- Backend: Java 17/21, Spring Boot, Spring Cloud (Gateway/Config/Eureka/OpenFeign), Spring Security (JWT), Spring Data JPA/Hibernate, Spring Kafka, Resilience4j, Micrometer Tracing
- Frontend: React 18, Vite, Material UI, Axios, React Router
- Infra: Docker/Docker Compose, MySQL, Redis, Kafka, Zipkin

---

## 3) AI Incident-to-Claim Autopilot
Repository: https://github.com/tarun56785/ai-claim-autopilot

### What it is
A production-grade microservices platform that converts unstructured insurance incident reports into a structured claim packet. It uses local LLMs for extraction, Kafka for fault-tolerant messaging, and real-time review via GraphQL subscriptions.

### Key capabilities
- Ingestion pipeline: intake service writes to PostgreSQL and emits Kafka events
- AI triage service extracts structured JSON using Spring AI + Ollama, with retries + DLQ
- Human-in-the-loop review service uses GraphQL + WebSockets/subscriptions for real-time updates
- Fulfillment service generates a claim dossier PDF and emails it (MailHog for local testing)

### Tech stack
- Backend: Java 21, Spring Boot
- AI Integration: Spring AI, Ollama (local LLM)
- Messaging: Apache Kafka (KRaft mode)
- Database: PostgreSQL (Spring Data JPA)
- Gateway/Security: Spring Cloud Gateway + Keycloak (OAuth2/OIDC)
- APIs: REST + GraphQL (Subscriptions/WebSockets)
- Docs/Email: iText (PDF generation), Spring Mail, MailHog
- Infra: Docker & Docker Compose

---

# 🧰 Skills Highlight

- Java 17/21, Spring Boot, Spring Security, Spring Cloud
- Microservices, Kafka, Redis, PostgreSQL/MySQL
- React, Vite, Material UI
- OAuth2/OIDC with Keycloak, JWT security
- GraphQL, SSE streaming, observability (Micrometer/Zipkin)
- External API integrations (Amadeus, OpenWeather)

---

📫 Connect:
- Email: tarunrao9878@gmail.com