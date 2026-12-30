# Talent Portal

Backend API for a training platform. It covers students, instructors and admins; programmes, modules and topics; quizzes, questions and tasks; timetables, notifications, progress tracking and Paystack payments.

## Stack

- .NET 8 Web API, split into `API`, `Application`, `Domain` and `Infrastructure` projects under `Src/`
- MediatR for commands and queries, AutoMapper
- Entity Framework Core on SQL Server
- JWT authentication, Serilog logging
- A `Dockerfile` for container builds

## Run locally

1. Point the API at your SQL Server. User secrets keep the connection string out of the repo:

   ```bash
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your connection string>" --project Src/API
   ```

2. Create the database:

   ```bash
   dotnet ef database update --project Src/Infrastructure --startup-project Src/API
   ```

3. Start the API:

   ```bash
   dotnet run --project Src/API
   ```
