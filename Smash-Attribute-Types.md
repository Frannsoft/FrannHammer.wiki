**[This page is currently outdated.  For more information take a look [here](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index#!/CharacterAttribute/CharacterAttribute_GetAllCharacterAttributeTypes)]**

Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.  This might be especially useful in this guide as the data structures get a bit more complex.  Swagger will prettify the response body for you, making it easier to read.  The raw request data is not prettified.

Smash Attribute Types consist of all the possible types of Sm4sh-based data.  All the types currently available can be seen here:

[/api/smashattributetypes](http://api.kuroganehammer.com/api/smashattributetypes)

##### SmashAttributeType data model overview

- **id** - The Id of the entry as it exists in the database

- **name** - The name of the smash attribute type. E.g., AIRSPEED

- **lastModified** - The datetime the entry was last changed


Smash Attribute Types are important in relation to Character Attributes.  Each Character Attribute contains a smashattributetypeId value, which ties it back to a specific type.

An example of this is:

[/api/smashattributetypes/3/characterattributes](http://api.kuroganehammer.com/api/smashattributetypes/3/characterattributes) `//Get the airspeed as it exists on the KuroganeHammer character attributes airspeed page`

This data is brought back in a CharacterAttributeRowDto object.

##### Character Attribute Row data model overview

This may seem complex at first, but just keep in mind the response body is formatted in a way that attempts to mimic the way the data is stored (tabular) on the KuroganeHammer site.  Also this format is subject to change while being refined.

A single row result contains the following:

- **rank** - The rank of the object.  Same as the rank of a table row on the KuroganeHammer site

- **smashAttributeTypeId** - The smash attribute type of the object.  More on these Ids can be found above

- **ownerId** - The character this row data pertains to

- **characterName** - The name of the character this row data pertains to.  Will most likely be going away soon

- **thumbnailUrl** - The url of the roster-type image for the character this row data pertains to.  Will most likely be going away soon

- **rawHeaders** - The actual header values contained to complete an entry of this smash attribute type.  For example, this single object would contain "MAX AIR SPEED VALUE" if we were bringing back all entries for Air Speed.  _May be deprecated for something better soon_

- **rawValues** - The actual values as they correspond to the columns.  Each one of these is a character attribute model data type.  More information on those can be found [here](https://github.com/Frannsoft/FrannHammer/wiki/Character-Attribute-Data#character-attribute-data-model-overview).  _May be deprecated for something better soon_

- **parsedValues** - This nested object contains the name 'keyName' of the value column in this result as well as the value and smash attribute type Id.  This is the start of something more efficient (and may replace the rawValues and rawHeaders above.


The response body will consist of an array of these objects.  Parsing them should allow you to bring back this type of data in a format similar to the tabular structure on KuroganeHammer's site.  Keep in mind this response model is still under construction.

This returns all of the character attribute formatted as it would look in a 'row' of the data on KuroganeHammer's web site.