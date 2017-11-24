# List of useful methods
Theses methods are extracted from the [official documentation](https://developer.valvesoftware.com/wiki/Steam_Web_API#GetFriendList_.28v0001.29).  
Some arguments or outputs have been omitted for the sake of simplicity.

* **GetFriendList**(steamid, relationship, format)
  * **Arguments**
    * **steamid**
      * 64 bit Steam ID to return friend list for.
    * **relationship**
      * Relationship filter. Possibles values: all, friend.
    * **format**
      * Output format. json (default), xml or vdf.
  * **Result data**
    * **Array of friends** containing: 
      * **steamid** of the friend
    * **relationship**: 
      * Relationship qualifier 
    * **friend_since** containing: 
      * Unix timestamp of the time when the relationship was created. 
* **GetOwnedGames**(steamid, format, appids_filter)
  * **Arguments**
    * **steamid**
      * The SteamID of the account.
    * **format**
      * Output format. json (default), xml or vdf.
    * **appids_filter**
      * we can optionally filter the list to a set of appids.
  * **Result data**
    * **game_count** 
      * the total number of games the user owns
    * A **games** array with the following contents
      * **appid** Unique identifier for the game
      * **name** The name of the game
      * **playtime_2weeks** The total number of minutes played in the last 2 weeks
      * **playtime_forever** The total number of minutes played "on record", since Steam began tracking total playtime in early 2009.
* **GetPlayerSummaries**(steamid, format)
  * **Arguments**
    * **steamid**
      * The SteamID of the account.
    * **format**
      * Output format. json (default), xml or vdf.
  * **Result data**  
Some data associated with a Steam account may be hidden if the user has their profile visibility set to "Friends Only" or "Private". In that case, only public data will be returned. 
  * **Public data**
    * **steamid** 
      * the total number of games the user owns
    * **personaname** 
      * The player's persona name (display name)
    * **avatar** 
      * The full URL of the player's 32x32px avatar. If the user hasn't configured an avatar, this will be the default ? avatar.
    * **lastlogoff** 
      * The last time the user was online, in unix time.
* WebAPI/**ResolveVanityURL**(key, vanityurl) [\[source\]](https://wiki.teamfortress.com/wiki/WebAPI/ResolveVanityURL)
  * **Arguments**
    * **key** Your Steam API Key.
    * **vanityurl** The user's vanity URL that you would like to retrieve a steam ID for, e.g. <http://steamcommunity.com/id/gabelogannewell> would use "gabelogannewell"
  * **Result data**  
    * **steamid** The 64 bit Steam ID the vanity URL resolves to. Not returned on resolution failures.

# Implemented Routes

## `/api/allinfos/<name>`

Returns all infos linked to the user whose name is passed as parameter.

### Parameters
- `name` is either the 64-bits integer steam id or the name present in the user's profile custom-url 

### Return value
A json object having the following properties:
- `status`: string
  - `ok`: everything went as expected.
  - `error`: an error occured. 
- `error_message`: string
  - Contains an error message
- `user`: An User object
- `friends`: A list of User objects
- `games`: A list of Game objects

# Objects
## User
Object describing an user.
### Properties
- `steam_id`: integer
- `persona_name`: string, the user's dispay name
- `profile_url`: string
- `avatar`: string, url of the user's 184x184px profile picture
- `persona_state`: integer, The user's current status.
  - 0 - Offline
  - 1 - Online 
  - 2 - Busy
  - 3 - Away 
  - 4 - Snooze
  - 5 - looking to trade
  - 6 - looking to play
- `last_logoff`: integer, last time the user was online, in unix time
- `games`: list of simple game objects having the following properties:
  - `app_id`: integer, the id of the game, referring to a game object
  - `playtime_2_weeks`: integer, number of minutes the user played this game in the last two weeks
  - `playtime_total`: integer, number of minutes the user played this game since 2009 (begging of the game time record by steam)
- There are also private data that are not yet used.



## Game
Object describing a game.
### Properties
- `app_id`: integer, id of the game
- `name`: string, name of the game
- `img_icon_url`: url of the game's icon
- `img_logo_url`: url of the game's logo
