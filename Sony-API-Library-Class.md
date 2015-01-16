## SonyAPI_Lib Class
requires .NET Framework 4.0  

This is the Main class of the API.  

***

**References Required**  
`SonyAPILib.dll`  

***

**Syntax**  
`public class SonyAPI_Lib()`  

***

**Partial Classes**  
[[LOG|.LOG Class]] - `Log Class used for API Logging information. `  
API - `API Class used for Device Discovery.`  
SonyDevice - `Sony Device Class contains all properties and methods associated with the device. `  
mySony - `Class that contains ALL UPnP services discovered on the LAN.`  

***

**Constructors**  
Be sure to add a reference to the SonyAPILib.dll, and then add `using SonyAPILib;` to your applications program.cs file.  
Then create a new instance of the API Library.  
For Example:  
`SonyAPI_Lib mySonyLib = new SonyAPI_Lib();`  
  
 
***
### API Object  
This object does not contain any properties and only has 1 method, the sonyDiscover(null) method.  
This method is only used to send a UPnP broadcast across the LAN to locate any devices that are loaded with the Sony UPnP IRCC service. This object will be used in conjuction with the SonyDevice object as it will return a list of SonyDevice objects that were discovered during the process.  
Use "null" as the param, for default IRCC service.  **NOTE:** If another service is used other than "null", this API may not function properly!
For Example:  
`List<SonyAPI_Lib.SonyDevice> fDev = mySonyLib.API.sonyDiscover(null)` will return a list of all SonyDevice's found on the LAN.  
