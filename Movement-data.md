Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.

Movement data is returned as part of `/movement` requests.

An example would be: `api/characters/name/bowser/movement`. This returns a collection of Bowser's movement data. This can include Weight, Max Jumps, Ability to tether, Wall Jumps, Wall Cling, etc.

Here's an excerpt: 
```
 {
    "InstanceId": "5c2a14854696596e10861cdc",
    "Name": "Max Jumps",
    "OwnerId": 2,
    "Owner": "Bowser",
    "Value": "2",
    "Links": [
      {
        "Rel": "self",
        "Href": "http://beta-api-kuroganehammer.azurewebsites.net/api/movements/5c2a14854696596e10861cdc"
      },
      {
        "Rel": "character",
        "Href": "http://beta-api-kuroganehammer.azurewebsites.net/api/characters/name/Bowser"
      }
    ]
  },

...rest of movement data
```