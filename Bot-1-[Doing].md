## Previous information
The bot will be operating from 7 AM to 11 PM
- 📝 Actually, we are going to be working on the 'likes'

Future work:
- [ ] Follows
- [ ] Unfollows

## How likes are going to be distributed

We don't want to do more than 100 Likes per day, we are going to use 6 intervals on the app.

In this way we are going to distribute 15 likes per hour in 6-hour intervals, doing 90 likes per day.


Interval | Starting | Ending
--- | --- | ---
1 | 7 am | 8 am
2 | 10 am | 11 am
3 | 2 pm | 3 pm
4 | 5 pm | 6 pm
5 | 8 pm | 9 pm
6 | 10 pm | 11 pm

Each Interval will send 15 likes with a fixed delay of 3 minutes between like.

Like | Starting Minute| Wait until next like
--- | --- | ---
1   | 1   | 4
2   | 4   | 7
3   | 7   | 10
3   | 7   | 10
3   | 7   | 10
3   | 7   | 10
3   | 7   | 10

As you can see we need 2 minutes to send a like to get a total of 5 likes per Iteration. Our bot will do every iteration as a single function that will wait between 1.5 or 2 minutes to send a like.