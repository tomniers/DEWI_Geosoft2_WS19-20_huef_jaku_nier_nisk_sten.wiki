## Datatypes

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

```