# Response codes

The standard DEWI API returns [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) in addition to JSON-based error codes and messages. The messages are provided as [String](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String).

<pre>
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}
</pre>
## HTTP Status Codes

| Code | Text | Description |
|------|------|-------------|
|400| Bad Request | The request was invalid or cannot be otherwise served. An accompanying error message will explain further. |
|404| Not Found | The requested resource could not be found.|
|500| Internal Server Error | Something is broken. This is usually a temporary error, for example in a high load situation or if an endpoint is temporarily having issues. Please create an [Issue on Github](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/issues/new) with description of the Error or try again later.|

## Error Messages

### active
| Code | Text |
|------|------|
| 400  | Parameter 'active' must be a Boolean.|

### bbox

| Code | Text |
|------|------|
|400 | Parameter 'bbox' needs a southWest attribute. bbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}`| 
|400 | Parameter 'bbox' needs a southWest.lat attribute. bbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}` |
|400 | Parameter 'bbox' needs a southWest.lng attribute. bbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}` |
|400 | Parameter 'bbox' needs a northeast attributebbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}` |
|400 | Parameter 'bbox' needs a northeast.lat attribute. bbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}` |
|400 | Parameter 'bbox' needs a northeast.lng attribute. bbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}` |
|400 | Parameter 'bbox': southWest.lat must be a number. bbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}` |
|400 | Parameter 'bbox': southWest.lng must be a number. bbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}` |
|400 | Parameter 'bbox': northEast.lat must be a number. bbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}` |
|400 | Parameter 'bbox': northEast.lng must be a number. bbox Schema: `{'bbox' : {'southWest': {'lat': <double>, 'lng': <double>}, 'northEast': {'lat': <double>, 'lng': <double>}}` |
|400 | Parameter 'bbox': southWest.lat must be lower than northEast.lat |
|400 | Parameter 'bbox': southWest.lng must be lower than northEast.lng |
|400 | Parameter 'bbox': Latitude must be between -90 and 90 |
|400 | Parameter 'bbox': Longitude must be between -180 and 180 |

### event

| Code | Text |
|------|------|
| 400  | Parameter 'events' must be an array|
| 400  | Parameter 'events' must be an array of strings|


### filter

| Code | Text |
|------|------|
| 400  | Parameter 'filter' must be an array|
| 400  | Parameter 'filter' must be an array of strings|

### postId
| Code | Text |
|------|------|
| 400  | Parameter 'postId' must be a Twitter-ID. This identifier only contains digits.

### weatherEvents

| Code | Text |
|------|------|
| 400  | Parameter 'weatherEvents' needs a type attribute. 'weatherEvents' Schema: `{'type': 'FeatureCollection', 'features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.type' needs to be a FeatureCollection. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents' needs a features attribute. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features' must be an array. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0]' needs a type attribute. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[ <longitude>, <latitude> ]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].type' needs to be a Feature. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0]' needs a properties attribute.'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].properties' must be a valid Json. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0]' needs a geometry attribute. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry' needs a type attribute. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.type' needs to be a MultiPolygon. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry' needs a coordinates attribute. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates' must be an array. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates' must be not an empty array. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0]' must be an array. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0]': a MultiPolygon consists of at least one Polygon. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0][0]' must be an array. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0][0]': a Polygon consists of at least four coordinates. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0][0][0]' must be an array. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0][0][0]' length must be 2. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0][0][0][0]' must be an number. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0][0][0][0]': Longitude must be between -180 and 180. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0][0][0][1]' must be an number. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0][0][0][1]' Latitude must be between -90 and 90. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|
| 400  | Parameter 'weatherEvents.features[0].geometry.coordinates[0][0]' a polygon must be closed. 'weatherEvents' Schema: `{'type': 'FeatureCollection','features': [{'type': 'Feature', 'geometry': {'type': 'MultiPolygon', 'coordinates': [[[[<longitude>, <latitude>]]]]}, 'properties': {}}]}`|