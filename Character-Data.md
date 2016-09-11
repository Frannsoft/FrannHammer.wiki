Pulling back Character data is a cornerstone feature as it leads into the majority of other data. **This is great place to start if you are looking to figure out the basics of the API.**

Remember, the [Live Docs](http://api.kuroganehammer.com/swagger/ui/index#/) will help you see this in action:

Get all character metadata:

`/api/characters - // This will pull back stuff like the Id, Name, image urls, color themes from KH, etc.  No move, movement or attribute will be contained in this response.  At the very least, this allows consumers to get the Id of a character.`

##### Character data model overview

- **id** - The Id of the character as it exists in the database

- **style**- The short phrase or description of a character (e.g., King of the Koops).  Most of these have not been entered yet because they aren't web scrapable

- **mainImageUrl**- The url to the image shown of a character on a character's page of KuroganeHammer's site

- **thumbnailUrl**- The url to the image shown of a character on the roster page of KuroganeHammer's site

- **description**- Short description about the character.  These have not been filled in yet

- **name**- The character's name

- **lastModified**- When the data for this character entry was last changed in the database


The Id and details of a character can also be retrieved via:

`/api/characters/name/{name} - //for example, {name} set to mario in the request will bring back mario specific character data.`

***

Lots of character specific information can be pulled back, such as movement, moves, attribute and metadata.  Here's how to do so.

The character Id can then be used to get additional information.  Such as:

`api/characters/{id}/movements`

The response from this request will contain all of the movement data on the specific character with the {id} the consumer entered.  This type of data is the Gravity, Run Speed, Fall Speed, Max Jumps, etc.  Think of the first table for a character on KuroganeHammer's website.

Similarly, moves and character attributes can be retrieved this way:

`/api/characters/{id}/moves` and `/api/characters/{id}/characterattributes` respectively.

Think of the meat and potatoes of a character's page on KuroganeHammer's website for the moves data and the Character Attribute pages for the /characterattributes call.  For character attributes in the case, the only data that will be returned is data specific to the Id of a single character.

These are the basics of getting character information and may be the most commonly made calls.  Lots of options are in the pipeline for sorting and organization as well as lighter requests that return less data (perhaps just the Id and Name of a character for example).  Remember this Web Api is still in beta and lots is changing rapidly.