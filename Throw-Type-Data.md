**[Throw type data is now obsolete with the current version of the API.  This page will be removed soon.]**

Remember, the [Live Docs](http://beta-api-kuroganehammer.azurewebsites.net/swagger/ui/index) will help you see this in action.

Throw Type data is used to determine the specific type of Throw data.  The current types are:

- Forward
- Backward
- Up
- Down

[api/throwtypes](http://api.kuroganehammer.com/api/ThrowTypes) //shows the Ids of each Throw Type.

ThrowTypes are assigned on each Throw so if you want to filter out specific types of throws you can filter on Throw Type.

##### Throw Type data model overview

- **id** - The Id of the Throw Type as it exists in the database
- **name** - The name of the Throw Type