# ProductApp

This is an ASP.NET Core MVC application with Clean Architecture and ASP.NET Core Identity.

## Prerequisites

- .NET 8 SDK
- SQL Server (LocalDB or full)

## Running the Project

1. Navigate to the project directory.
2. Run `dotnet restore`
3. Run `dotnet ef database update` to apply migrations.
4. Run `dotnet run --project src\ProductApp.Web`
5. Open https://localhost:5001
6. Register a new user or login to access the Product CRUD functionality.

## Features

- User registration and login with ASP.NET Core Identity
- Protected Product CRUD operations (requires authentication)
- Clean Architecture with separate layers for Domain, Application, Infrastructure, and Presentation