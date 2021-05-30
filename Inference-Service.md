inference-service implementation details

# Inference-Service, Flask Microservice [![Build Status](https://travis-ci.com/yrutis/movie-recommender-system.svg?branch=main)](https://travis-ci.com/yrutis/movie-recommender-system) [![Quality Gate Status](https://sonaruzh.dev.eng.c-alm.ch/api/project_badges/measure?project=mrs-inference-service&metric=alert_status)](https://sonaruzh.dev.eng.c-alm.ch/dashboard?id=mrs-inference-service)

The purpose of the inference-service microservice is to generate movie recommendations for free users (not signed-in users). 

## Algorithm 
We will refer to free users as clients in this section to avoid confusion.
When the inference-service receives the ratings from the client, we first search for all the movies that have been rated by other users in the database and generate a new table that consists of the userId, movieId, user's rating, and client's rating.
We then add a column where we calculate the absolute difference between the users' ratings and the client's ratings of the respective movie. Next, we are interested which user is the most similar in terms of ratings to the client. We group by the userId and create a column to check the MAE (mean absolute error) and the count of movies. Here we filter all the results where the MAE is 0 and the count is 1. Why? They are biased towards 1 movie rating that is the same. We calculate the rating difference with the formula: 
the total sum of rating dif / combined rated movies ** 2 (we use the power of 2 to give more bias towards a higher count of rated movies). 
<img src="https://render.githubusercontent.com/render/math?math=the\:total\:sum\:of\:rating dif / combined rated movies ^ 2">


By sorting the table according to the specified formula, we can find the most similar user to the client. Then we sort the rated movies of the most similar user according to his/her preference and save the top 50 rated movies with a rating above and including 4. If there aren't enough movies, we retrieve more movies in the same way from the 2nd most similar user and so on. We check that we don't accidentally include any rated movies from the client. 

## Run the microservice
In order to run the inference-service, the postgres database has to be running first! 
### Docker-Compose
The easiest way to run the inference-service is using the `docker-compose.yml` file provided in the project root.
### Using an IDE
The project can also be run using any IDE and their integrated tools start a flask server.
### Start manually
First, navigate to the inference-service folder. Then, create a new virtual environment using `python3.9 -m venv env`. After, install all dependencies using `pip install -r requirements.txt`. Finally start the server using `python manage.py run -h 0.0.0.0`.

## Endpoint

### Get Recommendations
Returns a list of actors
|||
| ------------- | ------------- |
| URL | http://server:port/recommendations |
| METHOD | POST |
| CONTENT-TYPE| application/json |
| REQUEST BODY | a list of rated movies
| RESPONSE | list of recommended movies |

<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
POST http://localhost:6000/recommendations
```

</p>
<b>Request Body</b>
<p>

```json
[
                {"movieId": 1, "my_rating": 2},
                {"movieId": 2, "my_rating": 2},
                {"movieId": 3, "my_rating": 2},
                {"movieId": 4, "my_rating": 2},
                {"movieId": 5, "my_rating": 2},
                {"movieId": 6, "my_rating": 2},
                {"movieId": 7, "my_rating": 2},
                {"movieId": 8, "my_rating": 2},
                {"movieId": 9, "my_rating": 2},
                {"movieId": 10, "my_rating": 2},
                {"movieId": 11, "my_rating": 2},
                {"movieId": 12, "my_rating": 2},
]
```

</p>
<b>Response</b>
<p>

```json
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50]
```

</p>
</details>  