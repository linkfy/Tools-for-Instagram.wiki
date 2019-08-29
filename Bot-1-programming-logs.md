## Previous information
The bot will be operating from 7 AM to 11 PM
- 📝 Actually we are going to be working on the 'likes'

Future work:
- [ ] Follows
- [ ] Unfollows

## How likes are going to be distributed

We dont want to do more than 20 Likes per hour, for that reason we are going to use 6 intervals on the app.

In this way we are going to distribute between 15 and 18 likes per hour in 6 hour intervals, doing between 90 and 108 likes per hour.


Interval | Starting | Ending
--- | --- | ---
1 | 7 am | 8 am
2 | 10 am | 11 am
3 | 2 pm | 3 pm
4 | 5 pm | 6 pm
5 | 8 pm | 9 pm
6 | 10 pm | 11 pm

Each Interval will have 3 iterations that will do 5 or 6 likes

Iteration | Starting Minute| Ending Minute
--- | --- | ---
1   | 10  | 20
2   | 30  | 40
3   | 50  | 60

As you can see we need 2 minutes to send a like to get a total of 5 likes per Iteration. Our bot will do every iteration as a single function that will wait between 1.5 or 2 minutes to send a like.