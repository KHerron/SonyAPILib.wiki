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

**Classes**  
LOG - `Gets or Sets API Logging information. `  
API - `Gets or Sets the API Information.`  
SonyDevice - `Gets or Sets the current Device. `  
mySony - `Gets or Sets ALL UPnP services discovered on the LAN.`  

***

**Constructors**  
Be sure to add a reference to the SonyAPILib.dll, and then add `using SonyAPILib;` to your applications program.cs file.  
Then create a new instance of the API Library.  
For Example:  
`SonyAPI_Lib mySonyLib = new SonyAPI_Lib();`  
  
### LOG Object  
The SonyAPI_Lib has it's own basic logging system.  
This can be implemented in to your own program by setting the LOG object properties.  
The **SonyAPI_Lib.LOG** object contains 4 properties.  
These are:  
**enableLogging** - Set to True or False to turn Logging On or Off.  
For Example:  
`mySonyLib.LOG.enableLogging = true`. (Default is set to FALSE).  

**enableLogginglev** - Set the level of logging. "Basic" only logs minimal information where "All" logs all information.  
For Example:  
`mySonyLib.LOG.enableLogginglev = "All"`. (Default is set to "Basic").  

**loggingPath** - Sets the location to save the Logging file.  
For Example:  
`mySonyLib.LOG.loggingPath = "c:\tempfolder"` (Default is set to "C:\ProgramData\Sony").  

**loggingName** - Sets the Log File Name to Use.  
For Example:  
`mySonyLib.LOG.loggingName = "MySonyLoggingFile.txt"` (Default is set to "SonyAPILib_LOG.txt").  
 
***
### API Object  
This object does not contain any properties and only has 1 method, the sonyDiscover(null) method.  
This method is only used to send a UPnP broadcast across the LAN to locate any devices that are loaded with the Sony UPnP IRCC service. This object will be used in conjuction with the SonyDevice object as it will return a list of SonyDevice objects that were discovered during the process.  
Use "null" as the param, for default IRCC service.  **NOTE:** If another service is used other than "null", this API may not function properly!
For Example:  
`List<SonyAPI_Lib.SonyDevice> fDev = mySonyLib.API.sonyDiscover(null)` will return a list of all SonyDevice's found on the LAN.  
