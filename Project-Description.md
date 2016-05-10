Our project is a new application which aims to be a central hub where players and their friends can communicate about their games together. In the future, we want to be able to help players plan before a game, communicate during a game, and review after the game. 

The application works similar to Slack, in that users create a Team page, creating a team name and tag, and are given a unique url that links them to their own personal version of the site. Once they go to their own version of the site, they can create a user on their site, and link their summoner name. After logging in with a new user, they can access the functionality of the site.

For this competition, we built one main applet that the team can use - the Comp Builder. The comp builder provides a way for players to plan out which champions they want to play either before a game or while in champ select. Our envisioned use case is that the 5 players log into league and our site, and open the same “Comp”. There, they can input their summoner name into one of the 5 “Lane” columns that are there to get a list sorted by their most mastered champions. Each user can then filter the list of champions through various filters (currently, there are two: filter by Role, and “Ban” a champion). Once they’ve added the appropriate filters, they can click on a champion to indicate to the team that they intend to play them.

All of the filtering and sorting and selection happens in real time for all connected clients using websockets. So while the users are in queue for a match, they can be talking on skype/curse/etc and updating the builder and seeing each others updates real time. 

Users who are not authenticated are still allowed to view the individual team site - albeit, with limited functionality. This is intended to allow other people who are maybe interested in the team, but not part of the team, to see what is going on.

Outside of the builder, we have a home page for the team that shows some short statistics for each summoner who is registered on that page.
