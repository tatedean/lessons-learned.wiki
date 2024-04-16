Boot into admin
Works on Windows 11, default is to disable admin account with no password set, so you can enable this account and login without needing a password.

* Boot into safemode w/ command prompt
* > regedit
* Go to HKLM
* Load from Hive
* Load the SAM file from C:\Windows\System32\config\SAM
* Save as TEMPHIVE
* Go to HKLM\TEMPHIVE\SAM\Domains\Account\Users\000001F4
* Open 'F'
* Hex 00000038 should be 11, change it to 10 (click On to save)
* Select TEMPHIVE
* Unload Hive
* Reboot and click on Administrator account to login without a password