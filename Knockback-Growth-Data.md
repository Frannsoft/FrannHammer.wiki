Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.

Knockback Growth data existed in a raw form under `/moves` calls before and now it has been parsed out and is available on its own.  

NOTE: Raw Knockback Growth data still exists under moves for compatibility purposes.  Raw knockback growth data also exists on the new knockback growth data model so consumers might consider modifying their usage to take advantage of this feature/response model.

This will hopefully alleviate some of the manual parsing of this data on the client side.

##### Knockback Growth data model overview

- **id** - The Id of the knockback growth information for a move as it exists in the database
- **ownerId** - The Id of the character who owns this knockback growth information
- **moveId** - The Id of the Move this knockback growth is referencing
- **moveName** - The name of the Move this knockback growth is referencing 
- **notes** - Most empty for now.  Will eventually consist of the special notes KH has added to some knockback growth data
- **hitbox1-6** - Each of these is designed to store a separate (by '/' delimiter) knockback growth entry.  This is still being worked on, but hopefully it assists in parsing out some of the raw knockback growth data into usable chunks.  For example, for [Zelda's Bair](http://api.kuroganehammer.com/api/knockbackgrowths/2503), hitbox1 will hold 96, hitbox2 will hold 80, hitbox3 will hold 80 and hitbox4 will hold 96.  This is as of patch 1.1.6.
- **rawValue** - The raw value of the knockback growth as it exists on the KuroganeHammer site.  

To Retrieve knockback growth information, the following calls are available:

`api/knockbackgrowths //get all knockback growth information`

`api/knockbackgrowths/{id} //get a specific knockback growth entry.  This will consist of all knockback growths for a move, but only for that move.  Is one full knockback growth model as described above`

`api/characters/{id}/knockbackgrowths //get all of the knockback growth information for a specific character's moves`