Remember, the [Live Docs](http://api.kuroganehammer.com/swagger/ui/index#/) will help you see this in action.

Movement data largely consists of that first table you see near the top of a character page on the KuroganeHammer website.  This involves data such as Gravity, Fall Speed, Tether, Crawl, Max Jumps, etc.  

This data can be retrieved for a specific character like so:

`/api/characters/{id}/movements`

Additionally, movement data can be compared without being attached to a character-based request.  This means a call like the following will bring back all the movement data of a specific name:

`/api/movements/byname?name=run%20speed` - //brings back the run speeds of all characters

Other queries revolving around movement data are being worked on and hopefully coming soon.  This includes

- Sorting and Organizing data server-side
- Get back movements of a specific type based on Id
- Get back movements of a specific type based on a certain threshold (e.g., Only get Gravity > x movements)
- Light-weight responses that include only the Id and perhaps the Value