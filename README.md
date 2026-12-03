# TaskBoard

A full-stack task management app in the style of Trello: boards, lists and cards, with a history of every action on a card.

## Tech stack

- **Backend:** ASP.NET Core 6 Web API, Entity Framework Core, PostgreSQL, AutoMapper, FluentValidation, Sieve (filtering, sorting, paging), Scrutor, Swagger
- **Frontend:** Angular 16, NgRx, Angular Material, Bootstrap, Storybook
- **Testing:** xUnit, Moq, FluentAssertions, integration tests with WebApplicationFactory
- **Infrastructure:** Docker, Docker Compose

## Architecture

The backend follows Clean Architecture:

- `TaskBoard.Domain` – entities and domain rules
- `TaskBoard.Application` – business logic, DTOs and mapping
- `TaskBoard.Infrastructure` – EF Core, PostgreSQL and repositories
- `TaskBoard.API` – controllers, validation and error-handling middleware
- `TaskBoard.Tests` – unit and integration tests

## Features

- Create and manage boards, lists and cards
- Activity history for every card
- Filtering, sorting and pagination
- Request validation and centralized error handling

## Run locally

```bash
docker compose up --build
```

- Frontend: http://localhost:4200
- API: http://localhost:7266/swagger
