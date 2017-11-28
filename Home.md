# Welcome to the 7zBackup wiki!

7zBackup.ps1 is a PowerShell script which helps you automate your backup (on file) procedures quick and easy using the great compression offered by [7-Zip](http://www.7-zip.org/).

**!!! Read this first !!!**

**This script makes use of Junction points (or Symbolic Links for Windows Vista/7/2008) typically placed in C: drive (root). These NTFS objects are displayed as folders in your Explorer interface. If, for any reason, the script should interrupt abnormally, it's generated junction points or symbolic links, may remain on disk. DO NOT USE WINDOWS EXPLORER TO DELETE JUNCTIONS OR SYMBOLIC LINKS AS IT TRAVERSES THE LINK AND MAY REMOVE YOUR REAL FILES AND FOLDERS.**

* **To remove a junction point use junction.exe with the -d switch**
* **To remove a symbolic link use the RD (remove directory) command line**

## List of Topics
* [Requirements](https://github.com/Isiweb/7zBackup/wiki/Requirements)
* [Get the script and prepare the environment](https://github.com/Isiweb/7zBackup/wiki/Prepare-the-Environment)
* [The 7zBackup-Vars.ps1 file](https://github.com/Isiweb/7zBackup/wiki/The-7zBackup-Vars.ps1-File)
* [Selection Directives](https://github.com/Isiweb/7zBackup/wiki/File-selection-directives)
* [Quick Start](https://github.com/Isiweb/7zBackup/wiki/Your-First-Backup-with-7zBackup.ps1) _your first backup_