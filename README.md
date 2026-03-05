# Flask JWT Todo API

A simple RESTful Todo API built with Flask, SQLAlchemy, and JWT authentication.

## Features

- User registration and login
- JWT-based authentication
- Create, read, update, and delete tasks (CRUD)
- Each user can only access their own tasks
- SQLite database for storage

## Requirements

- Python 3.7+
- Flask
- Flask-SQLAlchemy
- Flask-JWT-Extended
- Werkzeug

## Setup

1. **Clone the repository**

   ```
   git clone <your-repo-url>
   cd python_prac/todo_api
   ```

2. **Install dependencies**

   ```
   pip install flask flask_sqlalchemy flask_jwt_extended werkzeug
   ```

3. **Run the application**

   ```
   python app.py
   ```

   The API will be available at `http://localhost:5000/`.

## API Endpoints

### Register

- **POST** `/register`
- **Body** (JSON):
  ```json
  {
    "username": "your_username",
    "password": "your_password"
  }
  ```
- **Response**:
  ```json
  { "message": "User registered successfully" }
  ```

### Login

- **POST** `/login`
- **Body** (JSON):
  ```json
  {
    "username": "your_username",
    "password": "your_password"
  }
  ```
- **Response**:
  ```json
  { "access_token": "<JWT_TOKEN>" }
  ```

### Get Tasks

- **GET** `/tasks`
- **Headers**:
  ```
  Authorization: Bearer <JWT_TOKEN>
  ```
- **Response**:
  ```json
  [
    { "id": 1, "title": "Buy groceries", "completed": false },
    ...
  ]
  ```

### Add Task

- **POST** `/tasks`
- **Headers**:
  ```
  Authorization: Bearer <JWT_TOKEN>
  ```
- **Body** (JSON):
  ```json
  { "title": "Buy groceries" }
  ```
- **Response**:
  ```json
  { "message": "Task added Successfully!" }
  ```

### Update Task

- **PUT** `/tasks/<task_id>`
- **Headers**:
  ```
  Authorization: Bearer <JWT_TOKEN>
  ```
- **Body** (JSON):
  ```json
  { "title": "New title", "completed": true }
  ```
- **Response**:
  ```json
  { "message": "Task updated Successfully!" }
  ```

### Delete Task

- **DELETE** `/tasks/<task_id>`
- **Headers**:
  ```
  Authorization: Bearer <JWT_TOKEN>
  ```
- **Response**:
  ```json
  { "message": "Task deleted successfully" }
  ```

## Notes

- The SQLite database file (`todos.db`) will be created automatically.
- The JWT secret key is set in `app.py`. Change it for production use.
- Add a `.gitignore` file to exclude `*.db`, `__pycache__/`, `venv/`, `.env`, etc.
