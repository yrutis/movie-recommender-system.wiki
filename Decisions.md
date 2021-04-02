# Member-Service
## Basic Auth vs Oauth2¨

# Free-Service
## Selecting movies to be rated
In the frontend, the users should be able to rate different movies. Since there are many movies in the database, we want to show more popular movies with a higher likelihood. To achieve this, we sort the movies in the database based on their popularity score (provided in the dataset). We then select a ID of a movie based on a negative exponential distribution, described in this post: [https://stackoverflow.com/a/20408401](https://stackoverflow.com/a/20408401). 
As lower bound for the distribution we use 1, as upper bound we use the amount of movies in the database. We generated 10000 random IDs with this method and plotted them into a histogram which shows the distribution of the IDs drawn.  ![Histogram](https://i.ibb.co/Kj24Q12/dist.png)
Since images with a lower ID are more popular due to our sorting, more popular movies are shown more often. 