# Django Blog Application 

Blog application developed using Python and Django with user authentication,user profiles,post management and interactive interface

## Features
* User Authentication: login, logout and user registration.
* Blog Management: Create, edit, delete and view blog posts
* User Profiles: Individual user profiles with profile picutres.
* Posts: Browse posts created by individual users.
* Pagination: Orgasied navigation through blog posts.
* Password Reset: Password Recovery functionality.

## Technologies Used
* Python 
* Django
* HTML5 
* CSS3
* SQLite

## Project Structure

```
django-blog/
│
├── blog/
│   ├── migrations/
│   ├── static/
│   │   └── blog/
│   ├── templates/
│   │   └── blog/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
├── users/
│   ├── migrations/
│   ├── templates/
│   │   └── users/
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── signals.py
│   ├── tests.py
│   └── views.py
│
├── my_project/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── media/
│   └── default.jpg
│
├── .gitignore
├── manage.py
├── requirements.txt
└── README.md
```

## Installation and Setup
1. Clone the repository:
  git clone https://github.com/IwaramMirak/django-blog.git

2. Navigate to the project directory:
  cd django-blog

3. Create a virtual environment:
  python -m venv venv

4. Activate the virtual environment(Windows):
  venv/Scripts/Activate

5. Install dependencies:
  pip install -r requirements.txt

6. Apply migrations:
  python manage.py migrate 

7. Start the development server:
  python manage.py runserver
  
8. Open http://127.0.0.1:8000/ in your browser.



## Author
Developed as a personal software development project.

