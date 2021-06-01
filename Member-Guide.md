In this section, we show how a member can signup, login, rate some movies, and retrieve recommendations. 
First, start the webapp (e.g. using docker-compose) and navigate to localhost. After clicking custom recommendations on the homepage press "create account" illustrated below.

![](https://i.ibb.co/DW8w8sk/member-1.png)

Then create a user as shown in the following image.

![](https://i.ibb.co/PT6WSgs/member-2.png)

After creating the account, log in.

![](https://i.ibb.co/gZFrWnT/member-3.png)

When the user is logged in, you can rate some movies.

![](https://i.ibb.co/TMyNQBt/member-movie-ratings.png)

You can also rate actors.

![](https://i.ibb.co/BBgXyHG/member-rate-actors.png)

After you have rated movies and/or actors, you will receive personalized recommendations on the recommendations page. The training is started every 24 hours. For illustration purposes, the training can be started by pressing on the link "For demonstration purposes, you can click here...". The process of training takes approximately 15 minutes on an AMD Ryzen™ 9 4900HS. If you have not trained the network yet, you will still be shown recommendations based on your actor and your movie rating. The recommendations are very limited and may contain movies you have already rated.

![](https://i.ibb.co/BL1fWNv/memberrec.png)


You can filter the recommended movies by genre, release, language, and much more.

![](https://i.ibb.co/bdMt8ws/memberfilters.png)