Notation types help map data types in the database for values.  It's entirely possible that the need for these will be phased out over time.  Right now, however they are useful in determining a data type since getting data from KuroganeHammer's site into a database involves a lot of strings.

##### Notation Type data model overview  

- **id** - The Id of the notation type as it exists in the database

- **name** - The name of the notation type.  E.g., Frames

- **notationType** - The numerical value of the notation type.  This is useful for mapping out types of values without needing to check on an alphanumerical value like 'frames'

- **lastModified** - The datetime when the entry was last changed

To get back the available Notation Types our request is fairly simple:

`/api/notationtypes //gets back all available notation types`

These are currently primarily used with character attribute data as it provides a stronger-typing than just bringing back all character attribute values as strings.  

For example, if a request is made for character attribute data the response will contain a characterAttributeTypeId.  This characterAttributeTypeId is mapped to a character attribute type in the database, which has a Notation Id.

That notationId lets the consumer know the value stored in this characterAttributeType is 'frames' or 'boolean' or a 'float' value.  This will hopefully assist with parsing back values that would otherwise be strings and perhaps mitigate the need for regex.