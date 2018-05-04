# Using features of the Vocaluxe server
The server delivers data in [JSON format](http://en.wikipedia.org/wiki/JavaScript_Object_Notation) and receives data as request parameters or as `JSON` frame via `POST` (depends on the method).
You can access the server with any application not only with the `Vocaluxe Remote Apps`.

## Activate the server
* Open the `Config.xml` file next to the `Vocaluxe.exe`
* Search for the `ServerActive` setting and change it to `TR_CONFIG_ON`

 ```xml
<!--Server On/Off: TR_CONFIG_OFF, TR_CONFIG_ON-->
<ServerActive>TR_CONFIG_ON</ServerActive>
```

## Login
To login and obtain a `session key` send the fowling request and the server will respond with a valid `session key`:
```
[http/https]://[ServerUrl]:[ServerPort]/login?username=[username]&password=[password]
```
<!---NOT IMPLEMENTED
## Keeping the session open
After amount of time without any request the server will close your session and will invalidate your `session key`. If you wand to keep the session active without other queries, you may want to request your `ownProfileId` (it's a small request):
```
[http/https]://[ServerUrl]:[ServerPort]/getOwnProfileId
```
-->
## Get/Send Data
Now you can access the feature provided by the server as long as you include the `session key` in the `session` field in your requests header:
```
[http/https]://[ServerUrl]:[ServerPort]/[featureUri]
```
You can find all valid featureUris in the `UriTemplate-Attribute` of the methodes in [ICWebservice.cs](https://github.com/Vocaluxe/Vocaluxe/blob/develop/ServerLib/ICWebservice.cs).


List of some (not all) featureUris
* `/getOwnProfileId` (returns the id of the own user)
* `/getCurrentSongId` (returns the id of the current song)
* `/getSong?songId=[songId]` (returns information about a song)
* `/getPlaylist?id=[playlistId]` (returns information about a playlist)
* `/addSongToPlaylist?songId=[songId]&playlistId=[playlistId]&duplicates=[allowDuplicates]` (Adds a song to a playlist)

### Playing around
To easily test a request or just to try out the server's capabilities you can just type your request in address bar of a browser:

[http://127.0.0.1:3000/getCurrentSongId](http://127.0.0.1:3000/getCurrentSongId)

Or if you like more comfort use a rest client like the [Advanced REST client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo)


Example request:
![getcurrentsongid](https://cloud.githubusercontent.com/assets/5115160/5222192/d3e38ef6-768e-11e4-9c85-d40ec30c22b1.png)
![getsong](https://cloud.githubusercontent.com/assets/5115160/5222191/d3e1ebd2-768e-11e4-98f4-d13aa6a038d7.png)

## User Roles and Rights
The server uses a small role based right system.
All roles are additive, so they can be combined freely.
The roles are (see [EUserRoles.cs](https://github.com/Vocaluxe/Vocaluxe/blob/develop/ServerLib/UserRoles.cs)):
* TR_USERROLE_GUEST
* TR_USERROLE_NORMAL
* TR_USERROLE_ADMIN
* TR_USERROLE_KEYBOARDUSER
* TR_USERROLE_ADDSONGSUSER
* TR_USERROLE_PLAYLISTEDITOR
* TR_USERROLE_PROFILEEDITOR

`TR_USERROLE_GUEST`, `TR_USERROLE_NORMAL` and `TR_USERROLE_ADMIN` can be set with the Voclauxe application.
All other roles can be set by an user with the role `TR_USERROLE_ADMIN` using:
```
[http/https]://[ServerUrl]:[ServerPort]/setUserRole?profileId=[profileId]&userRole=[userRole]
```
(Automatically removes all other roles from the user)

## Limitation 
One user can only have one session at the same time.
When a new session is created the old session is invalidated.