Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.

Base/Set Knockback data existed in a raw form under /moves calls before and now it has been parsed out and is available on its own.

_NOTE: Raw Base/Set Knockback data still exists under [moves](https://github.com/Frannsoft/FrannHammer/wiki/Move-Data) for compatibility purposes. Raw Base/Set Knockback data also exists on the new Base Knockback data model and new Set Knockback data model so consumers might consider modifying their usage to take advantage of these new features/response models._

This will hopefully alleviate some of the manual parsing of this data on the client side.

Both Base and Set Knockback have the same fields with varying values.

##### Base/Set Knockback model overview

- **id** - The Id of the Base/Set Knockback information for a move as it exists in the database
- **ownerId** - The Id of the character who owns this Base/Set Knockback information
- **moveId** - The Id of the Move this Base/Set Knockback is referencing
- **moveName** - The name of the Move this Base/Set Knockback is referencing 
- **notes** - Most empty for now.  Will eventually consist of the special notes KH has added to some Base/Set Knockback data
- **hitbox1-6** - Each of these is designed to store a separate (by '/' delimiter) Base/Set Knockback entry.  This is still being worked on, but hopefully it assists in parsing out some of the raw Base/Set Knockback data into usable chunks.  For example, for [Zelda's Bair Base Knockback](http://api.kuroganehammer.com/api/BaseKnockbacks/1881), hitbox1 will hold 28, hitbox2 will hold 5, hitbox3 will hold 5 and hitbox4 will hold 5.  This is as of patch 1.1.6.
- **rawValue** - The raw value of the Base/Set Knockback as it exists on the KuroganeHammer site. 

_NOTE: There are two ways to get to this data.  You can use a 'direct' request via `api/baseknockbacks/{id}` or go through the `api/moves` route.  The Base and Set Knockback moves calls are:_

//where id is the move id
- `api/moves/{id}/baseknockbacks`
- `api/moves/{id}/setknockbacks`

This way you can focus on having the move id rather than needing the specific id of a base or set knockback entry.

