Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.

Movement data largely consists of that first table you see near the top of a character page on the KuroganeHammer website.  This involves data such as Gravity, Fall Speed, Tether, Crawl, Max Jumps, etc.  

This data can be retrieved for a specific character like so:

`/api/characters/{id}/movements`

##### Movement data model overview

- **id** - The Id of the movement entry as it exists in the database

- **name** - The name of the movement entry

- **ownerId** - The Id of the character who this movement entry pertains to

- **value** - The actual value of the movement entry

- **characterName** - The name of the character who this movement data belongs to.  Most likely going away

- **thumbnailUrl** - The url of the roster-type image of the character who this movement data belongs to.  Most likely going away

- **lastModified** - The datetime this data was last changed


Additionally, movement data can be compared without being attached to a character-based request.  This means a call like the following will bring back all the movement data of a specific name:

`/api/movements/name/run speed //brings back the run speeds of all characters`

Other queries revolving around movement data are being worked on and hopefully coming soon.  This includes

- Sorting and Organizing data server-side
- Get back movements of a specific type based on Id
- Get back movements of a specific type based on a certain threshold (e.g., Only get Gravity > x movements)
- Light-weight responses that include only the Id and perhaps the Value