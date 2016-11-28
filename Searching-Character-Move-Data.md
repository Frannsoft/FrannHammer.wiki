### Searching Moves

Character moves data can be searched and retrieved based on specific criteria that a move meets.  For example, if looking for all moves that have a `BaseDamage` of `10` the necessary request would
look like this:

`/api/moves/search //optional fields parameter can go here as well.  Otherwise all default moves response body details will be returned.`

With the following request headers:

`Content-Type: application/json`

And the following request body:

    {
         "baseDamage": {
         "startValue": 10,
         "rangeConstraint": 0 //0 is EqualTo.
         }
    }


##### [Range Constraint Option Details](https://github.com/Frannsoft/FrannHammer/blob/develop/FrannHammer.Models/RangeConstraint.cs) option details wiki page


This request will bring back all of the `/moves` that have a `BaseDamage` attribute equal to 10.  It will bring back the whole `move` entry and not just the `BaseDamage` by default.  If interested 
in getting back a subset of the found `move` entries check out this [wiki entry](https://github.com/Frannsoft/FrannHammer/wiki/Custom-tailored-response-body)

***

Move searches can have multiple constraints.  Another, more complex example request body would be the following:

**NOTE: The "//" followed by the name of the range constraint is only used to help show which range constraint is being used.  It is not necessary in actual searches.**

    {
      "hitboxActiveLength": {
        "startValue": 1,
        "rangeConstraint": 1 //greater than
      },
      "hitboxStartupFrame": {
        "startValue": 3,
        "rangeConstraint": 3 //greater than or equal to
      },
      "hitboxActiveOnFrame": {
        "startValue": 2,
        "rangeConstraint": 1 //greater than
      },
      "firstActionableFrame": {
        "startValue": 10,
        "rangeConstraint": 5, //in between
        "endValue": 40
      },
      "autoCancel": {
        "startValue": 5,
        "rangeConstraint": 3 //greater than or equal to
      },
      "baseDamage": {
        "startValue": 1,
        "rangeConstraint": 4 //less than or equal to
      },
      "angle": {
        "startValue": 10,
        "rangeConstraint": 1 //greater than
      },
      "baseKnockback": {
        "startValue": 50,
        "rangeConstraint": 1  //greater than
      },
      "knockbackGrowth": {
        "startValue": 5,
        "rangeConstraint": 4 //less than or equal to
      }
    }

One important item to remember is `EndValue` is only utilized for a `rangeConstraint` of `InBetween`.  If you specify it with other types of `rangeConstraint`s the `EndValue` will not be used in the 
search.

Additionally, you can search by move `Name` and `CharacterName`.  This has a slightly different structure in the request body, but can still be included with other criteria like above:

    {
    	"name": "smash",
    	"characterName": "greninja"
    }

The above will bring back all moves that contain the name `smash` for only `greninja`.  Remember, you can filter further by including more `move` attributes.