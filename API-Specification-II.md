<img src="https://trello-attachments.s3.amazonaws.com/5db04f4543b6db4e205eca74/5db050cc3cc62269e46209f6/9a797436aaf2da147aaa14089727342e/DEWI_Logo.jpg" alt="DEWI direct extrem weather information" width="350"/> 

# API Specification
All requests assume the payload encoded as JSON with ```Content-type: application/json``` header. Parameters prepended with a colon ( are parameters which should be specified through the URL. Incorrect or missing parameters result in a response with the status code 400 and a message for further information to help the user to achieve a successfull response.
 
An ```X-Request-Id``` header can be set for all requests. The [output](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes/#requeststatus) of [status updates](#13-status-updates-of-requests) contain the id that was set as the ```X-Request-Id``` in the request. However, it is not necessary to set an ID. Example:
<pre>
headers: {
              "Content-Type": "application/json",
              "X-Request-Id": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>
          }
</pre>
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
Receive information about if the api is connected to the twitter stream. Access via client:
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
Request returns extrem weather events provided by the DWD.on local authority level in JSON format.
### REQUEST:
<pre>
POST /api/v1/weather/events/dwd
{
  "bbox" : {
            "southWest": {"lat": <<a target="_blank"href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#latitude">Latitude</a>>, "lng": <double>}, 
            "northEast": {"lat": <double>, "lng": <double>}
           },
  "events" : [<<a href=https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherevents>WeatherEvents<a>>]
}
</pre>

| Parameter | Description | Required |
|-----------|-------------|----------|
| bbox      | Filters the extreme weather events by the given bbox. If one extreme weather polygons intersects with the bbox, the polygon will be returned | false |
| events | Selection of [extrem weather events](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/Datatypes#weatherevents), which filter the extreme weather polygons. The matching polygons will be returned | false |
### RESPONSE:
on success:
<pre>
HTTP 1.1 200 OK

{
   "weatherEvents": <<a href="#weatherfeaturecollection">WeatherFeatureCollection</a>>
}
</pre>
on failure / error:
```
HTTP 1.1 400 Bad Request
{
 "message" : <ErrorObject>
}
```
```
HTTP 1.1 500 Internal Server Error
{
 "message" : <ErrorObject>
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
   "tweets" : [tweetObject]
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