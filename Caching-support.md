### Caching support in the FrannHammer Api

Support for caching is fairly standard.  All GET calls will currently return an ETag as part of the response headers.  This ETag is basically used as a checksum for the response data.

When creating a request to send to the server that you have sent before add the following request header:

`If-None-Match: [previous response for this request ETag goes here - no brackets]`

The server will receive your request, evaluate the ETag and see if it matches or is different than the one stored previously.  If it is indeed different the full response and data will be returned.  If the ETag matches the server-side ETag an HTTP code of 304 will be returned with no data in the response body.

As example of this can be seen with your browser and a traffic monitoring tool (or the raw headers).

The following request is made through the Chrome browser: 

`http://localhost/KHApi/api/characters` - localhost is just for demo purposes.  You'll be using the published api available at this root (http://beta-api-kuroganehammer.azurewebsites.net/api)

Observe the ETag in your traffic monitoring tool (or just the response header):

`ETag: "dc25816b2ea54addad7bad8edxxxxxxx"`

Now make the same request again through Chrome.

Observe the In-None-Match header sent with the request:
If-None-Match: "dc25816b2ea54addad7bad8edxxxxxxx"

And the 304 HTTP code returned with no data this time.  This means the data on the server has not been updated and no new response data is necessary.


***

**NOTE:**
This API uses [CacheCow](https://github.com/aliostad/CacheCow) to handle server-side caching.  I am not affiliated with that software other than being a consumer of it.

The API also specifically uses the SqlServer Cache Store to store caching information in the database rather than storing it in memory.  More information on that can be found [here](https://github.com/aliostad/CacheCow/wiki/Getting-started#cachecowserverentitytagstoresqlserver).

More information on ETags in general can be found on the [Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag)

As always, questions can be routed to the email on my [GitHub Profile](https://github.com/Frannsoft) or twitter (@FrannDotExe)