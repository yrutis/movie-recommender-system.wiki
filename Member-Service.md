# Member-Service, Spring Boot Microservice [![Build Status](https://travis-ci.com/yrutis/movie-recommender-system.svg?branch=main)](https://travis-ci.com/yrutis/movie-recommender-system) [![Quality Gate Status](https://sonaruzh.dev.eng.c-alm.ch/api/project_badges/measure?project=mrs-member-service&metric=alert_status)](https://sonaruzh.dev.eng.c-alm.ch/dashboard?id=mrs-member-service)

The purpose of the member-service microservice is to handle all requests related to the functionalities that are available for registered users. 

## Configuration
In the `application.yml` file of the microservice, a few important properties can be configured.
```
...
# database connection and login credentials
3: spring.datasource.url: jdbc:postgresql://localhost:5432/mrs
4: spring.datasource.username: admin
5: spring.datasource.password: admin
...
# hosts, gui is used to whitelist the frontend (CORS), training is used to talk to the training service
17: hosts:
18:   gui: "http://localhost:4200"
19:   training: "http://localhost:6004"
...
# the api-key is needed to query themoviedb API, either set it directly or use the TMDB-API-KEY environment variable
# the watch-provider-locale is a country code which determines from which country the watch providers (e.g. available on Netflix) should be displayed
21: tmdb:
22:   url: "https://api.themoviedb.org/3"
23:   api-key: ${TMDB-API-KEY}
24:   watch-provider-locale: "CH"

```

## Run the microservice
In order to run the member-service, the postgres database has to be running first! Make sure you provide a valid tmdb API-KEY. On the first startup, the member-service initializes the database all the user ratings of movies, such that they later can be used for generating recommendations.
### Docker-Compose
The easiest way to run the free-service is using the `docker-compose.yml` file provided in the project root.
### Using an IDE
The project can also be run using any IDE and their integrated tools to start a spring-boot server.
### Start manually
After building the project using `mvn clean install`, a `member-service.jar` file is generated in the `target` folder. Navigate to this folder and execute `java -jar member-service.jar`


## Endpoints
### Check Username
Checks if a username is still available during the signup process
|||
| ------------- | ------------- |
| URL | http://server:port/api/signup/checkUsernameAvailable/{username} |
| METHOD | GET |
| CONTENT-TYPE | application/json |
| PATH VARIABLES | username = the username to check |
| RESPONSE | boolean, whether username is available or not |


<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
GET http://localhost:8080/api/signup/checkUsernameAvailable/user123
```

</p>
<b>Response</b>
<p>

```json
true
```

</p>
</details>  

### Create User
Create a new user
|||
| ------------- | ------------- |
| URL | http://server:port/api/signup |
| METHOD | POST |
| CONTENT-TYPE | application/json |
| RESPONSE | the newly created user |


<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
POST http://localhost:8080/api/signup
```

</p>
<b>Request Body</b>
<p>

```json
{
    "username": "user123",
    "password": "password123"
}
```

</p>
<b>Response</b>
<p>

```json
{
    "id": 1,
    "username": "user123",
    "password": null,
    "tblRatingUserId": 176273,
    "lastTrainedOn": null
}
```

</p>
</details>  

### Login
Authentication request of an user
|||
| ------------- | ------------- |
| URL | http://server:port/api/login |
| METHOD | POST |
| CONTENT-TYPE | application/json |
| RESPONSE | the logged in user |


<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
POST http://localhost:8080/api/login
```

</p>
<b>Request Body</b>
<p>

```
{
    "username": "user123",
    "password": "password123"
}
```

</p>

<b>Response</b>
<p>

```json
{
    "id": 1,
    "username": "user123",
    "password": "password123",
    "tblRatingUserId": 176273,
    "lastTrainedOn": null
}
```

</p>
</details>  

### Rate Movie
Rates a movie for a signed-in user. Basic Authentication Required.
|||
| ------------- | ------------- |
| URL | http://server:port/api/members/movieRating |
| METHOD | POST |
| CONTENT-TYPE| application/json |
| RESPONSE | void |


<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
POST http://localhost:8080/api/members/movieRating --header 'Authorization: Basic dXNlcjEyMzpwYXNzd29yZDEyMw==' 
```

</p>
<b>Request Body</b>
<p>

```
{
    "tmdbId": 6262,
    "rating": 4.0
}
```

</p>

<b>Response</b>
<p>
No response
</p>
</details>  

### Rate Actor
Rates an actor for a signed-in user. Basic Authentication Required.
|||
| ------------- | ------------- |
| URL | http://server:port/api/members/actorRating |
| METHOD | POST |
| CONTENT-TYPE| application/json |
| RESPONSE | void |


<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
POST http://localhost:8080/api/members/actorRating --header 'Authorization: Basic dXNlcjEyMzpwYXNzd29yZDEyMw==' 
```

</p>
<b>Request Body</b>
<p>

```
{
    "tmdbId": 6262,
    "rating": 4.0
}
```

</p>

<b>Response</b>
<p>
No response
</p>
</details>  
  
### Get Recommendations
Returns a list of recommendations for the signed-in user. Basic Authentication Required.
|||
| ------------- | ------------- |
| URL | http://server:port/api/recommendations|
| METHOD | GET |
| CONTENT-TYPE| application/json |
| RESPONSE | list of recommendations|


<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
GET http://localhost:8080/api/recommendations
```

</p>
<b>Response</b>
<p>

```json
[
    {
        "id": 767,
        "title": "Harry Potter and the Half-Blood Prince",
        "tagline": "Dark Secrets Revealed",
        "overview": "As Lord Voldemort tightens his grip on both the Muggle and wizarding worlds, Hogwarts is no longer a safe haven. Harry suspects perils may even lie within the castle, but Dumbledore is more intent upon preparing him for the final battle fast approaching. Together they work to find the key to unlock Voldemorts defenses and to this end, Dumbledore recruits his old friend and colleague Horace Slughorn, whom he believes holds crucial information. Even as the decisive showdown looms, romance blossoms for Harry, Ron, Hermione and their classmates. Love is in the air, but danger lies ahead and Hogwarts may never be the same again.",
        "genres": [
            {
                "id": 12,
                "name": "Adventure"
            },
            {
                "id": 14,
                "name": "Fantasy"
            }
        ],
        "popularity": 86.053,
        "runtime": 153,
        "revenue": 9.33959197E8,
        "budget": 2.5E8,
        "cast": {
            "cast": [
                {
                    "name": "Daniel Radcliffe",
                    "character": "Harry Potter",
                    "order": 0
                },
                {
                    "name": "Rupert Grint",
                    "character": "Ron Weasley",
                    "order": 1
                },
                {
                    "name": "Emma Watson",
                    "character": "Hermione Granger",
                    "order": 2
                }
            ]
        },
        "watchProviders": {
            "link": "https://www.themoviedb.org/movie/767-harry-potter-and-the-half-blood-prince/watch?locale=CH",
            "rent": [
                {
                    "providerName": "Apple iTunes",
                    "logoPath": "/q6tl6Ib6X5FT80RMlcDbexIo4St.jpg",
                    "displayPriority": 2
                },
                {
                    "providerName": "SwissCom",
                    "logoPath": "/dSBzj4T9P7PMUr015gnV7meT2LR.jpg",
                    "displayPriority": 3
                },
                {
                    "providerName": "Hollystar",
                    "logoPath": "/567LmXMmafb8e2jGOmpHDZNl2r8.jpg",
                    "displayPriority": 8
                },
                {
                    "providerName": "Videobuster",
                    "logoPath": "/kd2fTHmmkCuZ4lCucf8xH48sl89.jpg",
                    "displayPriority": 22
                },
                {
                    "providerName": "Microsoft Store",
                    "logoPath": "/paq2o2dIfQnxcERsVoq7Ys8KYz8.jpg",
                    "displayPriority": 41
                },
                {
                    "providerName": "Google Play Movies",
                    "logoPath": "/p3Z12gKq2qvJaUOMeKNU2mzKVI9.jpg",
                    "displayPriority": 52
                },
                {
                    "providerName": "Rakuten TV",
                    "logoPath": "/wuViyDkbFp4r7VqI0efPW5hFfQj.jpg",
                    "displayPriority": 91
                },
                {
                    "providerName": "Pantaflix",
                    "logoPath": "/p9T3rJjhDEK7QE56EhqC6nRgsLY.jpg",
                    "displayPriority": 543
                }
            ],
            "flatrate": [
                {
                    "providerName": "Amazon Prime Video",
                    "logoPath": "/68MNrwlkpF7WnmNPXLah69CR5cb.jpg",
                    "displayPriority": 70
                }
            ],
            "buy": [
                {
                    "providerName": "Apple iTunes",
                    "logoPath": "/q6tl6Ib6X5FT80RMlcDbexIo4St.jpg",
                    "displayPriority": 2
                },
                {
                    "providerName": "SwissCom",
                    "logoPath": "/dSBzj4T9P7PMUr015gnV7meT2LR.jpg",
                    "displayPriority": 3
                },
                {
                    "providerName": "Hollystar",
                    "logoPath": "/567LmXMmafb8e2jGOmpHDZNl2r8.jpg",
                    "displayPriority": 8
                },
                {
                    "providerName": "Videobuster",
                    "logoPath": "/kd2fTHmmkCuZ4lCucf8xH48sl89.jpg",
                    "displayPriority": 22
                },
                {
                    "providerName": "Microsoft Store",
                    "logoPath": "/paq2o2dIfQnxcERsVoq7Ys8KYz8.jpg",
                    "displayPriority": 41
                },
                {
                    "providerName": "Google Play Movies",
                    "logoPath": "/p3Z12gKq2qvJaUOMeKNU2mzKVI9.jpg",
                    "displayPriority": 52
                },
                {
                    "providerName": "Rakuten TV",
                    "logoPath": "/wuViyDkbFp4r7VqI0efPW5hFfQj.jpg",
                    "displayPriority": 91
                }
            ]
        },
        "imdbId": "tt0417741",
        "originalLanguage": "en",
        "originalTitle": "Harry Potter and the Half-Blood Prince",
        "spokenLanguages": [
            {
                "name": "English",
                "englishName": "English",
                "languageCode": "en"
            }
        ],
        "posterPath": "/z7uo9zmQdQwU5ZJHFpv2Upl30i1.jpg",
        "productionCompanies": [
            {
                "name": "Warner Bros. Pictures",
                "originCountry": "US"
            },
            {
                "name": "Heyday Films",
                "originCountry": "GB"
            }
        ],
        "productionCountries": [
            {
                "name": "United Kingdom",
                "countryCode": "GB"
            },
            {
                "name": "United States of America",
                "countryCode": "US"
            }
        ],
        "voteAverage": 7.7,
        "voteCount": 14608,
        "releaseDate": "2009-07-07"
    },
    ...
]
```

</p>
</details> 
 
### Last Training
Get the date and time of the last training for the currently signed-in user. Basic Authentication Required.
|||
| ------------- | ------------- |
| URL | http://server:port/api/recommendations/lastTrained |
| METHOD | GET |
| CONTENT-TYPE| application/json |
| RESPONSE | date and time of last training |


<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
GET http://localhost:8080/api/recommendations/lastTrained
```

</p>
<b>Response</b>
<p>

```json
"2021-05-30T00:14:24"
```

</p>
</details>  

### Train
Start the training. This endpoint is scheduled to run every day at 2 AM but can also be started manually. Basic Authentication Required.
|||
| ------------- | ------------- |
| URL | http://server:port/api/recommendations/train |
| METHOD | GET |
| CONTENT-TYPE| application/json |
| RESPONSE | void |


<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
GET http://localhost:8080/api/recommendations/train
```

</p>
<b>Response</b>
<p>
No response
</p>
</details>  

## The Movie Database API
Since the quality of the initial dataset was too bad, we only use the IDs and popularity scores of movies and actors. With the IDs we query the original [The Movie Database API](https://developers.themoviedb.org/3) to get up to date information about movies and actors. Requests to the Movie Database API are cached using the default spring caching mechanism.

## Security
In order to protect the member endpoints, we use Basic Authentication. Another option would have been OAuth2, but in our use case, we do not need sessions or enhanced user access with different roles etc. Therefore, we implemented simple Basic Authentication and use BCrypt for password encryption.