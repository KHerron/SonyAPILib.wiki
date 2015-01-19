# SonyAPILib Stages

This API consist of 4 different stages.  
Each stage has it's own importance and requirements.  
Some stages require that other stages be completed before the next one will work properly!

### Discovery - Stage 1  
This is the initial stage of the API.  
  
This stage is used to send a UPnP broadcast across the LAN for devices loaded with the Sony IRCC service and listens for any return responses. If a device responds, a new SonyDevice is created containing certain information obtained from the device. Each SonyDevice found is then added to a list that is returned. 

For example: `List<SonyAPI_Lib.SonyDevice> fDev = mySonyLib.API.sonyDiscover(null);`  
The list **fDev** above will contain all the Sony devices found on the LAN.

To determine how many devices were discovered by the API, use the Count() method on the list.
For example: `int x = fDev.Count()`

To extract a device from the list just specify the array element.  
**REMEMBER** Arrays start at 0(Zero) not 1! So if the list only has 1 device, then the array is only 0. If the list contains 2 or more devices, then the array is 0, 1, 2, 3, ....

To retrieve the first device in the list use this example: `SonyAPI_Lib.SonyDevice myDevice = fDev[0]` or change the array to the item you wish.

Now you can Save the device's information in a database or text file or whatever medium your application uses. Saving the Device's Friendly Name and IP Address is all that is required to Initialize the device WITHOUT having to use SonyDiscovery() method every time you execute the application.

For Example:  
     `List<SonyAPI_Lib.SonyDevice> fDev = mySonyLib.API.sonyDiscover(null);`  
     `SonyAPI_Lib.SonyDevice myDevice = fDev[0];`  
     `string sql = "INSERT INTO Devices set Name = myDevice.Name, IP = myDevice.Device_IP_Address";`  

For more information see: [[API Class|.API Class]]

### Initialization - Stage 2
Initializes a new Sony Device Class Object.  
  
This Stage is used to retrieve any UNKNOWN information required to connect and communicate with the selected device. The Initialization process can be achieved by providing ONLY 2 Device Properties (Name and IP Address). This information can be manually entered or can be retrieved from a database or text file as explained above in Stage 1. This provides the application a way to reuse devices WITHOUT having to run the SonyDiscover() method. However, even if the SonyDiscover() method was used, the device should still be initialized.

To Initialize the first device found using SonyDiscover() use this example:  
`List<SonyAPI_Lib.SonyDevice> fDev = mySonyLib.API.sonyDiscover(null);`  
`SonyAPI_Lib.SonyDevice myDevice = new SonyAPI_Lib.SonyDevice();`  
`myDevice.initialize(fDev[0]);`  

To Initialize a device previously found using SonyDiscover(), but saved to a database or text file use this example:  
`saved_Name = getinfofromfile('device_name');`  
`saved_IP_Address = getinfofromfile('device_ip');`  
`SonyAPI_Lib.SonyDevice myDevice = new SonyAPI_Lib.SonyDevice();`  
`myDevice.Name = saved_Name;`  
`myDevice.Device_IP_Address = saved_IP_Address;`  
`myDevice.initialize();`  

**NOTE:** When using the above method, the Name property must exactly match with what the Device returns!

For more information see: [[SonyDevice Class|.SonyDevice Class]]  

### Registration - Stage 3
Registers the controlling device (Computer, Phone, Tablet) with the Sony device to be controled.

All Generations of Sony devices use the IRCC UPnP service (By: Sony) to send commands to the device. UPnP Services do NOT require the controlling device to be registered. However, if a registration process is not completed, other certain functions and features may not be available. This API is written with the conception that a Registration Process **WILL** be used, otherwise the API may have undesirable results, errors or possibly cause an application crash. (Please report any bugs or issues here [Issues](https://github.com/KHerron/SonyAPILib/issues)).

Depending on the Generation of the device will determine the correct Registration process to follow. For example, Generation 1 devices will automatically display a confirmation screen on the device(TV) that the user must confirm to complete the registration. Generation 2 devices have to be put in to "Registration Mode" before a registration attempt is made. Generation 3 devices will display a PIN Code on the screen that has to be confirmed with the device before registration is able to be completed. So regardless of the device's generation, user interaction at the Sony device is required to complete the registration process.  

The registration Process uses a Server Name to register with the device. For example, TVSideview uses your Computer's name along with their name like this: `Your_Computer_Name(TVSideView)`. This API will automatically use the name: `Your_Computer_Name(SonyAPILib)`. To use a different name or the name of your application, set the devices Server_Name before Initializing the device and registering it. Also, once registered with this name, you will need to set it every time you initialize the device with the same name!  

For Example:  
`saved_Name = getinfofromfile('device_name');`  
`saved_IP_Address = getinfofromfile('device_ip');`  
`MyServer_Name = "The_Name_of_my_application"`  
`SonyAPI_Lib.SonyDevice myDevice = new SonyAPI_Lib.SonyDevice();`  
`myDevice.Name = saved_Name;`  
`myDevice.Device_IP_Address = saved_IP_Address;`  
`myDevice.Server_Name = MyServer_Name;`  
`myDevice.initialize();`  

**NOTE:** Before running the registration process, make sure the device has been Initialized!  

**NOTE:** If registration returns true, this method does NOT have to be ran again on the same machine. If you wish to run the application on another computer or machine, it will have to complete the registration process at least ONCE!  

For Generations 1 and 2 devices, use this example:  
`List<SonyAPI_Lib.SonyDevice> fDev = mySonyLib.API.sonyDiscover(null);`  
`SonyAPI_Lib.SonyDevice myDevice = new SonyAPI_Lib.SonyDevice();`  
`myDevice.initialize(fDev[0]);`  
`bool registration = myDevice.register();`  
`if(registration==true) { // Do whatever; }`  

For Generation 1, 2 & 3 devices, this requires an additional step. Use this example:   
`List<SonyAPI_Lib.SonyDevice> fDev = mySonyLib.API.sonyDiscover(null);`  
`SonyAPI_Lib.SonyDevice myDevice = new SonyAPI_Lib.SonyDevice();`  
`myDevice.initialize(fDev[0]);`  
`bool registration = myDevice.register();`  
`if(myDevice.Generation == 3)`  
`{`  
`   string pin = Console.ReadLine(); // Allow user to enter PIN Code. Could be a Form in a Forms App`  
`   registration = myDevice.sendAuth(pin);`  
`}`  
`if(registration==true) { // Do whatever; }`

For more information see: [[Sony Device Registration|.SonyDevice Class]]  

### Remote Control - Stage 4
Sends Remote Control commands to the device.

All Generations of Sony devices use the IRCC UPnP service (By: Sony) to send commands to devices. During the Initialization process, the SonyDevice's Command list was populated. These are accessible by using the following method: `myDevice.Commands`. Each command consist of a Name:Value pair. However, the device only needs the Value to execute. For Example, the Volume Up command value is `AAAAAQAAAAEAAAASAw==`. This is what needs to be sent to the device.

To retrieve the Command value string, use this example:  
`string irccCmd = myDevice.getIRCCcommandString("VolumeUp");`

Then to send this value to the device, use this example:  
`string results = myDevice.send_ircc(irccCmd);`  

A shorter way to accomplish this is to use this example:  
`string results = myDevice.send_ircc(myDevice.getIRCCcommandString("VolumeUp"));`

**NOTE:** The string `results` will contain any information returned by the device.

For more information see: [[Sony Device getIRCCcommandString() or send_ircc()|.SonyDevice Class]].  