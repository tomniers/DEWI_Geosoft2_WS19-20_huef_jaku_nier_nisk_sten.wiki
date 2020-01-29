<img src="https://trello-attachments.s3.amazonaws.com/5db04f4543b6db4e205eca74/5db050cc3cc62269e46209f6/9a797436aaf2da147aaa14089727342e/DEWI_Logo.jpg" alt="DEWI direct extrem weather information" width="350"/> 

# API Specification
All requests assume the payload encoded as JSON with ```Content-type: application/json``` header. Parameters prepended with a colon are parameters which should be specified through the URL. Incorrect or missing parameters result in a response with the status code 400 and a message for further information to help the user to achieve a successfull response.
 
An ```X-Request-Id``` header can be set for all requests. The [output](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes/#requeststatus) of [status updates](#13-status-updates-of-requests) contain the id that was set as the ```X-Request-Id``` in the request. However, it is not necessary to set an ID. Example:
<pre>
headers: {
              "Content-Type": "application/json",
              "X-Request-Id": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>
          }
</pre>


You can find the whole source code of the API at GitHub in the [DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten) repository.
If there is something unclear or there is a mistake in this documentation please open an [issue](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/issues/new) in the GitHub repository.

## 1 WebSockets-Stream

You can subscribe to real time data updates using [WebSocktes](https://en.wikipedia.org/wiki/WebSocket). The implementation is based on [Socket-io](https://socket.io/) and using their client is recommended.

```
# create a socket.io client:
let socket = io('http://localhost:3001');
```

### 1.1 updates on extreme weather events
Receive a notification when extreme weather events have changed. Access via client:
<pre>
socket.on('weatherChanges', function (<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherchanges">weatherChanges</a>) {
   // do something
});
</pre>


### 1.2 updates on new geolocated tweets of Germany
Receive a notification when a new geoloceated tweet is stored. Access via client:
<pre>
socket.on('tweet', function (<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#tweetupdate">tweetUpdate</a>) {
   // do something
});
</pre>

### 1.3 status updates of requests
Receive status notifications about requests send to the server. Access via client:
<pre>
socket.on('requestStatus', function (<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#requeststatus">requestStatus</a>) {
   // do something
});
</pre>

### 1.4 connection of twitter stream
Receive information about whether the api is connected to the twitter stream. Access via client:
<pre>
socket.on('twitterStatus', function (<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#twitterstatus">twitterStatus</a>) {
   // do something
});
</pre>

### 1.5 status of live-weather updates
Receive information about when the last weather request was called and if it was successfull. Access via client:
<pre>
socket.on('weatherStatus', function (<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherstatus">weatherStatus</a>) {
   // do something
});
</pre>
## 2 DWD
### 2.1 Get extreme weather events
Request returns extrem weather events provided by the DWD. The data accuracy is at municipal level.

**NOTE:** Although the request is a GET request, it is implemented as a POST request. This ensures that no filter data is lost.
### REQUEST:
<pre>
POST /api/v1/weather/events/dwd
{
  "bbox" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#bbox">bbox<a>>,
  "events" : [<<a href=https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherevents>WeatherEvents<a>>]
}
</pre>

| Parameter | Description | Required |
|-----------|-------------|----------|
| bbox      | Filters the extreme weather events by the given [bbox](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#bbox). If one extreme weather polygon intersects with the bbox, the polygon will be returned. | false |
| events | Selection of [extrem weather events](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherevents), which filter the extreme weather polygons. The matching polygons will be returned. | false |
### RESPONSE:
_on success:_
<pre>
HTTP 1.1 200 OK

{
   "weatherEvents": <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherfeaturecollection">WeatherFeatureCollection</a>>
}
</pre>
_on failure / error:_
<pre>
HTTP 1.1 400 Bad Request
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}
</pre>
<pre>
HTTP 1.1 500 Internal Server Error
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}</pre>


## 3 Twitter
### 3.1 Get Tweets
Request returns social media posts provided by Twitter. The accuray of the data is transparently communicated to the user.

NOTE: Although the request is a GET request, it is implemented as a POST request. This ensures that no filter data is lost.
### REQUEST:
<pre>
POST /api/v1/social/twitter/post
{
     "bbox" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#bbox">bbox<a>>
     "weatherEvents": <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherfeaturecollection">WeatherFeatureCollection</a>>
     "filter" : [<<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>]
}
</pre>
| Parameter | Description | Required |
|-----------|-------------|----------|
| bbox      | Filters the tweets by the given [bbox](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#bbox). Only tweets which are located inside the bbox will be returned. | false |
| filter | Selection of keywords, which the tweet must contain. The matching tweets will be returned. Note: not case sensetive. | false |
| weatherEvents | A [feature collection of extreme weather events](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherfeaturecollection). Only Tweets which are laying inside thes areas will be returned. | false |


### RESPONSE:
_on success:_
<pre>
HTTP 1.1 200 OK
{
   "tweets" : [<<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#tweet-object">TweetObject</a>>]
}
</pre>

_on failure / error:_
<pre>
HTTP 1.1 400 Bad Request
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}
</pre>
<pre>
HTTP 1.1 500 Internal Server Error
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}</pre>

### 3.2 Get Tweet
Request returns one social media post provided by Twitter. The accuray of the data is transparently communicated to the user.

NOTE: Although the request is a GET request, it is implemented as a POST request. This ensures that no filter data is lost.
### REQUEST:
<pre>
POST /api/v1/social/twitter/post/:postId
{
     "bbox" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#bbox">bbox<a>>
     "weatherEvents": <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherfeaturecollection#weatherfeaturecollection">WeatherFeatureCollection</a>>
     "filter" : [<<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>]
}
</pre>
| Parameter | Description | Required |
|-----------|-------------|----------|
| bbox      | Filters the tweets by the given [bbox](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#bbox). Only tweets which are located inside the bbox will be returned. | false |
| filter | Selection of keywords, which the tweet must contain. The matching tweets will be returned. Note: not case sensetive. | false |
| weatherEvents | A [Feature collections of extreme weather Events](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherfeaturecollection). Only tweets which are laying inside these areas will be returned. | false |
|postId | The Id of the post. In relation to twitter, it is the unique TweetId. | true
(if not delivered, a [normal Twitter](#31-get-tweets) search is performed.) |



### RESPONSE:
_on success:_
<pre>
HTTP 1.1 200 OK
{
   "tweet" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#tweet-object">TweetObject</a>>
}
</pre>

_on failure / error:_
<pre>
HTTP 1.1 400 Bad Request
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}
</pre>
<pre>
HTTP 1.1 500 Internal Server Error
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}</pre>

## 4 Demo
### 4.1 PUT Demo
Possibility to start or stop the Demo.
### REQUEST:
<pre>
PUT /api/v1/demo
{
     active: <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Boolean">Boolean</a>>
}
</pre>

| Parameter | Description | Required |
|-----------|-------------|----------|
| active    | Boolean to set the demo active or not active. | true |



### RESPONSE:
_on success:_
<pre>
HTTP 1.1 200 OK
{
   message: 'Demo is not activated.'
}
</pre>

<pre>
HTTP 1.1 200 OK
{
   message: 'Demo is activated.'
}
</pre>

_on failure / error:_
<pre>
HTTP 1.1 400 Bad Request
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}
</pre>
<pre>
HTTP 1.1 500 Internal Server Error
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}</pre>
