# FastAPI REST Backend - User Management System

A complete user management system with JWT authentication and role-based access control (RBAC).

## Features

- **User CRUD**: Create, Read, Update, Delete users.
- **JWT Authentication**: Secure login and token-based authorization.
- **RBAC**: Role-based access control (Admin/User).
- **FastAPI Documentation**: Interactive Swagger UI at `/docs`.

## Getting Started

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure Environment

Copy `.env.example` to `.env` and update the values.

```bash
cp .env.example .env
```

### 3. Run the Application

```bash
uvicorn app.main:app --reload
```

## API Endpoints

### Authentication

- `POST /api/v1/login/access-token`: Login to get JWT.

### Users

- `POST /api/v1/users/`: Register a new user.
- `GET /api/v1/users/me`: Get current user info (Required Token).
- `GET /api/v1/users/`: List all users (Required Admin Token).
