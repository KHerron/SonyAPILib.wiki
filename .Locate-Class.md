Locate Class  

This class contains the methods and Properties used for Locating, Saving and Loading of Devices objects.  

***

### **Syntax**  
`public class SonyAPI_Lib.locate()`  

***
 
### Methods
**locateDevices** - This method is only used to send a UPnP broadcast across the LAN to locate any devices that are loaded with the Sony UPnP IRCC service.  

Syntax: `SonyAPI_Lib.Locate.locateDevices();`  

Returns: A String List of Description Document URL's for each Devices found. 
Example:  
`List<string> fDev = mySonyLib.Locate.locateDevices()`.  
The list `fDev` will return a A list containing the full URL to each device's "Description Document.xml" file 

**DeviceLoad** - This method will load a previously saved API device file to a device object. Populating all information without having to connect to the actual device. This is the preferred method. Must have saved a device object using the "DeviceSave" method.

Syntax: `mySonyLib.Locate.DeviceLoad(Path)`  

Path - A string value containing the FULL path to the device file. (Including File Name)  

Example:  
`myDevice = mySonyLib.Locate.DeviceLoad(@"C:\myDevices\BRAVIA KDL-42W828B.xml");`  

**DeviceSave** - This method will save a device object to an API device file. This is a Serialized xml representation of the actual device object. Use this file to load previously found devices and to increase execution speed of your applications.

Syntax: `mySonyLib.Locate.DeviceSave(Path, Device)`  

Path - A string value containing the FULL path to the device file. (Including File Name)  
Device - A fully populated Device object.

Example:  
`mySonyLib.Locate.Devicesave(@"C:\myDevices\BRAVIA KDL-42W828B.xml", myDevice);`  

***
For more information see: [[SonyDevice Class|.SonyDevice Class]]