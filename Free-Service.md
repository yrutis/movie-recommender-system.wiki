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
In order to run the free-service, the postgres database has to be running first! Make sure you provide a valid tmdb API-KEY. On the first startup, the free-service initializes the database with the modified movie and actor data provided by the initial dataset. 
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
GET http://localhost:8081/api/movies/1/5
```

</p>
<b>Response</b>
<p>

```json
[
    {
        "id": 49047,
        "title": "Gravity",
        "tagline": "Don't Let Go",
        "overview": "Dr. Ryan Stone, a brilliant medical engineer on her first Shuttle mission, with veteran astronaut Matt Kowalsky in command of his last flight before retiring. But on a seemingly routine spacewalk, disaster strikes. The Shuttle is destroyed, leaving Stone and Kowalsky completely alone-tethered to nothing but each other and spiraling out into the blackness of space. The deafening silence tells them they have lost any link to Earth and any chance for rescue. As fear turns to panic, every gulp of air eats away at what little oxygen is left. But the only way home may be to go further out into the terrifying expanse of space.",
        "genres": [
            {
                "id": 878,
                "name": "Science Fiction"
            },
            {
                "id": 53,
                "name": "Thriller"
            },
            {
                "id": 18,
                "name": "Drama"
            }
        ],
        "popularity": 24.674,
        "runtime": 91,
        "revenue": 7.23192705E8,
        "budget": 1.05E8,
        "cast": null,
        "watchProviders": null,
        "imdbId": "tt1454468",
        "originalLanguage": "en",
        "originalTitle": "Gravity",
        "spokenLanguages": [
            {
                "name": "English",
                "englishName": "English",
                "languageCode": "en"
            }
        ],
        "posterPath": "/wmUeEacsFZzDndaeOtNNmy26rYJ.jpg",
        "productionCompanies": [
            {
                "name": "Esperanto Filmoj",
                "originCountry": "US"
            },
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
        "voteAverage": 7.2,
        "voteCount": 12369,
        "releaseDate": "2013-10-03"
    }
]
```

</p>
</details>  

### Get Actors
Returns a list of actors
|||
| ------------- | ------------- |
| URL | http://server:port/api/actors/{amount}/{popularity} |
| METHOD | GET |
| CONTENT-TYPE| application/json |
| PATH VARIABLES | amount = the number of actors to be returned, popularity = the popularity of the actors to be returned |
| RESPONSE | list of actors |


<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
GET http://localhost:8081/api/actors/1/5
```

</p>
<b>Response</b>
<p>

```json
[
    {
        "id": 192,
        "name": "Morgan Freeman",
        "profilePath": "/oIciQWr8VwKoR8TmAw1owaiZFyb.jpg"
    }
]
```

</p>
</details>  

### Get Recommendations
Returns a list of actors
|||
| ------------- | ------------- |
| URL | http://server:port/api/recommendations |
| METHOD | POST |
| CONTENT-TYPE| application/json |
| REQUEST BODY | RatingDto object containing list of actor ratings and list of movie ratings |
| RESPONSE | list of recommended movies |

<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
GET http://localhost:8081/api/recommendations
```

</p>
<b>Request Body</b>
<p>

```json
{
    "actorRatings": [
        {
            "tmdbId": 127738,
            "rating": 3
        },
        {
            "tmdbId": 34,
            "rating": 3
        },
        {
            "tmdbId": 12834,
            "rating": 3
        }
    ],
    "movieRatings": [
        {
            "tmdbId": 381284,
            "rating": 4
        },
        {
            "tmdbId": 120,
            "rating": 2
        },
        {
            "tmdbId": 281957,
            "rating": 2
        }
    ]
}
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

## The Movie Database API
Since the quality of the initial dataset was too bad, we only use the IDs and popularity scores of movies and actors. With the IDs we query the original [The Movie Database API](https://developers.themoviedb.org/3) to get up to date information about movies and actors. Requests to the Movie Database API are cached using the default spring caching mechanism.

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


