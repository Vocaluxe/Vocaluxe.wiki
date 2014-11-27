#Using PlayerCommunication for bidirectional server communication 
**The whole PlayerCommunication was/is just a test and many cases are untested!!!**
**Handle with care ;-)**

Here you can find my branch:
[PlayerCommunication  code + demo in current song screen](https://github.com/lukeIam/Vocaluxe/tree/newPlayerComCurrentSongDemo)

##Server part
1. Create a new entry in `EPlayerComunicationType` for your service.
2. Check if there is suitable wrapper class for your kind of data. If not create a new class which derivates from `CPlayerComunicationData`. Check `CPlayerComunicationDataSubscription` for an example.
3. Sending a message to
 * a single player, use:
 ```
CPlayerCommunication.AddNewPlayerMessage(int tagertPlayerId, EPlayerComunicationType type, ISerializable data)
```
  * to all players who have subscripted to your service/`EPlayerComunicationType`, use:
  ```
CPlayerCommunication.AddNewPlayerMessage(EPlayerComunicationType type, ISerializable data)
```
4. Receive data from users
 * A new datatype has to registered with:
  ```
public static void SetDataType(EPlayerComunicationType type, Type dataType)
```
 * Register your handler with
 ```
AddIncommingHandler(EPlayerComunicationType type, IncommingMessageDelegate handler)
```
See `CPlayerCommunication.init` for an example.

##Client part
1. Get sure that you check for new messages frequently:

 ```
[http/https]://[ServerUrl]:[ServerPort]/playerComunication
POST your outgoing data as JSON stringified array of `datapackets`
```
2. Format of a `datapacket` see `SPlayerComunicationFrame`:

 ```
{
    "ProfileId": [ownProfileId],
    "ValidTill": [Date],
    "Type": [EPlayerComunicationType],
    "Data": [Your !!JSON stringified!! data]
}
```

##Remote app part (most client work is already done here)
1. Be sure `PlayerComunication.EPlayerComunicationType` has the same values as in `EPlayerComunicationType.cs`
2. Subscribe to an dataType/service with:

 ```
var subscriptionId = playerComunication.subscribe(function(dataPacket){ //Do something });
// subscriptionId is now something like "2ff16f3e-f4e2-4d00-a95b-723c53ddfef7"
```
3. Change the pull interval
The default interval is 5000ms, but you can decrease it (temporarily) down to 50ms if you need.
 ```
playerComunication.requestIntervall(newIntervall);
```
 And remove it again:
 ```
playerComunication.removeIntervall(oldIntervall);
```

4. Unsubscribe

 ```
subscriptionId = playerComunication.subscribe(subscriptionId);
// subscriptionId is now ""
```