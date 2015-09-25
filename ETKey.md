#ETKey
The ETKey Class consists of functions related to ETKey. ETKey is a file consisting of a unique GUID which is often used in identifying players, saving of XP, admin levels, etc.

##Functions
###CheckETKey
This function checks fs_homepath and fs_basepath of the user's Wolfenstein: Enemy Territory Installation for ETKey.
  
**Code Format:** `CheckETKey([fs_homepath], [fs_basepath])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    

###GenerateETKey (ETKey Generation)
This function generates a new ETKey by contacting an Online ETKey Generation Server which would generate a new ETKey with a unique GUID and download it onto the user's Wolfenstein: Enemy Territory Installation's etmain directory. This method **requires an internet connection.** It is recommended to add a check for internet connection in your code before using this method.  
  
**Depends:** CheckETKey Function (GenerateETKey Function **only** works if you add CheckETKey Function before adding GenerateETKey Function. This is to ensure that there is no ETKey file in the user's Wolfenstein: Enemy Territory Installation's etmain directory before a new ETKey is generated.)
  
**Code Format:** `GenerateETKey([GenerateETKeyServer], [fs_basepath])`  
[GenerateETKeyServer] - The ETKey Generation Server Address. eg. `http://example.com/etkey.php`  
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory  
  
**ETKey Generation Server List**  
A list of available Online ETKey Generation Server with their respective ETKey Generation Server Address. The developer of ETLibrary is not the author of any of the Online ETKey Generation Server. All Online ETKey Generation Server are created by other developers and hence, the servers are not maintained by the developer of ETLibrary. In the event the Online ETKey Generation Server goes offline, ETLibrary's GenerateETKey method will not work. You can create your own Online ETKey Generation Server and used it in ETLibrary. This list is updated as of 13 September 2015. It is recommended to use [etkey.org](http://etkey.org/) ETKey Generation Server.  
  
1. [etkey.org](http://etkey.org/) - ETKey Generation Server Address: `http://www.etkey.org/etkey.php`
2. [etkey.net](http://www.etkey.net/) - ETKey Generation Server Address: `http://www.etkey.net/getkey`




