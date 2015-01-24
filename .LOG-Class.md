The SonyAPI_Lib has it's own basic logging system.  
This can be implemented in to your own program by setting the LOG object properties.  

This class contains the methods and Properties used in the API Logging system.  
***

### **Syntax**  
`public class SonyAPI_Lib.LOG()`  

***

### **Methods**  
**writetolog** - Write a message line to the API Log file.  
Syntax: `mySonyLib.LOG.writetolog(message, oride);`  
Param `message` is a string containing the TEXT to write to the file.  
Param `oride` is a Bool value that sets if the line should be logged regardless of the **enableLogginglev** value.  
For example: `mySonyLib.LOG.writetolog("This is my Text", true);` will write this line to the log file NO matter what the logging level is set to.

**clearLog** - Clears the contents of the Log File.  
Syntax: `mySonyLib.LOG.clearLog(newName);`  
Param `newName` if not set to "null", will rename the existing logfile to _newName_ before clearing.
**NOTE:** Must be a text file (.txt)  

This example will just clear the log: `mySonyLib.LOG.clearLog(null);`  
This example will copy the log file to a new file with the name provided, then clear the log file:  `mySonyLib.LOG.clearLog("Old_LOG_File.txt");`  

***

### **Properties**  
**enableLogging** - Set to True or False to turn Logging On or Off.  
Syntax: `mySonyLib.LOG.enableLogging = true`. (Default is set to FALSE).  

**enableLogginglev** - Set the level of logging. "Basic" only logs minimal information where "All" logs all information.  
Syntax:  
`mySonyLib.LOG.enableLogginglev = "All"`. (Default is set to "Basic").  

**loggingPath** - Sets the location to save the Logging file.  
Syntax:  
`mySonyLib.LOG.loggingPath = "c:\tempfolder"` (Default is set to "C:\ProgramData\Sony").  

**loggingName** - Sets the Log File Name to Use.  
Syntax:  
`mySonyLib.LOG.loggingName = "MySonyLoggingFile.txt"` (Default is set to "SonyAPILib_LOG.txt").