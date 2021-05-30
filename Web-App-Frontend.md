# Webapp, Angular Frontend [![Build Status](https://travis-ci.com/yrutis/movie-recommender-system.svg?branch=main)](https://travis-ci.com/yrutis/movie-recommender-system) [![Quality Gate Status](https://sonaruzh.dev.eng.c-alm.ch/api/project_badges/measure?project=mrs-webapp&metric=alert_status)](https://sonaruzh.dev.eng.c-alm.ch/dashboard?id=mrs-webapp)

The purpose of the webapp is to enable a user to access all the functionalities provided by the backend microservices. Furthermore, the webapp itself also provided functionalities (e.g. filtering movies). The webapp is built using Angular. 

## Configuration
In the `environments` folder of the project, the host for the free-service and for the member-service can be adjusted for the local and the production environment. The environment variables cannot be set using docker-compose, since the environment variables are hardcoded during the build process. If environment variables have to be changed, one should either start the webapp locally or build the docker container again. 

## Run the webapp
### Docker-Compose
The easiest way to run the webapp is using the `docker-compose.yml` file provided in the project root.
### Using an IDE
The project can also be run using any IDE and their integrated tools to start an angular cli server.
### Start manually
After downloading the dependencies using `npm install`, running `npm start` runs the webapp locally.