# Technology

* Frontend: JavaScript, HTML, CSS
* Backend: Django + Celery + RabbitMQ
* Database: Postgres
* Deployment: Docker
* Server: Gunicorn, Nginx

ScreenDoor pages are directly rendered using Django views and HTML templates. Additional functionality is provided using JavaScript. All JavaScript is written in the ES6 standard and transpiled to ES5 using Babel, with additional polyfills. Features such as upload progress bars, favouriting, adding notes, sharing positions, are done using AJAX requests and responses.

The [Materialize](https://materializecss.com/) CSS framework is used for a CSS base with additional styling built atop.

The majority of dependencies relate to parsing data from PDF files and NLP. This project makes extensive use of [spaCy](https://github.com/explosion/spaCy), a powerful Python NLP library. Other dependencies include [python-magic](https://github.com/ahupp/python-magic), a wrapper for file-type validation, [cryptography](https://cryptography.io/en/latest/) for account validation token generation, [celery](https://github.com/celery/celery) for asynchronous and scheduled task execution, [gunicorn](https://github.com/benoitc/gunicorn) for WSGI HTTP serving, and [nginx](http://nginx.org/) for reverse-proxying and static file delivery.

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