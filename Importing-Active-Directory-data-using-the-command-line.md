In addition to the wizard described on the [Importing users and roles from Active Directory](https://github.com/Kentico/ADImport/wiki/Importing-users-and-roles-from-Active-Directory) page, the AD Import Utility can also be launched from the Windows command line. 

You can do this by executing the **ADImport.exe** file located in the **bin** folder of your downloaded ADImport project. If the executable is not present, you first need to build the project by running **build.cmd** in the root directory.

To perform the actual import:

1. Create an import profile using the wizard.
1. Run **ADImport.exe** from the command line using the following syntax: _ADImport /profile <profile file name>_
  * You can specify either an absolute or relative path.
  * Make sure that you use proper quotation when entering an absolute path containing special characters (e.g., blank spaces).

`ADImport /profile my_profile.xml`

`ADImport /profile "C:\Temp\AD Import\my_profile.xml"`

After executing the command, the utility imports users or groups from Active Directory to your Kentico instance based on the settings of the specified import profile.

You can also launch the utility with the **-h** parameter to display help on using the utility from the command line:

`ADImport -h`

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/ADImport/wiki/Importing-Active-Directory-data-using-the-command-line?pixel)