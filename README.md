# TodoApp

A full-stack Todo application built with **FastAPI**, featuring user authentication, JWT-based authorization, database management with SQLAlchemy, Alembic migrations, server-side HTML rendering with Jinja2, and automated testing with Pytest.

This project was developed as part of my journey into backend development with Python and was built while following the course "FastAPI - The Complete Course 2026 (Beginner + Advanced)" on Udemy created by Eric Roby and Chad Darby, with additional work and configuration performed throughout the development process.

---

## Features

### User Authentication & Authorization

- User registration
- User login
- Password hashing with bcrypt
- JWT-based authentication
- Protected routes
- User-specific access to Todo items
- Different permissions for regular users and administrators

### Todo Management

- Create Todo items
- View Todo items
- Edit Todo items
- Delete Todo items
- Mark Todo items as completed
- Associate Todo items with individual users

### Web Interface

- Server-side rendered HTML using Jinja2
- Responsive interface using Bootstrap
- Dedicated pages for:
  - Login
  - Registration
  - Todo list
  - Adding Todos
  - Editing Todos
  - User management
  - Administrative functionality

### Database

- SQLAlchemy ORM
- SQLite database
- Database migrations with Alembic
- Separate database models and database configuration

### Testing

- Automated tests using Pytest
- Tests covering authentication, users, Todos, administration and application routes

---

## Technologies

| Technology | Purpose |
|------------|---------|
| **Python** | Programming language |
| **FastAPI** | Web framework |
| **SQLAlchemy** | ORM and database interaction |
| **Pydantic** | Data validation and serialization |
| **Jinja2** | Server-side HTML templating |
| **SQLite** | Current database |
| **Alembic** | Database migrations |
| **JWT** | Authentication and authorization |
| **bcrypt** | Password hashing |
| **Pytest** | Automated testing |
| **Uvicorn** | ASGI server |
| **Bootstrap** | Front-end styling |

---

## Project Structure

```text
TodoApp/
│
├── alembic/
│   ├── versions/
│   │   └── 885b00071a02_create_phone_number_for_user_column.py
│   ├── env.py
│   ├── script.py.mako
│   └── README
│
├── routers/
│   ├── __init__.py
│   ├── admin.py
│   ├── auth.py
│   ├── todos.py
│   └── users.py
│
├── static/
│   ├── css/
│   │   ├── base.css
│   │   └── bootstrap.css
│   │
│   └── js/
│       ├── base.js
│       ├── bootstrap.js
│       ├── bootstrap.js.map
│       ├── jquery-slim.js
│       ├── popper.js
│       └── popper.min.js.map
│
├── templates/
│   ├── add-todo.html
│   ├── edit-todo.html
│   ├── home.html
│   ├── layout.html
│   ├── login.html
│   ├── navbar.html
│   ├── register.html
│   └── todo.html
│
├── test/
│   ├── __init__.py
│   ├── test_admin.py
│   ├── test_auth.py
│   ├── test_example.py
│   ├── test_main.py
│   ├── test_todos.py
│   ├── test_users.py
│   └── utils.py
│
├── database.py
├── main.py
├── models.py
├── alembic.ini
├── requirements.txt
└── README.md