# Creatify Backend Interview Project

A Django REST framework project with JWT authentication implementing three API endpoints.

## Features

- ✅ User registration (`/signup/`)
- ✅ User login with JWT tokens (`/signin/`)  
- ✅ User profile retrieval (`/me/`)
- ✅ Docker containerization
- ✅ JWT authentication

## API Endpoints

### 1. POST /signup/
Register a new user.

**Request:**
```json
{
    "email": "user@example.com",
    "password": "password123"
}
```

**Response:**
```json
{
    "id": 1,
    "email": "user@example.com"
}
```

### 2. POST /signin/
Login and get JWT tokens.

**Request:**
```json
{
    "email": "user@example.com", 
    "password": "password123"
}
```

**Response:**
```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 3. GET /me/
Get current user information (requires JWT authentication).

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response:**
```json
{
    "id": 1,
    "email": "user@example.com",
    "username": "user"
}
```

## Quick Start

### Prerequisites
- Docker
- Docker Compose

### Running the Project

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd creatify-project
   ```

2. **Start the services**
   ```bash
   docker-compose up
   ```

3. **Test the APIs** (in a new terminal)
   ```bash
   # Register
   curl -X POST "http://127.0.0.1:8000/signup/" \
        -H "Content-Type: application/json" \
        -d '{"email": "test@test.com", "password": "123"}'

   # Login
   curl -X POST "http://127.0.0.1:8000/signin/" \
        -H "Content-Type: application/json" \
        -d '{"email": "test@test.com", "password": "123"}'

   # Get user info (replace with actual token)
   curl -X GET "http://127.0.0.1:8000/me/" \
        -H "Authorization: Bearer <access_token>"
   ```

## Project Structure

```
creatify-project/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── manage.py
├── creatify/          # Django project
└── api/               # Django app with API endpoints
```

## Technologies Used

- Django 4.2.7
- Django REST Framework 3.14.0
- Django REST Framework Simple JWT 5.3.0
- Docker + Docker Compose
- SQLite (development)