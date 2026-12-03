# API-Hospital

A REST API for managing hospitals, doctors, patients and appointments, built on ASP.NET Core 8.

## Structure

| Folder | Role |
| --- | --- |
| `Controllers` | One controller per resource: hospitals, doctors, patients, appointments |
| `Services/Abstracts`, `Services/Concretes` | Service interfaces and their implementations |
| `Services/BusinessRules` | Domain checks kept out of the services, such as "the record must exist" |
| `Services/ValidationRules` | Input validation for create and update requests |
| `DataAccess` | Repository interfaces and EF Core implementations |
| `Models/Dtos` | Separate request and response DTOs for each resource |
| `Exceptions/Types` | `BusinessException`, `NotFoundException`, `ValidationException` |

All services, repositories and rule classes are registered through dependency injection in `Program.cs`.

## Stack

C# · ASP.NET Core 8 Web API · Entity Framework Core 8 · SQL Server · Swagger

The project also contains a `MongoDbContext` built on the MongoDB EF Core provider, kept as an experiment; the repositories use the SQL Server context.

## Running locally

Requirements: .NET 8 SDK and SQL Server LocalDB (installed with Visual Studio).

```bash
# Create the database (connection string: DataAccess/Contexts/SqlDbContext.cs)
dotnet ef database update --context SqlDbContext

# Start the API (Swagger: http://localhost:5125/swagger)
dotnet run
```
