7zBackup.ps1 has been designed with IT admins in mind: thus the need to have a notification about the status of each backup task with a detailed explanation of things has gone.

If you want to get notified at the end of each job simply pass the command line arguments like this (or, if you prefer, set them permanently in the 7zBackup-Vars.ps1 file)

    PS C:\Scripts> .\7zbackup.ps1 --type full --selection myselection.txt --destpath C:\ --smtpserver <yourrelay> --notify youremailaddress --notifyfrom addressofthesender

You will get an email with the detailed transcript of the Task like this one

	 ------------------------------------------------------------------------------
	 
	  7zBackup.ps1 ver. 2.1.1-Stable (https://github.com/Isiweb/7zBackup)
	  
	 ------------------------------------------------------------------------------
	 
	 Started on ........ :  nov 28, 2017 12:32:44
	 Backup Type ....... :  full
	 Files' Archive attr :  Will be cleared
	 Selection File .... :  C:\Scripts\pc-test.txt
	 Reparse points .... :  Will NOT be followed
	 Destination ....... :  e:\
	 Archive Name ...... :  PC-ANDREA-full-20171128-123244.7z
	 Archive Type ...... :  7z
	 Rotation policy ... :  Keep last 3 archive(s) 
	 7zip binary ....... :  C:\Program Files\7-Zip\7z.exe (ver. 16.04) 
	 7zip threading .... :  Auto 
	 7zip Compression .. :  Auto
	 
	 ------------------------------------------------------------------------------
	 Backup From Sources   
	 ------------------------------------------------------------------------------
	 + Scripts <== C:\Scripts\
	 
	 Remove Directories Criteria
	 ------------------------------------------------------------------------------
	 + Regex : .*\\unuseful$

	 All directories matching the above listed regular expressions will be deleted !!!

	 Remove Files Criteria
	 ------------------------------------------------------------------------------
	 + Regex : .*\.tmp$

	 All files matching the above listed regular expressions will be deleted !!!

	 Files Inclusion Criteria 
	 ------------------------------------------------------------------------------
	 + Any file name 

	 Files Exclusion Criteria 
	 ------------------------------------------------------------------------------
	 - Regex : thumbs\.db$|.*~$|\.(7z|rar|lnk)$|\..{15,}$

	 All files matching the above listed regular expressions 
	 WILL NOT BE INCLUDED IN BACKUP !!!
	 
	 Scanning Directories and Files ...
	 ------------------------------------------------------------------------------
	 Phase time   : 0 d : 0 h : 0 m : 1,234 s
	 Selected     : 94 out of 134 files in 15 folders. 24,51 MBytes to backup
	 Performance  : 108,56 files/sec 
	 
	 Selection Details
	 ------------------------------------------------------------------------------
	 Extension                              Count          Total MB  Abs %   Inc % 
	 -------------------------------  ----------- ----------------- ------- -------
	 .dll                                     11             11,72   47,80   47,80
	 .exe                                      3              8,86   36,13   83,93
	 .nfo                                      1              2,65   10,81   94,74
	 .ps1                                     38              0,95    3,88   98,62
	 .txt                                     20              0,20    0,83   99,45
	 .test                                     1              0,08    0,32   99,76
	 .vbs                                      4              0,02    0,09   99,86
	 .zip                                      2              0,01    0,05   99,91
	 .ini                                      1              0,01    0,04   99,95
	 .wsf                                      1              0,00    0,02   99,97
	 .xml                                      1              0,00    0,01   99,99
	 .bat                                      3              0,00    0,00   99,99
	 .json                                     2              0,00    0,00  100,00
	 .cmd                                      2              0,00    0,00  100,00
						   2              0,00    0,00  100,00
	 .csv                                      2              0,00    0,00  100,00
						  ----------- ----------------- 
	 Total                                    94             24,51
						  =========== ================= 

	 Created      : PC-ANDREA-full-20171128-123244.7z in e:\ 
	 Archive Size : 8,35 MB = 34,04% of original size
	 7zip time    : 0 d : 0 h : 0 m : 7,547 s
	 Performance  : 12,46 files/sec
	 IO Avg Speed : Read 3,25 MB/Sec / Write 1,11 MB/Sec
	 
	 Clearing Archive bit for Archived Files
	 -------------------------------------------
	 Phase time   : 0 d : 0 h : 0 m : 1,250 s
	 Performance  : 72,00 files/sec

	 Archives in e:\
	 ------------------------------------------------------------------------------
	 New      : PC-ANDREA-full-20171128-123244.7z                           8,35 MB 
	 Kept     : PC-ANDREA-full-20171128-122801.7z                           8,35 MB 
	 Kept     : PC-ANDREA-full-20171128-120659.7z                           8,35 MB 
	 Removed  : PC-ANDREA-full-20171128-120618.7z                           8,35 MB 
	 ------------------------------------------------------------------------------
	 Used space by listed archives (New and Kept)                          25,04 MB
	 Remaining Free space on target                                    61.871,83 MB
	 ------------------------------------------------------------------------------

	 Task status : All Done !! Yuppieee
	 Task time   : 0 d : 0 h : 0 m : 10 s
	 Task end    : nov 28, 2017 12:32:55
