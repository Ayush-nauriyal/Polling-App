Java + Spring Boot (backend) • Angular (frontend)

A full-stack polling application where users can create polls, vote in real time, and view results instantly.

✨ Features

Create single/multi-choice polls with start/end times

Vote once per user/session (server-side validation)

Live results with percentage bars

Search/sort/filter polls

Auth (JWT) (optional – toggleable)

Responsive UI (Angular + Lazy Loading)

API first design with OpenAPI/Swagger docs

🧱 Tech Stack

Backend: Java 17, Spring Boot 3, Spring Web, Spring Data JPA, Spring Security (JWT – optional), MapStruct/Lombok (optional)
DB: H2 (dev) / PostgreSQL or MySQL (prod)
Frontend: Angular 16+, RxJS, Angular Router, Tailwind/Material (optional)
Build/Tooling: Maven, Angular CLI, Docker (optional), Swagger/OpenAPI

🗂️ Repository Structure
.
├── backend/                         # Spring Boot service
│   ├── src/main/java/com/yourorg/polls/...
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── db/migration/            # Flyway SQL migrations (optional)
│   └── pom.xml
└── frontend/                        # Angular app
    ├── src/
    ├── angular.json
    └── package.json

🏗️ Architecture (High Level)
[Angular SPA]  <—HTTP/JSON—>  [Spring Boot API]  <—JPA—>  [RDBMS]
     UI                      Controllers/Services         (H2/Postgres)
   (Polling, Votes)          Auth, Validation, DTOs        Flyway (opt)

🚀 Quick Start
Prerequisites

Java 17, Maven 3.9+

Node 18+ and Angular CLI: npm i -g @angular/cli

(Prod) PostgreSQL/MySQL if not using H2

1) Backend (Spring Boot)
cd backend
# dev profile uses H2 by default
mvn spring-boot:run
# API will be at http://localhost:8080


Config (dev): src/main/resources/application.yml

spring:
  datasource:
    url: jdbc:h2:mem:polls;DB_CLOSE_DELAY=-1;MODE=PostgreSQL
    driverClassName: org.h2.Driver
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: update
    open-in-view: false
  h2:
    console:
      enabled: true
      path: /h2
server:
  port: 8080

# Optional JWT
security:
  jwt:
    secret: CHANGE_ME
    expiration: 86400


Config (prod) example (Postgres):

spring:
  datasource:
    url: jdbc:postgresql://HOST:5432/DB_NAME
    username: DB_USER
    password: DB_PASS
  jpa:
    hibernate:
      ddl-auto: validate

2) Frontend (Angular)
cd frontend
npm install
ng serve -o
# App at http://localhost:4200 (proxy to backend recommended)


Proxy (dev): frontend/proxy.conf.json

{
  "/api": {
    "target": "http://localhost:8080",
    "secure": false,
    "changeOrigin": true
  }
}


Run with proxy:

ng serve --proxy-config proxy.conf.json

🔌 API Overview
Base URL
/api/v1

Key Endpoints
Method	Path	Description	Auth
GET	/polls	List polls (query: q, state, page)	No
POST	/polls	Create a poll	Yes*
GET	/polls/{id}	Get poll details + results	No
POST	/polls/{id}/vote	Cast a vote (optionId)	No*
GET	/polls/{id}/results	Aggregated counts + percentages	No
POST	/auth/login	Obtain JWT (email/password)	No
GET	/users/me	Current user profile	Yes

* Depending on your configuration. Many apps allow anonymous voting but prevent multiple votes (cookie/IP/device/userId strategy).

Sample cURL
# Create a poll (JWT optional)
curl -X POST http://localhost:8080/api/v1/polls \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT" \
  -d '{
    "question": "Best JS framework in 2025?",
    "options": ["Angular", "React", "Vue", "Svelte"],
    "allowMultiple": false,
    "startsAt": "2025-08-15T06:00:00Z",
    "endsAt": "2025-08-20T18:00:00Z"
  }'

🧠 Data Model (Simplified)

Poll

id: UUID

question: string

options: List<Option>

allowMultiple: boolean

startsAt: Instant

endsAt: Instant

createdBy: UserRef

createdAt/updatedAt: Instant

Option

id: UUID

text: string

votes: long (derived via Vote rows or materialized)

Vote

id: UUID

pollId: UUID

optionId: UUID

voterId: String (userId/email/sessionId/IP hash)

createdAt: Instant

Unique on (pollId, voterId) to prevent duplicates.

🔐 Preventing Multiple Votes

Server-side constraint: unique (pollId, voterId)

Client hints: set a cookie or localStorage key with a per-poll token

Optional auth: Require login → use userId as voterId

Extra: IP/device fingerprinting (privacy-aware), rate limiting

🧪 Testing

Backend

cd backend
mvn test
# Integration tests with @SpringBootTest and Testcontainers (optional)


Frontend

cd frontend
npm run test
npm run lint
