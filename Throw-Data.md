Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.

Throw data is part of `/moves` request data, but can be requested separate with `/throws` requests.

An example would be `api/characters/name/bowser/throws`. This returns a collection of all the throw moves for Bowser.

Here's an excerpt:

```
  {
    "InstanceId": "5c2a14854696596e10861d1b",
    "Name": "Fthrow",
    "OwnerId": 2,
    "Owner": "Bowser",
    "HitboxActive": null,
    "FirstActionableFrame": null,
    "BaseDamage": "12",
    "Angle": "45",
    "BaseKnockBackSetKnockback": "60",
    "LandingLag": null,
    "AutoCancel": null,
    "KnockbackGrowth": "66",
    "MoveType": "throw",
    "IsWeightDependent": true,
...rest of throws
```