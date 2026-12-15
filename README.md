# Razor Pages CRUD with EF Core and Distributed Cache

[![CI](https://github.com/TrongDatUTC/razor-pages-efcore-ncache/actions/workflows/ci.yml/badge.svg)](https://github.com/TrongDatUTC/razor-pages-efcore-ncache/actions/workflows/ci.yml)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![EF Core](https://img.shields.io/badge/EF%20Core-SQL%20Server-512BD4)
![License](https://img.shields.io/badge/license-MIT-green)

An ASP.NET Core **Razor Pages** web app for managing a movie catalogue, built to explore EF Core and caching:

- Full **CRUD** with server-side validation (`StringLength`, `Range`, `RegularExpression`, `Required`).
- **Entity Framework Core** on SQL Server.
- **Change tracking** through `INotifyPropertyChanging` / `INotifyPropertyChanged` on the `Movie` entity.
- **Distributed caching** with NCache behind `IDistributedCache`, with a sliding expiration of 20 seconds.

## Run

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) and a SQL Server instance.

1. Provide the connection string and NCache server list in `razor-impl/Program.cs`. They are intentionally blank in the repo. Prefer [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) over committing real values.
2. Create the database:

   ```bash
   cd razor-impl
   dotnet ef database update
   ```

3. Start the app:

   ```bash
   dotnet run
   ```

## Layout

| Path | Purpose |
|---|---|
| `Models/Movie.cs` | Entity and validation rules, with change notification |
| `Context/MovieDbContext.cs` | EF Core `DbContext` |
| `Pages/Movies/*` | Create, Read, Update, Delete pages |

## Roadmap

- [ ] Move connection strings to user secrets and environment variables
- [ ] Docker Compose with SQL Server
- [ ] Integration tests with `WebApplicationFactory`

## License

[MIT](LICENSE)
