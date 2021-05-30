In this section, we list the tools we used to collaborate and work together.

## Github Kanban Board
To manage the project, we made use of the Github Kanban Board. It can be found [here](https://github.com/yrutis/movie-recommender-system/projects/1)

## Branching Model
We used the Gitflow branching model, shown in the image below. 

![Giflow Model](https://i.ibb.co/s28rqwK/4-2-1-1-gitflow.png)

Sometimes it was not clear where the code belongs (e.g. integration tests). Then we created a branch without the prefix "hotfix" or "feature".

## Pull Requests
Regularly, we merged the branches into the development branch (e.g. after a feature has been completed). 

## Docker and Docker-compose
We used docker to run and test our code. To start the complete project or several microservices, just run `docker-compose -d (optional microservice names)`.

## Continuous Integration
To continuously test and build our project, we used TravisCI because it can be integrated nicely into the Github project. The image below shows TravisCI during a build.

![TravisCI](https://i.ibb.co/H4Jkxwb/travisci.png)

## Code Quality
In order to ensure the quality of our code, we used SonarQube.
[https://sonaruzh.dev.eng.c-alm.ch/projects](https://sonaruzh.dev.eng.c-alm.ch/projects) 

## Whatsapp Group
We used a Whatsapp group to discuss the workload and distribute the jobs.