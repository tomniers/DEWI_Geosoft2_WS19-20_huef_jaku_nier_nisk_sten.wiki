## Datatypes

### WeatherChanges
<pre>
{
    weatherEvents: {<<a href="#weatherfeaturecollection">WeatherFeatureCollection</a>>}
    stats: {deleted : <<a target="_blank" href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>, new: <<a target="_blank" href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>, updated: <<a onclick="return ! window.open(this.href);" href="https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Number">Number</a>>}
}
</pre>

### WeatherFeatureCollection

```
{
    {
	"type": "FeatureCollection",
	"features": [{
		"type": "Feature",
		"geometry": {
			"type": "MultiPolygon",
			"coordinates" : [ [ [
                                              [<longitude>, <latitude>],
                                              [<longitude>, <latitude>],
                                              [<longitude>, <latitude>],
                                              ...
                                        ] ] ],
                            },
		"properties": {
			"IDENTIFIER": <String>,
			"SENDER": <String>,
			"SENT": <Date>,
			"STATUS": <String>,
			"MSGTYPE": <String>,
			"SOURCE": <String>,
			"SCOPE": <String>,
			"CODE": <String>,
			"LANGUAGE": <String>,
			"CATEGORY": <String>,
			"EVENT": <String>,
			"RESPONSETYPE": <String>,
			"URGENCY": <String>,
			"SEVERITY": <String>,
			"CERTAINTY": <String>,
			"EC_PROFILE": <String>,
			"EC_LICENSE": <String>,
			"EC_II": <String>,
			"EC_GROUP": <String>,
			"EC_AREA_COLOR": <String>,
			"EFFECTIVE": <String>,
			"ONSET": <String>,
			"EXPIRES": <String>,
			"SENDERNAME": <String>,
			"HEADLINE": <String>,
			"DESCRIPTION": <String>,
			"INSTRUCTION": <String>,
			"WEB": <String>,
			"CONTACT": <String>,
			"PARAMETERNAME": <String>,
			"PARAMETERVALUE": <String>,
			"ALTITUDE": <int>,
			"CEILING": <int>
		}
	}]
}

```