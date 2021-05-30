## Idea

For our project, we implemented a recommender system for movies with a free and a membership version. 

In the free version, the user can get movie recommendations within seconds. The user rates randomly shown movies and actors. Based on the ratings the algorithm will show the user new movie recommendations. Additionally, the user can now further filter these results by genre and rating. More about our custom algorithm for the free users can be found in the "Inference Service" section.

In the membership version, the user first registers and logs in. Then, similarly to the free version, the user selects movies and actors. The users' preferences are stored in the database and he/she then waits for 24h and will get recommendations based on movies liked by similar users (collaborative filtering). Furthermore, the user can extend his/her preferences by rating more movies. Since more preferences about the user are known, the algorithm will make better predictions. More on collaborative filtering can be found in the "Training Service" section.

## Advantages

Compared to other recommender systems, the advantage is the fact that you can get recommendations without the need for the tool to know you in advance. This facilitates the following use cases:
* You can also get recommendations based on two people’s opinions by using the free version together and rate movies and actors you both know.
* Get recommendations also based on actors, not only movies
* Since the free version does not know you in advance, you can get recommendations from other genres you would not get if an algorithm tracks your previously watched films. (e.g. Someone who never watches fantasy movies →  Netflix would not recommend a fantasy movie. The free version of our tool still would recommend one and allow us to broaden the horizon of the user.)
* You can adjust the popularity score of the movies/actors shown to you
* You can filter the recommended movies by genre and language, genre, provider, and more

In addition to the free version, the membership version covers the following use cases:
* Refine your recommendations over time
* Get more precise recommendations

