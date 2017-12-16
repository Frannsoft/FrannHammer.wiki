Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.

Angle data existed in a raw form under `/moves` calls before and now it has been parsed out and is available on its own.  

NOTE: Raw Angle data still exists under moves for compatibility purposes.  Raw Angle data also exists on the new Angle data model so consumers might consider modifying their usage to take advantage of this feature/response model.

This will hopefully alleviate some of the manual parsing of Angle data on the client side.

##### Angle data model overview

- **id** - The Id of the Angle information for a move as it exists in the database
- **ownerId** - The Id of the character who owns this Angle information
- **moveId** - The Id of the Move this Angle is referencing
- **moveName** - The name of the Move this Angle is referencing 
- **notes** - Most empty for now.  Will eventually consist of the special notes KH has added to some Angle data
- **hitbox1-6** - Each of these is designed to store a separate (by '/' delimiter) Angle.  This is still being worked on, but hopefully it assists in parsing out some of the raw Angle data into usable chunks.  For example, for [Bowser's Jab 1](http://api.kuroganehammer.com/api/Angles/61), hitbox1 will hold 30, hitbox2 will hold 50 and hitbox3 will hold 85.  This is as of patch 1.1.6.
- **rawValue** - The raw value of the Angle as it exists on the KuroganeHammer site.  

To Retrieve Angle information, the following calls are available:

`api/angles //get all angle information`

`api/angles/{id} //get a specific angle entry.  This will consist of all angles for a move, but only for that move.  Is one full Angle model as described above`

`api/characters/{id}/angles //get all of the angle information for a specific character's moves`