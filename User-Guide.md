# Welcome to the Euro Championship app
_This application is developed for Mobile Applications Development module in ATU Galway 2021-22_


This is an app that will display the leaderboard and the fixtures (games) that happened in the latest 2020 season of Euro Championship. This makes use of the sports API as well as geolocation plugin for displaying the local team.

# Home Page
![Home Page of the app](https://i.imgur.com/uUqu7HT.png)

The home page consists of three main sections:
* Latest Match = the latest match that happened from the fixtures.
* Top 5 Teams = the top 5 teams in the Championship (sorted by wins)
* Your local team = the scores of the local team in the user's area (e.g. if the user is in Sweden, the section will display the statistics from person in the country) _This feature is prone to errors, per the CORS policy errors in the project._

# Leaderboard Page
![Leaderboard page of the app](https://i.imgur.com/e6avB7J.png)

This page displays all* of the teams that competed in the Euro Championship, with their logo and basic statistics (plays, wins, draws, loses) as well as an ability to favourite your team by pressing on the heart icon. This team would then show up on the favourites tab, and saved to the local machine.

_*As per mention in the previous section, due to CORS policy errors, not all the teams would be shown_

# Fixtures Page
![Fixtures page of the app](https://i.imgur.com/9P52IRW.png)

This page displays the latest 10 fixtures from the Championship, with the team logo, name from both home and away teams as well as the score of the match itself.

# Favourites Page
![Favourites page of the app](https://i.imgur.com/kLLmlCc.png)

This page displays the same feature as the leaderboard page, but with the teams that the user wanted to save earlier in the leaderboard page. The user can remove the team from this page by pressing the crossed heart icon to remove the team. If there's no teams in the list, nothing, except the headings will be displayed.