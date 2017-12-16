Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.

Throw data is stored separately from move data, but it also shares some of the characteristics of standard moves.  Due to this, throw response data contains a reference to the Move Id.  Using this MoveId will help you get that additional data when necessary.

Get all throw data:

`/api/throws //brings back all throw specific data.  This includes a reference to the Move itself in order look up additional data`

You can also get all of a specific character's throw data with:

`/api/characters/{id}/throws //all throw data for the character with the specified id`

Get a specific throw:

`/api/throws/{id}`

##### Throw data model overview

- **id** - The Id of the throw as it exists in the database
- **moveId** - The Id of the Move this throw is stored as.  Using this will allow you to get additional data on this throw.
- **throwTypeId** - The type of this throw.  See [ThrowTypes](https://github.com/Frannsoft/FrannHammer/wiki/Throw-Type-Data) for more info
- **weightDependent** - Whether or not the throw is weight dependent