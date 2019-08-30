# List of scripts
By default all the scripts are async. Use await for concurrent execution.

* login
* getUserInfo
* getFollowers
* likeUrl
* likePost
* likeMediaId
* recentHashtagList
* recentLocationList
* topHashtagList
* topLocationList
* followUser || followUser(ig, accountName, force = true)
* followUserByPost()
* unfollowUser(ig, accountName) || unfollowUser(ig, accountName, force = true)
* getLikeActivityByHours()
* getFollowActivityByHours()
* getUnfollowActivityByHours()
* isTimeInRange()
* getLikeActivityFromHourToNow()
* lastLikeMinutesAgo()
* likeRecentHashtagsByIntervals()

### Useful functions
* sleep(seconds) : sleep for desired seconds
* ig.loggedInUser : gives the user information
* ig.save() : save Database
* id.db : interact with the lowdb Database collection