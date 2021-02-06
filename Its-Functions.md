### There are some functions involved:

No. | Function Name | Description
:----: | :----: | :----
1 | `Get-OSArchitecture` | This function used for identifying the Windows OS architecture for the target system ( i.e. 32-bit or 64-bit ).
2 | `Get-TortoiseGit` | This function used for validating the existing of installed TortoiseGit from target system.
3 | `Get-TortoiseGitBinary` | This function used for downloading the latest version of TortoiseGit from its official site.
4 | `Install-TortoiseGit` | This function used for installing *silently* the TortoiseGit application from temporary download directory. i.e.: `C:\Users\<UserProfile>\Downloads`.