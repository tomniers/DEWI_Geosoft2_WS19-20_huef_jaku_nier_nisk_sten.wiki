## Weather Datatypes

### WeatherChanges
<pre>
{
    weatherEvents: {<<a href="#weatherfeaturecollection">WeatherFeatureCollection</a>>}
    stats: {deleted : <<a target="_blank" href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>, new: <<a target="_blank" href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>, updated: <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>}
}
</pre>

### WeatherFeatureCollection
<pre>
{
	"type": "FeatureCollection",
	"features": [{
		"type": "Feature",
		"geometry": {
			"type": "MultiPolygon",
			"coordinates" : [ [ [
                                              [<<a target="_blank"href="#longitude">Longitude</a>>, <<a target="_blank"href="#latitude">Latitude</a>>],
                                              [<<a target="_blank"href="#longitude">Longitude</a>>, <<a target="_blank"href="#latitude">Latitude</a>>],
                                              [<<a target="_blank"href="#longitude">Longitude</a>>, <<a target="_blank"href="#latitude">Latitude</a>>],
                                              ...
                                        ] ] ],
                            },
		"properties": {
			"IDENTIFIER":  <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"SENDER": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"SENT": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"STATUS": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"MSGTYPE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"SOURCE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"SCOPE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"CODE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"LANGUAGE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"CATEGORY": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"EVENT": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"RESPONSETYPE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"URGENCY": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"SEVERITY": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"CERTAINTY": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"EC_PROFILE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"EC_LICENSE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"EC_II": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"EC_GROUP": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"EC_AREA_COLOR": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"EFFECTIVE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"ONSET": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"EXPIRES": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"SENDERNAME": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"HEADLINE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"DESCRIPTION": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"INSTRUCTION": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"WEB": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"CONTACT": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"PARAMETERNAME": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"PARAMETERVALUE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
			"ALTITUDE": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>,
			"CEILING": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>
		}
	}]
}

</pre>

### Weather Events
Possible Events:
*  'HEAT'
*  'UV'
*  'POWERLINEVIBRATION'
*  'THAW'
*  'GLAZE'
*  'FROST'
*  'FOG'
*  'SNOWDRIFT'
*  'SNOWFALL'
*  'HAIL'
*  'RAIN'
*  'TORNADO'
*  'WIND'
*  'THUNDERSTORM'

## Twitter Datatypes

### TweetUpdate

<pre>
{
     "tweet": {<<a href="#tweet-object">TweetObject</a>>}     
}
</pre>


### TweetObject

<pre>
{
        "_id" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>,
        "geometry" : {
                "type" : "Point",
                "coordinates" : [
                        <<a target="_blank"href="#longitude">Longitude</a>>,
                        <<a target="_blank"href="#latitude">Latitude</a>>
                ]
        },
        "createdAt" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Date">Date</a>>,
        "demo" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Boolean">Boolean</a>>,
        "tweetId" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
        "url" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
        "text" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
        "accuracy" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>, //Accuracy of Tweet in kilometers
        "place" : {
                "name" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
                "bbox" : [ //bbox of the place
                        <<a target="_blank"href="#longitude">Longitude</a>>,  //longitude start
                        <<a target="_blank"href="#latitude">Latitude</a>>,  //latitude start
                        <<a target="_blank"href="#longitude">Longitude</a>>,  //longitude end
                        <<a target="_blank"href="#latitude">Latitude</a>>,  //latitude end
                ],
                "accuracy" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>> //Accuracy of Place in meters
        },
        "author" : {
                "id" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
                "name" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
                "url" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
                "profileImage" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>
        },
        "media" : [
                {
                        "id" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
                        "url" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
                        "type" : <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>
                }
        ]
}
</pre>

## Status Datatypes

### RequestStatus
<pre>
{
     "id": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>,
     "message": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String">String</a>>
}
</pre>

### TwitterStatus
<pre>
{
     "connected": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Boolean">Boolean</a>>
}
</pre>


### WeatherStatus
<pre>
{
     "timestamp": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Date">Date</a>>
     "success": <<a target="_blank"href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Boolean">Boolean</a>>
}
</pre>

## bbox
<pre> 
{
      "southWest": {"lat": <<a target="_blank"href="#longitude">Longitude</a>>, <<a target="_blank"href="#latitude">Latitude</a>>, "lng": <<a target="_blank"href="#longitude">Longitude</a>>}, 
      "northEast": {"lat": <<a target="_blank"href="#longitude">Longitude</a>>, <<a target="_blank"href="#latitude">Latitude</a>>, "lng": <<a target="_blank"href="#longitude">Longitude</a>>}
}
<pre/>

## Coordinates

### Latitude
 <[Number](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number)> between -90 and 90 (each included). Represents degrees in WGS84.

### Longitude
 <[Number](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number)> between -180 and 180 (each included). Represents degrees in WGS84.


 