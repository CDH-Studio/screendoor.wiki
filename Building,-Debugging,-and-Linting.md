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

# Linting code through SonarQube

The `screendoor-dev` branch has SonarQube integrated into its build pipeline. To run code review and analysis:

1. Switch to branch `screendoor-dev`.
2. Run `docker-compose build`.
3. Download the latest Linux build of `sonar-scanner` from [here](https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/).
4. Extract the contents of the `sonar-scanner` zip into a `sonar-scanner` folder in the project root.
5. Start ScreenDoor with `docker-compose up`.
6. After SonarQube has started and `sonar-scanner` is complete, view results at localhost:9000.
