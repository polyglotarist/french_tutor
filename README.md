# French Tutor

A REST API for learning French through songs. Artists, songs (with lyrics and translations), and vocabulary terms are stored together so learners can study real French lyrics one word at a time.

## Features

- Browse artists, songs (with full lyrics + English translations), and vocabulary terms
- Each song links to its vocabulary terms; each term links back to the songs it appears in
- Auto-migration and seed data on startup — no manual DB setup needed
- Serilog structured logging
- Swagger UI

## Tech Stack

- **ASP.NET Core 9** — minimal API
- **Entity Framework Core 9** — SQL Server, Code-First migrations
- **Serilog** — structured logging

## Prerequisites

- .NET 9 SDK
- Docker (for SQL Server)

## Setup

### 1. Start SQL Server

```bash
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Password123" \
  -p 1433:1433 --name french-tutor-sql -d mcr.microsoft.com/mssql/server:2022-latest
```

### 2. Configure the connection string

Set the `CONNECTION_STRING` environment variable:

```bash
export CONNECTION_STRING="Server=localhost,1433;Database=FrenchTutor2Db;User Id=sa;Password=Password123;TrustServerCertificate=True;MultipleActiveResultSets=True;"
```

Or create a `connection_string.env` file in the project root with the connection string as its only content.

### 3. Run the API

```bash
dotnet run --project src/FrenchTutor.Api
# Swagger UI at https://localhost:7xxx/swagger
```

The database is created and seeded automatically on first run.

## API Endpoints

### Artists
| Method | Path | Description |
|--------|------|-------------|
| GET | `/artists` | List all artists |
| GET | `/artists/{id}` | Get artist with song list |
| POST | `/artists` | Create artist |

### Songs
| Method | Path | Description |
|--------|------|-------------|
| GET | `/songs` | List all songs |
| GET | `/songs/{id}` | Get song with lyrics, translation, and terms |
| POST | `/songs` | Create song |

### Terms
| Method | Path | Description |
|--------|------|-------------|
| GET | `/terms` | List all vocabulary terms |
| GET | `/terms/{id}` | Get term with linked songs |
| POST | `/terms` | Create term |
