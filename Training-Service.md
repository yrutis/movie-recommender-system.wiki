# Training-Service, Flask Microservice [![Build Status](https://travis-ci.com/yrutis/movie-recommender-system.svg?branch=main)](https://travis-ci.com/yrutis/movie-recommender-system) [![Quality Gate Status](https://sonaruzh.dev.eng.c-alm.ch/api/project_badges/measure?project=mrs-training-service&metric=alert_status)](https://sonaruzh.dev.eng.c-alm.ch/dashboard?id=mrs-training-service)

The purpose of the training-service microservice is to run a training session to generate high-quality (and potentially better) recommendations for signed-in users.

## Algorithm 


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