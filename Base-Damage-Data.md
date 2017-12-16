Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.

Base Damage data existed in a raw form under `/moves` calls before and now it has been parsed out and is available on its own.  

NOTE: Raw base damage data still exists under moves for compatibility purposes.  Raw base damage data also exists on the new base damage data model so consumers might consider modifying their usage to take advantage of this feature/response model.

This will hopefully alleviate some of the manual parsing of base damage data on the client side.

##### Base Damage data model overview

- **id** - The Id of the base damage information for a move as it exists in the database
- **ownerId** - The Id of the character who owns this base damage information
- **moveId** - The Id of the Move this base damage is referencing
- **moveName** - The name of the Move this base damage is referencing 
- **notes** - Most empty for now.  Will eventually consist of the special notes KH has added to some base damage data
- **hitbox1-6** - Each of these is designed to store a separate (by '/' delimiter) base damage.  This is still being worked on, but hopefully it assists in parsing out some of the raw base damage data into usable chunks.  For example, for [Zero Suit Samus' Ftilt (angled down)](http://api.kuroganehammer.com/api/BaseDamages/2524), hitbox1 will hold 8, hitbox2 will hold 8 and hitbox3 will hold 6.5.  This is as of patch 1.1.6.
- **rawValue** - The raw value of the base damage as it exists on the KuroganeHammer site.  

To Retrieve base damage information, the following calls are available:

`api/basedamages //get all base damage information`

`api/basedamages/{id} //get a specific base damage entry.  This will consist of all base damages for a move, but only for that move.  Is one full base damage model as described above`

`api/characters/{id}/basedamages //get all of the base damage information for a specific character's moves`