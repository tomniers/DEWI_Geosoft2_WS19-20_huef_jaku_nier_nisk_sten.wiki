# API Specification

## 1 DWD
### 1.1 extreme weather events

### REQUEST:
```
POST /api/v1/dwd/extremeWeather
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
   "FeatureCollection": 
          {
           ...
          }
}
```
on failure / error:
```
HTTP 1.1 400 Bad Request
{
 "error" : "<errorMessage:string>"
}
```

### 1.2 precipitation radar observation

### REQUEST:
```
POST /api/v1/dwd/radar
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

???

```
on failure / error:
```
HTTP 1.1 400 Bad Request
{
 "error" : "<errorMessage:string>"
}
```

## 2 Twitter
### 2.1 Start Stream

### REQUEST:
```
GET /api/v1/twitter/startStream
```

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK

???
```
_on failure / error:_
```
HTTP 1.1 400 Bad Request
{
 "error" : "<errorMessage:string>"
}
```

### 2.2 Search Tweets

### REQUEST:
```
POST /api/v1/twitter/searchTweets
{
     "bbox" : {
            "southWest": {"lat": <double>, "lng": <double>}, 
            "northEast": {"lat": <double>, "lng": <double>}
           },
    "filter" : "<keyword:String>",
    "since" : <minutes:int>
}
```

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK
{
   "statuses" : [{
                   "createdAt" : <date>, 
                   "id" : <int>,  
                   "text" : <String>, 
                   "user" : {"name" : <String>, "url" : <String>},  
                   "url" : <String>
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

### 2.3 User Information

### REQUEST:
```
GET /api/v1/twitter/getUser/:id
```

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK
{
    "user" : { 
               "id" : <int>, 
               "name" : <String>,
               "url" : <String>
             }               
}
```
_on failure / error:_
```
HTTP 1.1 400 Bad Request
{
 "error" : "<errorMessage:string>"
}
```
### 2.4 Media Information

### REQUEST:
```
GET /api/v1/twitter/getMedia/:userId/:mediaId
```

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK
{
    "mediaUrl" : <String>               
}
```
_on failure / error:_
```
HTTP 1.1 400 Bad Request
{
 "error" : "<errorMessage:string>"
}
```

### 2.5 Set stream filter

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

### 2.6 Place Coordinate

### REQUEST:
```
GET /api/v1/twitter/getPlaceCoord/:placeId
```

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK
{
    "name" : "<placeName:String>",
    "coordinate" : {"lat" : <double>, "lng" : <double>}           
}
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
 "_id" : <String>,
 "Nid" : <int>,
 "url" : <String>,
 "text" : <String>,
 "createdAt" : <date>,
 "places": {
   "coordinates" : {"lat" : <double>, "lng" : <double>},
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
POST /api/v1/mongo/postWeather

{
  "FeatureCollection" : <DWDResponse>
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

### 3.4 get extreme weather

### REQUEST:
```
POST /api/v1/mongo/getWeather

{
    "bbox" : {
            "southWest": {"lat": <double>, "lng": <double>}, 
            "northEast": {"lat": <double>, "lng": <double>}
        },
    "event": ['<event>', '<event>', ... , '<event>']
}
```

### RESPONSE:
_on success:_
```
HTTP 1.1 200 OK

{
  "FeatureCollection" : <DWDResponse>
}
```
_on failure / error:_
```
HTTP 1.1 400 Bad Request
{
 "error" : "<errorMessage:string>"
}
```


### 3.5 post radar
???

### 3.6 get radar
???