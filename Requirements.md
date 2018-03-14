For this script to run properly on your system here is what you need.
* Windows (XP / Vista / 7 / 8 / 10 / 2003 / 2008 / 2008 R2 / 2012 / 2016) with at least one drive formatted as NTFS
* Powershell 2.0 (or better) available [here](http://support.microsoft.com/kb/968929)
* **7zip 9.20 (or newest)** by Igor Pavlov available [here](http://www.7-zip.org/download.html). Choose either 32 or 64bit version according to your system's architecture.
If you're running Windows XP or Windows 2000/2003 you also need
* SysInternals Junction Tool available [here](https://docs.microsoft.com/en-us/sysinternals/downloads/junction)
## Install SysInternals Junction Tool (skip if you're on Windows Vista or better)
SysInternals Junction Tool does not have a setup package: it gets delivered as a single compressed archive (.zip): by the means of this documentation I will assume you have extracted the binary into 
`"%programfiles%\SysInternalsSuite\"`
or
`"%programfiles(x86)%\SysInternalsSuite\"`
## Usage of MKLINK for Windows Vista or better
If you're on Windows Vista or better the script will create symbolic links using MKLINK which is embedded in the OS.
However there are limitations about users who are allowed to create symbolic links which are enforced by group policy.
So you have two alternative options:
* either your run the script with "Administrator" privileges
* or you give permission to the user running this script to create symbolic links

If the latter you have to run gpedit.msc and navigate to Computer configuration → Windows Settings → Security Settings → Local Policies → User Rights Assignment → Create symbolic links
Here you can set which users can create symbolic links.

## Check everyting is ok
### PowerShell
Of course if you mean to run this script you must be on a Windows computer. I assume you already know which flavour of Windows you're running on and have already checked it's on the list depicted on top of this page.
Now let's go ahead and look Powershell's is at least version 2. To do this you must open a PowerShell session window by finding the appropriate launcher icon in your Start menu. If you can't find it then simply open a command window using Start -> Run and entering cmd in the input field. Press enter and in the command window simpy type:

`C:\> powershell and press Enter`

This will load the Powershell environment which will display this banner info:

`Windows PowerShell`
`Copyright (C) 2016 Microsoft Corporation. Tutti i diritti sono riservati.`

`PS C:\>`

Notice that the prompt now has "PS" prefix. To check which version of PowerShell you're on simply type:

`PS C:\> $Host.Version.Major` and press Enter

If it returns a value equal (or greater) than 2 then you're ok. You can now close Powershell (and optionally command window) by typing Exit (followed by Enter) as many times it takes to close all the open propmpt windows.

### 7zip 9.20 (or better)
If you have downloaded and installed 7zip with the default settings then you'll find the executable 7z.exe into "%programfiles%\7-Zip" (or "%programfiles(x86)%\7-Zip") . To check it's working open a command window (Start->Run cmd) and, at command prompt type:
"%programfiles%\7-Zip\7z.exe"
You should receive this output

	C:\>"%programfiles%\7-zip\7z.exe"

	7-Zip [64] 16.04 : Copyright (c) 1999-2016 Igor Pavlov : 2016-10-04

	Usage: 7z <command> [<switches>...] <archive_name> [<file_names>...]
		   [<@listfiles...>]

	<Commands>
	  a : Add files to archive
	  b : Benchmark
	  d : Delete files from archive
	  e : Extract files from archive (without using directory names)
	  h : Calculate hash values for files
	  i : Show information about supported formats
	  l : List contents of archive
	  rn : Rename files in archive
	  t : Test integrity of archive
	  u : Update files to archive
	  x : eXtract files with full paths

	<Switches>
	  -- : Stop switches parsing
	  -ai[r[-|0]]{@listfile|!wildcard} : Include archives
	  -ax[r[-|0]]{@listfile|!wildcard} : eXclude archives
	  -ao{a|s|t|u} : set Overwrite mode
	  -an : disable archive_name field
	  -bb[0-3] : set output log level
	  -bd : disable progress indicator
	  -bs{o|e|p}{0|1|2} : set output stream for output/error/progress line
	  -bt : show execution time statistics
	  -i[r[-|0]]{@listfile|!wildcard} : Include filenames
	  -m{Parameters} : set compression Method
		-mmt[N] : set number of CPU threads
	  -o{Directory} : set Output directory
	  -p{Password} : set Password
	  -r[-|0] : Recurse subdirectories
	  -sa{a|e|s} : set Archive name mode
	  -scc{UTF-8|WIN|DOS} : set charset for for console input/output
	  -scs{UTF-8|UTF-16LE|UTF-16BE|WIN|DOS|{id}} : set charset for list files
	  -scrc[CRC32|CRC64|SHA1|SHA256|*] : set hash function for x, e, h commands
	  -sdel : delete files after compression
	  -seml[.] : send archive by email
	  -sfx[{name}] : Create SFX archive
	  -si[{name}] : read data from stdin
	  -slp : set Large Pages mode
	  -slt : show technical information for l (List) command
	  -snh : store hard links as links
	  -snl : store symbolic links as links
	  -sni : store NT security information
	  -sns[-] : store NTFS alternate streams
	  -so : write data to stdout
	  -spd : disable wildcard matching for file names
	  -spe : eliminate duplication of root folder for extract command
	  -spf : use fully qualified file paths
	  -ssc[-] : set sensitive case mode
	  -ssw : compress shared files
	  -stl : set archive timestamp from the most recently modified file
	  -stm{HexMask} : set CPU thread affinity mask (hexadecimal number)
	  -stx{Type} : exclude archive type
	  -t{Type} : Set type of archive
	  -u[-][p#][q#][r#][x#][y#][z#][!newArchiveName] : Update options
	  -v{Size}[b|k|m|g] : Create volumes
	  -w[{path}] : assign Work directory. Empty path means a temporary directory
	  -x[r[-|0]]{@listfile|!wildcard} : eXclude filenames
	  -y : assume Yes on all queries

	C:\>
If you can see this you're ok with 7zip. Close any command prompt by typing exit followed by enter.

### Junction tool (skip if you're on Windows Vista or better)
f you're on Windows XP or Window 2000 you need to have SysInternals Junction Tool installed. I have explained earlier how to get it and where to place it. To test it's working do the following. Open a command prompt window (Start->Run cmd) and type :

    "%programfiles%\SysInternalsSuite\Junction.exe" /accepteula and press Enter

You shoud receive a prompt like this

	Junction v1.05 - Windows junction creator and reparse point viewer
	Copyright (C) 2000-2007 Mark Russinovich
	Systems Internals - http://www.sysinternals.com

	The first usage is for displaying reparse point information, and the
	second usage is for creating or deleting a NTFS junction point:

	usage: C:\Program Files\SysinternalsSuite\junction.exe [-s] [-q] <file or directory>
		   -q     Don't print error messages (quiet)

		   -s     Recurse subdirectories

	usage: C:\Program Files\SysinternalsSuite\junction.exe [-d] <junction directory> [<junction target>]
		   -d     Delete the specified junction
		   example: junction d:\link c:\winnt

If you see this you're ok with Junction. Close any command prompt by typing exit followed by enter.