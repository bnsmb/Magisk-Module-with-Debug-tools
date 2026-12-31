# Magisk Module with Debug Tools

This repository contains the scripts and executables to trouble shoot issues in Android and all other necessary files for the Magisk module with **DebugTools**.

The executables are compiled for Android on **arm64** CPUs. All binaries are either statically linked or dynamically linked for the standard Android libraries only.
 The binaries should work in **Android 13** and newer versions; they may also work in older Android versions.
 
The binaries from the Magisk Module are installed in the directory **/system/usr/bin** and for most of them there is a symbolic link in the directory **/system/bin**.

To use one of the binaries from this repository without installing the Magisk module, download the binary from this repository and copy it to the phone into the directory **/data/local/tmp** or any other writable directory with execute permissions enabled.

The changelog for the files in the repository is in the file <a href="./CHANGELOG">CHANGELOG</a>

The ZIP file with the Magisk Module is on the release page, the filename is **DebugTools_<module_version>.zip**, for example: **DebugTools_9.3.4.20.zip**

To create a ZIP file with the Magisk Module you can also download the repository and execute the script **create_zip.sh** in the directory with the files from this repository.

Or you fork this GitHub repository and use the GitHub Action "**Release**" to create a new release


# Binaries and scripts in this repository and in the Magisk Module

As of **30.12.2026** the repository contains these binaries and scripts:

The binaries and scripts in this GitHub repository in the directory **system/usr/bin** are:

| executable | tpye | version | description |
| ---| ---| ---| ---|
|7zz_26.06|	binary|	26.06|compress or decompress files<br> supports most archive formats,<br> rpm files, filesystem images, executables, etc<br>**7zz** is a symbolic link for this binary|
|7zz_static_26.06|	binary|	26.06|	this is a statically linked **7zz** binary |
|ar|	binary|	BinUtils 2.45.50|create, modify, and extract from archives (*.a) |
|as|	binary|	BinUtils 2.45.50 | an assembler |	
|avc2inject| binary | 1.3.4 |a simple program to convert **avc: denied** messages for SELinux violations to **magiskpolicy** or **sepolicy-inject** commands
|bash|	binary|	5.2.37(3)| see the <a href="#bash">details below</a><br> The symbolic link in **/system/bin** for this bash binary is **sbash**  <br> This is a statically linked binary |
|bat|	binary|	0.27.0|	a replacement for **cat**|
|bgrep|	binary|	0.3|	grep for binary files|	
|bmore|	binary|	1.5.0| more for binary files |
|bmore.1.5.0.static | binary | 1.5.0 |this is the statically linked binary | 
|bpftool |	binary|	5.16.0| see [this guide](http://bnsmb.de/Compiling_programs_for_Android.html#mozTocId930714) for a usage example for **bpftool**| 
|bpftool_static_5.16.0 | binary | 5.16.0 | this is the statically linked binary |
|btop| binary|	1.4.7 | **btop** can be used by any user. However, when <br>started by a non-root user, **btop** can not show network statistics in Android |
|bvi|	binary|	1.5.0| editor for binary files |
|bvi-1.5.0.static | binary | 1.5.0 | this is a statically linked binary |
|cfdisk|	binary|	util-linux 2.40| disk partition manager |
|chcpu|	binary|	util-linux 2.40| configure CPUs in a multi-processor system |  
|chrt|	binary|	util-linux 2.40| show or change the real-time scheduling attributes of a process |
|dmesg|	binary|	util-linux 2.40| view kernel messages|
|dua|	binary|	3.1.1 | a replacement for **du**  |
|dust|	binary|	1.2.8| a replacement for **du** |	
|enable_tmux_for_shell_user.sh|	script|	| the script uses the binary **magiskpolicy** <br>to enable socket access for the user shell	|
|enosys|	binary|	util-linux 2.40|  |
|eza|	binary|	0.23.5| a replacement for **ls**<br> **ll** is a symbolic link to **eza** |
|fd|	binary|	10.5.0|	a replacement for **find**  | 
|fdisk|	binary|	util-linux 2.32.81-4852| a disk partition manager |  |
|file|	binary|	5.48|	detect the type of a file<br> the file binary was build with embedded magic db | 
|fsck|	binary|	util-linux 2.40| file system check for ext2/3/4 filesystems	|	
|fsmon|	binary|	1.8.8|a low level filesystem monitor utility |
|fuser|	binary|	22.14|	show which processes use the named files, sockets, or filesystems |
|gdb_181.1 |	binary | 	18.1|	GNU debugger <br> **gdb** is a symbolic link for this binary |
|gdb_18.1_static|	binary|	18.1|	GNU debugger <br>This is a statically linked binary |
|gdisk|	binary|	1.0.3|	disk partition manager | 
|hexcurse|	binary|	1.60.0|	a hex editor|	
|hexdump|	binary|	20181221|	|
|htop|	binary|	3.5.3 |	better **top**<br>the default config file for this binary is <br>/data/local/tmp/etc/htoprc<br>This is a statically linked binary; |
|inotifywait|	binary|	4.23.9.0|	Wait for a particular event on a file or set of files <br>see https://github.com/inotify-tools/inotify-tools |	
|inotifywatch|	binary|	4.23.9.0|	Gather filesystem usage statistics <br>see https://github.com/inotify-tools/inotify-tools |	
|killall|	binary|	22.14|	|	
|knife | binary | 1.8.3 | a disassembler| 
|ld|	binary|	BinUtils 2.45.50 | a linker |
|less|	binary|	710 | a replacement for more |
|lessecho|	binary|	1.15|	|
|list_bind_mounts.sh|	script|	1.3.1| see [How to list bind mounts](http://bnsmb.de/My_HowTos_for_Android.html#How_to_list_bind_mounts) |	
|load_policy|binary|1.0.0|load the SELinux policy from a file |
|losetup|	binary|	util-linux 2.40| Associate a loopback device with a file, or show current file (if any) associated with a loop device<br>this is a statically linked binary	|
|lsblk|	binary|util-linux 2.40|	List information about block devices |
|lsclocks|	binary|	util-linux 2.40|	display system clocks |
|lscpu|	binary|	util-linux 2.40|	Display information about the CPU architecture |
|lsipc|	binary|	util-linux 2.40| Show information on IPC facilities |	
|lsirq|	binary|	util-linux 2.40|Utility to display kernel interrupt information |
|lsof|	binary|	4.99.4|	list open files |	
|ltrace|binary|	0.8.1|	Trace library calls of a given program	<br>ltrace_static is a statically linked binary |
|mount|	binary|	util-linux 2.40| mount filesystems <br>this is a statically linked binary |
|mount_dynamic_partitions|	binary|	1.1.0| see [here](http://bnsmb.de/My_HowTos_for_Android.html#How_to_mount_the_root_filesystem__and_other_dynamic_partitions_in_Android_in_readwrite_mode) for details|
|myfile |script| 1.1.0 | a wrapper script for **file**| 
|myldd |script|	2.2.1 |a wrapper script for **ldd**; <br>see [How to list the libraries needed by a binary](https://bnsmb.de/My_HowTos_for_Android.html#How_to_list_the_libraries_needed_by_a_binary) 
|namei|	binary|	util-linux 2.40|	Follow a pathname until a terminal point is found |
|nano|	binary|	9.4|	Visual editor<br>	this is a statically linked binary | 
|ncat|	binary|	7.93|	swiss army knife for network connections|
|ngrep|binary|	V1.49| a grep for network packets |	
|nm|	binary|	BinUtils 2.45.50 |	 List symbols in file(s) |
|nmon|binary|16t | system monitor | 
|numfmt| binary|	Coreutils 9.12|	format a number |
|objdump|	binary|	BinUtils 2.45.50|	display information from object files|	
|objcopy|	binary|	BinUtils 2.45.50 	| copy and translate object files|	
|omnidiff|binary|0.7.0|enhanced diff command | 
|pagemon|	binary|	0.02.06|	pagemon is a viewer for the memory|	
|patchelf|	binary|	0.19.1 | patch an executable | 	
|pik| binary | 1.0.1-android | an interactive process killer <br> the original source code is here https://github.com/jacek-kurlit/pik |
|prlimit|	binary|	util-linux 2.40|  Show or change the resource limits of a process |	
|procps, etc|	binary|	3.3.17 | see the <a href="#procps">details below</a>	|  
|procs|	binary|	0.14.12|	a replacement for **ps** 	|
|pstree|	binary|	22.14 |	Display a tree of processes |	
|ranlib|binary|	BinUtils 2.45.50 |  Generate an index to speed access to archives (*.a)	 |
|readelf|	binary|	BinUtils 2.45.50 | display information about ELF files	|
|rev|	binary|	util-linux 2.40|	Reverse lines characterwise	|
|repgrep | binary | 0.17.1 | an interactive wrapper for **ripgrep**<br>**rgr** is a symbolic link to this binary
|ripgrep|	binary|	16.0|	a better **grep** <br>**rg** is a symbolic link for **ripgrep** |
|script|	binary|	util-linux 2.40|	copy STDOUT and STDERR of an CLI session to a file|	
|sfdisk|	binary|	util-linux 2.40|	a disk partition manager 	|
|sqlite3|	binary|	3.53.4|	process sqlite3 databases |	
|strace|	binary|	7.3|	trace system calls and signals|
|strip|	binary|	BinUtils 2.40 |	discard symbols and other data from object files and executables |
|sudo|	script||wrapper script for 'su -c [command]'|	
|swapon|	binary|	BinUtils 2.42.1|	Enable devices and files for paging and swapping | 	
|tcpdump|	binary|	4.99.7|	dump traffic on a network | 
|tmux|	binary|	3.8b for Android |	screen multiplexer ; see the <a href="#tmux">details below</a> |
|tmux_3.8a_static | 3.8a | statically linked **tmux** binary |
|uname26|	binary|	util-linux 2.40|	Change the reported architecture and set personality flags |	
|umount|	binary|	util-linux 2.40 |	umount a filesystem<br>this is a statically linked binary |
|vim | binary  | 9.2.1588 | |
|waitpid|	binary|	util-linux 2.40| wait until a process ends	|
|wipefs|	binary|	util-linux 2.40|	Wipe signatures from a device |
|xcp|	binary|	0.24.8|	a companion for the **cp** command |
|zramctl|	binary|	zramctl from util-linux 2.42.1 (android-1)|	Set up and control zram devices <br> see [this guide](http://bnsmb.de/My_HowTos_for_Android.html#How_to_use_a_compressed_zram_device_as_swap_device_in_Android) for the documentation for zramctl |

## Notes

Keep in mind, that **statically linked binaries** in Android can NOT use hostname resolution via DNS.




Tools for troubleshooting network issues are available in the [Magisk Module with Network Tools](https://github.com/bnsmb/Magisk-Module-with-network-tools/).


Further scripts for maintaining Android are available in the [Magisk Module with my scripts](http://bnsmb.de/Magisk_Modules.html#Documentation_for_the_Magisk_Module_with_my_scripts).

Another GitHub repository with binaries for Android is [https://github.com/bnsmb/binaries-for-Android](https://github.com/bnsmb/binaries-for-Android/)

-----

# Details for some of the tools

----
## bash

<a name=bash></a>

In most bash binaries for Android I know file permission tests like
```
[ -x /bin/sh ] && echo "execution permission is set"
[ -r /bin/sh ] && echo "read permission is set"
```
do not work for non-root users for some files (the tests work if **bash** is executed by the **root** user).

This "bug" is fixed in the **bash** executable in this Magisk module.

----
## procs

<a name=procps></a>

The executables from **procps** are in the directory **/system/usr/procps-3.3.17** after installing the Magisk module:
```
ASUS_I006D:/ $ date
Tue Dec 15 13:53:37 CET 2026
ASUS_I006D:/ $ 

ASUS_I006D:/ $ ls /system/usr/procps-3.3.17/                                                                                                                                                                                 
free  kill  pgrep  pidof  pkill  pmap  ps  pwait  pwdx  slabtop  sysctl  tload  top  uptime  vmstat  w  watch
ASUS_I006D:/ $ 
ASUS_I006D:/ $ 
```

----
## tmux

<a name=tmux></a>

If using **tmux** without the Magisk Module you must correct the SELinux policies manually to allow the user shell to run **tmux**.
Without these changes root access is required to run **tmux** in adb sessions.

The necessary SELinux policy changes for running **tmux** as user **shell** are done in the **service.sh** script of the module

To manually correct the SELinux policy the script **enable_tmux_for_shell_user.sh** can be used

An example config file for **tmux** is : **/system/etc/example_tmux.conf**

Note that the SELinux policy changes are NOT necessary for running **tmux** as application user (e.g. in a Termux shell or other local shells) but you must change the socket path to a directory writable by the user in the other shell e.g.
```
tmux -S $PWD/tumx_socket
```

The **tmux** binary in this Magisk Module searches the config files in this order:
```
/system/etc/tmux.conf
~/.tmux.conf
$XDG_CONFIG_HOME/tmux/tmux.conf
~/.config/tmux/tmux.conf
```

The **tmux** binary creates the sockets in 

**/data/local/tmp/**


**tmux** is dynamically linked (but only for the standard Android OS libraries); **tmux_3.5a_static** is a statically linked tmux binary. 
Note that hostname resolution via DNS does not work in **tmux** session if the statically linked tmux binary is used.

----
## util-linux

<a name=util-linux></a>

To use one of the binaries from **util-linux** package that is already part of the standard Android OS, use either the fully qualified path, e.g.
```
/system/usr/bin/mount
```
or the symbolic link with special name for the binary:
```
ASUS_I006D:/ $ date
Tue Dec 15 14:00:34 CET 2026
ASUS_I006D:/ $ 
ASUS_I006D:/ $ ls -l /system/bin/*linux_utils
lrwxrwxrwx 1 root root 15 1970-04-03 05:16 /system/bin/chrt.linux_utils -> ../usr/bin/chrt
lrwxrwxrwx 1 root root 16 1970-04-03 05:16 /system/bin/dmesg.linux_utils -> ../usr/bin/dmesg
lrwxrwxrwx 1 root root 15 1970-04-03 05:16 /system/bin/file.linux_utils -> ../usr/bin/file
lrwxrwxrwx 1 root root 18 1970-04-03 05:16 /system/bin/losetup.linux_utils -> ../usr/bin/losetup
lrwxrwxrwx 1 root root 16 1970-04-03 05:16 /system/bin/mount.linux_utils -> ../usr/bin/mount
lrwxrwxrwx 1 root root 17 1970-04-03 05:16 /system/bin/swapon.linux_utils -> ../usr/bin/swapon
lrwxrwxrwx 1 root root 17 1970-04-03 05:16 /system/bin/umount.linux_utils -> ../usr/bin/umount
ASUS_I006D:/ $ 
``` 

----
# Source code for the tools

|  Tools |	Source |	Comment| 
|---|---|---|
|GNU BinUtils|	https://www.gnu.org/software/binutils/ | |
|GNU Core utils|	https://github.com/coreutils/coreutils| |
|GNU util-linux|	https://github.com/util-linux/util-linux/|	 |
|avc2inject| https://github.com/bnsmb/Tools-for-Android/tree/main/avc2inject | | 
|bat|	https://github.com/sharkdp/bat |	| 
|bgrep|	https://github.com/tmbinc/bgrep |	|
|bvi, bmore|	https://bvi.sourceforge.net/ |	 |
|btop|	https://github.com/aristocratos/btop | |
|dua |	https://github.com/Byron/dua-cli | |
|dust|	https://github.com/bootandy/dust | |
|eza| 	https://github.com/eza-community/eza |	| 
|fd|	https://github.com/sharkdp/fd |	|
|file|	https://github.com/file | |	
|fsmon|	https://github.com/nowsecure/fsmon | | 
|gdb|	https://sourceware.org/gdb/ |	| 
|hexcurse|	https://github.com/LonnyGomes/hexcurse | |
|hexdump|	https://github.com/wahern/hexdump |	|
|htop|	https://github.com/htop-dev/htop | |
|knife| https://github.com/bl4ckr0ss3/knife | | 
|load_policy | https://github.com/bnsmb/Tools-for-Android/tree/main/load_policy | | 
|ltrace|	https://gitlab.com/cespedes/ltrace |  |
|inotifywait, inotifywatch|	https://github.com/inotify-tools/inotify-tools | |
|mount_dynamic_partitions|	https://github.com/bnsmb/parse-android-dynparts-for-Android | 	|
|ncat|	https://nmap.org/ncat/ | | 
|nmon| https://nmon.sourceforge.io | | 
|omnidiff| https://github.com/ivankovic/omnidiff | | 
|ngrep|	https://ngrep.sourceforge.net/usage.html | |
|pagemon|	https://github.com/ColinIanKing/pagemon |  |
|patchelf|	https://github.com/nixos/patchelf |	| 
|pik| https://github.com/jacek-kurlit/pik | |
|procs|	https://github.com/dalance/procs |	|
|procps|	https://sourceforge.net/projects/procps-ng | | 	
|ptree, fuser, killall |	https://github.com/acg/psmisc|	|
|repgrep| https://github.com/acheronfail/repgrep | | 
|ripgrep| 	https://github.com/BurntSushi/ripgrep |	|
|sqlite3|	https://www.sqlite.org/ |	|
|strace|	https://strace.io | |  
|tcpdump|	https://www.tcpdump.org/ |  |
|tmux|	https://github.com/tmux/tmux/wiki |	|
|vim | https://vim.org | | 
|xcp |	https://github.com/tarka/xcp | | 	
|zramctl | https://github.com/bnsmb/Tools-for-Android/tree/main/zramctl | | 

