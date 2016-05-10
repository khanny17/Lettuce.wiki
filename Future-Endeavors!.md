### Live Chat System

A simple chat for everyone on a specific league page. Thinking it could be two chats one for authenticated users of a team page and one for random people just checking the team page out. Also, long term we want to investigate using webRTC for voice chatting on a team page. Once someone logs into the page it sends them into a voice chat room to communicate with their fellow summoners. We looked into this technology and it actually looks decently easy to use. We wanted to implement it for this version, but external engagements forced us to cut this feature.

### More Backend Authentication

There are several places where we only used front end authentication for certain functionality. For example, we need to add backend authentication for the socket updates. If someone was to right click on the page and delete the disabled attribute on a filter input, they could change the filter without being logged in. We realized this was an issue, but didn't have time to look into how to implement authentication on sockets while still keeping the speed of the sockets up.
There are some other validation checks that need to be verified on the backend as well. Given more time, we would go back and make sure everything is completely validated on both ends.

### Updated Styling 

There are places around the site where we could improve the styles, make it cleaner and look smoother. 

### Team Page Admin

One of the things we really wanted to add in but didn't have time for it was a concept of a team page admin. This user would serve as the creator and manager of a specific team page. When the team page is created the user who created it would get an access code and then would then share the link and the access code to all members who are part of the team/club and then only them (using the access code) will be able to create an account on that team page to assure that random people couldn't mess with comps created.



