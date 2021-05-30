# Quickstart the Project
Start the whole project in a few simple steps. 
## 1. Get a TMDB API Key
* Go to [themoviedb.org](https://www.themoviedb.org/) and signup for a free account. 
* Go to [https://www.themoviedb.org/settings/api](https://www.themoviedb.org/settings/api) and request a free API-Key. There is no limit on the quota.
* Save your `API Key (v3 auth)`

## 2. Modify Docker-Compose
* Copy the [docker-compose file](https://github.com/yrutis/movie-recommender-system/blob/main/docker-compose.yml) to a folder on your system. (You can also directly modify the original one)
* Insert your API Key from step 1 in the docker-compose file where it says `tmdb.api-key: "Please insert API Key here"`. There are two occurrences where you have to insert your key.
* You can also change the watch-provider locale. This variable determines from which country the watch-providers should be displayed (e.g. Movie Available for streaming on Netflix in Switzerland). There are two occurrences of `tmdb.watch-provider-locale: "CH"`.

## 3. Setup and Start Docker
* Create the docker network using `docker network create mrs`
* Start the project using `docker-compose up -d`. 
* The first startup takes a while, since the databases have to be initialized with a lot of data. The python micro-services might restart until they are able to initialize themselves with the data they need.
* After a while, you can visit [http://localhost](http://localhost) to access the webapp

## Remarks to Performance of Training
When the system starts the training process (every 15min or upon request), the performance of docker might drop drastically for a while. This is due to the fact that we have to train the recommender system on a CPU, which is not at all optimized for such tasks. We have to train on a CPU in order to make it work on every system, since training on the GPU needs GPU specific libraries. Under real conditions, we would obviously train the system on a GPU, where it would be a matter of 1-2 minutes to train the whole system. Furthermore, the Docker VM needs at least 16GB RAM in order to train on the full dataset. If the system to test on does not have the required amount of RAM, one can stop the training container and use the app anyway. The recommendations for signed-in users are then only based on previously rated movies and actors but do not consider the preferences of similar users.