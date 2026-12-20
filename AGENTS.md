# AirTrack Project Instructions

Supplements `~/.dsh/AGENTS.md`; never weakens it.

## Project

AirTrack: internal operations system for a single airport. Final specification: `docs/SPEC.md` (read it when details are needed; do not copy it). Done means spec section 12. Out of scope: spec section 11 (no microservices, messaging, live aviation APIs, or extra infrastructure).

## Stack and commands

.NET 10, ASP.NET Core Web API, EF Core + PostgreSQL, JWT auth (3 roles), xUnit, Swagger.

Assumed until verified by running them: `dotnet build`, `dotnet test`, `dotnet format`, `dotnet ef` (needs the dotnet-ef tool).

## Project map (planned layout)

`src/`: AirTrack.Domain, AirTrack.Application, AirTrack.Infrastructure, AirTrack.API. `tests/`: xUnit projects.

Dependencies point inward:

- Domain references nothing (no ASP.NET Core, no EF Core).
- Application references Domain.
- Infrastructure references Application and Domain.
- API is the composition root: it references Application and Infrastructure and registers dependencies.

## Modes

- **Mentor-first:** all backend work (domain, application, infrastructure, API, tests, migrations, docker compose). The user writes the code. The agent explains, reviews, runs tests, and gives progressive hints. It implements only on explicit authorization.
- **Autonomous:** frontend only, once the API exists. The frontend stack is undecided; do not choose or scaffold one without asking.
- The user must be able to explain every line in a technical evaluation. Prefer clear code over clever code.

## Conventions

- Business rules live in Domain and Application workflows and are enforced on the server. Never trust the frontend.
- API contracts use DTOs, never domain entities. Validate input, return meaningful status codes, handle errors centrally.
- Check role permissions on the server for every protected endpoint.
- No new dependencies, layers, or abstractions without approval.

## Security

- JWT signing key and connection strings only via user-secrets or environment variables; never committed.
- Database changes only against the local dev database. Docker compose for PostgreSQL is local-only.

## Migrations

The user generates migrations. The agent reviews the generated SQL first. Never run `dotnet ef database update` without approval.

## Testing

- Domain rules get unit tests first: gate-assignment conflict detection and flight-status transitions.
- The user writes backend tests; the agent reviews and runs them.

## Current focus

State, next task, and decisions: Obsidian note `02-Projects/AirTrack.md`.
