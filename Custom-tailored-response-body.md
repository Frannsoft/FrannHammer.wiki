### How to form your own response body based on the default model 

By default, all GET requests will return the listed DTO in the response body (listed on the [Swagger docs](http://api.kuroganehammer.com/swagger/ui/index)).  The body will contain all fields present on the model type.  Consumers who do not necessarily need all of the data in the default response body can list the specific fields they care about in the request url.  This should help with response sizes and ensure responses are as light as possible for consumers.

By default `api/characters/name/mario` will return the following response body:

> {
>   "style": "",
>   "mainImageUrl": "http://kuroganehammer.com/Smash4/logo2/Mario.png",
>   "thumbnailUrl": "http://kuroganehammer.com/Smash4/character/character-mario.png",
>   "description": "",
>   "colorTheme": "#DF3F45",
>   "name": "Mario",
>   "displayName": "Mario",
>   "id": 27
> }

If we only want the id, displayname and thumbnailUrl our request would look like this:

`api/Characters/name/mario?fields=id,displayname,thumbnailurl`

Now our response body is:

> {
>   "id": 27,
>   "displayName": "Mario",
>   "thumbnailUrl": "http://kuroganehammer.com/Smash4/character/character-mario.png"
> }

_NOTE: Notice how there are no spaces in-between the comma-separated fields._

**Specifying no fields will return the default object**  


**Fields that do not exist on the response model type will simply not be included.**

The available fields for each request can be found in the model schema details on the Swagger docs pages.  For example, here's the [link](http://api.kuroganehammer.com/swagger/ui/index#!/Characters/Characters_GetCharacterByName) to `api/characters/name/{name}`

Feel free to try these out for yourself on the [API Swagger docs](http://api.kuroganehammer.com/swagger).  