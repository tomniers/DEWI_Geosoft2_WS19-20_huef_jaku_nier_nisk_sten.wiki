# API Specification


## 1 Socket-Stream
### 1.1 save extreme weather events
receive a notification when extreme weather events have changed. Access via client:
```
socket.on('weatherchanges', function (data) {
// do something
});
```

### 1.2 save geolocated tweets of Germany
receive a notification when a new geoloceated tweet is stored. Access via client:
```
socket.on('tweet', function (data) {
// do something
});
```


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
POST /api/v1/twitter/setStreamFilter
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
## 3 MongoDB
### 3.1 get Tweets

### REQUEST:
```
POST /api/v1/mongo/getTweets
{
  "filter" : {
       "bbox" : {
            "southWest": {"lat": <double>, "lng": <double>}, 
            "northEast": {"lat": <double>, "lng": <double>}
        },
        "keywords" : [<String>, <String>, ...]
   }
}
```
Optional parameters:
* bbox
* keywords

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK
{ 
   "tweetCollection" : [<tweet>, <tweet>, ...]
}

```
_on failure / error:_
```
HTTP 1.1 404 Not Found
{
 "error" : "<errorMessage:string>"
}
```

### 3.2 post Tweet

### REQUEST:
```
POST /api/v1/mongo/postTweet
{
 "tweetId" : <int>,
 "url" : <String>,
 "text" : <String>,
 "createdAt" : <date>,
 "places" : {
   "coordinates" : {"lat": <double>, "lng": <double>},
   "placeName" : <String>
 },
 "author" : {
   "id" : <int>, 
   "name" : <String>,
   "url" : <String>
   },
 "media" : [{
   "id" : <int>,
   "url" : <String>
   }]
}
```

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

### 3.3 post extreme weather

### REQUEST:
```
POST /api/v1/mongo/extremeWeather

{
  "FeatureCollection" : <DWDResponse>
}
```

### RESPONSE:
_on success:_

```
HTTP 1.1 200 Ok

{
  "code": "success",
  "message": "No data - nothing to store."
}
```

```
HTTP 1.1 201 Created

{
  "code": "success",
  "message": "Everything is updated or stored."
  "stats": {
             "new": <Number>,
             "updated": <Number>,
             "deleted": <Number>
  }
}
```

_on failure / error:_
```
HTTP 1.1 400 Bad Request

{
  "code": "error",
  "message": "Error while storing data in MongoDB."
}
```

### 3.4 get extreme weather

### REQUEST:
```
GET /api/v1/mongo/extremeWeather

{
    "bbox" : {
            "southWest": {"lat": <double>, "lng": <double>}, 
            "northEast": {"lat": <double>, "lng": <double>}
        },
    "events": ['<event>', '<event>', ... , '<event>'],
    "minutes": <Number>
}

parameter 'events' and 'minutes' are optional
```

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK

{
  "code": "success",
  "result": <GeoJSON>
}
```
_on failure / error:_
```
HTTP 1.1 400 Bad Request
{
 "code": "error" 
 "message" : "Error while getting extreme weather events from MongoDB."
}
```