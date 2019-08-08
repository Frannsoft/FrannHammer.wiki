Pulling back Character data is a cornerstone feature as it leads into the majority of other data. **This is great place to start if you are looking to figure out the basics of the API.**

Remember, the [Live Docs](https://api.kuroganehammer.com/swagger/index.html) will help you see this in action:

Get all character metadata:

`/api/characters` -> This will pull back data like the Id, Name, image urls, color themes from KH, etc.  No move, movement or attribute will be contained in this response.  At the very least, this allows consumers to get the Id of a character.

**To get Ultimate data, add `?game=ultimate` to the end of your request uri.**

##### Character data model overview

- **OwnerId** - The Id of the character according to the api

- **DisplayName** - The variant of the Character's name used on the site

- **ColorTheme** - The theme color of the character expressed as a hex code

- **MainImageUrl**- The url to the image shown of a character on a character's page of KuroganeHammer's site

- **ThumbnailUrl**- The url to the image shown of a character on the roster page of KuroganeHammer's site

- **Name**- The character's name

- **FullUrl** - The full, instantly usable to the KuroganeHammer site page for this character


The metadata of a character can also be retrieved via:

`/api/characters/name/{name}` -> For example, `{name}` set to `mario` in the request will bring back mario specific character data.`

***

Lots of character specific information can be pulled back, such as movement, moves, attribute and metadata.  Here's how to do so.

The character's `OwnerId` can then be used to get additional information.  Such as:

`api/characters/{ownerid}/movements`

The response from this request will contain all of the movement data on the specific character with the {id} the consumer entered.  This type of data is the Gravity, Run Speed, Fall Speed, Max Jumps, etc.  Think of the first table for a character on KuroganeHammer's website.

Similarly, moves and character attributes can be retrieved this way:

`/api/characters/{ownerid}/moves` and `/api/characters/{ownerid}/characterattributes` respectively.

***

These are the basics of getting character information and may be the most commonly made calls.