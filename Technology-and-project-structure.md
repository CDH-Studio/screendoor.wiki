# Technology

* Frontend: JavaScript, HTML, CSS
* Backend: Django + Celery + RabbitMQ
* Database: Postgres
* Deployment: Docker
* Server: Gunicorn, Nginx

ScreenDoor pages are directly rendered using Django views and HTML templates. Additional functionality is provided using JavaScript. All JavaScript is written in the ES6 standard and transpiled to ES5 using Babel, with additional polyfills. Features such as upload progress bars, favouriting, adding notes, sharing positions, are done using AJAX requests and responses. The [Materialize](https://materializecss.com/) CSS framework is used for a CSS base with additional styling built atop.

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
# Notes on technologies used

## Docker and docker-compose

Building ScreenDoor on Docker and using `docker-compose` was invaluable for dependency management and
ease of deployment. For a web application of any complexity, these tools will considerably improve
the development process, especially when working in a team. While configuration can be
time-consuming in the beginning stage, the result is the ability to build and spin up an application
comprised of numerous parts using one command. By the end of development, our `docker-compose.yml`
contained around 10 separate containers, including the Postgres database, Django running on the
`gunicorn` server, `Nginx` for static file delivery and reverse proxy, `celery` for asynchronous
tasks, `rabbitmq` for passing messages between celery and Django, `Tika` for PDF parsing, and
`Selenium` for pulling data from the web. 

## Views and template rendering in Django

[Django's own documentation](https://docs.djangoproject.com/en/2.2/) is the best resource for
learning how Django functions. 

Briefly, Django "views" (either a Python class or function) contain some kind of logic which results
in a return statement, typically returning a rendering of an HTML template coupled with a dictionary
of various objects from a database, and the current request. For example: 

```
return render(request, 'registration/register.html', {'register_form': register_form})
```

A Django template file will look something like this, with the template tag values supplied by the
particular data being returned according to the logic of the view:

```
{% load static %}
<html>
<head>
    <title>{% block title %}{% endblock %}</title>
</head>
<body>
    <img src="{% static "images/sitelogo.png" %}" alt="Logo">
    {% block content %}{% endblock %}
</body>
</html>
```

A `models.py` file is used to define data models for a relational database.

`urls.py` contains `urlpatterns` associating a URL path with a particular Django view.

Any Python functions and tools can be used within Django.

## Celery and async functions

ScreenDoor uses Celery with RabbitMQ as a message broker to carry out scheduled and non-blocking
tasks. While powerful, Celery can be complicated and difficult to configure. For instance, changing
and accessing the state of a task in progress is a commonly-used feature and well-documented.
However, it is less well-documented that in order for a task's state to be accessed, it must first
be saved, and this requires setting the `CELERYD_STATE_DB` value in the Django project's
`settings.py`, for instance `CELERYD_STATE_DB = '/tmp/celery_state'` (`CELERY_BROKER_URL` and
`CELERY_RESULT_BACKEND` should also be set).

Tasks to be carried out asynchronously are defined in a `tasks.py` file. An async function existing
in tasks.py, for example `process_applications()` can be imported to views.py and called from a view 
using the `delay()` function, e.g. `process_applications().delay`. This causes the task to be
executed in the background by a celery worker, as opposed to immediately by the main Django process. 
Any parameters of the function in tasks.py should be passed into the `delay()` function, not the parent function.

Task functions belonging to the entire application should be annotated with `@shared_task`, e.g.:
```
@shared_task
def async_function(optional_param):
    pass
```

The `.ready()` method indicates if a task is completed, while the `.get()` method gets its return
value, if any, e.g.:

```
if async_function.ready():
    result = async_function.get()
```

The `.get()` method can be called without checking for `ready()` if a timeout value is set in the
 parameters of `.get()`, e.g. `result = async_function.get(timeout=60)`

`current_task.update_state()` can be called inside a task function to specify the `state` value 
(`PENDING`, `STARTED`, `PROGRESS`, `SUCCESS`, `FAILURE`, `RETRY`, `RECEIVED`, etc) and any `meta`
information, as a dictionary. e.g.: `meta = {'total': 25, 'completed': num_completed}`

A task state can be queried at any time by calling `AsyncResult(task_id)`. Task id is a UUID found at `task.id`.

## AJAX functions

AJAX requests are all performed using standard JavaScript, with no jQuery dependencies. A typical
AJAX function in ScreenDoor looks like the following:

```
/* Define what message displays on the applicant uploading modal */
const displayProgress = function(queryUrl) {
  fetch(queryUrl, {
    method: "POST",
    body: JSON.stringify(taskData), // data to send to Django view
    headers:{
      "Content-Type": "application/json"
    }
  }).then(function(response) {
    response.json().then(function(data) { // data being the response from Django view
      if (data.state == "PENDING") {
        progressText.innerHTML = document.getElementById("calculating-applicants-text").value + ": " + data.meta.total;
      } else if (data.state == "PROGRESS") {
        showProgressBar();
        updateProgress(data.state, data.meta);
      } else if (data.state == "SUCCESS") {
        clearInterval(updateTimer);
        uploadModal.close(); // from sd-modal.js
        window.location.assign(reloadUrl);
      } else if (data.state == "FAILURE") {
        displayError();
      }
    }).catch(error => console.error());
  });
};
```

## JavaScript and ES5 compatibility

All JavaScript is written in ES6 standard, and transpiled using `Babel` for compatibility with older
browsers such as IE11. Various polyfills are also used to make up for ES6 functions missing in older
standards. Edits to JavaScript are made in the `/static/js/es6` folder, followed by `npm run build`
being run in the `/static/js` folder to transpile the files to ES5. Polyfill scripts are included or
not included based on a script in `base_logged_in.html` which checks if the user is running Internet
Explorer. If so, the polyfill scripts are included within `<script src=` tags. 

## Scheduled tasks

ScreenDoor uses scheduled tasks executed by `celery-beat` for deleting unused authorization tokens,
deleting orphaned positions, and deleting temporary files. 

Scheduled tasks have two components: the task and the scheduling. Like async tasks, scheduled tasks
are defined as functions in tasks.py. The scheduled execution of those tasks is defined in
screendoor_app/settings.py, under `CELERY_BEAT_SCHEDULE` using json formatting. The scheduled tasks follow the format:
```
'name_of_task': {
        'task': 'screendoor.tasks.function_name',
        'schedule': crontab(minute=0, hour='*/3')
    }
```

The value for `'schedule'` can be seconds, or a `crontab()` value. For example, `crontab(minute=0,
hour=0)` will carry out the task each day at midnight. Further documentation on crontab can be found
at https://docs.celeryproject.org/en/latest/userguide/periodic-tasks.html#crontab-schedules. The
application must be restarted if a new schedule is set or an existing schedule is changed.

## String translation and resource files

All visible strings in ScreenDoor are sourced from the file `screendoor/uservisibletext.py`and
displayed via Django template language. To output a file containing all strings for translation,
first enter the Django shell inside Docker using `docker-compose exec sh` from the root directory, 
then run the following command: `python manage.py makemessages -l fr`. This will create a
`/locale/fr/` folder containing a file called `django.po`.

The django.po file contains each string used in the program as well as a description, the source
file, and the line number of the string. It also includes a field for the language-specific
translation of each String, e.g.

```
#. Translators: Confirming Position Information
#: screendoor/uservisibletext.py:113
msgid "Selection process number"
msgstr "Numéro du processus de sélection"
```

After a django.po messages file has been translated, run the following command in the Docker Django
shell: `django-admin compilemessages`. Now, the String language displayed on screen will be
determined by the session value for `LANGUAGE_SESSION_KEY`, which can be set like:
`request.session[translation.LANGUAGE_SESSION_KEY] = 'fr'`. For a more in-depth guide to translation
in Django, see [Localization: How to Create Language
Files](https://djangobook.com/localization-create-language-files/) from *The Django Book*.