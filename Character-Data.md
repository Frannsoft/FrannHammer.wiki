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

- **full_url** - The full, instantly usable to the KuroganeHammer site page for this character


The Id and details of a character can also be retrieved via:

`/api/characters/name/{name} - //for example, {name} set to mario in the request will bring back mario specific character data.`

***

Lots of character specific information can be pulled back, such as movement, moves, attribute and metadata.  Here's how to do so.

The character Id can then be used to get additional information.  Such as:

`api/characters/{id}/movements`

The response from this request will contain all of the movement data on the specific character with the {id} the consumer entered.  This type of data is the Gravity, Run Speed, Fall Speed, Max Jumps, etc.  Think of the first table for a character on KuroganeHammer's website.

Similarly, moves and character attributes can be retrieved this way:

`/api/characters/{id}/moves` and `/api/characters/{id}/characterattributes` respectively.

***

### Getting all character non-move data at once

Sometimes you may want to execute a single call that gets all of the following data for a character:

- Metadata
- Movement data
- Character Attribute data

You can get this data back with the following calls:

`/api/characters/{id}/details`
OR
`/api/characters/name/{name}/details`

Either of these calls will return all of this data separate into the following JSON:

    {   
        "metadata": [all of the data from the `/api/characters/{id}` call],
        "movementData": [all of the data from the `/api/characters/{id}/movements` call],
        "characterAttributeData": [all of the data from the `/api/characters/{id}/characterattributes` call]
        
    }   

For a full demonstration see the [Swagger Docs Demo](http://api.kuroganehammer.com/swagger/ui/index#!/Characters/Characters_GetCharacterDetailsById)

*** 

### Get a Character's parsed move data

When calling `/api/characters/{id}/moves` the response will consist of character move data in a raw form as it exists on the KuroganeHammer site.  Sometimes this is useful, other times it would be more useful to have this data more parsed out and separated.

Right now the way to get back parsed out data is to use one of the available calls like `/api/moves/{id}/angles`.  However, this is only really useful if you know the exact id of the move you want.  If we want to get a bulk set of moves using these calls many requests will need to be made, which is inefficient.

For bulk data retrieval in a more parsed format use `/api/characters/{id}/detailedmoves` or `/api/characters/name/{name}/detailedmoves`.  These calls will bring back all of a character's moves (excluding throw data right now) in the same format that calling `/api/moves/{id}/basedamages` and others like it would return.  

Here's an example, via the [Swagger docs - click to view example results](http://api.kuroganehammer.com/api/Characters/name/greninja/detailedmoves).  Notice how each move is separated into its respective hitboxes along with other pertinent information depending on the type of move.  Each item in the response consists of the move name, id and specific column information (such as, angle, hitboxes, base damage, base/set knockback, etc.)

Hopefully this helps reduce any manual parsing you might be doing in your usage of the api.

*** 

Think of the meat and potatoes of a character's page on KuroganeHammer's website for the moves data and the Character Attribute pages for the /characterattributes call.  For character attributes in the case, the only data that will be returned is data specific to the Id of a single character.

These are the basics of getting character information and may be the most commonly made calls.  Lots of options are in the pipeline for sorting and organization as well as lighter requests that return less data (perhaps just the Id and Name of a character for example).  Remember this Web Api is still in beta and lots is changing rapidly.