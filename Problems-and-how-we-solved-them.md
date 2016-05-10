### How to store the Comp/Lanes/Filters relationship

We had to decide whether we wanted to store the relationship from the "Comp" model to its Lanes on the Comp object (a list of Lane IDs) or on the Lane object (each lane has a Comp ID). We took a moment and brainstormed the possible use cases for accessing the Lane objects. We decided to store the comp ID on the Lane objects. Our reasoning was that the slow operation was getting the full comp object - constructing a comp with lanes and filters from the ground up to send to the frontend. However, we realized that after the initial time cost of constructing the full comp, further access to the lanes and filters would be done with sockets. Storing the id of its parent on the child made adding and deleting those children documents simpler and faster to do. This model slowed down the initial pull of the full comp, but kept the live updates lean, so we went with that, and were happy with the results.

### Unique subdomains for each team

This feature causes us some interesting challenges. Despite the challenges, we agreed that the personal touch the subdomain added was worth writing a bit of hacky code.

 We are handling the routing for this entirely on the frontend. In our routes.js file, we have a listener for the ui-router $stateChangeStart event that grabs the subdomain from the url and determines if you are trying to view the team-specific version of the site, or the generic, non-team version of the site. We then redirect you if you're trying to go to the wrong state.

One interesting case is when a user types in a subdomain name that doesn't actually exist. To handle that event, we have a state that does not have the "base" nor "team" state as its' parent. This is called "notfound". (yes, i didn't camelcase it. I'm not sure why, but I at least kept it consistent as in the url, which is "/notfound", the controller module, which is "NotfoundController", and the controller itself, which is notfoundController, not to mention the filename, "notfound-controller.js" and the template filename, "notfound.html". Making notfound one word is probably the most ridiculous thing I've done, and I could easily rename it, but I am just so painfully lazy that I just kept rolling with it, even as I was coding it for the first time)

Anyways, that case caught me off guard because I originally had it under the "team" state (team.notfound), but that was being caught by our $stateChangeStart watcher and caused some interesting errors.



Something else the subdomain gives us is a restriction on the team names themselves - you cant have teamnames that are the same but with different casing. When you type your subdomain into your browser and hit enter, it lowercases the name - it doesn't preserve your casing. This is not a problem per se, although we do need to validate this when creating teams.
This led to us adding a field to our database model called "nameLower" - the reason being that querying by a case-insensitive regex is apparently slow. We made the decision that the extra space used by the new field was preferable to increasing the time of the query. Querying for teamnames is something we will need to do very frequently, so it is worth the extra space cost to hold a lowercase version of the name.

### Static Data Versioning

The static api data changes very infrequently (hence the word "static"). To save time, we have a collection in our database of versions, where we map versions to a data type. When we first get static data from an endpoint, we save the version number in a new entry in our Version collection. Then, when we grab the static data again, we check our version number before committing anything to the database. If we already have the same version number, we don't bother updating our data