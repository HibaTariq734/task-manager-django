# Task Manager (Django)

A simple full-stack task management app built with Django templates and Bootstrap — no separate frontend framework, just Django rendering HTML directly.

## Features
- Add new tasks with title and description
- View all tasks in a list
- Edit tasks (update title, description, status)
- Delete tasks
- Status tracking (Pending / Done)

## Tech Stack
- Backend: Django
- Frontend: Django Templates + Bootstrap 5
- Database: SQLite

## Setup

```bash
python -m venv env
env\Scripts\activate
pip install django
python manage.py migrate
python manage.py runserver
```

Visit `http://127.0.0.1:8000/`

## Learning Focus
This project was built to understand:
- CRUD operations (Create, Read, Update, Delete)
- Django's template system
- Form handling with CSRF protection
- URL routing with dynamic parameters

## Author
Hiba Tariq — BSCS Student