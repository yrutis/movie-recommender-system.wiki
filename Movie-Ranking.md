In the movies dataset, there's a popularity attribute for each movie in the movies_metadata table. According to [TMDB](https://developers.themoviedb.org/3/getting-started/popularity) it is calculated based on the number of votes, views, users who marked it as a favorite, and the number of total votes, which does make sense when we are concerned about popularity. But we want to recommend movies that are not only popular but also have good quality. So we used a weighted rating(WR) equation to rank the movies and make recommendations according to this ranking. And IMDB uses this equation to determine which movie can make it to the top 250 of their list.

The WR equation is:
WR = (v ÷ (v+m)) × R + (m ÷ (v+m)) × C , where:
* R = average rating of the movie (mean) = (Rating)
* v = number of votes for the movie = (votes)
* m = minimum votes required to be listed in the Top 250 (currently 3000)
* C = the mean vote across the whole report (currently 6.9)