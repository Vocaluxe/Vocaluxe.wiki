#Using services of the Vocaluxe server
The server delivers data in [JSON format](http://en.wikipedia.org/wiki/JavaScript_Object_Notation) and receives data as request parameters or as `JSON` frame via `POST` (depends on the method).
You can access the server with any application not only with the `Vocaluxe Remote Apps`.

##Login
To login and obtain a `session key` send the fowling request and the server will respond with a valid `session key`:
```
[http/https]://[ServerUrl]:[ServerPort]/login?username=[username]&password=[password]
```
<!---NOT IMPLEMENTED
##Keeping the session open
After amount of time without any request the server will close your session and will invalidate your `session key`. If you wand to keep the session active without other queries, you may want to request your `ownProfileId` (it's a small request):
```
[http/https]://[ServerUrl]:[ServerPort]/getOwnProfileId
```
-->
##Get/Send Data
Now you can access the services provided by the server as long as you include the `session key` in the `session` field in your requests header:
```
[http/https]://[ServerUrl]:[ServerPort]/[serviceUri]
```
You can find all valid serviceUris in the `UriTemplate-Attribute` of the methodes in [ICWebservice.cs](https://github.com/Vocaluxe/Vocaluxe/blob/develop/ServerLib/ICWebservice.cs).

List of some (not all) serviceUris
* `/getOwnProfileId` (returns the id of the own user)
* `/getCurrentSongId` (returns the id of the current song)
* `/getSong?songId=[songId]` (returns information about a song)
* `/getPlaylist?id=[playlistId]` (returns information about a playlist)
* `/addSongToPlaylist?songId=[songId]&playlistId=[playlistId]&duplicates=[allowDuplicates]` (Adds a song to a playlist)

##User Roles and Rights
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

##Limitation 
One user can only have one session at the same time.
When a new session is created the old session is invalidated.