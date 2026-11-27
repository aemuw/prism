# Prism

A work-in-progress backend foundation for a personalised news and article platform, built with **C# and .NET**.

Prism models users, content sources, articles, tags, subscriptions, and saved articles. Its application layer uses command and query handlers to define the core workflows for authentication, source management, article feeds, search, and personal reading lists.

![C%23](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%20%2F%209-512BD4?logo=dotnet)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Clean%20Architecture-5C2D91)
![Status](https://img.shields.io/badge/Status-In%20progress-orange)

## Current Scope

### Domain Model

- Users with roles, email-verification state, blocked status, and refresh tokens.
- Content sources with types, status, verification state, and failed-fetch tracking.
- Articles with source relationships, tags, publication dates, processing status, and optional AI summaries.
- User subscriptions to sources.
- Saved articles for personal reading lists.

### Application Layer

The application layer defines commands and queries for:

- User registration, login, logout, refresh-token handling, and email verification.
- User profile retrieval and user blocking.
- Creating, deleting, subscribing to, and unsubscribing from sources.
- Retrieving a personalised feed and articles by tag.
- Searching articles.
- Saving and removing articles from a reading list.
- Retrieving saved articles.

### Persistence Foundation

- `PrismDbContext` with Entity Framework Core entity sets.
- PostgreSQL provider configuration through Npgsql.
- Docker Compose configuration for a local PostgreSQL 16 instance.

### Planned Service Contracts

The application layer defines interfaces for:

- Password hashing.
- JWT creation.
- Email delivery.
- AI-generated article summaries.

These contracts are present, but their infrastructure implementations are not yet included.

## Tech Stack

| Area | Technology |
|---|---|
| Language | C# |
| Domain and application projects | .NET 8 |
| Infrastructure project | .NET 9 |
| Architecture | Clean Architecture |
| Application pattern | CQRS with MediatR |
| Validation dependency | FluentValidation |
| Persistence | Entity Framework Core |
| Database | PostgreSQL |
| Database provider | Npgsql |
| Local database environment | Docker Compose |

## Architecture

```text
Prism.Domain
    ├── Entities
    ├── Enums
    └── Repository contracts
          |
          v
Prism.Application
    ├── Commands and queries
    ├── DTOs
    ├── Application service contracts
    └── MediatR handlers
          |
          v
Prism.Infrastructure
    └── Entity Framework Core DbContext
          |
          v
PostgreSQL
```

## Project Structure

```text
prism/
├── Prism.Domain/
│   ├── Entities/           # User, article, source, tag, saved article
│   ├── Enums/              # Article, source, and user states
│   └── Interfaces/         # Repository contracts
├── Prism.Application/
│   ├── Common/             # Pagination and mapping
│   ├── DTOs/               # Response models
│   ├── Features/           # CQRS commands and queries
│   ├── Interfaces/         # JWT, email, AI, password contracts
│   └── Exceptions/
├── Prism.Infrastructure/
│   └── Persistence/        # PrismDbContext
├── Prism.sln
└── docker-compose.yml
```

## Local Database

The repository includes a PostgreSQL service for local development:

```bash
docker compose up -d
```

It starts PostgreSQL 16 with a database named `prism_db`.

## Current Limitations

- The solution currently includes only `Prism.Domain` and `Prism.Application`.
- `Prism.Infrastructure` is present in the repository but is not yet included in the solution.
- Repository implementations, migrations, and completed database mappings are not included.
- There is no API host, controller layer, or runnable HTTP service.
- JWT, password hashing, email, and AI-summary service interfaces do not yet have implementations.
- Tests and API documentation have not been added.

## Roadmap

### Completed

- [x] Domain entities for users, sources, articles, tags, subscriptions, and saved articles.
- [x] Domain state models for article processing and source status.
- [x] CQRS commands and queries for the main planned workflows.
- [x] DTOs, pagination model, and article mapping.
- [x] Entity Framework Core `DbContext`.
- [x] PostgreSQL Docker Compose environment.

### Planned

- [ ] Add `Prism.Infrastructure` to the solution.
- [ ] Implement repository contracts with Entity Framework Core.
- [ ] Add database configurations and migrations.
- [ ] Implement JWT, password hashing, email, and AI-summary services.
- [ ] Create an ASP.NET Core Web API.
- [ ] Add validation rules and global error handling.
- [ ] Add authentication and authorisation middleware.
- [ ] Add unit and integration tests.
- [ ] Document API endpoints with OpenAPI.
