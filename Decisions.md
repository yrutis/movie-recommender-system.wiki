# Member-Service
## Basic Auth vs Oauth2¨

# Free-Service
## Selecting movies to be rated
In the frontend, the users should be able to rate different movies. Since there are many movies in the database, we want to show more popular movies with a higher likelihood. To achieve this, we sort the movies in the database based on their popularity score (provided in the dataset). We then select a ID of a movie based on a negative exponential distribution, described [here](https://stackoverflow.com/a/20408401). 
The formula is as follows:
`X = -ln(exp(-λl) - (exp(-λl) - exp(-λh)) * U) / λ` Where `l` is the lower bound, `h` the upper bound and `U` a random number between 0 and 1.
As lower bound for the distribution we use 1, as upper bound we use the amount of movies in the database.
As a lambda value we used `λ = 1/(number of movies) * 5`. We generated 10000 random IDs with this method and plotted them into a histogram which shows the distribution of the IDs drawn. Since images with a lower ID are more popular due to our sorting, more popular movies are shown more often. 

![Histogram](https://i.ibb.co/Kj24Q12/dist.png)

