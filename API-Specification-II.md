<img src="https://trello-attachments.s3.amazonaws.com/5db04f4543b6db4e205eca74/5db050cc3cc62269e46209f6/9a797436aaf2da147aaa14089727342e/DEWI_Logo.jpg" alt="DEWI direct extrem weather information" width="350"/> 

# API Specification


## 1 WebSockets-Stream

You can subscribe to real time data updates using [WebSocktes](https://en.wikipedia.org/wiki/WebSocket). The implementation is based on [Socket-io](https://socket.io/) and using their client is recommended.

```
# create a socket.io client:
let socket = io('http://localhost:3001');
```

### 1.1 updates on extreme weather events
receive a notification when extreme weather events have changed. Access via client:
<pre>
socket.on('weatherchanges', function (<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherchanges">weatherChanges</a>) {
// do something
});
</pre>


### 1.2 updates on new geolocated tweets of Germany
receive a notification when a new geoloceated tweet is stored. Access via client:
<pre>
socket.on('tweet', function (<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#tweetupdate">tweetUpdate</a>) {
// do something
});
</pre>

### 1.3 status updates of requests
receive a notification when a new geoloceated tweet is stored. Access via client:
<pre>
socket.on('tweet', function (<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#tweetupdate">tweetUpdate</a>) {
// do something
});
</pre>


## 2 DWD
### 2.1 extreme weather events

### REQUEST:
```
GET /api/v1/weather/events/dwd
{
  "bbox" : {
            "southWest": {"lat": <double>, "lng": <double>}, 
            "northEast": {"lat": <double>, "lng": <double>}
           },
  "events" : [<String>, <String>]
}
```

### RESPONSE:
on success:
```
HTTP 1.1 200 OK

{
   "message": "success",
   "result": <GeoJSON>
}
```
on failure / error:
```
HTTP 1.1 500 Internal Server Error
{
 "message" : "Error while getting extreme weather events."
}
```

### 2.2 precipitation radar observation

### REQUEST:
```
POST /api/v1/weather/precipitation/radar/dwd 
{
  "bbox" : {
            "southWest": {"lat": <double>, "lng": <double>}, 
            "northEast": {"lat": <double>, "lng": <double>}
           }
}
```

### RESPONSE:
on success:
```
HTTP 1.1 200 OK

{
   "message": "success",
   "result": <GeoJSON>
}
```

on failure / error:
```
HTTP 1.1 500 Internal Server Error
{
 "message" : <String>
}
```

## 2 Twitter
### 2.1 Get Tweets

### REQUEST:
```
POST /api/v1/social/twitter/posts
{
     "bbox" : {
            "southWest": {"lat": <double>, "lng": <double>}, 
            "northEast": {"lat": <double>, "lng": <double>}
           },
    "filter" : "<keyword:String>"
}
```

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK
{
   "tweets" : [{
                "_id" : <String>,
                "tweetId" : <int>,
                "url" : <String>,
                "text" : <String>,
                "createdAt" : <date>,
                "geometry" : {
                           "coordinates" : [<long>, <lat>],
                           "type" : "Point"
                 },
                 "placeName" : <String>,
                 "author" : {
                           "id" : <int>, 
                           "name" : <String>,
                           "url" : <String>
                  },
                 "media" : [{
                            "id" : <int>,
                            "url" : <String>
                 }]
               }]
             }

```
_on failure / error:_
```
HTTP 1.1 400 Bad Request
{
 "error" : "<errorMessage:string>"
}
```

### 2.2 Set stream filter

### REQUEST:
```
POST /api/v1/social/twitter/stream
{
  "bbox" : {
            "southWest": {"lat": <double>, "lng": <double>}, 
            "northEast": {"lat": <double>, "lng": <double>}
           },
  "keywords" : [<String>, <String>, ...]
}
```
Optional parameters:
* keywords

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK
```
_on failure / error:_
```
HTTP 1.1 400 Bad Request
{
 "error" : "<errorMessage:string>"
}
```