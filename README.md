# FlowOps

![Java](https://img.shields.io/badge/Java-21+-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-brightgreen)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-blue)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-green)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue)
![CI](https://img.shields.io/badge/GitHub%20Actions-CI-success)
![Tests](https://img.shields.io/badge/Tests-36-brightgreen)

**FlowOps is a backend application for task management and business workflow organization**, built with Java 21, Spring Boot, PostgreSQL, and Spring Security.

The platform provides employee management, task assignment, task execution, review workflows, and role-based access control through JWT authentication.

The project focuses on backend engineering practices, including layered architecture, REST API design, relational persistence, database migrations, automated testing, containerization, and application security.

**Production API:** [https://flowops-n6tc.onrender.com](https://flowops-n6tc.onrender.com)

**Swagger Documentation:** [Access Swagger UI](https://flowops-n6tc.onrender.com/swagger-ui/index.html)

---

## Problem

Many organizations manage internal processes using spreadsheets, emails, and messaging applications.

This can lead to:

- Delayed tasks and missed deadlines.
- Unclear task ownership.
- Duplicated work.
- Limited workflow visibility.
- Difficulty tracking task progress.

FlowOps aims to centralize these operations in a structured task management platform.

## Features

### Task Management

- Create and retrieve tasks.
- Assign employees to tasks.
- Start and complete tasks.
- Cancel tasks.
- Approve or reject completed tasks.
- Track task deadlines and priorities.
- Enforce business rules for task transitions.

### Employee Management

- Register employees.
- Associate employees with tasks.
- Authenticate users through email and password.
- Manage employee roles.

### Security

- JWT-based authentication.
- BCrypt password hashing.
- Role-based authorization (RBAC).
- Employee and Manager roles.
- Protected REST endpoints.
- Stateless authentication.

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.x |
| API | Spring Web MVC, REST |
| Security | Spring Security, JWT |
| Persistence | Spring Data JPA, Hibernate |
| Database | PostgreSQL 18 |
| Migrations | Flyway |
| Validation | Jakarta Validation |
| API Documentation | SpringDoc OpenAPI, Swagger UI |
| Testing | JUnit, Mockito, Spring Boot Test, MockMvc |
| Build | Maven |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Deployment | Render |

## Architecture

FlowOps follows a layered architecture that separates HTTP handling, business logic, domain entities, and persistence.

```text
HTTP Request
     |
     v
Controller Layer
     |
     v
Service Layer
     |
     v
Domain Layer
     |
     v
Repository Layer
     |
     v
Spring Data JPA
     |
     v
Hibernate
     |
     v
PostgreSQL
```

### Main Components

- **Controller:** Handles HTTP requests and API responses.
- **Service:** Coordinates application operations and business rules.
- **Domain:** Contains entities, enumerations, and domain behavior.
- **Repository:** Provides database access through Spring Data JPA.
- **DTO:** Defines request and response structures.
- **Configuration:** Contains application and security configuration.

The application is structured as a modular monolith, keeping business responsibilities organized within a single deployable application.

## Security and Authorization

FlowOps uses stateless authentication with JSON Web Tokens (JWT).

Passwords are hashed using BCrypt, and authenticated users receive a signed JWT containing their identity and role.

### Roles

| Role | Permissions |
|---|---|
| EMPLOYEE | Access tasks, start tasks, and complete tasks |
| MANAGER | Access tasks, create tasks, assign employees, and manage task reviews and cancellations |

### Authorization Rules

| Operation | Permission |
|---|---|
| Employee registration | Public |
| Authentication | Public |
| Retrieve tasks | EMPLOYEE / MANAGER |
| Create tasks | MANAGER |
| Assign employees | MANAGER |
| Start tasks | EMPLOYEE / MANAGER |
| Complete tasks | EMPLOYEE / MANAGER |
| Approve reviews | MANAGER |
| Reject reviews | MANAGER |
| Cancel tasks | MANAGER |

Authorization is enforced by Spring Security at the HTTP endpoint level.

### Security Validation

The following authorization scenarios were manually verified through Swagger UI in production:

- Successful employee registration: `201 Created`
- Successful authentication: `200 OK`
- Authenticated task retrieval: `200 OK`
- Employee attempting to create a task: `403 Forbidden`

## REST API

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/login` | Authenticate and generate JWT |

### Tasks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/tasks` | Retrieve all tasks |
| GET | `/tasks/{id}` | Retrieve task by ID |
| POST | `/tasks` | Create a task |
| PATCH | `/tasks/{id}/assign/{employeeId}` | Assign employee |
| PATCH | `/tasks/{id}/start` | Start task |
| PATCH | `/tasks/{id}/complete` | Complete task |
| PATCH | `/tasks/{id}/approve` | Approve review |
| PATCH | `/tasks/{id}/reject` | Reject review |
| PATCH | `/tasks/{id}/cancel` | Cancel task |

### Employees

| Method | Endpoint | Description |
|---|---|---|
| POST | `/employees` | Register employee |

## Production Deployment

FlowOps is deployed using Render with a Docker-based deployment.

| Component | Platform |
|---|---|
| Backend API | Render Web Service |
| Database | Render PostgreSQL |
| Containerization | Docker |
| Deployment automation | GitHub integration |
| CI pipeline | GitHub Actions |

**Production URL:**  
https://flowops-n6tc.onrender.com

**Swagger UI:**  
https://flowops-n6tc.onrender.com/swagger-ui/index.html

**OpenAPI Specification:**  
https://flowops-n6tc.onrender.com/v3/api-docs

The application uses environment variables to manage database credentials and JWT signing secrets.

### Free Tier Limitations

The current deployment uses Render's free resources.

- The web service may spin down after inactivity.
- The first request after inactivity may take approximately 50 seconds or longer.
- The free PostgreSQL database has a limited lifetime and storage capacity.

The deployment is intended for portfolio demonstration and testing.

## API Documentation

FlowOps uses SpringDoc OpenAPI to generate interactive API documentation.

After starting the application locally, access:

- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

The Swagger interface supports Bearer JWT authorization for testing protected endpoints.

## Domain Model

### Employee

Represents a platform user.

Main attributes:

- ID
- Name
- Email
- Password hash
- Role

### Task

Represents an activity managed by the platform.

Main attributes:

- ID
- Title
- Description
- Deadline
- Priority
- Status
- Review status
- Assigned employee

### Business Rules

The application enforces rules such as:

- Tasks must have an assigned employee before being started.
- Only tasks in progress can be completed.
- Completed tasks enter a pending review state.
- Task reviews can be approved or rejected.
- Completed tasks cannot be canceled.
- Canceled or completed tasks cannot be reassigned.
- Overdue tasks are identified based on deadlines and task status.

## Database and Persistence

FlowOps uses PostgreSQL for relational data persistence.

Spring Data JPA provides repository abstractions, while Hibernate handles object-relational mapping.

Flyway manages database schema evolution through versioned migrations.

Migration files are located in:

```text
src/main/resources/db/migration/
```

Hibernate validates the database schema instead of automatically modifying it.

```properties
spring.jpa.hibernate.ddl-auto=validate
spring.flyway.enabled=true
```

## Automated Testing

FlowOps includes an automated test suite with **36 tests** covering domain behavior, services, REST endpoints, and persistence.

Testing technologies:

- JUnit
- Mockito
- Spring Boot Test
- Spring MockMvc
- H2 for isolated test database execution

Test coverage includes:

- Domain business rules.
- Task lifecycle operations.
- Service behavior.
- Repository interactions.
- HTTP responses.
- Request validation.
- Exception handling.
- Persistence behavior.

### Running Tests

Windows:

```powershell
.\mvnw.cmd clean verify
```

Linux / macOS:

```bash
./mvnw clean verify
```

## Local Configuration

### Requirements

- Java 21 or later.
- Docker Desktop (recommended).
- Maven Wrapper.
- PostgreSQL, if running without Docker.

### Environment Variables

Configure the following variables:

| Variable | Description |
|---|---|
| `DB_URL` | PostgreSQL JDBC connection URL |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |
| `JWT_SECRET` | Base64-encoded JWT signing secret |

Example:

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver
security.jwt.secret=${JWT_SECRET}
```

Never commit database credentials or JWT secrets to version control.

### Running with Docker Compose

Start the application and database:

```bash
docker compose up --build
```

Stop the containers:

```bash
docker compose down
```

### Running Locally with Maven

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Linux / macOS:

```bash
./mvnw spring-boot:run
```

Flyway automatically applies pending migrations during application startup.

## Continuous Integration

FlowOps uses GitHub Actions to automate build and test validation.

The CI pipeline runs on pushes and pull requests targeting the configured branches.

The workflow includes:

- Repository checkout.
- Java 21 setup.
- Maven dependency caching.
- Maven clean verification.
- Automated test execution.

## Project Status

**FlowOps 1.0 — Published**

Completed:

- [x] REST API architecture.
- [x] Layered application structure.
- [x] DTOs and request validation.
- [x] Global exception handling.
- [x] PostgreSQL persistence.
- [x] Spring Data JPA and Hibernate.
- [x] Database relationships.
- [x] Transaction management.
- [x] Flyway migrations.
- [x] Automated tests.
- [x] JWT authentication.
- [x] BCrypt password hashing.
- [x] Role-based authorization.
- [x] OpenAPI and Swagger documentation.
- [x] Docker and Docker Compose.
- [x] GitHub Actions CI.
- [x] Cloud deployment.
- [x] Production API validation.

## Author

**Leonardo Sironi**

- GitHub: [Leonardo-Sironi](https://github.com/Leonardo-Sironi)
- LinkedIn: [Leonardo Sironi](https://www.linkedin.com/in/leonardo-sironi/)
- Project Repository: [FlowOps](https://github.com/Leonardo-Sironi/flowops)

---

*FlowOps — Organizing work. Managing execution. Improving workflows.*