**Heroku URL:**
https://codeleague-prototype.herokuapp.com/

Fantasy Premier League is a soccer team management game heavily relying on data. The API we use has several endpoints based on the API URL, and the endpoint path we mainly use is “bootstrap-static/” https://fantasy.premierleague.com/api/bootstrap-static/ 

In this endpoint, we can visit most general information about soccer teams and soccer players, and this is the primary endpoint we use for the project. Under this endpoint path, four sections are mainly what we need to concentrate on: 
1. events: This game has a statistic based on Gameweek. So, the section stores basic information for each Gameweek including average score, highest score, top scoring player, etc. This section has a primary key of “id”. 
1. elements: This game is about the team management, and players in each team are the core elements for the API. This section stores all players’ information including personal information, team information, points, status, value, match statistics, etc. 
Our prototype will use **players’ names** in this section as **the search criteria**. After entering when the input form is empty, all players will appear as the search result. But when a player’s name get input, no matter it’s first, second or full name, **the summary result** will be narrowed down to show only **names containing the input search criteria**. After clicking a name, three **detail results** will appear below the name: **cost, rank, and the number of yellow cards**.
1. teams: This section stores teams’ information including team names and strength statistics. The primary key “id” can be relational with the “team” variable in the “elements” section.
1. element-type: This section stores the information of 4 positions whose id is the primary relational with “element-type” in the “elements” section. 

Besides the above, the API has one more endpoint “fixtures/” storing each match’s information containing home team, away team, statistics, etc. 

This API has been structured as a relational database whose data can be fetched directly into our data model. Besides that, we’ll create three more schemas for a MySQL database containing foreign keys linking to the data from API. This database will store user information and team information which is managed by users. Our back-end server will manipulate the both to communicate with the client side. The below is the ERD showing how we handle the API and MySQL database. In this ERD, we basically only list primary keys and foreign keys showing the relationship between schemas. Most detail attributes are hidden with a "other fields". Moreover, more schemas about users will be added in the MySQL database later. 

![](https://github.com/paqc5/wbdv-sp21-codeleague-prototype/blob/master/Database%20ER%20diagram.jpeg)