# SocialMedia .NET App (ScolarProject)

A social media REST API built with **ASP.NET Core 8**, following **Clean Architecture**.
Users can register and log in (JWT or Facebook), follow each other with follow requests, and chat in private or group chat rooms.

## Features

- **Authentication**: register, log in with a JWT, Facebook login (ASP.NET Core Identity)
- **Follow system**: send a follow request, accept or refuse it, unfollow, list followers, followings and pending requests
- **Chat rooms**: create private or group chat rooms, add or remove members, list a user's chat rooms
- **Messages**: send a message to a chat room and fetch its message history
- **API docs**: Swagger UI in development

## Tech stack

| Area | Technology |
|------|------------|
| Framework | .NET 8, ASP.NET Core Web API |
| Database | PostgreSQL with Entity Framework Core 9 (Npgsql) |
| Auth | ASP.NET Core Identity, JWT Bearer, Facebook OAuth |
| Mapping | AutoMapper |
| Real-time (planned) | SignalR (hub scaffolded in `Infrastructure/Context/HubContext.cs`) |
| Docs | Swagger / Swashbuckle |
| Container | Docker (Linux) |

## Architecture

The solution `ScolarProject.sln` uses Clean Architecture. Each layer depends only on the layers inside it.

```
web.Api  ──►  Infrastructure  ──►  Core.Application  ──►  Core.Domain
```

| Project | Folder | Role |
|---------|--------|------|
| `Core.Domain` | `Domain/` | Entities (`User`, `Follow`, `ChatRoom`, `Message`), enums, repository interfaces |
| `Core.Application` | `Application/` | DTOs, service interfaces, services, AutoMapper profiles |
| `Infrastructure` | `Infrastructure/` | `ApplicationDbContext`, EF Core migrations, repositories, Identity and JWT `AuthService` |
| `web.Api` | `web.Api/` | Controllers, `Program.cs` (DI, JWT and Swagger setup), configuration, Dockerfile |
| `Core` | `Core/` | Placeholder for future MediatR CQRS features |

### Domain model

- **User** extends `IdentityUser` with `Biography` and `Birthday`
- **Follow** links a `Sender` and a `Receiver` with a `Status` of `Pending` or `Accepted`
- **ChatRoom** has members, messages, a creator and an `isGroup` flag
- **Message** has content, a sender, a chat room and a timestamp

## API endpoints

### Auth: `api/Auth`
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/Register` | Create an account (`email`, `userName`, `password`, `confirmPassword`) |
| POST | `/Login` | Log in and receive a JWT |
| GET | `/FacebookLogin` | Start the Facebook login |
| GET | `/CallBack` | Facebook login callback |

### Follow: `api/Follow`
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/Follow` | Send a follow request |
| POST | `/AcceptFollowRequest/{followId}` | Accept a request |
| POST | `/RefuseFollowRequest/{followId}` | Refuse a request |
| POST | `/Unfollow` | Unfollow a user |
| GET | `/Following/{userId}` | Users that `userId` follows |
| GET | `/Followers/{userId}` | Followers of `userId` |
| GET | `/WaitingFollowRequests/{userId}` | Pending requests for `userId` |

### Chat rooms: `api/ChatRoom`
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/Create` | Create a chat room |
| POST | `/AddUser` | Add a user to a chat room |
| POST | `/RemoveUser` | Remove a user from a chat room |
| GET | `/UserChatRooms/{userId}` | List a user's chat rooms |

### Messages: `api/messages`
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/chatRoom/{chatRoomId}` | Get the messages of a chat room |
| POST | `/` | Send a message |

## Getting started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [PostgreSQL](https://www.postgresql.org/download/) running locally
- EF Core CLI: `dotnet tool install --global dotnet-ef`

### 1. Clone

```bash
git clone https://github.com/Farah-frija/SocialMedia-.Net-App.git
cd SocialMedia-.Net-App
```

### 2. Configure

Edit `web.Api/appsettings.json` or, better, use [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) so secrets stay out of Git:

```json
{
  "ConnectionStrings": {
    "WebApplication1Context": "Server=localhost;Database=ScolarProject;Username=postgres;Password=<your-password>;"
  },
  "JwtBearerTokenSettings": {
    "SecretKey": "<a-long-random-secret>",
    "Issuer": "<issuer>",
    "Audience": "<audience>",
    "ExpireTimeInSeconds": 320
  }
}
```

### 3. Create the database

```bash
dotnet ef database update --project Infrastructure --startup-project web.Api
```

### 4. Run

```bash
dotnet run --project web.Api
```

Open Swagger at **https://localhost:7280/swagger** (or http://localhost:5241/swagger).

### Run with Docker

```bash
docker build -f web.Api/Dockerfile -t socialmedia-api .
docker run -p 8080:8080 socialmedia-api
```

The container must be able to reach PostgreSQL. Set the connection string with an environment variable, for example
`-e ConnectionStrings__WebApplication1Context="Server=host.docker.internal;..."`.

## Roadmap

- Real-time chat with the SignalR hub
- Posts and comments
- CQRS with MediatR in the `Core` project
