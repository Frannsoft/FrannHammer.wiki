Remember, the [Live Docs](http://api.kuroganehammer.com/swagger/ui/index#/) will help you see this in action.

Getting the move data for a specific character is a fairly common request.  To do so you'll need a to make a call like this:

`/api/characters/{id}/moves - //Gets back all the move data for this specific character`

##### Move data model overview

- **hitboxActive** - Frames in which the hitbox of this move are active

*Deprecated* ~~- **totalHitboxActiveLength**- This is most likely going away.  Was intended to calculate total hitbox active frames.  Is currently unpopulated~~

- **firstActionableFrame** - First frame on which you can perform another move. This will be the animation's end or the IASA frame if the move has one

- **baseDamage** - Base damage values for each hitbox

- **angle** - Angle at which the opponent will be knocked away

- **baseKnockBackSetKnockback** - Base knockback of the move/Set knockback of the move (Determined by weight)

- **landingLag** - Aerials only. Number of frames the character lags when they hits the ground during an aerial

- **autoCancel** - Aerials only. Frames during which the character can land without the aerial move's landing lag. (They will instead suffer normal jump landing lag.)

- **knockbackGrowth** - Knockback growth of the move

- **moveType** - The type of the move.  Consists of Aerial(0), Ground(1), Special(2) and Throw(3)

- **name** - The name of the Move

- **ownerId** - The character who can perform this move

- **id** - The Id of the move as it exists in the database

- **lastModified** - The datetime when the move entry was last changed

- **characterName** - The name of the character who performs this move (most likely going away)

- **thumbnailUrl** - The url of the thumbnail for the character who performs this move (most likely going away)


(Credit for many of these definitions goes to KuroganeHammer.  For more terms go to the site [Glossary](http://kuroganehammer.com/Glossary).

Think of the largest table on a character page on the KuroganeHammer web site.  This data is primarily representative of that table.

However, we're not limited to just getting a character's moves.  Consumers can get move data of a specific name as well.  For example:

`/api/moves/byname?name=Jab%201 //gets back all moves named 'Jab 1'`

Now all of the Jab 1 frame data stored can be checked out at once.  Names of moves are stored as they appear on the KuroganeHammer website so if you're looking to compare a move, check there to get the name.

Other calls coming soon:

- Get moves by other column values such as Base Damage, Knockback Growth, Angle, move type etc.
- Specify how to sort moves on the server prior to returning them
- Trimmed down calls for lighter-weight querying



