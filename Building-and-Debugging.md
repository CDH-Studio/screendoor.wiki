# Building the application locally

Prerequisites for building ScreenDoor locally are:
* docker
* docker-compose

Build using `docker-compose build` and run with `docker-compose up` inside the project directory.

The only valid inputs for this program are Government of Canada job postings and applications in PDF
format. The application will also not run without a valid settings.ini file containing secrets. 

# Debugging

Debugging locally on non-asynchronous functions can be done using pdb. Simply add `breakpoint()` at
any point in the code, run `docker attach screendoor` in a terminal in the project root, and execute
the code.
