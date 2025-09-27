# 🚀 Serverus - Secure backend server with FastAPI

This project implements a RESTful backend server developed with FastAPI, designed as a foundation for web applications with authentication and database connectivity.

It focuses on the implementation of cybersecurity techniques, following the recommendations of the OWASP Top 10, with the goal of protecting the application against the most common vulnerabilities in web systems. Security measures include:

- 🔐 Password hashing using bcrypt for secure credential storage.

- 🔑 JWT-based authentication (JSON Web Tokens) to control access to protected resources.

- 📦 A modular and maintainable architecture inspired by Clean Architecture / DDD, aligned with FastAPI community conventions.
  ```
  # Project structure
  .
  └── app
      ├── api
      │   └── v1
      │   └── routes
      ├── core
      ├── crud
      ├── db
      │   └── models
      ├── exceptions
      ├── schemas
      └── utils
  ```

## 📋 Requirements

- Python 3.10+

- pip (Python package manager)

- Git

- (Optional) MySQL, if connecting to a database later

  > ⚠️ **Important Note – User Model**
  > 
  > The database model for storing user information is basic and includes the following fields:
  > 
  > - `id` (NUMBER)
  > - `username` (VARCHAR)
  > - `email` (VARCHAR)
  > - `password` (VARCHAR)
  > - `created_at` (DATE)
  > 
  > If you need to modify the model, make sure to update the corresponding application files:
  > 
  > - `app/db/models/user.py`
  > - `app/crud/user.py`
  > - `app/schemas/user.py`

  > ⚙️ **Important Note – Database Configuration**
  > 
  > The project is configured to connect to a MySQL database exposed on port `3306` at `localhost`, using SQLAlchemy to manage sessions.
  > 
  > If you plan to use a different DBMS (e.g., PostgreSQL), you must update the session configuration files accordingly:
  > 
  > - `app/core/config.py`
  > - `app/db/session.py`

## ✅ Check the installed versions:
```bash
python --version
pip --version
git --version
```
## ⚙ Installation
### 1. Clone this repository:

```bash
git clone https://github.com/DaCeL13/Serverus.git
cd Serverus
```
### 2. Create and activate a virtual environment:

#### Linux/macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

#### Windows (PowerShell)

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies:

```bash
pip install -r requirements.txt
```

## ▶️ Server Execution
Start the server with:

```bash
uvicorn main:app --reload --port 8080
```

- The API will be available at: http://127.0.0.1:8080

- Interactive documentation:

  - Swagger UI: http://127.0.0.1:8080/docs

  - ReDoc: http://127.0.0.1:8080/redoc

## ✨ And that’s it! Your backend application is up and running 🚀