# AirTrack - Final Project Specification

## 1. Project Identity

AirTrack is an Airport Operations Management System built using .NET 10.

It represents the internal operational software of a single airport.

Its purpose is to help airport employees coordinate flights, aircraft, airlines, terminals, gates, staff assignments, and operational activities through a centralized system.

AirTrack is an employee-facing operational application, not a passenger booking platform.

The project should demonstrate professional .NET development, layered architecture, domain modeling, relational database design, business rules, authentication, authorization, API development, and testing.

## 2. Core Objectives

The completed application must allow authorized airport employees to:

1. Manage airlines.
2. Manage aircraft.
3. Manage terminals and gates.
4. Register and manage flights.
5. Assign flights to appropriate gates.
6. Validate gate assignments.
7. Prevent conflicting assignments.
8. Manage airport staff.
9. Track flight status changes.
10. Review operational information through dashboards, maps, and graphs.
11. Access functionality according to their assigned roles.

The system represents one airport with multiple employees working against a centralized database.

Use seeded or mock airport data so the application can be demonstrated without relying on real aviation APIs.

## 3. Technology Stack

Backend:

- C#.
- .NET 10.
- ASP.NET Core Web API.
- Entity Framework Core.
- PostgreSQL.
- Dependency Injection.
- ASP.NET Core authentication and authorization.
- JWT authentication where appropriate.
- Swagger / OpenAPI.

Architecture:

- AirTrack.API
- AirTrack.Application
- AirTrack.Domain
- AirTrack.Infrastructure

Testing:

- xUnit.
- Unit tests for domain behavior.
- Application/service tests where appropriate.
- Integration tests for important API and persistence workflows.

Frontend:

- A clean employee-facing interface.
- Maps and graphs for operational visualization.
- Clear tables, filters, and forms.
- Responsive layout.

The frontend should consume the backend API rather than duplicate business logic.

## 4. Architecture Expectations

The application must use a layered architecture with clear responsibilities.

### AirTrack.Domain

Contains the core business model.

Responsibilities:

- Domain entities.
- Domain rules.
- Business invariants.
- Enums and value objects where appropriate.
- Domain behavior.

It should not depend on ASP.NET Core, Entity Framework infrastructure, or frontend concerns.

### AirTrack.Application

Contains application use cases.

Responsibilities:

- Application services.
- Commands and queries.
- DTOs.
- Interfaces.
- Validation.
- Business workflow coordination.

It should coordinate domain behavior without becoming a place for arbitrary business logic.

### AirTrack.Infrastructure

Contains external implementation details.

Responsibilities:

- Entity Framework Core.
- PostgreSQL integration.
- DbContext.
- Entity configurations.
- Repository implementations where needed.
- Persistence.
- Authentication-related infrastructure where appropriate.

### AirTrack.API

The application's HTTP entry point.

Responsibilities:

- Controllers or endpoints.
- HTTP request and response handling.
- Authentication and authorization configuration.
- Dependency injection registration.
- Middleware.
- API documentation.
- Error handling.

The architecture should remain understandable and avoid unnecessary abstractions.

## 5. Main Domain Entities

The domain should represent the operational relationships of a single airport.

Expected entities include:

### Airline

Represents an airline operating flights at the airport.

Possible information:

- Name.
- IATA or ICAO code.
- Contact information where needed.

### Aircraft

Represents an aircraft used for flights.

Possible information:

- Registration.
- Aircraft model.
- Manufacturer.
- Passenger capacity.
- Aircraft category.

### Terminal

Represents an airport terminal.

Possible information:

- Name.
- Code.
- Description.

### Gate

Represents a boarding or arrival gate belonging to a terminal.

Possible information:

- Gate number or code.
- Terminal relationship.
- Operational status.
- Aircraft compatibility restrictions where applicable.

### Flight

Represents an individual flight operation.

Possible information:

- Flight number.
- Airline.
- Aircraft.
- Origin.
- Destination.
- Scheduled arrival.
- Scheduled departure.
- Estimated arrival or departure where implemented.
- Flight status.

### GateAssignment

Represents the assignment of a flight to an airport gate.

It must preserve assignment information and enforce operational constraints.

### StaffMember

Represents an employee working at the airport.

Possible information:

- Name.
- Employee identifier.
- Role.
- Contact information where necessary.
- Employment status.

### StaffAssignment

Represents the assignment of staff members to operational duties where implemented.

### FlightStatusHistory

Records changes in flight status.

It should preserve:

- Previous status.
- New status.
- Timestamp.
- User or system responsible for the change where applicable.

The final domain model should reflect actual operational requirements rather than creating entities merely to increase project size.

## 6. Main Functional Modules

### A. Authentication and Authorization

The application must support multiple employees.

Expected roles:

- Administrator.
- Operations Manager.
- Operations Staff.

Responsibilities should be separated according to permissions.

Examples:

- Administrators manage users and system configuration.
- Operations Managers coordinate flights, gates, and assignments.
- Operations Staff access operational information and permitted workflows.

Protect API endpoints and validate permissions on the server.

### B. Flight Management

Authorized employees must be able to:

- Create flights.
- View flights.
- Update flight information.
- Filter and search flights.
- Change flight status.
- Review flight history.

Possible flight statuses:

- Scheduled.
- Boarding.
- Departed.
- Arrived.
- Delayed.
- Cancelled.

Status transitions should follow sensible business rules.

### C. Aircraft and Airline Management

The system must allow authorized employees to manage aircraft and airline information.

Flights must reference valid airlines and aircraft.

The application should prevent invalid references and preserve relational consistency.

### D. Terminal and Gate Management

The application must support:

- Creating and managing terminals.
- Creating and managing gates.
- Viewing gate availability.
- Viewing gate assignments.
- Managing gate operational status.

Gates must belong to valid terminals.

### E. Gate Assignment and Conflict Detection

This is one of the defining business workflows of AirTrack.

The application must validate gate assignments before accepting them.

Examples of business rules:

- A gate cannot have conflicting flight assignments during overlapping operational periods.
- A flight cannot be assigned to an unavailable gate.
- Aircraft must satisfy applicable gate compatibility restrictions.
- Invalid assignments must be rejected with meaningful explanations.

The backend must enforce these rules. The frontend must not be trusted to enforce them independently.

The system should make assignment conflicts understandable to employees.

### F. Staff Management

The system should support managing airport staff and their operational assignments.

Where staff assignments are implemented, the application should validate that employees are available and appropriately assigned.

Avoid unnecessary workforce-management complexity.

### G. Flight Status History

Important flight status changes should be recorded.

Employees should be able to review the operational history of a flight.

History should be append-oriented so that previous changes are not silently overwritten.

### H. Operational Dashboard

The application should provide a useful overview of airport operations.

Possible dashboard information:

- Total scheduled flights.
- Arrivals and departures.
- Delayed and cancelled flights.
- Currently occupied gates.
- Available gates.
- Upcoming flights.
- Recent status changes.
- Operational conflicts requiring attention.

Use meaningful graphs and statistics.

### I. Maps and Visualizations

The application should include visual representations of airport operations.

Examples:

- Airport terminal and gate overview.
- Gate occupancy visualization.
- Flight status distribution.
- Arrivals and departures over time.
- Flight schedules and operational trends.

Use seeded or mock airport data.

The purpose is to make operational information easier to understand, not to create a complete aviation navigation system.

## 7. Database Expectations

Use PostgreSQL with Entity Framework Core.

The database must represent the domain relationships correctly.

Expected relationships include:

- Airline to Flights.
- Aircraft to Flights.
- Terminal to Gates.
- Flight to GateAssignments.
- StaffMember to StaffAssignments.
- Flight to FlightStatusHistory.

Use:

- Appropriate foreign keys.
- Unique constraints.
- Database indexes where useful.
- EF Core migrations.
- Entity configurations.
- Correct deletion behavior.
- Referential integrity.

Important business rules should also be enforced at the application/domain level rather than relying exclusively on database constraints.

## 8. API Requirements

The API should expose organized endpoints for the application's functional modules.

It should include:

- Consistent HTTP semantics.
- DTO-based request and response contracts.
- Input validation.
- Authentication and authorization.
- Meaningful HTTP status codes.
- Centralized error handling.
- Swagger documentation.

Avoid exposing internal domain entities directly as API contracts.

## 9. Quality Requirements

The finished project must demonstrate:

- Correct layered architecture.
- Separation of domain and infrastructure concerns.
- Meaningful domain modeling.
- Clear business rules.
- Dependency injection.
- Entity Framework Core usage.
- Relational database design.
- Authentication and authorization.
- Input validation.
- Error handling.
- Automated tests.
- Maintainable and readable code.

The gate-assignment and flight-status workflows should receive particular attention because they demonstrate actual business logic.

## 10. Documentation and Presentation

The final repository must include:

- A professional README.
- Project description.
- Functional requirements.
- Technology stack.
- Architecture explanation.
- Layer responsibilities.
- Domain model.
- Entity relationship diagram.
- API documentation.
- Database setup.
- Migration instructions.
- Seed data explanation.
- Authentication and role explanation.
- Business-rule documentation.
- Testing instructions.
- Screenshots.
- Architecture diagram.

The project should be explainable during a technical evaluation, including why the layers exist, how dependencies flow, how Entity Framework interacts with PostgreSQL, and where business rules are enforced.

## 11. Scope Restrictions

AirTrack is an internal operations application for one airport.

It is not:

- A passenger booking system.
- An airline reservation platform.
- A baggage tracking system.
- A payment system.
- A multi-airport management platform.
- A real-time aviation data integration platform.
- An aircraft hardware integration system.

Do not depend on live aviation APIs.

Do not introduce microservices, distributed messaging, or unnecessary infrastructure simply to make the project appear more complex.

Keep the architecture appropriate for a single well-structured application.

## 12. Definition of Done

AirTrack is complete when an employee can:

1. Authenticate.
2. Access permitted functionality based on their role.
3. Manage airlines and aircraft.
4. Manage terminals and gates.
5. Create and manage flights.
6. Assign flights to gates.
7. Receive clear validation when assignments conflict.
8. Track flight status changes.
9. Manage relevant staff assignments.
10. View airport operational statistics and visualizations.

The backend must enforce business rules, the database must preserve relational integrity, automated tests must verify critical behavior, and the application must be documented and ready for demonstration.

The final result should resemble a small but professionally engineered airport operations management system, not merely a CRUD demonstration.
