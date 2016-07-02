Remember, the [Live Docs](http://api.kuroganehammer.com/swagger/ui/index#/) will help you see this in action.

Stored Character Attribute data is representative of the data found in the Character Attribute section of the KuroganeHammer website.  More of this will be added eventually, but for now the attribute types can be found below.

[/api/characterattributetypes](http://api.kuroganehammer.com/api/characterattributetypes)

##### Character Attribute Type data model overview

- **id** - The id of this specific character attribute type
- **name** - The name of this character attribute type.  This pertains to what would be seen in the column headers for the character attribute in question
- **notation** - Will be deprecated soon.
- **notationId** - The Id of the [Notation type](https://github.com/Frannsoft/FrannHammer/wiki/Notation-Types)
- **lastModified** - The datetime when this entry was last modified

The Ids returned from this request contain a list of the available types of character attributes.  Now, keep in mind how data is in a tabular format on KuroganeHammer.  

##### Character Attribute call results pertain to a specific column of a character attribute.  For example,

Take a look at the [FallSpeed](http://kuroganehammer.com/Smash4/FallSpeed) page on KuroganeHammer's site.  Each column of this data is stored as a separate value in the Character Attribute table for the API.

Let's say we want all of Fox's character attribute data.

[/api/characters/12/characterattributes](http://api.kuroganehammer.com/api/characters/12/characterattributes)

This request will give us all of the character attribute data for Fox.  Notice the value in the SmashAttributeTypeId key in the response.  This is the type of the character attribute data entry.  FallSpeed is 5, so right now if we want to filter out results to only FallSpeed we just look for results with this SmashAttributeTypeId in the language of our choice.

How did we find out what each SmashAttributeTypeId corresponds to for character attributes?

[/api/smashattributetypes](http://api.kuroganehammer.com/api/smashattributetypes)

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


