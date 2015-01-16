## SonyAPI_Lib Class
requires .NET Framework 4.0  

This is the Main class of the API.  

***

### **References Required**  
`SonyAPILib.dll`  

***

### **Syntax**  
`public class SonyAPI_Lib()`  

***

### **Partial Classes**  
[[LOG|.LOG Class]] - `Log Class used for API Logging information. `  
[[API|.API Class]] - `API Class used for Device Discovery.`  
SonyDevice - `Sony Device Class contains all properties and methods associated with the device. `  
mySony - `Class that contains ALL UPnP services discovered on the LAN.`  

***

### **Constructors**  
Be sure to add a reference to the SonyAPILib.dll, and then add `using SonyAPILib;` to your applications program.cs file.  
Then create a new instance of the API Library.  
For Example:  
`SonyAPI_Lib mySonyLib = new SonyAPI_Lib();`  
  