# Technology

* Frontend: JavaScript, HTML, CSS
* Backend: Django + Celery + RabbitMQ
* Database: Postgres
* Deployment: Docker
* Server: Gunicorn, Nginx

# Project Structure

The ScreenDoor project structure is as follows. All dependencies can be found in DOCKERFILE, requirements.txt, and docker-compose.yml. 

```
├── celerybeat-schedule			# Scheduled tasks file
├── data				# RabbitMQ data directory
├── docker-compose.yml			# Docker-compose configuration
├── Dockerfile				# Docker configuration 
├── LICENSE				# MIT license
├── manage.py				# Django project management script
├── nginx				# Nginx configuration directory
├── README.md				# Readme file
├── requirements.txt			# Pip dependencies
│
├── screendoor				# Django application folder
│   ├── admin.py			# Admin panel settings
│   ├── apps.py				# Application configuration
│   ├── forms.py			# Django forms
│   ├── locale				# String localization
│   ├── management			# Custom management functions
│   ├── migrations			# ORM data
│   ├── models.py			# Data models
│   ├── NLP				# NLP-related scripts
│   ├── parseapplication.py		# Application parsing
│   ├── parseposter.py			# Job posting parsing
│   ├── redactor.py			# Redacting sensitive information from applications
│   ├── tasks.py			# Async tasks executed by Celery
│   ├── templates			# HTML templates rendered by Django
│   ├── templatetags			# Custom filters used in templates
│   ├── tests.py			# Unit tests
│   ├── urls.py				# URL configuration
│   ├── uservisibletext.py		# String resource file
│   ├── utils.py			# Misc. helper functions
│   └── views				# Folder containing Django views
│
├── screendoor_app			# Django project settings folder
│   ├── celery.py			# Celery configuration
│   ├── settings.py			# Django project settings
│   ├── urls.py				# Django project URLs
│   └── wsgi.py				# Django WSGI settings
│
└── static				# Static files (js, css, img)
```