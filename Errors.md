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

### bbox



