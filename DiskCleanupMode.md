#DiskCleanupMode
The DiskCleanupMode Class consists of functions related to Disk Cleanup for Wolfenstein: Enemy Territory Files.

##Functions
###Basic
This function checks fs_homepath and fs_basepath of the user's Wolfenstein: Enemy Territory Installation for unnecessary files that might take up space in the Wolfenstein: Enemy Territory Installation Folder such as Custom Menu Files, Custom Skinpacks, Custom Soundpacks, Temporary Files, etc. This function **does not** files such as mod and maps files.
  
Although it was mentioned earlier that this function does not delete files such as mod and map files, this function is **basic** and its reliability is based on whether the Local List used is accurate and updated.
  
For those who are concern over the safety concerns with regards to using such Local List, it is always a good habit to check the Local List which you create or download before using them. This is to ensure that no important files are deleted when using the function. The Local List is only used to check what pk3 files should be deleted.
  
**Depends:** Local List which is a text file containing the list of pk3 file names that should be deleted from the user's Wolfenstein: Enemy Territory Installation. An example Local List can be downloaded from ETLibrary's GitHub Repository: [Link](https://raw.githubusercontent.com/blackknight8653/ETLibrary/master/Examples/Default.txt).
  
You can also create your own or download Local List from third party sources. However, ETLibrary's Developer is not responsible if any damages result from the use of your own or Local List which you downloaded from third party sources. A tutorial on how you can create your own Local List will be compiled in the future.
    
**Code Format:** `Basic([fs_homepath], [fs_basepath], [LocalListFilePath])`  
[fs_homepath] - The fs_homepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory  
[fs_basepath] - The fs_basepath of the user's Wolfenstein: Enemy Territory Installation. eg. C:\Program Files (x86)\Enemy Territory  
[LocalListFilePath] - The file path of the Local List.  

