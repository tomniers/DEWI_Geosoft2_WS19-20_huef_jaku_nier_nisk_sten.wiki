# Response codes

The standard DEWI API returns [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) in addition to JSON-based error codes and messages. The messages are provided as [String](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/String)

<pre>
{
 "message" : <<a href="https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/wiki/errors">ErrorObject</a>>
}
</pre>
## HTTP Status Codes

| Code | Text | Description |
|------|------|-------------|
|400| Bad Request | The request was invalid or cannot be otherwise served. An accompanying error message will explain further. |
|500| Internal Server Error | Something is broken. This is usually a temporary error, for example in a high load situation or if an endpoint is temporarily having issues. Please create an [Issue on Github](https://github.com/tnier01/DEWI_Geosoft2_WS19-20_huef_jaku_nier_nisk_sten/issues) with description of the Error or try again later.|

## Error Messages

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

### bbox

| Code | Text |
|------|------|
|400 | Parameter 'bbox' needs a southWest attribute. bbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}}| 
|400 | Parameter 'bbox' needs a southWest.lat attribute. bbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}} |
|400 | Parameter 'bbox' needs a southWest.lng attribute. bbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}} |
|400 | Parameter 'bbox' needs a northeast attributebbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}} |
|400 | Parameter 'bbox' needs a northeast.lat attribute. bbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}} |
|400 | Parameter 'bbox' needs a northeast.lng attribute. bbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}} |
|400 | Parameter 'bbox': southWest.lat must be a number. bbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}} |
|400 | Parameter 'bbox': southWest.lng must be a number. bbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}} |
|400 | Parameter 'bbox': northEast.lat must be a number. bbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}} |
|400 | Parameter 'bbox': northEast.lng must be a number. bbox Schema: {'bbox' : {'southWest': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}, 'northEast': {'lat': &lt;double&gt;, 'lng': &lt;double&gt;}} |
|400 | Parameter 'bbox': southWest.lat must be lower than northEast.lat |
|400 | Parameter 'bbox': southWest.lng must be lower than northEast.lng |
|400 | Parameter 'bbox': Latitude must be between -90 and 90 |
|400 | Parameter 'bbox': Longitude must be between -180 and 180 |