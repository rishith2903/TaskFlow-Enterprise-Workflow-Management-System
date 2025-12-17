# TaskFlow – Enterprise Workflow Management System

<div align="center">

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**A secure, scalable workflow management system designed for enterprise teams**

[Features](#-features) • [Architecture](#-architecture) • [Getting Started](#-getting-started) • [API Documentation](#-api-documentation) • [Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Project Structure](#-project-structure)
- [API Documentation](#-api-documentation)
- [Database Schema](#-database-schema)
- [Authentication & Authorization](#-authentication--authorization)
- [Task Workflow](#-task-workflow)
- [Environment Variables](#-environment-variables)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

TaskFlow is a production-grade, full-stack workflow management system that helps organizations manage projects, tasks, ownership, and accountability across teams. Built with enterprise best practices, it emphasizes:

- **Backend Correctness** – Strict validation, business rule enforcement
- **Auditability** – Complete history tracking for compliance
- **Role-Based Control** – Granular permissions at every level
- **Scalability** – Stateless APIs ready for horizontal scaling

### Problem Statement

Organizations frequently rely on informal or fragmented tools (spreadsheets, chats, emails) to manage internal work. These approaches suffer from:

| Challenge | Impact |
|-----------|--------|
| No role-based access control | Security vulnerabilities |
| No audit trail | Compliance risks |
| Poor ownership tracking | Missed deadlines |
| Lack of workflow enforcement | Operational inefficiency |
| Scalability limitations | Growth bottlenecks |

TaskFlow addresses all these challenges with a secure, auditable, and scalable solution.

---

## ✨ Features

### 🔐 Authentication & Security
- JWT-based authentication with access & refresh tokens
- Token rotation and revocation on logout
- Secure password hashing (BCrypt)
- Session expiration handling
- Role-based access control (RBAC)

### 👥 User Management
- Create, update, and deactivate users
- Dynamic role assignment (Admin, Manager, Employee)
- Soft delete with login prevention
- Comprehensive activity timestamps

### 📁 Project Management
- Full CRUD operations with archiving
- Manager assignment and oversight
- Project lifecycle management:
  - `Active` → `On Hold` → `Completed`
- Role-based access restrictions

### ✅ Task Management
- Create tasks with title, description, priority, due date
- Multi-user task assignments
- Subtask support with independent tracking
- Parent-child integrity enforcement

### 🔄 Workflow Enforcement
- Enforced status transitions:
  ```
  Pending → In Progress → Completed
                ↓
             Blocked
  ```
- Invalid transition prevention
- Assignment-based update restrictions

### 📜 Audit Trail
- Immutable status change logs
- Complete change history:
  - Old status, new status
  - Changed by (user)
  - Timestamp
- Read-only audit endpoints

### 💬 Collaboration
- Task comments with author tracking
- Soft delete with history preservation
- Real-time notification triggers

### 🔔 Notifications
- Event triggers for:
  - Task assignment
  - Status changes
  - Approaching due dates
- Email and webhook channels
- Async background processing

### 📊 Analytics & Reporting
- Task completion metrics
- Overdue task reports
- User workload summaries
- Project progress analytics

### 🔍 Search & Filtering
- Filter by status, priority, assignee, project, date range
- Multiple sorting options
- Mandatory pagination for performance

---

## 🏗 Architecture

TaskFlow follows **Clean Architecture** principles with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                        PRESENTATION                          │
│                    (React TypeScript SPA)                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                          API LAYER                           │
│              (ASP.NET Core Web API Controllers)              │
│         DTOs • Swagger • Error Handling • Auth               │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                       │
│                   (Business Logic Services)                  │
│       Validators • Mappings • Orchestration • DTOs           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                         CORE LAYER                           │
│                     (Domain Entities)                        │
│          Entities • Interfaces • Enums • Contracts           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     INFRASTRUCTURE LAYER                     │
│                   (Data Access & External)                   │
│      EF Core • Repositories • Email • Background Jobs        │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠 Tech Stack

### Backend (Primary Focus)

| Technology | Purpose |
|------------|---------|
| **ASP.NET Core 8** | Web API framework |
| **C#** | Primary language |
| **Entity Framework Core** | ORM (Code-First) |
| **SQL Server** | Relational database |
| **JWT** | Authentication tokens |
| **FluentValidation** | Request validation |
| **AutoMapper** | Object mapping |
| **Swagger/OpenAPI** | API documentation |

### Frontend (Supporting Layer)

| Technology | Purpose |
|------------|---------|
| **React 18** | UI framework |
| **TypeScript** | Type safety |
| **Axios** | HTTP client |
| **React Router** | Navigation |
| **Redux Toolkit** | State management |
| **React Hook Form** | Form handling |
| **Tailwind CSS** | Styling |

### DevOps & Tooling

| Tool | Purpose |
|------|---------|
| **Git & GitHub** | Version control |
| **Postman** | API testing |
| **Docker** | Containerization |
| **VS Code / Visual Studio** | Development |

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js 18+](https://nodejs.org/)
- [SQL Server](https://www.microsoft.com/sql-server) (or LocalDB)
- [Git](https://git-scm.com/)

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/taskflow.git
   cd taskflow
   ```

2. **Navigate to backend**
   ```bash
   cd backend
   ```

3. **Restore dependencies**
   ```bash
   dotnet restore
   ```

4. **Update database connection** in `TaskFlow.API/appsettings.json`:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=TaskFlowDb;Trusted_Connection=True;"
     }
   }
   ```

5. **Apply migrations**
   ```bash
   cd TaskFlow.API
   dotnet ef database update
   ```

6. **Run the API**
   ```bash
   dotnet run
   ```
   
   API will be available at: `https://localhost:7001` and `http://localhost:5001`

7. **Access Swagger UI**: `https://localhost:7001/swagger`

### Frontend Setup

1. **Navigate to frontend**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure API endpoint** in `.env`:
   ```env
   VITE_API_URL=https://localhost:7001/api
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```
   
   Frontend will be available at: `http://localhost:5173`

---

## 📂 Project Structure

```
TaskFlow/
├── backend/
│   ├── TaskFlow.API/                 # Web API (Controllers, Middleware)
│   │   ├── Controllers/              # API endpoints
│   │   ├── Middleware/               # Error handling, auth
│   │   ├── Program.cs                # Entry point
│   │   └── appsettings.json          # Configuration
│   │
│   ├── TaskFlow.Core/                # Domain Layer
│   │   ├── Entities/                 # Domain models
│   │   ├── Interfaces/               # Contracts
│   │   └── Enums/                    # Status, Priority, Role
│   │
│   ├── TaskFlow.Application/         # Business Logic
│   │   ├── Services/                 # Application services
│   │   ├── DTOs/                     # Data transfer objects
│   │   ├── Mappings/                 # AutoMapper profiles
│   │   └── Validators/               # FluentValidation
│   │
│   └── TaskFlow.Infrastructure/      # Data & External
│       ├── Data/                     # DbContext, Migrations
│       ├── Repositories/             # EF Core implementations
│       └── Services/                 # Email, notifications
│
├── frontend/
│   ├── src/
│   │   ├── api/                      # Axios & API calls
│   │   ├── components/               # Reusable components
│   │   ├── contexts/                 # React contexts
│   │   ├── hooks/                    # Custom hooks
│   │   ├── pages/                    # Route pages
│   │   │   ├── auth/                 # Login
│   │   │   ├── admin/                # Admin dashboard
│   │   │   ├── manager/              # Manager dashboard
│   │   │   └── employee/             # Employee dashboard
│   │   ├── routes/                   # Route config & guards
│   │   ├── types/                    # TypeScript types
│   │   └── utils/                    # Helpers
│   ├── package.json
│   └── tailwind.config.js
│
├── docs/                             # Additional documentation
├── .gitignore
├── docker-compose.yml                # Docker configuration
└── README.md                         # This file
```

---

## 📡 API Documentation

### Base URL
```
https://localhost:7001/api
```

### Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/auth/login` | Authenticate user, get tokens |
| `POST` | `/auth/refresh` | Refresh access token |
| `POST` | `/auth/logout` | Revoke refresh token |

### User Management

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/users` | List all users | Admin |
| `GET` | `/users/{id}` | Get user by ID | Admin |
| `POST` | `/users` | Create new user | Admin |
| `PUT` | `/users/{id}` | Update user | Admin |
| `DELETE` | `/users/{id}` | Soft delete user | Admin |
| `PUT` | `/users/{id}/role` | Assign role | Admin |

### Project Management

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/projects` | List projects | All |
| `GET` | `/projects/{id}` | Get project | All |
| `POST` | `/projects` | Create project | Manager+ |
| `PUT` | `/projects/{id}` | Update project | Manager+ |
| `PUT` | `/projects/{id}/archive` | Archive project | Manager+ |
| `PUT` | `/projects/{id}/status` | Update status | Manager+ |

### Task Management

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/tasks` | List tasks (filtered) | All |
| `GET` | `/tasks/{id}` | Get task details | Assigned |
| `POST` | `/tasks` | Create task | Manager+ |
| `PUT` | `/tasks/{id}` | Update task | Assigned |
| `PUT` | `/tasks/{id}/status` | Transition status | Assigned |
| `POST` | `/tasks/{id}/assign` | Assign users | Manager+ |

### Subtasks

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/tasks/{taskId}/subtasks` | List subtasks | Assigned |
| `POST` | `/tasks/{taskId}/subtasks` | Create subtask | Assigned |
| `PUT` | `/subtasks/{id}` | Update subtask | Assigned |

### Comments

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/tasks/{taskId}/comments` | List comments | Assigned |
| `POST` | `/tasks/{taskId}/comments` | Add comment | Assigned |
| `DELETE` | `/comments/{id}` | Soft delete | Author |

### Audit & Analytics

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/tasks/{taskId}/history` | Status history | Assigned |
| `GET` | `/analytics/completion` | Completion metrics | Manager+ |
| `GET` | `/analytics/overdue` | Overdue report | Manager+ |
| `GET` | `/analytics/workload` | User workload | Manager+ |

### Standard Response Format

**Success Response:**
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful"
}
```

**Error Response:**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      { "field": "title", "message": "Title is required" }
    ]
  }
}
```

---

## 🗄 Database Schema

### Entity Relationship Diagram

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│     User     │       │    Project   │       │     Task     │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ Id (PK)      │       │ Id (PK)      │       │ Id (PK)      │
│ Email        │       │ Name         │       │ Title        │
│ PasswordHash │       │ Description  │       │ Description  │
│ FirstName    │       │ Status       │       │ Priority     │
│ LastName     │       │ ManagerId(FK)│──┐    │ Status       │
│ RoleId (FK)  │──┐    │ CreatedAt    │  │    │ DueDate      │
│ IsActive     │  │    │ UpdatedAt    │  │    │ ProjectId(FK)│──┐
│ CreatedAt    │  │    │ IsArchived   │  │    │ CreatedAt    │  │
└──────────────┘  │    └──────────────┘  │    │ UpdatedAt    │  │
                  │                       │    └──────────────┘  │
                  │                       │           │          │
                  │    ┌──────────────┐  │           │          │
                  │    │     Role     │  │           ▼          │
                  │    ├──────────────┤  │    ┌──────────────┐  │
                  └───▶│ Id (PK)      │  │    │  SubTask     │  │
                       │ Name         │  │    ├──────────────┤  │
                       │ Description  │  │    │ Id (PK)      │  │
                       └──────────────┘  │    │ Title        │  │
                                         │    │ Status       │  │
                  ┌──────────────────────┘    │ TaskId (FK)  │──┘
                  │                           └──────────────┘
                  │
                  │    ┌──────────────────┐
                  │    │  TaskAssignment  │
                  │    ├──────────────────┤
                  │    │ Id (PK)          │
                  └───▶│ TaskId (FK)      │
                       │ UserId (FK)      │
                       │ AssignedAt       │
                       └──────────────────┘

┌───────────────────┐    ┌──────────────────┐    ┌──────────────┐
│ TaskStatusHistory │    │   TaskComment    │    │ Notification │
├───────────────────┤    ├──────────────────┤    ├──────────────┤
│ Id (PK)           │    │ Id (PK)          │    │ Id (PK)      │
│ TaskId (FK)       │    │ TaskId (FK)      │    │ UserId (FK)  │
│ OldStatus         │    │ UserId (FK)      │    │ Type         │
│ NewStatus         │    │ Content          │    │ Title        │
│ ChangedById (FK)  │    │ CreatedAt        │    │ Message      │
│ ChangedAt         │    │ IsDeleted        │    │ IsRead       │
└───────────────────┘    └──────────────────┘    │ CreatedAt    │
                                                  └──────────────┘
```

### Core Entities

| Entity | Description |
|--------|-------------|
| `User` | System users with role assignment |
| `Role` | Admin, Manager, Employee |
| `Project` | Container for tasks with lifecycle |
| `Task` | Work items with priority and workflow |
| `SubTask` | Child tasks with independent status |
| `TaskAssignment` | Many-to-many user-task mapping |
| `TaskStatusHistory` | Immutable audit records |
| `TaskComment` | Collaboration comments |
| `Notification` | User notifications |
| `RefreshToken` | JWT refresh token storage |

---

## 🔐 Authentication & Authorization

### JWT Token Flow

1. **Login**: User submits credentials → Receives access token + refresh token
2. **API Requests**: Include `Authorization: Bearer <access_token>` header
3. **Token Refresh**: When access token expires, use refresh token to get new pair
4. **Logout**: Refresh token is revoked server-side

### Token Configuration

| Setting | Value |
|---------|-------|
| Access Token Lifetime | 15 minutes |
| Refresh Token Lifetime | 7 days |
| Algorithm | HS256 |

### Role Permissions

| Permission | Admin | Manager | Employee |
|------------|:-----:|:-------:|:--------:|
| Manage Users | ✅ | ❌ | ❌ |
| Assign Roles | ✅ | ❌ | ❌ |
| View System Metrics | ✅ | ❌ | ❌ |
| Create Projects | ✅ | ✅ | ❌ |
| Manage Projects | ✅ | ✅ | ❌ |
| Create Tasks | ✅ | ✅ | ❌ |
| Assign Tasks | ✅ | ✅ | ❌ |
| View Assigned Tasks | ✅ | ✅ | ✅ |
| Update Task Status | ✅ | ✅ | ✅ |
| Add Comments | ✅ | ✅ | ✅ |

---

## 🔄 Task Workflow

### Status Transition Rules

```
┌─────────────────────────────────────────────────┐
│                 TASK LIFECYCLE                   │
└─────────────────────────────────────────────────┘
                       │
                       ▼
                 ┌─────────┐
                 │ PENDING │ ◀── Task Created
                 └────┬────┘
                      │ Start Work
                      ▼
              ┌───────────────┐
         ┌────│  IN PROGRESS  │────┐
         │    └───────────────┘    │ Issue Found
         │           │             │
         │           │ Complete    ▼
         │           │       ┌─────────┐
         │           │       │ BLOCKED │
         │           │       └────┬────┘
         │           │            │ Issue Resolved
         │           ▼            │
         │    ┌───────────┐       │
         └────│ COMPLETED │◀──────┘
              └───────────┘
```

### Allowed Transitions

| From | To | Condition |
|------|-----|-----------|
| Pending | In Progress | Task assigned |
| In Progress | Completed | All subtasks done |
| In Progress | Blocked | Issue documented |
| Blocked | In Progress | Issue resolved |

### Prohibited Transitions

- Pending → Completed (must go through In Progress)
- Completed → Any status (closed tasks are final)
- Any → Pending (cannot revert to initial)

---

## 🔧 Environment Variables

### Backend (`appsettings.json`)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=...;Database=TaskFlowDb;..."
  },
  "Jwt": {
    "SecretKey": "your-256-bit-secret-key-here",
    "Issuer": "TaskFlow",
    "Audience": "TaskFlowApp",
    "AccessTokenExpirationMinutes": 15,
    "RefreshTokenExpirationDays": 7
  },
  "Email": {
    "SmtpHost": "smtp.example.com",
    "SmtpPort": 587,
    "Username": "noreply@example.com",
    "Password": "your-email-password"
  }
}
```

### Frontend (`.env`)

```env
VITE_API_URL=https://localhost:7001/api
VITE_APP_NAME=TaskFlow
```

---

## 🧪 Testing

### Backend Tests

```bash
cd backend
dotnet test
```

**Test Categories:**
- Unit Tests: Service logic, validators
- Integration Tests: API endpoints, database operations
- E2E Tests: Full workflow scenarios

### Frontend Tests

```bash
cd frontend
npm test
```

**Test Coverage:**
- Component rendering
- Form validation
- Route guards
- API integration

---

## 🐳 Deployment

### Docker Compose

```bash
docker-compose up -d
```

This starts:
- SQL Server container
- Backend API container
- Frontend Nginx container

### Production Checklist

- [ ] Set secure JWT secret key
- [ ] Configure HTTPS certificates
- [ ] Set up database backups
- [ ] Configure logging (Serilog)
- [ ] Set up monitoring (Application Insights)
- [ ] Configure rate limiting
- [ ] Enable CORS for production domains

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Code Standards

- Follow C# coding conventions
- Use TypeScript strict mode
- Write unit tests for new features
- Update documentation as needed

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Support

- **Documentation**: Check the `/docs` folder
- **Issues**: [GitHub Issues](https://github.com/yourusername/taskflow/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/taskflow/discussions)

---

<div align="center">

**Built with ❤️ for Enterprise Teams**

</div>
#   T a s k F l o w - E n t e r p r i s e - W o r k f l o w - M a n a g e m e n t - S y s t e m  
 