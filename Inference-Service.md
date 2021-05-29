inference-service implementation details


## Endpoints

### Get Movies
Returns a list of movies

|||
| ------------- | ------------- |
| URL | http://server:port/api/movies/{amount}/{popularity} |
| METHOD | GET |
| PATH VARIABLES | amount = the number of movies to be returned, popularity = the popularity of the movies to be returned |
| RESPONSE | list of movies |