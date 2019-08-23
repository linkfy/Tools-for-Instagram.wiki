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
* followUser || followUser(ig, accountName, forceUnfollow = true)
* unfollowUser(ig, accountName) || unfollowUser(ig, accountName, forceUnfollow = true)
* getLikeActivityByHours()

### Useful functions
* loadScripts : load all scripts on the global scope
* sleep(seconds) : sleep for desired seconds
* ig.loggedInUser : gives the user information
* ig.save() : save Database
* id.db : interact with the lokijs Database collection