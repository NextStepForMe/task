# Todo App with Authentication

A Django-based todo application with user authentication and a beautifully styled interface.

## Features

- User registration and authentication
- Create, read, update, and delete todos
- Mark todos as complete/incomplete
- User-specific todo management (users can only see their own todos)
- Responsive design with custom CSS animations
- Modern UI with smooth interactions

## Technologies Used

- Django 4.2
- Python 3
- HTML5
- CSS3 with custom animations
- SQLite database

## Installation

1. Clone or download the project files
2. Install Django: `pip install django`
3. Run migrations: `python manage.py migrate`
4. Create a superuser: `python manage.py createsuperuser`
5. Start the development server: `python manage.py runserver`
6. Visit `http://127.0.0.1:8000/` in your browser

## Usage

1. Register a new account or log in with your credentials
2. Create new todos using the "Add New Todo" button
3. Edit or delete existing todos
4. Mark todos as complete/incomplete with the toggle button
5. View all your todos in the main dashboard

## Project Structure

```
todo_app/
├── manage.py
├── todo_app/                 # Django project settings
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── accounts/                 # Authentication app
│   ├── __init__.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   └── templates/
│       └── registration/
│           ├── login.html
│           └── register.html
├── todos/                    # Todo management app
│   ├── __init__.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   └── templates/
│       └── todos/
│           ├── todo_list.html
│           ├── todo_form.html
│           └── todo_confirm_delete.html
├── templates/                # Base templates
│   └── base.html
├── static/                   # Static files
│   └── css/
│       └── style.css
└── README.md
```

## Security Features

- Password hashing using Django's built-in authentication
- CSRF protection
- SQL injection prevention
- User authorization (users can only access their own todos)

## Design Highlights

- Modern gradient background
- Glass-morphism inspired navigation
- Smooth animations and transitions
- Responsive layout for all devices
- Intuitive user interface with clear visual feedback
- Custom checkboxes with animation effects
- Hover and focus states for interactive elements

## Known Issues and Fixes

- If you encounter a "TemplateSyntaxError: Invalid block tag" error, ensure the `{% load static %}` tag is present in base.html before using `{% static %}` tags.

## CORS Configuration

This application includes CORS headers configuration to allow cross-origin requests:
- All origins are allowed for development purposes
- Specific common development ports are explicitly allowed
- Use with caution in production environments

## Installation

1. Clone or download the project files
2. Install Django: `pip install django`
3. Run migrations: `python manage.py migrate`
4. Create a superuser: `python manage.py createsuperuser`
5. Start the development server: `python manage.py runserver`
6. Visit `http://127.0.0.1:8000/` in your browser

## Usage

1. Register a new account or log in with your credentials
2. Create new todos using the "Add New Todo" button
3. Edit or delete existing todos
4. Mark todos as complete/incomplete with the toggle button
5. View all your todos in the main dashboard

## Project Structure

```
todo_app/
├── manage.py
├── todo_app/                 # Django project settings
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── accounts/                 # Authentication app
│   ├── __init__.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   └── templates/
│       └── registration/
│           ├── login.html
│           └── register.html
├── todos/                    # Todo management app
│   ├── __init__.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   └── templates/
│       └── todos/
│           ├── todo_list.html
│           ├── todo_form.html
│           └── todo_confirm_delete.html
├── templates/                # Base templates
│   └── base.html
├── static/                   # Static files
│   └── css/
│       └── style.css
└── README.md
```

## Security Features

- Password hashing using Django's built-in authentication
- CSRF protection
- SQL injection prevention
- User authorization (users can only access their own todos)

## Design Highlights

- Modern gradient background
- Glass-morphism inspired navigation
- Smooth animations and transitions
- Responsive layout for all devices
- Intuitive user interface with clear visual feedback
- Custom checkboxes with animation effects
- Hover and focus states for interactive elements

## Customization

You can customize the application by modifying:

- `static/css/style.css` for visual changes
- Templates in the `templates/` directory for layout changes
- Forms in the app `forms.py` files for input changes
- Views in the app `views.py` files for behavior changes

## License

This project is created for educational purposes.