# Welcome to the SonyAPILib C# wiki!

## SonyAPILib.dll v5.0  
# Written by: Kirk Heron 2014-2015

This C# API provides 4 stages of Methods and Properties used to Discover, Register and Control Sony Smart devices equipped with a LAN or WiFi port and has the IRCC UPnP service installed.

See [[Sony API Library Class|Sony API Library Class]]

**[[SonyAPILib Stages:|SonyAPILib-Stages]]**  
1 Discovery  
2 Registration  
3 Initialization  
4 Remote Control  

Sony Smart devices are loaded with 1 of 3 different generations of a Linux based web server. Depending on the year of the device will determine the generation of the API loaded in the device. Generations 1 and 2 mainly use UPnP SOAP services to communicate or send commands. Generation 3 devices are now mainly using JSON to communicate or send commands.

To access ALL features of any generation device, a Registration process MUST be completed! (It has been determined by several users that registration is not required to send commands, however other features will not be available.) Depending on the Generation of the device will determine the correct Registration process to follow. For example, Generation 1 devices will automatically display a confirmation screen on the device(TV) to complete the registration. Generation 2 devices have to be put in to "Registration Mode" before a registration attempt is made. Generation 3 devices will display a PIN Code on the screen that has to be confirmed with the device before registration is complete.

All generations of devices uses an IRCC Name:Value pair for sending commands to the device. Retrieval of this list from the device is determined by the generation of the device. Generations 1 and 2 will have an actionList_Url that contains the URL method used to retrieve the [[remoteCommandList|Example-Remote-Command-List]] from the device. You MUST have completed the registration process before the device will return this information. Generations 1 & 2 devices will return an XML file (String) containing the Name:Value pairs. For example: `     <command name="VolumeUp" type="ircc" value="AAAAAQAAAAEAAAASAw==" />. `Generation 3 devices uses a JSON command to retrieve the Command list and returns a JSON value like this: `{"name":"VolumeUp","value":"AAAAAQAAAAEAAAASAw=="}`