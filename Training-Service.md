# Training-Service, Flask Microservice [![Build Status](https://travis-ci.com/yrutis/movie-recommender-system.svg?branch=main)](https://travis-ci.com/yrutis/movie-recommender-system) [![Quality Gate Status](https://sonaruzh.dev.eng.c-alm.ch/api/project_badges/measure?project=mrs-training-service&metric=alert_status)](https://sonaruzh.dev.eng.c-alm.ch/dashboard?id=mrs-training-service)

The purpose of the training-service microservice is to run a training session to generate high-quality (and potentially better) recommendations for signed-in users.

## Algorithm 
In this section, we will cover the collaborative filtering (CF) algorithm that is used for the recommender system. We use the CF algorithm based on the assumption that similar users like similar things. CF has two approaches: user-based and item-based. For the user-based CF, we first have client for whom the recommendation is aimed. Then we search for a similar user and recommend the client something the user likes. Now the tricky part is how do we measure similarities? We represent the movies and the users as embeddings. Hence each user and movie is represented in a 50-dimensional vector space. The image below shows that Jon is represented by 4 the second row of the user embedding matrix and the user bias and the movie forest gump is represented by the first column in the movie embedding matrix and the movie bias matrix. 
![collaborative_filtering_embedding](https://i.ibb.co/4SVkdV0/collaborative-filtering-embedding.png)

Model prediction of rating (3.25 in yellow cell) = Dot product of the 2 green vectors (embedding vectors)+ 0.14 (Movie bias) + 0.87 (User bias). Now, these embedding matrices can be learned and this is basically what the learner does by adjusting the values in the embedding matrics using gradient descent. We train the CF algorithm for 5 epochs using the 1cycle policy recommended by fastAI. This takes approximately 15 minutes on an AMD Ryzen™ 9 4900HS. 

The explanation is adapted from [here](https://towardsdatascience.com/collaborative-filtering-and-embeddings-part-1-63b00b9739ce).

## Run the microservice
In order to run the training-service, the postgres database has to be running first! 
### Docker-Compose
The easiest way to run the training-service is using the `docker-compose.yml` file provided in the project root.
### Using an IDE
The project can also be run using any IDE and their integrated tools start a flask server.
### Start manually
First, navigate to the training-service folder. Then, create a new virtual environment:

`python3.7 -m venv env`. 

Activate the environment:

`source env/bin/activate`

After, install PyTorch for CPU: 

`pip install torch==1.7.1+cpu torchvision==0.8.2+cpu torchaudio==0.7.2 -f https://download.pytorch.org/whl/torch_stable.html` 

Then, install fastai:

`pip install fastai==2.3.0 --no-dependencies` (no-dependencies flag due to a fastAI dependencies missmatch on the cpu distribution) 

Finally, install the remaining dependencies:

`pip install -r requirements.txt` 

Start the server:

`python manage.py run -h 0.0.0.0`.

## Endpoint

### Start a training session
Returns true (training session started), status code 202
|||
| ------------- | ------------- |
| URL | http://server:port/train-recommendations |
| METHOD | GET |
| CONTENT-TYPE| application/json |
| RESPONSE | true, status code 202 |

<details>
<summary>Example Request/Response</summary>
<b>Request</b>
<p>

```
GET http://localhost:6000/train-recommendations
```

</p>

<b>Response</b>
<p>

```json
true
```

</p>
</details>  
The ports are not exposed. Hence the training can only be started from another container inside docker-compose