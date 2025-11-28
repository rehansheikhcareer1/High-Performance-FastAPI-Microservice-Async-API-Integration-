# ⚡ High-Performance FastAPI Microservice

**FastAPI Microservice – Async • High Performance • API Integration**

A production-ready microservice built with FastAPI, featuring async operations, JWT authentication, and clean architecture. Built for speed, scalability, and real-world deployment.

## 🎯 Why This Project Stands Out

This isn't just a basic API - it's a complete microservice architecture that demonstrates modern Python backend development. Every line of code is written with performance and maintainability in mind.

**What makes it special:**
- Fully async operations using SQLAlchemy 2.0
- JWT-based authentication with secure password hashing
- Clean separation of concerns (models, schemas, routes)
- Production-ready configuration management
- RESTful API design following best practices

## ✨ Features

### 🔐 Authentication System
- User registration and login
- JWT token-based authentication
- Password hashing with bcrypt
- Token expiration and refresh mechanism
- Role-based access control (User/Admin)

### 📋 Task Management API
- Create, read, update, delete tasks
- Filter tasks by status and priority
- User-specific task isolation
- Admin dashboard for all tasks
- Async database operations for better performance

### 🚀 Performance & Architecture
- Fully asynchronous operations
- Non-blocking database queries
- Efficient connection pooling
- CORS enabled for frontend integration
- Environment-based configuration

## 🛠️ Tech Stack

- **Framework:** FastAPI 0.104+ (Modern, fast, async)
- **Server:** Uvicorn with async workers
- **Database:** SQLAlchemy 2.0 (Async ORM)
- **Authentication:** Python-JOSE (JWT), Passlib (Password hashing)
- **Validation:** Pydantic v2 (Data validation)
- **Database:** SQLite (easily switch to PostgreSQL/MySQL)

## 📦 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Step 1: Clone the Repository
```bash
git clone https://github.com/rehansheikhcareer1/High-Performance-FastAPI-Microservice.git
cd High-Performance-FastAPI-Microservice
```

### Step 2: Create Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment
```bash
# Copy example env file
cp .env.example .env

# Edit .env file with your settings (optional for local development)
```

### Step 5: Run the Application
```bash
python run.py
```

The API will be available at `http://localhost:8000` 🎉

## 📚 API Documentation

FastAPI automatically generates interactive API documentation:

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

### Quick API Reference

#### Authentication Endpoints
```
POST   /api/auth/register      - Register new user
POST   /api/auth/login         - Login (get JWT token)
GET    /api/auth/me            - Get current user info
GET    /api/auth/health        - Auth service health check
```

#### Task Endpoints
```
POST   /api/tasks/             - Create new task
GET    /api/tasks/             - Get my tasks (with filters)
GET    /api/tasks/{id}         - Get specific task
PUT    /api/tasks/{id}         - Update task
DELETE /api/tasks/{id}         - Delete task
GET    /api/tasks/all/admin    - Admin: Get all tasks
```

#### System Endpoints
```
GET    /                       - API info
GET    /health                 - Health check
```

## 🔑 Authentication Flow

1. **Register a new user:**
```bash
POST /api/auth/register
{
  "email": "user@example.com",
  "username": "johndoe",
  "password": "securepass123"
}
```

2. **Login to get token:**
```bash
POST /api/auth/login
Form Data:
  username: johndoe
  password: securepass123

Response:
{
  "access_token": "eyJhbGc...",
  "token_type": "bearer"
}
```

3. **Use token in requests:**
```bash
Authorization: Bearer eyJhbGc...
```

## 💡 Code Structure

```
p2/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI app & configuration
│   ├── config.py            # Settings management
│   ├── database.py          # Database connection & session
│   ├── models.py            # SQLAlchemy models
│   ├── schemas.py           # Pydantic schemas
│   ├── auth.py              # Authentication logic
│   └── routers/
│       ├── auth_routes.py   # Auth endpoints
│       └── task_routes.py   # Task endpoints
├── run.py                   # Application runner
├── requirements.txt         # Dependencies
├── .env.example            # Environment template
└── README.md
```

## 🧪 Testing the API

### Using Swagger UI (Easiest)
1. Go to http://localhost:8000/docs
2. Click "Try it out" on any endpoint
3. Fill in the parameters
4. Click "Execute"

### Using cURL
```bash
# Register user
curl -X POST "http://localhost:8000/api/auth/register" \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","username":"testuser","password":"test123"}'

# Login
curl -X POST "http://localhost:8000/api/auth/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=testuser&password=test123"

# Create task (use token from login)
curl -X POST "http://localhost:8000/api/tasks/" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"title":"My Task","description":"Task description","status":"pending","priority":"high"}'
```

## 🚀 Deployment

### Environment Variables for Production
```env
DEBUG=False
SECRET_KEY=your-super-secret-key-change-this
DATABASE_URL=postgresql+asyncpg://user:pass@localhost/dbname
ALLOWED_ORIGINS=https://yourdomain.com
```

### Docker Deployment (Optional)
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "run.py"]
```

## 💭 What I Learned

Building this microservice taught me:
- Async programming in Python (asyncio, async/await)
- FastAPI framework and its powerful features
- JWT authentication implementation
- Database design with SQLAlchemy ORM
- RESTful API best practices
- Clean code architecture and separation of concerns
- Production-ready configuration management

## 🎓 Key Concepts Demonstrated

- **Async/Await:** All database operations are non-blocking
- **Dependency Injection:** FastAPI's powerful DI system
- **Pydantic Models:** Type-safe request/response validation
- **JWT Security:** Industry-standard authentication
- **Clean Architecture:** Separation of routes, models, and business logic
- **Environment Config:** 12-factor app methodology

## 🤝 Connect With Me

Built this project to showcase my backend development skills. Let's connect!

- **GitHub:** [@rehansheikhcareer1](https://github.com/rehansheikhcareer1)
- **LinkedIn:** [linkedin.com/in/therehansheikh](https://www.linkedin.com/in/therehansheikh)
- **Email:** rehan.sheikh.career1@gmail.com
- **Mobile:** +91 7719984704

## 📝 License

This project is open source and available under the MIT License.

---

⭐ If you find this project useful, please give it a star!

**Note:** This is a portfolio project demonstrating modern Python backend development with FastAPI. The code is production-ready and follows industry best practices. Feel free to use it as a reference or starting point for your own microservices.
