## weather
* api/v1/weather/events/dwd
  * GET weather events
  * POST weather events (request from dwd and save events in mongoDB)
* api/v1/weather/precipitation/radar/dwd
  * GET precipitation data

## social media
* api/v1/social/twitter/stream
  * GET Start stream
  * POST set stream filter?
* api/v1/social/twitter/posts
  * GET Search Tweets
* api/v1/social/twitter/user/:userId
  * GET User Information
* api/v1/social/twitter/user/:userId/media/:mediaId
  * GET Media Information
* api/v1/social/twitter/place/:placeId
  * GET Place coordinate