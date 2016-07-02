Remember, the [Live Docs](http://api.kuroganehammer.com/swagger/ui/index#/) will help you see this in action.

Stored Character Attribute data is representative of the data found in the Character Attribute section of the KuroganeHammer website.  More of this will be added eventually, but for now the attribute types can be found below.

[/api/characterattributetypes](http://api.kuroganehammer.com/api/characterattributetypes)

##### Character Attribute Type data model overview

- **id** - The id of this specific character attribute type

- **name** - The name of this character attribute type.  This pertains to what would be seen in the column headers for the character attribute in question

- **notation** - Will be deprecated soon

- **notationId** - The Id of the [Notation type](https://github.com/Frannsoft/FrannHammer/wiki/Notation-Types)

- **lastModified** - The datetime when this entry was last modified

The Ids returned from this request contain a list of the available types of character attributes.  Now, keep in mind how data is in a tabular format on KuroganeHammer.  

##### Character Attribute data model overview

- **id** - The Id of the character attribute entry as it exists in the database

- **ownerId** - The Id of the character to which this character attribute pertains to

- **rank** - The assigned rank of this character attribute with regards to others like it (Like the rankings of character attributes on the KuroganeHammer site)

- **value** - The actual value of the character attribute in question

- **name** - The name of the character attribute.  Remember this is not something like 'Fall Speed' this is an individual column header of overarching character attribute 'row'.  If you're on the fall speed KuroganeHammer page, this is (for example) Speed Increase.  More info on why this is the way it is below

- **smashAttributeType** - Will be deprecated soon

- **smashAttributeTypeId** - The Id of the [SmashAttributeType](https://github.com/Frannsoft/FrannHammer/wiki/Smash-Attribute-Types) this character attribute pertains to

- **characterAttributeType** - Will be deprecated soon

- **characterAttributeTypeId** - The Id of the character attribute type this specific character attribute is assigned to.  More info on CharacterAttributeTypes can be found above

##### Character Attribute call results pertain to a specific column of a character attribute.

For example,

Take a look at the [FallSpeed](http://kuroganehammer.com/Smash4/FallSpeed) page on KuroganeHammer's site.  Each column of this data is stored as a separate value in the Character Attribute table for the API.

Let's say we want all of Fox's character attribute data.

[/api/characters/12/characterattributes](http://api.kuroganehammer.com/api/characters/12/characterattributes)

This request will give us all of the character attribute data for Fox.  Notice the value in the SmashAttributeTypeId key in the response.  This is the type of the character attribute data entry.  FallSpeed is 5, so right now if we want to filter out results to only FallSpeed we just look for results with this SmashAttributeTypeId in the language of our choice.

How did we find out what each SmashAttributeTypeId corresponds to for character attributes? 

[/api/smashattributetypes](http://api.kuroganehammer.com/api/smashattributetypes).  More information on these can be found on this [Wiki page](https://github.com/Frannsoft/FrannHammer/wiki/Smash-Attribute-Types)

The table as it exists on KuroganeHammer's site can be retrieved for character attributes as well.  We've been working with Fall Speed so let's get that data back.

[/api/smashattributetypes/5/characterattributes](http://api.kuroganehammer.com/api/smashattributetypes/5/characterattributes)

This returns all of the character attribute formatted as it would look in a 'row' of the data on KuroganeHammer's web site.

Basic documentation on the model of this data can be found [here](http://api.kuroganehammer.com/api/smashattributetypes/5/characterattributes).  Checking out the Swagger link we used above to retrieve it will help as well since it contains actual data.

**NOTE**:  It should be mentioned that Character Attributes are one of the areas under most heavy construction in the API.  There are a great deal of features going to be implemented asap.  These include:

- Ability to get back all character attributes of a specific type (such as Gravity)
- Sorting data server-side based on request input
- Get back a character's attribute of a specific type (e.g., Greninja's Run Speed)
- Get back all character attributes of a specific type that meet a specific criteria (e.g., all Max Fall Speeds > x)
- Light-weight responses with perhaps only ownerId, characterattributeId and smashattribuettypeId


