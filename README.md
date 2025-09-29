Task Management API
A scalable RESTful API for a Task Management System built with ASP.NET Core 8. Features include task CRUD operations, user authentication, and role-based authorization. Designed to integrate with an Angular 17 frontend.
Features

Built with .NET 8 and ASP.NET Core Web API
HTTPS enabled for secure communication
CORS configured for Angular frontend
Swagger UI for API documentation
SQL Server database with Entity Framework Core code-first migrations
Follows REST best practices

Getting Started

Prerequisites: Install .NET 8 SDK and SQL Server Express.
Clone the repo: git clone https://github.com/sadekurrahman225/task-management-api.git
Restore dependencies: dotnet restore
Apply migrations: dotnet ef database update
Run the API: dotnet run
Access Swagger: Open https://localhost:7160/swagger in your browser.

Database

Uses SQL Server with EF Core code-first migrations.
Connection string configured in appsettings.json.
Run dotnet ef migrations add InitialCreate to create new migrations.

Upcoming Features

Task model and CRUD endpoints
JWT-based authentication and role management
Integration with Angular frontend for task management UI

License
MIT