##  Part1 Question: Video Search(using YouTube API)1.
 Create an application which will display the desired videos based on the keywords entered by the user in the search tab (Hint: You tube API)
## Youtube
Home page of Youtube search. If user clicks "Search" with keyword, it will show the most popular video according to YouTube to users:
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Youtube%20Search/home.PNG?raw=true)
I used http services in AngularJS to perform YouTube API call then use loop the result around with data-np-repeat. Each iteration of the loop will insert a iframe tag:
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Youtube%20Search/youtube%20search%20keyword.PNG?raw=true)
<br>
Youtube top 5 results<br>
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Youtube%20Search/top%205%20outputs.PNG?raw=true)
<br>
Youtube Api Key
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Youtube%20Search/youtube%20api%20key.PNG?raw=true)

## Part2: Develop a Tic-Tac-Toe game with Angular JS <br>
1. Define an empty board (3*3) [It can be any m*m, but minimum 3*3]<br>
2. Create 2 players [It can be any no of players but minimum 2]<br>
3. Create recursive method to fill the blocks until any of the players wins the game <br>
## Tic-Tac-Toe 
Home page for tic tac toe.Click on the game,Players will switch turn between users and marks the cell on the game. Click on the "New Game" will clear the game and restart the game.
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Tic%20Tac%20Toe/home.PNG?raw=true)
Player O's turn after player X ,where O won the game
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Tic%20Tac%20Toe/output%20o%20won.PNG?raw=true)
Player X's turn  ,where X won the game
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Tic%20Tac%20Toe/output%20x%20won.PNG?raw=true)
Tie game between X and O
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Tic%20Tac%20Toe/output%20tie%20game.PNG?raw=true)
Code game logic
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Tic%20Tac%20Toe/javascript%20logic.PNG?raw=true)

## Part3: Friends Family
1.Get the twitter friends list using twitter API (https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/overview) and visualize them through D3.JS <br>
## Twitter Friends list 
I created my own REST endpoint via Node.js (express framework) and twitter library (an asynchronous client library for Twitter REST API). After user entered a Twitter screen name, it will create an REST API endpoint which contains the data it gets from Twitter API. Home page is displayed below
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Twitter%20Friends/home.PNG?raw=true)
Output search keyword
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Twitter%20Friends/search%20keyword.PNG?raw=true)
Output of the keyword in the form of d3 visualization
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Twitter%20Friends/output%20d3.PNG?raw=true)
Twitter api key
![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%202/Documentation/Twitter%20Friends/twitter%20api%20key.PNG?raw=true)


