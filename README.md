# ContactManager

ContactManager is an ASP.NET Core Razor Pages sample for maintaining contact records. It includes create, list, details, edit, and delete pages backed by Entity Framework Core and SQL Server.

## Features

- Contact records with name, address, city, state, ZIP code, and email fields.
- Razor Pages for creating, listing, viewing, editing, and deleting contacts.
- ASP.NET Core Identity UI and account configuration.
- Entity Framework Core SQL Server persistence and checked-in migrations.
- Development seed data for the contact list.

## Technology and prerequisites

- .NET 5 SDK
- SQL Server
- EF Core CLI tool (`dotnet-ef`) to apply migrations
- Git

The application targets .NET 5 and uses ASP.NET Core Razor Pages, ASP.NET Core Identity, and Entity Framework Core 5.

## Configure and run

From the repository root, set `ConnectionStrings:DefaultConnection` using .NET User Secrets, then restore packages, apply the migrations, and start the application:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your-local-sql-server-connection-string>" --project ContactManager/ContactManager.csproj
dotnet restore ContactManager.sln
dotnet ef database update --project ContactManager/ContactManager.csproj --startup-project ContactManager/ContactManager.csproj
dotnet run --project ContactManager/ContactManager.csproj
```

The project has a User Secrets identifier. Keep real database credentials out of committed files.

## Project structure

- `ContactManager/Pages/Contacts` — contact create, list, details, edit, and delete pages
- `ContactManager/Models/Contact.cs` — contact entity
- `ContactManager/Data/ApplicationDbContext.cs` — Identity and contact persistence
- `ContactManager/Data/Migrations` — EF Core migration history
- `ContactManager/Data/SeedData.cs` — development contact seed records

## Privacy and testing

The application seeds example contact records at startup. Verify that seed records contain only fictional or test data before using the project with real contacts or distributing a copy. Do not publish real personal contact information.

No automated test project is included in the repository. Project commands and tests were not run during this README review.

## License

No license file is present in the repository, so usage and redistribution terms are not specified.
