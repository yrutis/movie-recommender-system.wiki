## Frontend (Angular 10+):

* Interface to access the Free- and the Member-Backend
* Presents some movies and actors to the users which can then be rated
* Displays recommendations based on the user's ratings which can also be filtered
* Allows a user to sign up and log in
* Logged-in users have the same functionalities as free users, but their preferences are stored and used in the next training cycle. The user, therefore, gets more precise ratings.
* _Why Angular: Today most web applications are built using either React, Vue or Angular. Angular comes with the most features already integrated into the default modules and we have substantial experience in using Angular._

## Free-Backend (Spring Boot Microservice):

* API to propose random movies and actors to the users
* Accepts the user's ratings of movies and actors and sends an inference request to the according to a python backend
* Sends the recommendations received from the python inference backend to the user
* Allows for filtering of the recommendations (e.g. genre, rating, etc.)
* _Why Spring Boot: Spring Boot is easy to configure and a state-of-the-art backend framework that very easily integrates with Angular. We have prior knowledge of this technology._

## Member-Backend (Spring Boot Microservice):

* API for user management (signup, login)
* Only uses BasicAuth for simplicity
* Persists users preferences in the database which are later used for training
* Shows the user recommendations that the recommender system was trained on. (The difference to the free version is the fact that in the free version, users get recommendations based on users that are similar without actually retraining the model. This means we look up the closest user and display the closest user’s recommendations. In the member version, the user has to wait until the recommender system is retrained, but then gets access to his personal recommendations)
* _Why Spring Boot: Spring Boot is easy to configure and a state-of-the-art backend framework that very easily integrates with Angular. We have prior knowledge of this technology._

## Training-Backend (Python, Flask Microservice):

* We will assign ratings to movies the user hasn’t watched before
* Using collaborative filtering, we train a neural network
* This neural network will embed similar users in a similar vector space
  * based on similar ratings of the same movies
* Fills the table with predictions of ratings on movies the users haven’t watched before
* Save results in the database
* Scheduled retraining
* _Why Python: Python is the state-of-the-art technology for machine learning or AI related problems. Flask is an easy to use wrapper to expose a python backend using a REST API. We have prior knowledge with python and flask and ML libraries._

## Inference-Backend (Python, Flask Microservice):

* Get the user in the database with the most similar ratings of the films selected by the user on the website
  * we will use a similarity measure like cosine-similarity/MSE
* Based on the most similar user, send back 100 of his/her top-rated movies (only 10 will be shown, but filters can be applied)
* _Why Python: Python is the state-of-the-art technology for machine learning or AI-related problems. Flask is an easy-to-use wrapper to expose a python backend using a REST API. We have prior knowledge with python and flask and ML libraries._

## Database (Postgres, RelationalDB):

* Stores the dataset 
* Stores the user-specific information
* Stores memberships
* _Why Postgres: Free relational database. High performance and integrates well with Spring JPA and Python._


