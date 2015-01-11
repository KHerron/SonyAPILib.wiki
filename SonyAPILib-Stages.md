# SonyAPILib Stages

This API consist of 4 different stages.  
Each stage has it's own importance and requirements.  
Some stages require that other stages be completed before the next one will work properly!

### Discovery - Stage 1  
This is the initial stage of the API.  
This stage is used to send a UPnP broadcast across the LAN for devices loaded with the Sony IRCC service and listens for any return responses. If a device responds, a new SonyDevice is created containing certain information obtained from the device and the controlling device. Each SonyDevice found is then added to a list that is returned. 

For example: `List<SonyAPI_Lib.SonyDevice> fDev = mySonyLib.API.sonyDiscover(null);`  
The list **fDev** above will contain all the Sony devices found on the LAN.

To determine how many devices were discovered by the API, use the Count() method on the list.
For example: `int x = fDev.Count()`

To extract a device from the list just specify the array element.  
**REMEMBER** Arrays start at 0(Zero) not 1! So if the list only has 1 device, then the array is only 0. If the list contains 2 or more devices, then the array is 0, 1, 2, 3, ....

To reteive the first device in the list for example: `SonyAPI_Lib.SonyDevice myDevice = fDev[0]`