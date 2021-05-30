# General Architecture
The movie recommender System is split into multiple different microservices. An abstract overview of the architecture is shown in the image below.
![Architecture](https://i.ibb.co/pJwx64P/Capture.png)

## Docker Compose
All microservices are dockerized and orchestrated using docker-compose. For the scope of this project, local deployment via docker-compose is sufficient. All containers have environment variables that allow us to connect them to each other. We only expose containers, that also need to be accessible for the users.

## Webapp (TypeScript, Angular 10+)
The Angular webapp serves as the entry point for the user and enables interaction with the two microservices. The webapp is exposed. Communication with protected member-service endpoints is secured using Basic Authentication. 

## Free-Service (Java, Spring Boot)
The free-service is a Spring Boot microservice and handles all functionality available for users that are not registered. The free-service is exposed and the endpoints are not protected. On startup, the free service initializes the database with movies and actors if they do not exist yet. Furthermore, the free-service connects to the official "The Movie Database API" to load up-to-date information about actors and movies (e.g. watch providers, current popularity, etc.). The requests to the Movie Database API are cached using the default spring caches. The free-service connects to the inference-service which is responsible for generating movie recommendations for users that are not signed in.

## Member-Service (Java, Spring Boot)
The member-service is a Spring Boot microservice and handles all functionality available for users that are registered or want to register. The member-service is exposed and the endpoints are protected using Basic Authentication. On startup, the free service initializes the database with the previous rating of other users if they do not exist yet. Furthermore, the member-service connects to the official "The Movie Database API" to load up-to-date information about movies (e.g. watch providers, current popularity, etc.). The requests to the Movie Database API are cached using the default spring caches. The member-service connects to the training-service which is responsible for generating movie recommendations for users that are signed in.

## Inference-Service (Python, Flask)
The inference-service is responsible for generating movie recommendations for users that are not signed in. It connects to the postgres database where it accesses information about previous user ratings. The inference-service is not exposed.  At startup, the inference service loads the rating table from the database in memory. This way it can handle recommendations faster. The job of the inference service is to generate recommendations based on the free user's preferences (who is not logged in). The algorithm is properly explained in the respective section. 

## Training-Service (Python, Flask)
The training-service is responsible for generating movie recommendations for users that are signed in. It connects to the postgres database where it accesses information about previous user ratings. The training-service is not exposed. The training service uses collaborative filtering (using the fastAI and PyTorch library) to generate high quality recommendations for the logged in user. The training is async started by calling the train recommendation endpoint. More details on the algorithm and the microservice is in the respective section.

## Postgres Database
The postgres database is not exposed. It stores information about users and their accounts. Furthermore, it holds a subset of the initially provided dataset. The subset only contains movie and actor IDs and their popularity score as well as user ratings which are enough for the inference and for training the recommender system. All other meta-data of movies and actors is provided by the Movie Database API.

## Comments about the architectural choice
We could have spilt the free-service and the member-service in a third one that handles everything that is connected to the MovieDB API, since both microservices connect to it anyway. But the free-service and the member-service have to query the information in a different way. Furthermore, we would then need all the classes related to the MovieDB API present in three microservices, since they need to parse the responses of the API and further process them. Additionally, we would have a microservice with only one endpoint. This is why we decided to spilt the microservices based on the user groups that targets them. 