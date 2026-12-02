# ContosoPizza

An ASP.NET Core Web API project targeting `.NET 10.0` for managing a pizza menu.

This project is part of the HCL .NET Training Program.

## Prerequisites

- [.NET 10.0 SDK](https://dotnet.microsoft.com/download)

## Getting Started

1. Restore dependencies and build the project:

   ```bash
   dotnet build
   ```

2. Run the application:

   ```bash
   dotnet run
   ```

   In development mode, OpenAPI documentation is mapped automatically via `Microsoft.AspNetCore.OpenApi`.

## Project Structure

- `Controllers/` — API controllers (`PizzaController.cs`, `WeatherForecastController.cs`)
- `Models/` — Data models (`Pizza.cs`)
- `Services/` — Business logic and in-memory data store (`PizzaService.cs`)
- `Program.cs` — Application startup and middleware configuration
- `ContosoPizza.http` — HTTP request file for testing endpoints

## Testing Endpoints

You can test the API endpoints using `ContosoPizza.http` (for example, in Visual Studio, VS Code with the REST Client extension, or Rider) or via `curl` while the app is running.
