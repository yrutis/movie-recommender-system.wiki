# Free-Service, Spring Boot Microservice [![Build Status](https://travis-ci.com/yrutis/movie-recommender-system.svg?branch=main)](https://travis-ci.com/yrutis/movie-recommender-system) [![Quality Gate Status](https://sonaruzh.dev.eng.c-alm.ch/api/project_badges/measure?project=mrs-free-service&metric=alert_status)](https://sonaruzh.dev.eng.c-alm.ch/dashboard?id=mrs-free-service)

The purpose of the free-service microservice is to handle all requests related to the functionalities that are available without being logged in.

## Configuration
In the `application.yml` file of the microservice, a few important properties can be configured.
```
...
# database connection and login credentials
3: spring.datasource.url: jdbc:postgresql://localhost:5432/mrs
4: spring.datasource.username: admin
5: spring.datasource.password: admin
...
# hosts, gui is used to whitelist the frontend (CORS), inference is used to talk to the inference service
15: hosts:
16:   gui: "http://localhost:4200"
17:   inference: "http://localhost:5004"
...
# the api-key is needed to query themoviedb API, either set it directly or use the TMDB-API-KEY environment variable
# the watch-provider-locale is a country code which determines from which country the watch providers (e.g. available on Netflix) should be displayed
20: tmdb:
21:   url: "https://api.themoviedb.org/3"
22:   api-key: ${TMDB-API-KEY}
23:   watch-provider-locale: "CH"

```

## Run the microservice
In order to run the free-service, the postgres database has to be running first! Make sure you provide a valid tmdb API-KEY.
### Docker-Compose
The easiest way to run the free-service is using the `docker-compose.yml` file provided in the project root.
### Using an IDE
The project can also be run using any IDE and their integrated tools to start a spring-boot server.
### Start manually
After building the project using `mvn clean install`, a `free-service.jar` file is generated in the `target` folder. Navigate to this folder and execute `java -jar free-service.jar`

## Endpoints

### Get Movies
Returns a list of movies

|||
| ------------- | ------------- |
| URL | http://server:port/api/movies/{amount}/{popularity} |
| METHOD | GET |
| CONTENT-TYPE| application/json |
| PATH VARIABLES | amount = the number of movies to be returned, popularity = the popularity of the movies to be returned |
| RESPONSE | list of movies |

<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
GET http://server:port/api/movies/1/5
```

</p>
<b>Response</b>
<p>

```json
{
}
```

</p>
</details>  

### Get Actors
Returns a list of actors
|||
| ------------- | ------------- |
| URL | http://server:port/api/actors/{amount}/{popularity} |
| METHOD | GET |
| PATH VARIABLES | amount = the number of actors to be returned, popularity = the popularity of the actors to be returned |
| RESPONSE | list of actors |

### Get Recommendations
Returns a list of actors
|||
| ------------- | ------------- |
| URL | http://server:port/api/recommendations |
| METHOD | POST |
| REQUEST BODY | RatingDto object containing list of actor ratings and list of movie ratings |
| RESPONSE | list of recommended movies |

## Using Popularity to return movies and actors
In the frontend, the users should be able to rate different movies and actors. Since there are many movies/actors in the database, we want to show more popular movies/actors with a higher likelihood. To achieve this, we sort the movies/actors in the database based on their popularity score (provided in the dataset). We then select a ID of a movies/actors based on a negative exponential distribution, described [here](https://stackoverflow.com/a/20408401).
The formula is as follows:
`X = -ln(exp(-λl) - (exp(-λl) - exp(-λh)) * U) / λ` Where `l` is the lower bound, `h` the upper bound and `U` a random number between 0 and 1.
As lower bound for the distribution we use 1, as upper bound we use the number of movies/actors in the database.
As a lambda value we started out using `λ = 1/(number of movies) * 25`. But we found that even though popular movies/actors are shown more often, there are still quite a few movies/actors that are not known to most people. To combat this, we introduced a popularity slider which allows the user to set the popularity of movies/actors returned based on their knowledge. The slider ranges from 1-10 and the new lambda value is calculated as follows: `λ = 1/(number of movies) * 50 * slider-value`

We generated 10000 random IDs with this method and plotted them into a histogram which shows the distribution of the IDs drawn. Since images with a lower ID are more popular due to our sorting, more popular movies are shown more often. The following picture shows the ID distribution using a slider-value of 1.

![Histogram](https://i.ibb.co/5xhwtjG/h1.png)

Furthermore, we generated 1000 random IDs using a slider-value of 10, which is shown below.

![Histogram](https://i.ibb.co/L9Bd84C/h2.png)

On a first glance, the histograms look quite similar. But the ID buckets differ by a lot. Whereas with a slider value of 1 the buckets range until 10000, with a slider-value of 10 they only range to 780. So roughly the top 10% of movies have a chance to be selected.


