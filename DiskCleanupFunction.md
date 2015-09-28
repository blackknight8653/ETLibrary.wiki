#DiskCleanupFunction
The DiskCleanupFunction Class consists of functions related to cleaning up user's Wolfenstein: Enemy Territory Installation.

##Functions
###DeleteETKey
This function checks fs_homepath and fs_basepath of the user's Wolfenstein: Enemy Territory Installation for ETKey and if it exists, the ETKey would be deleted.
  
**Code Format:** `DeleteETKey([fs_homepath], [fs_basepath])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    

###DeleteModKey
This function checks fs_homepath and fs_basepath of the user's Wolfenstein: Enemy Territory Installation for specified Mod Keys and if the specified mod key exists, it would be deleted.

As of ETLibrary Version 1.0.0.0 Beta, mods which are supported by this function are silent and nitmod.
  
**Code Format:** `DeleteModKey([fs_homepath], [fs_basepath], [ModName])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[ModName] - Name of Mod eg. For silent mod, write `silent`.

List of [ModName] as of ETLibrary Version 1.0.0.0 Beta,

* `silent`
* `nitmod`    

###DeleteCustomModKey
This function checks fs_homepath and fs_basepath of the user's Wolfenstein: Enemy Territory Installation for Custom Mod Key not supported by DeleteModKey Function and if it exists, the custom mod key would be deleted.
  
**Code Format:** `DeleteCustomModKey([fs_homepath], [fs_basepath], [ModFolderName], [ModKeyFile])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[ModFolderName] - The mod folder name in the user's Wolfenstein: Enemy Territory Installation. eg. silent mod folder name is `silent`.
[ModKeyFile] - The mod key in the mod folder located in the user's Wolfenstein: Enemy Territory Installation. eg. The mod key in silent mod is `silent.dat`.    

###DeleteProfiles
This function checks fs_homepath and fs_basepath of the user's Wolfenstein: Enemy Territory Installation for profiles and if profiles exists, the profiles would be deleted.
  
**Code Format:** `DeleteProfiles([fs_homepath], [fs_basepath])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    

###DeleteTemporaryFiles
This function checks fs_homepath and fs_basepath of the user's Wolfenstein: Enemy Territory Installation for Temporary Files and if it exists, the temporary files would be deleted.
  
**Code Format:** `DeleteTemporaryFiles([fs_homepath], [fs_basepath])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    

###DeleteUnnecessaryFiles
This function checks fs_homepath and fs_basepath of the user's Wolfenstein: Enemy Territory Installation for unnecessary files such as .pid, hunkusage.dat and servercache.dat files. If they exists, the ETKey would be deleted.
  
**Code Format:** `DeleteUnnecessaryFiles([fs_homepath], [fs_basepath])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    

###DeleteLogFiles
This function checks fs_homepath and fs_basepath of the user's Wolfenstein: Enemy Territory Installation for Log Files and if they exists, the log files would be deleted.
  
**Code Format:** `DeleteLogFiles([fs_homepath], [fs_basepath])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    

###DeleteMapFiles
This function delete map files by contacting an Online Map List Server which would compare the user's Wolfenstein: Enemy Territory Installation's map files with the list. When all the map files in the user's Wolfenstein: Enemy Territory Installation are found, they are deleted.  This method **requires an internet connection.** It is recommended to add a check for internet connection in your code before using this method.  
  
**Code Format:** `DeleteMapFiles([fs_homepath], [fs_basepath], [MapListServer])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[MapListServer] - The Map List Server Address. eg. `http://example.com/maplist.txt`

**Map List Server List**  
A list of available Online Map List Server with their respective Map List Server Address. The developer of ETLibrary is not the author of any of the Online Map List Server unless otherwise stated. All Online Map List Server are created by other developers and hence, the servers are not maintained by the developer of ETLibrary unless otherwise stated. In the event the Online Map List Server goes offline, ETLibrary's DeleteMapFiles method will not work. You can create your own Online Map List Server and used it in ETLibrary.
  
Currently Unavailable. This list will be updated in the future.

###DeleteUserConfigurationFiles
This function delete User Configuration Files by contacting an Online User Configuration List Server which would compare the user's Wolfenstein: Enemy Territory Installation's User Configuration files with the list. When all the User Configuration files in the user's Wolfenstein: Enemy Territory Installation are found, all User Configuration files besides those that are found in the User Configuration List are deleted.  This method **requires an internet connection.** It is recommended to add a check for internet connection in your code before using this method.  
  
**Code Format:** `DeleteUserConfigurationFiles([fs_homepath], [fs_basepath], [UserConfigurationListServer])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory    
[UserConfigurationListServer] - The User Configuration List Server Address. eg. `http://example.com/userconfigurationlist.txt`

**User Configuration List Server List**  
A list of available Online User Configuration List Server with their respective User Configuration List Server Address. The developer of ETLibrary is not the author of any of the Online User Configuration List Server unless otherwise stated. All Online User Configuration List Server are created by other developers and hence, the servers are not maintained by the developer of ETLibrary unless otherwise stated. In the event the Online User Configuration List Server goes offline, ETLibrary's DeleteUserConfigurationFiles method will not work. You can create your own Online User Configuration List Server and used it in ETLibrary.
  
Currently Unavailable. This list will be updated in the future.