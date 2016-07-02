### Move Data

Remember, the [Live Docs](http://api.kuroganehammer.com/swagger/ui/index#/) will help you see this in action.

Getting the move data for a specific character is a fairly common request.  To do so you'll need a to make a call like this:

`/api/characters/{id}/moves - //Gets back all the move data for this specific character`

Think of the largest table on a character page on the KuroganeHammer web site.  This data is primarily representative of that table.

However, we're not limited to just getting a character's moves.  Consumers can get move data of a specific name as well.  For example:

`/api/moves/byname?name=Jab%201 - //gets back all moves named 'Jab 1'.`

Now all of the Jab 1 frame data stored can be checked out at once.  Names of moves are stored as they appear on the KuroganeHammer website so if you're looking to compare a move, check there to get the name.

Other calls coming soon:

- Get moves by other column values such as Base Damage, Knockback Growth, Angle, move type etc.
- Specify how to sort moves on the server prior to returning them
- Trimmed down calls for lighter-weight querying



