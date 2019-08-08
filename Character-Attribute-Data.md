Remember, the [Live Docs](https://api.kuroganehammer.com/swagger/index.html) will help you see this in action.

Character attribute data is returned as part of `/characterattributes` requests.

An example would be: `api/characters/name/bowser/characterattributes`. This returns a collection of Bowser's character attribute data. This can include, Weight, Gravity, Fall Speed, Run Speed, etc.

Here's an excerpt:

```
{
    "InstanceId": "5c2a14854696596e10861d23",
    "Name": "FallSpeed",
    "OwnerId": 2,
    "Owner": "Bowser",
    "Values": [
      {
        "Value": "1.39",
        "Owner": "Bowser",
        "OwnerId": 2,
        "Name": "MAX FALL SPEED"
      },
      {
        "Value": "2.224",
        "Owner": "Bowser",
        "OwnerId": 2,
        "Name": "FAST FALL SPEED"
      },
      {
        "Value": "60%",
        "Owner": "Bowser",
        "OwnerId": 2,
        "Name": "SPEED INCREASE"
      }
    ],
..rest of attribute data
```
