#HowTo: Add a new feature to the Vocaluxe server
The Vocaluxe server uses [WCF](http://en.wikipedia.org/wiki/Windows_Communication_Foundation), so you can easly add new features to the server.

**Note:** `WCF` uses the term `service` for a whole instance with a lot of `Contracts`.
Here I will use `feature` for a `contract` of our main `service`.

##Adding a new feature
* Basic data types works fine as parameter or result: `int`, `String`, `ENums`, ... and Arrays of those.

 But if you want to send or receive non-basic datatypes or packed data you have to declare a for it `[DataContract]` first. 
You may put your new struct in `DataStructs.cs`.

 Example:

 ```c#
[DataContract]
    public struct SProfileData
    {
        [DataMember] public CBase64Image Avatar;
        [DataMember] public string PlayerName;
        [DataMember] public int Type;
        [DataMember] public int Difficulty;
        [DataMember] public int ProfileId;
        [DataMember] public bool IsEditable;
        [DataMember] public string Password;
    }
```
 **Note:** We can use `CBase64Image` here because it has also a `DataContract` defined.

* Add your new `feature` to `ICWebservice`:

 ```c#
[OperationContract, WebInvoke(Method = "[GET | POST]",
            ResponseFormat = WebMessageFormat.Json,
            UriTemplate = "/[uriForYourFeature]?[[UriParameterName={FunctionParameterName}][&...]]")]
 [RetrunTypeOfYourFeature] [FeatureHandlerName]([FunctionParameterType FunctionParameterName] [, ...]);
```
 Example:
 
 ```c#
 [OperationContract, WebInvoke(Method = "GET",
            ResponseFormat = WebMessageFormat.Json,
            UriTemplate = "/getProfile?profileId={profileId}")]
 SProfileData GetProfile(int profileId);
```

* Now you have to implement your function in `CWebservice`

* Now every time someone requests your feature uri `WCF` will:
 * validate the request
 * deserializes the data
 * cast the parameters
 * call your function
 * serializes the return value
 * sends it back as response 

##Session functions in Vocaluxe server
When you have to handle a request you may need information about the current user:
* `_GetSession()` gives you the `sessionID` of the current user
* `CSessionControl.GetUserIdFromSession([sessionID])` gets you the UserId of the user with `sessionID`
* `_CheckRight([EUserRights])` gets you whether the current user has the specified right (if not the `response status code` is automatically set to `HttpStatusCode.Forbidden``

If you just want to check if the user session valid you can do:
```c#
Guid sessionKey = _GetSession();
if (sessionKey == Guid.Empty)
{
    if (WebOperationContext.Current != null)
    {
        WebOperationContext.Current.OutgoingResponse.StatusCode = HttpStatusCode.Forbidden;
        WebOperationContext.Current.OutgoingResponse.StatusDescription = "No session";
    }
    return;
}
//Do your work
```

##Accessing data from Vocaluxe
You might noticed that you can not access any of the classes in the `Vocaluxe` project (not `ServerLib`).
This results from the project structure and has nothing to do with the webserver.
(Interfaces and References can not solve the problem in this case, because some of the classes are static)
But there is a workaround (if you find a better solution, please let us know):
* Define a delegate for your function in `DataStructs.cs`. Example:
 
 ```c#
public delegate SProfileData GetProfileDataDelegate(int profileId, bool isReadonly);
```
* Create a property with the type of the new property in `CServer`
 
 ```c#
public static GetProfileDataDelegate GetProfileData { internal get; set; }
```
* Switch to `CVocaluxeServer` and:
  * Create an other function which will do your work in the `Vocaluxe` context

    ```c#
private static SProfileData _GetProfileData(int profileId, bool isReadonly)
        {         
            return /* Get the profile */;
        }
```
  * Set the new property in `CServer` to the new fuction in `CVocaluxeServer.Init()`

    ```c#
CServer.GetProfileData = _GetProfileData;
```

* Finally now you should be able to call your function in `CVocaluxeServer` over the created property in `CProfile`:

    ```c#
var profile = CServer.GetProfileData(profileId, isReadonly);
```