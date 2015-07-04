SonyDevice Class  

This class contains all the methods and Properties used in Initializing, Registering, and Controlling Sony Devices.   

***

### **Syntax**  
`public class SonyAPI_Lib.SonyDevice()`  

***

### Constructor
`SonyAPI_Lib.SonyDevice SonyDevice = new SonyAPI_Lib.SonyDevice()`

***

### Methods
**.initialize** - This method is used to initialize the SonyDevice with all information required to Access and Control the Sony device.  

Syntax 1: `SonyDevice.initialize();`  
Syntax 2: `SonyDevice.initialize(SonyDevice);`  

**NOTE:** This method requires the SonyDevice's "Name" and "Device_IP_Address" properties be set **PRIOR** to execution. This can be entered manually through user input, retrieved from a saved database or file, or retrieved using Discovery ([[See API Class|.APIClass]]).  

The **Initialize** method will automatically perform the following task:  
1. Determine what Generation the Device is.  
2. Locate the Port number used in communications  
3. Retrieve the Devices Mac Address if needed(Gen3)  
4. Retrieve the Computers Mac Address(Used in Gen 1 & 2 registration and authentication)  
5. Retrieve the IRCC Remote Command List from the device  
6. Check to see if registration has been completed successfully Prior  
7. If Gen 3 and Registration is TRUE, loads the saved cookie for authentication.  
8. Checks the current Status of the device.  

**IMPORTANT** You MUST initialize the device before performing any other task, such as registration, check status or sending commands.  

The **Initialize** method has 2 overrides that provides 2 different ways to initialize the device.

This example initializes a new SonyDevice object based on another SonyDevice object or the one returned from the Discovery() method.  

    List<SonyAPI_Lib.SonyDevice> fDev = mySonyLib.API.sonyDiscover(null);  
    SonyAPI_Lib.SonyDevice mySonyDev = new SonyAPI_Lib.SonyDevice();  
    fDev[0].Server_Name = "TheNameofMyApplication";  
    mySonyDev.initialize(fDev[0]);  

This example manually initializes a new SonyDevice object without using the Discovery() method.  

    SonyAPI_Lib.SonyDevice mySonyDev = new SonyAPI_Lib.SonyDevice();  
    mySonyDev.Name = "Bravia KDL-48W600B";  
    mySonyDev.Device_IP_Address = "192.168.0.222";  
    mySonyDev.Server_Name = "TheNameofMyApplication";  
    mySonyDev.initialize();  

===
**.register** - This method is used to perform the Registration process with the Sony Device.  

Syntax: `SonyDevice.register();`  

**NOTE:** You MUST execute an initialize method before attempting to execute the register method.  

Returns: Will return a Bool value of True or False depending if the registration was successful of not.  

**IMPORTANT:** Generation 3 devices will return a value of **FALSE** because there is an additional step required to complete the registration process. The Device will display a PIN code on the screen that needs to be Authenticated with the device. To do this, allow user to enter the PIN code displayed, then immediately execute `SonyDevice.sendAuth(pincode)`. (See .sendAuth method)

Example:  

    SonyAPI_Lib.SonyDevice mySonyDev = new SonyAPI_Lib.SonyDevice();  
    mySonyDev.Name = "Bravia KDL-48W600B";  
    mySonyDev.Device_IP_Address = "192.168.0.222";  
    mySonyDev.Server_Name = "TheNameofMyApplication";  
    mySonyDev.initialize();  
    if(mySonyDev.Registered == false)  
    {  
        Bool isreg = mySonyDev.register();  
        if(mySonyDev.Generation == 3 && isreg == false)  
        {  
            Console.WriteLine("Enter PIN Code displayed on device screen.");  
            string ckii = Console.ReadLine();  
            isreg = mySonyDev.sendAuth(ckii);  
        }  
    }  
    if(isreg == true) { // do whatever; }

**Note** This method will also set the SonyDevice.Registered property to the corresponding value. (See Properties)  

===
**.sendAuth** - This method is used to send the Authentication PIN code to the device for confirmation. This is ONLY used with generation 3 devices.  

Syntax: `SonyDevice.sendAuth(pincode);`  
Param: `pincode` is a string containg the PIN code entered by the user.

**NOTE:** This method must be used in conjunction with the SonyDevice.register method, and must be called with in 30 seconds after the device displays the PIN information on the screen, otherwise the device will "Time Out".  

Example:  

    SonyAPI_Lib.SonyDevice mySonyDev = new SonyAPI_Lib.SonyDevice();  
    mySonyDev.Name = "Bravia KDL-48W600B";  
    mySonyDev.Device_IP_Address = "192.168.0.222";  
    mySonyDev.Server_Name = "TheNameofMyApplication";  
    mySonyDev.initialize(fDev[0]);  
    if(mySonyDev.Registered == false)  
    {  
        Bool isreg = mySonyDev.register();  
        if(mySonyDev.Generation == 3 && isreg == false)  
        {  
            string ckii = Console.ReadLine();  
            Console.WriteLine("Enter PIN Code displayed on screen.");  
            isreg = mySonyDev.sendAuth(ckii);  
        }  
    }  
    if(isreg == true) { // do whatever; }  

**Note** This method will also set the SonyDevice.Registered property to the corresponding value. (See Properties)

===
**.get_remote_command_list** - This method is used to retrieve the IRCC Remote Command List from the device.  
This is also preformed during `SonyDevice.Initialize` and will populate the SonyDevice.Commands list. 

Syntax: `SonyDevice.get_remote_command_list();`  

**NOTE:** 
Returns: This method will return the XML file containing the retrieved command list as a string for your own use.  

Example:
  
    string cmdList = mySonyDev.get_remote_command_list();  
    
For more information see:  
.initialize above  
Properties below  
[[Example Remote Command List|Example Remote Command List]]    

===
**.checkStatus** - This method is used to Check the current Status of the Device.  

Syntax: `SonyDevice.checkStatus();`  

**Note:**  
Returns: This method will return a string containing the devices response.

**Important:** Generation 1 & 2 devices will not respond if the device is OFF. Generation 2 & 3 devices have the ability to set the network port to stay active even when powered off.

Example:  

    string devStatus = mySonyDev.checkStatus()  
    if(devStatus == "") { console.writeline("Device May be OFF!"); }  

Example String Returned: `viewing:HDMI1` or `status:active`

===
**.getIRCCCommandString** - This method is used to retrieve the actual IRCC Command value from the SonyDevice.Commands list.  

Syntax: `SonyDevice.getIRCCCommandString(CommandName);`  
Param: `CommandName` - A string containing the Command Name to convert to IRCC value.  
returns: - This method will return the IRCC value for the Command Name provided. If Command Name is not found, returns an empty string ("").  

**Note:** May be used in conjunction with .sendIRCC (see below)  

Example:  

    string myCommand = mySonyDev.getIRCCCommandString("VolumeUp");  
    if(myCommand == "") 
    {  
        console.writeline("Command not found");  
    }
    else  
    {  
        mySonyDev.sendIRCC(myCommand);  
    }  

Example String Returned: `AAAAAQAAAAEAAAASAw==`  

===
**.sendIRCC** - This method is used to send an IRCC command value to the device

Syntax: `SonyDevice.sendIRCC(CommandValue)`  
Param: `CommandValue` This is a string containing the Remote Command Value retrieved by using the getIRCCCommandString method, or retrieved from the SonyDevice.Commands list.  
Returns: This method will return a string containing the device's response.

**Note:** May be used in conjunction with .getIRCCCommandString (see abaove)  

Example:  

    string response = mySonyDev.sendIRCC(mySonyDev.getIRCCCommandString("VolumeUp"));  
    if(response == "") { console.writeline("Command not found"); }  

===
**.send_text** - This method is used to send text to the device's search screen.

Syntax: `SonyDevice.send_text(usertext)`  
Param: `usertext` This is a string containing the text to send to the device.  
Returns: This method will return a string containing the device's response.  

**NOTE:** Search screen must be visible before executing this method!  

Example:  

    string response = mySonyDev.send_text("Action Movies");  

===
**.channel_set** - This method is used to send a complete channel to the Device, instead of one number at a time.

Syntax: `SonyDevice.channel_set(channel)`  
Param: `channel` This is a string containing a valid channel to send to the device.

**NOTE:** This method should **ONLY** be used on devices that have a ChannelUp or ChannelDown command! Home Theater Amplifiers and DVD/Blueray players will crash if this method is sent to them! This method will also update the SonyDevice.current_channel property. 

Example:  

    mySonyDev.channel_set("47.1");  

***

### Properties  
**.Name** - (string)Gets or Sets the Friendly Name retrieved from the Device.  
> **Must be set manually or from Discovery, before Initializing.**  
> **Must match the Friendly Name return by the Device.**  
Example:  
`mySonyDevice.Name="BRAVIA KDL-48W600B"; `  
or  
`String DeviceName = mySonyDevice.Name;`

===
**.Generation** - (Integer)Gets or Sets the Generation of the Device.  
> Represents the Generation of the devices Built-In API (1, 2 or 3)  
> Will automatically be set during Initializing.  
> **Manually entering an incorrect value may cause undesirable results.**  
Example:  
`mySonyDevice.Generation = 1;`  
or  
`int x = mySonyDevice.Generation;`  

===
**.Device_IP_Address** - (string)Gets or Sets the IP Address of the Device.  
> **Must be set manually or from Discovery, before Initializing.**  
Example:  
`mySonyDeviec.Device_IP_Address = "192.168.1.160";`  
or  
`string deviceIP = mySonyDevice.Device_IP_Address;`  

===
**.Device_Macaddress** - (string)Gets or Sets the MAC Address of the Device.  
> This is only used with Generation 3 devices.  
> Will automatically be set during Initializing.  
> **Manual setting is NOT suggested!**  
Example:  
`mySonyDeivce.Device_Macaddress = "62:32:A5:F2:10:EA";`  
or  
`string deviceMac = mySonyDevice.Device_Macaddress;`  

===
**.Device_Port** - (Integer)Gets or Sets the Port number of the Device.  
> Will automatically be set during Initializing.  
> **Manual setting is NOT suggested!**  
Example:  
`mySonyDeivce.Device_Port = 8080;`  
or  
`int devicePort = mySonyDevice.Device_Port;`  

===
**.Commands** - (List< Command Objects >)Gets or Sets the Commands List for the Device.  
> This is a List of Sony Command objects retrieved from the device during initializing.  
> Each item will contain a Command Name and a Command Value.  
> The Command value is the IRCC string that is sent to the device.
> This list is provided your your use, and is used by the getIRCCCommandString method.   
To perform a search of the commands in your own application use this Example:  

    string cmdname = "VolumeUP";
    var results = mySonyDevice.Commands.FirstOrDefault(o => o.name == cmdname);
    string cmdValue = results.value;
    string results = mySonyDevice.send_IRCC(cmdValue);

**.Server_Macaddress** - (String)Gets or Sets the Mac Address of the controlling device.  
> This represents the computer, table or other device's **Mac Address** being used to control the Sony device.  
> Will automatically be set during Initializing.  
> **Manual setting is NOT suggested!**  
Example:  
`mySonyDeivce.Server_Macaddress = "62:32:A5:F2:10:EA";`  
or  
`string ServerMac = mySonyDevice.Server_Macaddress;`  

===
**.Server_Name** - (String)Gets or Sets the Server Name (Application Name) to be used in Registration and Authorization.  
> **This needs to be set before initializing, otherwise Default will be Used**  
> The default Server Name is the name of the computer plus the API: "MyComputer(SonyAPILib)"  
> This represents the computer or application **Name** used to control the Sony device.  
> Default Will automatically be set during Initializing.  
Example:  
`mySonyDeivce.Server_Name = "MyApplicationName";`  
or  
`string ServerName = mySonyDevice.Server_Name;`  
 
===
**.Cookie** - (String)Gets or Sets the Cookie string used in Authentication for this Device.  
> Contains the contents of the Cookie.Json file saved during the Registration process.  
> Will automatically be set during Initializing.  
> **Manual setting is NOT suggested!**  
Example:  
`mySonyDeivce.Cookie = "[{"Comment":"","CommentUri":null,"HttpOnly":false,"Discard":false,"Domain":"192.168.1.160","Expired":false,"Expires":"\/Date(1422719955623-0700)\/","Name":"auth","Path":"/sony/","Port":"","Secure":false,"TimeStamp":"\/Date(1421510355623-0700)\/","Value":"7197b5e69d4e4fab8a24a5716d7aaadd3acfafc0ba05771c454d2c170fe00a37","Version":0}]";`  
or  
`string myCookie = mySonyDevice.Cookie;`  

===
**.Registered** - (Boolean)Gets or Sets if the Registration has been completed.  
> Represents the status of the Registration process between the controlling device and the Sony device.  
> Will automatically be set during Initializing.  
> **Manual setting is NOT suggested!**  
Example:  
`bool reg = mySonyDevice.Registered;`  
or  
`mySonyDevice.Registered = true;`  

===
**.actionList_URL** - Gets or Sets the URL to the Action_List for the Device.  
> Will contain the Action List URL used in Gen 1 & 2 devices.  
> Will automatically be set during Initializing.  
> **Manual setting is NOT suggested!**  
Example:  
`string actionList = mySonyDevice.actionlist_URL;`  
or  
`mySonyDevice.actionList_URL = "http://192.168.1.160:50001/cers/ActionList.xml";`  

===
**.control_URL** - Gets or Sets the URL to use for IRCC Commands to be sent to.  
> Will contain the IRCC Control URL.  
> Will automatically be set during Initializing.  
> **Manual setting is NOT suggested!**  
Example:  
`string controlURL = mySonyDevice.control_URL;`  
or  
`mySonyDevice.control_URL = "http://192.168.1.160/upnp/control/IRCC";`  

===
**.current_channel** - Gets or Sets the Current Channel of the Device.  
> Contains the current channel when the channel_set method is used

===
**current_volume** - Gets or Sets the Current Volume level of the Device.  
> NOT USED YET