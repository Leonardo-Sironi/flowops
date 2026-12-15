# FlowOps

![Java](https://img.shields.io/badge/Java-21+-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-brightgreen)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-blue)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-green)
![Flyway](https://img.shields.io/badge/Flyway-Migrations-red)
![Tests](https://img.shields.io/badge/Tests-36-brightgreen)

**FlowOps is a backend application for task management and business workflow organization**, built with Java 21, Spring Boot, PostgreSQL, and Spring Security.

The platform provides employee management, task assignment, task execution, review workflows, and role-based access control through JWT authentication.

The project focuses on backend engineering practices, including layered architecture, REST API design, relational persistence, database migrations, automated testing, and application security.

---

## Problem

Many organizations manage internal processes using spreadsheets, emails, and messaging applications.

This can lead to:

- Delayed tasks and missed deadlines
- Unclear task ownership
- Duplicated work
- Limited workflow visibility
- Difficulty tracking task progress

FlowOps aims to centralize these operations in a structured task management platform.

## Features

### Task Management

- Create and retrieve tasks
- Assign employees to tasks
- Start and complete tasks
- Cancel tasks
- Approve or reject completed tasks
- Track task deadlines and priorities
- Enforce business rules for task transitions

### Employee Management

- Register employees
- Associate employees with tasks
- Authenticate users through email and password

### Security

- JWT-based authentication
- BCrypt password hashing
- Role-based authorization
- Employee and Manager roles
- Protected REST endpoints
- Stateless authentication

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.x |
| API | Spring Web MVC, REST |
| Security | Spring Security, OAuth2 Resource Server, JWT |
| Persistence | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Migrations | Flyway |
| Validation | Jakarta Validation |
| API Documentation | SpringDoc OpenAPI, Swagger UI |
| Testing | JUnit, Spring Boot Test, MockMvc |
| Build | Maven |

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

The following authorization scenarios were manually verified through Swagger UI:

- Successful manager authentication: `200 OK`
- Manager creating a task: `201 Created`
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

## API Documentation

FlowOps uses SpringDoc OpenAPI to generate interactive API documentation.

After starting the application, access:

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

Current migrations:

```text
src/main/resources/db/migration/

V1__create_initial_schema.sql
V2__add_task_indexes.sql
```

Hibernate validates the database schema instead of automatically modifying it.

```properties
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.open-in-view=false
```

## Automated Testing

FlowOps includes automated tests covering domain behavior, services, REST endpoints, and database persistence.

**Current test suite: 36 tests.**

Testing technologies:

- JUnit
- Mockito
- Spring Boot Test
- Spring MockMvc
- PostgreSQL integration testing

Test coverage includes:

- Domain business rules
- Task lifecycle operations
- Service behavior
- Repository interactions
- HTTP responses
- Request validation
- Exception handling
- Database persistence

### Running Tests

Windows:

```powershell
.\mvnw.cmd clean test
```

Linux / macOS:

```bash
./mvnw clean test
```

The integration tests require an accessible PostgreSQL database and the appropriate environment variables.

## Local Configuration

### Requirements

- Java 21 or later
- PostgreSQL
- Maven Wrapper

### Database

Create a PostgreSQL database named:

```sql
CREATE DATABASE flowops;
```

### Environment Variables

Configure the following variables:

| Variable | Description |
|---|---|
| DB_URL | PostgreSQL connection URL |
| DB_USERNAME | Database username |
| DB_PASSWORD | Database password |
| JWT_SECRET | Base64-encoded JWT signing secret |

Example database configuration:

```properties
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/flowops}
spring.datasource.username=${DB_USERNAME:postgres}
spring.datasource.password=${DB_PASSWORD}
security.jwt.secret=${JWT_SECRET}
```

Never commit database credentials or JWT secrets to version control.

### Run the Application

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Linux / macOS:

```bash
./mvnw spring-boot:run
```

Flyway automatically applies pending migrations during application startup.

## Project Roadmap

Completed:

- [x] REST API architecture
- [x] Layered application structure
- [x] DTOs and request validation
- [x] Global exception handling
- [x] PostgreSQL persistence
- [x] Spring Data JPA and Hibernate
- [x] Database relationships
- [x] Transaction management
- [x] Flyway migrations
- [x] Automated tests
- [x] JWT authentication
- [x] BCrypt password hashing
- [x] Role-based authorization
- [x] OpenAPI and Swagger documentation

Planned:

- [ ] Docker and Docker Compose
- [ ] CI/CD pipeline
- [ ] Cloud deployment

## Author

**Leonardo Sironi**

- GitHub: https://github.com/Leonardo-Sironi
- LinkedIn: https://www.linkedin.com/in/leonardo-sironi/
- Project: https://github.com/Leonardo-Sironi/flowops