# Community Knowledge Sharing Platform — .NET Edition

A full-stack learning project that explores a community knowledge-sharing workflow through a JavaScript frontend and an ASP.NET Core Web API backend.

## Overview

The application is organized into separate frontend and backend directories. The backend exposes API operations for user profiles and posts, while the frontend contains pages and scripts for interacting with the platform.

This repository is the .NET implementation of the Community Knowledge Sharing Platform project.

## Implemented functionality

- **Profile operations:** create, retrieve, update, and delete user profiles.
- **Profile login endpoint:** authenticate a profile using the submitted email and password.
- **Post management:** create, list, retrieve, update post title/description, and delete posts.
- **Post search:** search posts by title keyword.
- **Database access:** Entity Framework Core with a relational database context.
- **Frontend organization:** separate HTML, JavaScript, CSS, post, and profile areas.

> **Security note:** The current profile implementation compares submitted passwords directly with stored values. It is a learning implementation, not production-ready authentication. Password hashing, secure session/token handling, input validation, and secret management should be added before real-world use.

## Technology stack

- C# and ASP.NET Core Web API
- Entity Framework Core
- Relational database / SQL Server project assets
- HTML5, CSS3, JavaScript
- Git and GitHub

## Repository structure

```text
.
├── Backend/
│   ├── Controllers/
│   ├── DTO/
│   ├── Repository/
│   ├── Program.cs
│   └── IDS.NET.csproj
├── Frontend/
│   ├── CSS/
│   ├── JS/
│   ├── Post/
│   ├── Profile/
│   └── home.html
├── Database.bacpac
└── README.md
```

## Run locally

### Prerequisites

- .NET SDK compatible with the project target framework
- SQL Server or a compatible configured database
- A modern web browser

### Backend

1. Open a terminal in the `Backend` directory.
2. Configure the database connection in the application settings for your local environment.
3. Restore dependencies and run the API:

```bash
dotnet restore
dotnet run
```

Use the API base URL printed by the .NET application. Open the Swagger UI only if Swagger is enabled in the current configuration.

### Frontend

Open `Frontend/home.html` in a browser or serve the `Frontend` directory through a local development web server. Ensure the API base URL used by the frontend matches the running backend.

## Scope

This repository documents the functionality present in the code. Ideas such as voting, threaded comments, reputation, notifications, and personalized feeds should be treated as future enhancements unless implemented in the source.

## Notes

This is an educational software project. Do not use real credentials or production data with the current authentication implementation.
