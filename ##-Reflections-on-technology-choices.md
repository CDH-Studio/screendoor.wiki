Developing ScreenDoor was a tremendous learning experience for us as co-op students, using languages and technology
with which we had no or little experience. Our basic technology choices were formulated during the
first sprint, and were primarily driven by our understanding of what would serve the Natural
Language Processing (NLP) component of the application. Specifically, we determined early on that
Python would be the most effective language for NLP and PDF processing, and choosing a Python-based
web framework would facilitate the integration of these functions into the overall logic. We found
that using a non-Python web framework would essentially mean calling Python scripts from the command
line and taking their return values, and a greater fragmentation of the application. Since all data
in the program is derived from scripts parsing PDF files, this was undesirable.

Determining that a Python-based web framework would be ideal for our use case, our choices were
essentially between Django and Flask, the latter being lightweight and the former being a "batteries
included" toolset featuring a robust ORM system and admin tools. Django was thus identified as the
back-end framework for ScreenDoor. PostgreSQL was chosen as a relational database engine due to its
open license, reputation, and wide use within Amazon Web Services (AWS). No specific front-end
framework was chosen, largely due to our team's lack of experience with React-like tools and the
possibility of learning such tools slowing development. Pages are rendered using data from the
Postgres database accessed through Django's ORM, using Django templates and template language, 
with additional functionality from JavaScript. 

This combination turned out to be beneficial for development and assisted us in reaching ambitious
sprint goals. Our first sprint goal was to parse a PDF job poster, and demonstrate user
registration and authentication. ScreenDoor uses a custom user model built on Django's default user
model, and takes advantage of Django's robust forms system to register and authenticate users.
Confirming user e-mail accounts uses a custom email authentication token model, comprised of a user
and a key, generated using Python's `cryptography` library. Upon registering an account with a
@canada.ca address, the prospective user will receive an e-mail containing a link with a unique
token to confirm the e-mail address and enable the user's account upon clicking. Once a token has
been used, it is deleted and is no longer valid. If a key is not used within 48 hours, it is
automatically deleted.

Django was likewise a good choice for its effortless integration with other Python code, allowing us
to directly access, manipulate, and deploy parsed PDF data. Django also scales well, and would
easily handle greater program complexity or size. It is unlikely that ScreenDoor's development would 
have been as successful with different technology choices. 

The main limitations we encountered during development concerned our direct rendering of pages from
Django templates. While this feature allows for fast development and easy code reuse, it results in
a static page whose data cannot be easily manipulated. For instance, changing how data is displayed
on a page would generally require a page reload, in the form of a GET or POST request. To avoid
awkwardness for the user, AJAX calls are used to track applicant processing progress, "favouriting"
applicants, sharing positions with other users, adding notes to questions, editing positions, and
notifying users if a page was changed by another user. However, sorting positions, and sorting and
filtering applicants, still relies on GET requests due to the complexity of directly manipulating a
large number of existing DOM elements.

Having limited experience designing web applications in the past, we did not anticipate these issue,
and AJAX was the best solution we found for most cases. From a front-end point of view, the
desirability of a REST (representational state transfer) API became evident during development. In a
REST-based web application, rather than directly rendering a website *ala* Django's HTML templates,
the web framework will return serialized data to be consumed by the front-end, typically using
JavaScript or a JavaScript framework. In the case of Django, [Django REST
Framework](https://www.django-rest-framework.org/) is a popular tool to return JSON data rather than
a template-based static page. A REST solution also allows for greater separation between the middle
and back-end and the user-visible front-end. 

Faced with the same choices again, the most significant change to consider would be the value of
using a REST framework. This would also change the approach to JavaScript; in ScreenDoor currently, 
JavaScript is heavily used but primarily manipulates existing DOM elements; using a REST API, the 
front-end would have to be written from scratch in JavaScript, possibly with the help of a front-end 
framework such as React. An additional benefit of a REST API is allowing for the possibility of
other programs directly tapping into an application and consuming its data, thus allowing for better
integration with other tools.

The biggest "hassle" overall with Django is the process of migrating when changes are made to data
models. Sometimes this required wiping the test database and clearing migration .py files and
rebuilding the application. While this was a minor nuisance, an important note is that you must
establish your user model before any others, or migration can be significantly more painful.