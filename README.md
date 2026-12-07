<div align="center">

# Codera Dev Road

**A learning platform: programming tracks, courses, lessons, quizzes and certificates, built with ASP.NET Core MVC.**

[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/8.0)
![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?logo=dotnet&logoColor=white)
![Identity](https://img.shields.io/badge/ASP.NET%20Core-Identity-512BD4)
![EF Core 8](https://img.shields.io/badge/EF%20Core-8.0-512BD4)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
[![Live demo](https://img.shields.io/badge/Live%20demo-codera.runasp.net-2ea44f)](https://codera.runasp.net/)

**Digital Egypt Pioneers Initiative (DEPI) graduation project**<br>
Backend lead and maintainer: **[Ahmed Abdelmonem](https://github.com/Ahmed15109)**

[Features](#features) · [Architecture](#architecture) · [Security](#security) · [Run locally](#run-locally) · [Team](#team)

</div>

---

## Overview

Learners pick a track, enroll in a course, follow its lessons, take quizzes and get a PDF certificate. Admins manage the whole catalog and see every result. It is a single server-rendered MVC app: **12 controllers, about 70 actions**, ASP.NET Core Identity with `Admin` and `User` roles, and SQL Server through EF Core.

## Features

| For | What they can do |
|---|---|
| **Learners** | Browse tracks and courses, enroll, watch lessons (video and images), take quizzes, review answers and past results, download certificates, manage their profile, read notifications |
| **Admins** | Manage tracks, courses, lessons, quizzes, questions, certificates and notifications; view all quiz results; broadcast or target notifications |
| **Access rules** | Lesson content opens only after enrollment; users only see their own profile, enrollments, results, certificates and notifications |

## Architecture

```mermaid
flowchart LR
    B[Browser] --> V[Razor views]
    V --> C[MVC controllers]
    C --> I[ASP.NET Core Identity]
    C --> D[ApplicationDbContext]
    I --> S[(SQL Server)]
    D --> S
    C --> P[Rotativa / wkhtmltopdf<br/>certificate PDFs]
```

| Layer | Technology |
|---|---|
| Web | ASP.NET Core MVC on .NET 8, Razor views |
| Identity | ASP.NET Core Identity with roles, linked to a domain `User` profile |
| Data | Entity Framework Core 8, SQL Server, code-first migrations |
| UI | Bootstrap 5.3, Bootstrap Icons, jQuery validation |
| PDF | Rotativa.AspNetCore with wkhtmltopdf |

## Security

- Role-based authorization on admin actions and ownership checks on every learner resource, resolved from the signed-in user's claim.
- Global anti-forgery validation on form posts.
- Identity cookies are HTTP-only, secure and `SameSite=Strict`.
- Uploads are checked for type and size and saved under generated file names.
- Connection strings and the first admin account come from User Secrets or environment variables, never from `appsettings.json`.

## Run locally

**Requirements:** .NET 8 SDK and SQL Server (Express or LocalDB is fine).

```powershell
git clone https://github.com/Ahmed15109/Codera-Dev-Road.git
cd Codera-Dev-Road

dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your local connection string>" --project .\progect_DEPI.csproj

dotnet tool install --global dotnet-ef --version 8.0.15
dotnet ef database update --project .\progect_DEPI.csproj
dotnet run --project .\progect_DEPI.csproj
```

Open the HTTPS address printed in the console. Certificate PDFs use the bundled Windows build of wkhtmltopdf.

<details>
<summary>Create the first admin account</summary>

On an empty database, turn on the one-time bootstrap, run the app once, then turn it off and remove the values:

```powershell
dotnet user-secrets set "BootstrapAdmin:Email" "<admin email>" --project .\progect_DEPI.csproj
dotnet user-secrets set "BootstrapAdmin:FullName" "<admin name>" --project .\progect_DEPI.csproj
dotnet user-secrets set "BootstrapAdmin:Password" "<strong password>" --project .\progect_DEPI.csproj
dotnet user-secrets set "BootstrapAdmin:Enabled" "true" --project .\progect_DEPI.csproj
dotnet run --project .\progect_DEPI.csproj

# After the first run
dotnet user-secrets set "BootstrapAdmin:Enabled" "false" --project .\progect_DEPI.csproj
dotnet user-secrets remove "BootstrapAdmin:Password" --project .\progect_DEPI.csproj
```

The bootstrap creates or links one admin profile and never resets an existing password.

</details>

## Project structure

```text
Controllers/   12 MVC controllers: courses, lessons, quizzes, results, certificates, notifications, accounts
Models/        Entities and ApplicationDbContext
ViewModels/    Form and quiz input models
Views/         Razor views grouped by feature
Migrations/    EF Core migrations
wwwroot/       CSS, JavaScript, uploads and Rotativa binaries
Program.cs     Services, middleware, roles and admin bootstrap
```

## Next steps

- Automated tests (there is no test project yet).
- Finish the `Payment` and `Review` features, which exist in the data model only.
- Score quizzes in one server-side step so results and certificates rely only on validated answers.
- Assign the learner role consistently at registration.
- Cross-platform PDF generation, so the app can run on Linux.

## Team

Built by a DEPI team; every commit is kept in the [history](https://github.com/Ahmed15109/Codera-Dev-Road/commits) and the [contributors graph](https://github.com/Ahmed15109/Codera-Dev-Road/graphs/contributors).

**Ahmed Abdelmonem (backend lead, maintainer)**
- Backend architecture, data models, relationships and migrations.
- Identity integration with domain profiles, role-based authorization and ownership checks.
- Enrollment, lessons, quizzes and results, certificates, notifications and profiles.
- Image uploads, startup and security configuration, merging the team's work, and this documentation.

**Teammates:** [MarthaFathy-1](https://github.com/MarthaFathy-1) and [mohamedgamall155](https://github.com/mohamedgamall155) worked on controllers and views, and the team built the front-end layouts.

## License and contact

No open-source license is included, so all rights are reserved. Third-party libraries keep their own licenses.

[GitHub](https://github.com/Ahmed15109) · [LinkedIn](https://www.linkedin.com/in/ahmed-abdelmonem-2a43b824a)
