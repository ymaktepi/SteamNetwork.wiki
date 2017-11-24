# Data
## Raw data table format
| Steamid | Displayed Name | List of friends | Games/Playtime map | Game Count | avatar |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 76561198060445909 | NsK // TheGAzou | Gan, jojoLeBarjo | Doom/25h, Portal 2/26h, ... | 79 | [url](https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/66/669154423b2ab7fe872240d53e79ff19b69f3b47_full.jpg)

## User Identification
This use must first provide the url of his steam profile to start the application.  
It can be a completURL or a customURL. Our application will then deduce its steamID.

### Most used Steam profile identification attributes
* Mandatory:
  * **steamID64** 64 bit unique Steam ID.
    * It is part of the full url of a user profile: <http://steamcommunity.com/profiles/76561198060445909>
  * **name** Current player displayed name.
* Optional:
  * **customURL** Url chosen by the user to access their profile page: <http://steamcommunity.com/id/thegazou>
  * **real name** Real name of the player

### Steam information examples
* **Public profiles**
  * Profile 1
    * [SteamIDFinder](https://steamidfinder.com/lookup/thegazou/)
    * [SteamCommunityProfile](http://steamcommunity.com/id/thegazou)
  * Profile 2
    * [SteamIDFinder](https://steamidfinder.com/lookup/76561198001403248/)
    * [SteamCommunityProfile](https://steamcommunity.com/profiles/76561198001403248)
* **Private profile**
  * [SteamIDFinder](https://steamidfinder.com/lookup/Garlegas/)
  * [SteamCommunityProfile](https://steamcommunity.com/id/Garlegas)

# Data Visualization
## Intention
We want to visualize the game that are played by our friends. We also want to visualize which game are played by who.  
It means that our concept must be user centered or game centered.  
  
Furthermore, we also want to be able to visualize who plays a certain game. This means the user should be able to change the source of focus.  
### Filters
The user should be able to alter the visualization through the following filters:
* Friends:
  * Last Log off date is inside a settable period
  * The date when they become friends is inside a settable period
  * The number of games owned is inside a settable range
* Game:
  * Forever playtime is inside a settable range
  * playtime during the last two weeks is inside a settable range
### Interactions
* Mouse over to focus on one user and see its friends and games or focus on a game to see its players.
* Click on a user to get details
* click on a game to get details

# Use Case
## Global overview
We want to have a global overview of the data set to gain an insight about the data set.

![Chord diagram](https://github.com/nichuguen/SteamNetwork/blob/master/Documentation/chord%20diagram.PNG?raw=true)  
[Source](https://bost.ocks.org/mike/uberdata/)  
  
This chord diagram represents the frequency of rides between various neighborhoods in San Francisco. The thickness of links be­tween neighborhoods encodes the relative frequency of rides between two neighborhoods: thicker links represent more frequent rides.

### Adaptation for our application:
* The thickness of links be­tween users and games encodes the absolute playtime for a game. The thicker links represent more playtime. The thickness of links be­tween users is a constant value
Links are colored blue when it is a link between users and in orange when it is between users and games
* Links are not directed
* Blue nodes represent users. Orange nodes represent games
* We want to clearly separate users side from games side with a blank space

### Critics
* **Positive**:
  * We can see everything on one screen
  * It is simple to interact
* **Negative**:
  * There is no link between games
  * The sickness of the links between users and between users and games is different
  * Nodes encodes two different data which may be hard to distinguish
  * The avatar is not displayed

## Most Played game in game time
We want to find the most played game among our friends relative to the game play time.
The visualization of the data can be done with a bar graph. The abscise represents the games while the y-axis represents the hours played.

## Most Played game ordered by number of player
We want to find the most played game among our friends.
The visualization of the data can be done with a bar graph. The abscise represents the games while the y-axis represents the number of people playing the game.

