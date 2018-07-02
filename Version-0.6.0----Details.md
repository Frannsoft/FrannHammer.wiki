## FrannHammer API version 0.6.0+ - Major Changes

Test out the beta here! [![Swagger Docs](https://img.shields.io/badge/Swagger%20Docs-Live-orange.svg)](http://beta-api-kuroganehammer.azurewebsites.net/swagger/)

**TL;DR**
- Can now get unique properties of a character back (e.g., Cloud's frame data with Limit)
- Support for unique properties includes ability to scrape data outside of KuroganeHammer.com via Pull Requests
- Now using MongoDb instead of Sql Server as a datastore
- Custom response objects via `fields` in request url are deprecated
- Responses now contain Hypermedia links
- Hosted on Azure

Full project details here if you're interested - https://github.com/Frannsoft/FrannHammer/projects/1 

It's been *long* time coming, but v0.6.0 is finally here.  There are a ton of structural changes as well a slew of new features in this release.  The tech stack and infrastructure has changed as well. This release has involved learning several technologies I've wanted to check out for a while and the problems I wanted to address in the API coincided with learning them.

It will still be a bit of time before this is merged into master since the changes are large.

### Unique Character Properties:

Up until this release, the API had no ability to accommodate the unique properties of characters since they are all non-standard formats when compared with the rest of the moves and attributes for characters.  An example of this would be [Cloud's Limit Break info](http://kuroganehammer.com/Smash4/Cloud) (Table labeled 'Limit Break' on Cloud's KH page).

The API can now handle storing this data.  Right now, only Cloud's Limit Break data is stored, but I'll be adding in more of these tables as time goes on.  

This also means data outside of KuroganeHammer.com can be stored and retrieved via the API.  **Pull Requests are welcome!** 

For an example of what this entails take a look at [LimitBreakScraper](https://github.com/Frannsoft/FrannHammer/blob/develop/src/Implementation/FrannHammer.WebScraping/LimitBreakScraper.cs) and [IUniqueDataScraper](https://github.com/Frannsoft/FrannHammer/blob/develop/src/Contracts/FrannHammer.WebScraping.Contracts/UniqueData/IUniqueDataScraper.cs) (C#).  I'll follow up shortly with another post explaining this process in more detail.  Feel free to ping me on twitter (@ FrannDotExe) or email me (address in my profile) in you have questions.

### Official Beta Deployment:

Other major new features with v0.6.0 include an official beta deployment.  I needed to make sure consumers had time to give feedback and adjust to the new responses so a new endpoint exists that will be the beta stream for the API.  Also, with the 0.5.0 release I broke some apps and want to avoid doing that again.  

Current **BETA** endpoint: http://beta-api-kuroganehammer.azurewebsites.net/api   

Yes, that name is hideously long and annoying.  It is also free!

A couple things to note:  This is **not** hosted on the same server as the production build.  I'm currently trying out Azure and if all goes well I will most likely move the production build to Azure as well.  I get a lot more analytics and can respond to feedback much more quickly using Azure over the current host.  Along with that, the current server has had a few issues crop up randomly that cause the API to malfunction (e.g., unplanned restarts with Sql Server not starting post-reboot).

Also, in the beta build the database is now hosted by [mLab](https://mlab.com/).  I've switched from Sql Server and Entity Framework to MongoDb with the C# driver.  Storing data as documents rather than in tables of relational data increase flexibility a ton and was a major factor in enabling support for unique properties on characters.

The `README` file will be updated with info pointing to the beta deployment as well as keeping the existing master deployment people will use most often.

*Keep in mind the beta build is considered unstable, yet will always get the updates as soon as they're completed and ready for testing.*

### Hypermedia Support:
When test driving the beta build you'll notice a new property in response objects named `Links`.  This contains endpoints for additional information around the resource you requested, hopefully making it easier to 'discover' other features as well as maintain them in your app.  For more information on hypermedia APIs and HATEOAS take a look [here](http://restfulapi.net/hateoas/).

Here's an example: http://beta-api-kuroganehammer.azurewebsites.net/api/characters/name/greninja (note: You might need to prettify this to make it a bit more readable)

### Custom Response Objects Support:

You'll probably notice the ability to request specific fields is not present.  I've decided to remove this feature. Custom responses caused problems everywhere outside of the root level of response objects including error handling, response building and caching.  Technology like [GraphQL](http://graphql.org/) will hopefully solve the issue I and others are/were attempting to mitigate with this type of approach anyways.  Even then, it seems controversial as to whether or not this approach scales well.  No point in reinventing the wheel.  If there ends up being incredibly high demand for this I'll reconsider.