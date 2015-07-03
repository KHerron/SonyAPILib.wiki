## SonyAPI_Lib Class
requires .NET Framework 4.0  

**This is the Main class of the API.** 

***

### **References Required**   
NewtonSoft.Json.dll
***

### **Syntax**  
`public SonyAPI_Lib()`  

***

### **Partial Classes**  
[[Locate|.Locate Class]] - `Locator Class used for Device Discovery, Loading and Saving.`  
[[LOG|.LOG Class]] - `Log Class used for API Logging information. `  
[[SonyDevice|.SonyDevice Class]] - `Sony Device Class used for API Logging information. `  
[[IRCC|.IRCC Class]] - `IRCC Service Class used to execute and read IRCC actions and Properties. `  
[[RenderingControl|.Rendering Control Class]] - `Rendering Control Service Class used to execute and read Rendering Control actions and Properties. `  
[[ConnectionManager|.ConnectionManger Class]] - `Connection Manager Service Class used to execute and read Connection Manager actions and Properties. `  
[[AVTransport|.AVTransport Class]] - `AVTransport Service Class used to execute and read AVTransport actions and Properties. `  
[[Party|.Party Class]] - `Party Service Class used to execute and read Party actions and Properties. `  
[[ContentDirectory|.ContentDirectory Class]] - `Content Directory Service Class used to execute and read Content Directory actions and Properties. `  
***

### **Constructors**  
Be sure to add a reference to the SonyAPILib.dll, and then add `using SonyAPILib;` to your applications program.cs file.  

Then create a new instance of the API Library like this:    
`SonyAPI_Lib mySonyLib = new SonyAPI_Lib();`  

Access partial classes, like this:  
`mySonyLib.LOG.enableLogging = true;`  
`List<string> fdev = mySonyLib.locate.locateDevices();`  
`SonyAPI_Lib.SonyDevice myDevice = new SonyDevice();`  
`myDevice.buildFromDocumnet(new URI(fdev.[0].value.toString()));`  
`mySonyLib.ircc1.XSendIRCC(myDevice, "AABBCCDDEEFFGG==");`  