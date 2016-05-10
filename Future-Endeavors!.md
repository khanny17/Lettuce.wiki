### Live Chat System

A simple chat for everyone on a specific league page. Thinking it could be two chats one for authenticated users of a team page and one for random people just checking the team page out. Also, long term we want to investigate using webRTC for voice chatting on a team page. Once someone logs into the page it sends them into a voice chat room to communicate with their fellow summoners.

### More Backend Authentication

One thing we realized is that even though we have authentication on the front end. In the backend, we need to fix how it is handled in regards to sockets. So if someone was to right click on the page and delete the disabled field they would be able to send data back to our database and change the comp which is something we want to fix. We realized that we need to work on a way to not only make it secure but also to keep website speeds up so that the site doesn't feel slow when in use.

### Updated Styling 

There are places around the site where we could improve the styles, make it cleaner and look smoother. 

### Team Page Admin

One of the things we really wanted to add in but didn't have time for it was a concept of a team page admin. This user would serve as the creator and manager of a specific team page. When the team page is created the user who created it would get an access code and then would then share the link and the access code to all members who are part of the team/club and then only them (using the access code) will be able to create an account on that team page to assure that random people couldn't mess with comps created.



