# Magisk Module with Debug Tools

This repository contains the scripts and executables to trouble shoot issues in Android and all other necessary files for the Magisk module with **DebugTools**.

The executables are compiled for Android on **arm64** CPUs. All binaries are either statically linked or dynamically linked for the standard Android libraries only.
 
The binaries from the Magisk Module are installed in the directory **/system/usr/bin** and for most of them there is a symbolic link in the directory **/system/bin**.

To use one of the binaries from this repository without installing the Magisk module, download the binary from this repository and copy it to the phone into the directory **/data/local/tmp** or any other writable directory with execute permissions enabled.

# Binaries and scripts in this repository and in the Magisk Module

As of **15.12.2026** the Magisk Module contains these binaries and scripts:

The binaries in this GitHub repository are:

| Executable | tpye | version | description |
| ---| ---| ---| ---|
|7zz_26.06|	binary|	26.06|compress or decompress files<br> supports most archive formats,<br> rpm files, filesystem images, executables, etc<br>**7zz** is a symbolic link for this binary|
|7zz_static_26.06|	binary|	26.06|compress or decompress files <br>	this is a statically linked binary |
|ar|	binary|	BinUtils 2.45.50|create, modify, and extract from archives (*.a) |
|as|	binary|	BinUtils 2.45.50 | an assembler |	
|avc2inject| binary | 1.3.4 |a simple program to convert **avc: denied** messages for SELinux violations to magiskpolicy or inject-policy commands
|bash|	binary|	5.2.37(3)| | This is a statically linked binary <br> The symbolic link in /system/bin for this bash binary is sbash.|
|bat|	binary|	0.27.0|	a replacement for bat written in Rust|
|bgrep|	binary|	0.3|	grep for binary files|	
|bmore|	binary|	1.5.0| more for binary files |
|bmore.1.5.0.static | binary | 1.5.0 |is the statically linked binary | 
|bpftool_5.16.0 |	binary|	5.16.0| | 
|bpftool_static_5.16.0 | binary | 5.16.0 | is the statically linked binary |
|btop| binary|	1.4.7 | btop can be used by any user. However, when <br>started by a non-root user, btop can not show network statistics |
|bvi|	binary|	1.5.0| editor for binary files |
|bvi-1.5.0.static | binary | 1.5.0 | this is a statically linked binary |
|cfdisk|	binary|	util-linux 2.40| disk partition manager |
|chcpu|	binary|	util-linux 2.40| |  
|chrt|	binary|	util-linux 2.40| |
|dmesg|	binary|	util-linux 2.40| |
|dua|	binary|	3.1.1 | a replacement for du |
|dust|	binary|	1.2.8| a replacement for du written in Rust |	
|enable_tmux_for_shell_user.sh|	script|	| the script uses the binary magiskpolicy <br>to enable socket access for the user shell	|
|enosys|	binary|	util-linux 2.40|  |
|eza|	binary|	0.23.5| a replacement for ls written in Rust<br> ll is a symbolic link to eza. |
|fd|	binary|	10.5.0|	a replacement for find written in Rust | 
|fdisk|	binary|	util-linux 2.32.81-4852| a disk partition manager |  |
|file|	binary|	5.48|	detect the version of a file<br> the file binary was build with embedded magic db | 
|fsck|	binary|	util-linux 2.40|	|	
|fsmon|	binary|	1.8.8|"Low level filesystem monitor utility for Linux, Android, <br>iOS and macOS."|
|fuser|	binary|	22.14|	|
|gdb_17.2_static|	binary | 	17.2|	GNU debugger <br> This is a statically linked binary |
|gdb_18.1_static|	binary|	18.1|	GNU debugger  <br>d This is a statically linked binary |
|gdisk|	binary|	1.0.3|	disk partition manager | 
|hexcurse|	binary|	1.60.0|	a hex editor|	
|hexdump|	binary|	20181221|	|
|htop|	binary|	3.5.3 |	This is a statically linked binary; <br> the default config file for this binary is /data/local/tmp/etc/htoprc. |
|inotifywait|	binary|	4.23.9.0|	"inotify-tools is a library and a set of command-line programs<br> providing a simple interface to inotify. "<br>see https://github.com/inotify-tools/inotify-tools |	
|inotifywatch|	binary|	4.23.9.0|	"inotify-tools is a library and a set of command-line programs <br>providing a simple interface to inotify." <br>see https://github.com/inotify-tools/inotify-tools |	
|killall|	binary|	22.14|	|	
|ld|	binary|	BinUtils 2.45.50 | a linker |
|less|	binary|	661| a replacement for more |
|lessecho|	binary|	1.15|	|
|lesskey|	binary|	661|	|	
|list_bind_mounts.sh|	script|	1.3.1| see [How to list bind mounts](http://bnsmb.de/My_HowTos_for_Android.html#How_to_list_bind_mounts) |	
|losetup|	binary|	util-linux 2.40| this is a statically linked binary	|
|nm|	binary|	BinUtils 2.45.50 |	|
|lsblk|	binary|util-linux 2.40|	|	|
|lsclocks|	binary|	util-linux 2.40|	|
|lscpu|	binary|	util-linux 2.40|	|
|lsipc|	binary|	util-linux 2.40| |	
|lsirq|	binary|	util-linux 2.40| |
|lsof|	binary|	4.99.4|	|	
|ltrace|binary|	0.8.1|	"ltrace intercepts and records dynamic library calls which are<br> called by an executed process and the signals received by <br>that process.<br> It can also intercept and print the system calls<br> executed by the program."	<br>ltrace_static is a statically linked binary |
|mount|	binary|	util-linux 2.40|this is a statically linked binary |
|mount_dynamic_partitions|	binary|	1.1.0| see [here](http://bnsmb.de/My_HowTos_for_Android.html#How_to_mount_the_root_filesystem__and_other_dynamic_partitions_in_Android_in_readwrite_mode) for details|
|myfile |script| 1.0.0 | a wrapper script for file| 
|myldd |script|	03.10.2026 2.2.1 |a wrapper script for ldd; <br>see [How to list the libraries needed by a binary](https://bnsmb.de/My_HowTos_for_Android.html#How_to_list_the_libraries_needed_by_a_binary) 
|namei|	binary|	util-linux 2.40|	|
|nano|	binary|	9.3|	Visual editor<br>	this is a statically linked binary | 
|ncat|	binary|	7.93|	swiss army knife for network connections|
|ngrep|binary|	V1.49| a grep for network packages|	
|nm|	binary|	BinUtils 2.45.50 |	|
|nmon|binary|16t | | 
|numfmt| binary|	Coreutils 9.12|	|	|
|objdump|	binary|	BinUtils 2.45.50|	display information from object files|	
|objcopy|	binary|	BinUtils 2.45.50 	| copy and translate object files|	
|omnidiff|binary|0.7.0|enhanced diff command | 
|pagemon|	binary|	0.02.06|	pagemon is a viewer for the memory|	
|patchelf|	binary|	0.19.1 | | 	
|pik| binary | 1.0.1-android | an interactive process killer <br> the original source code is here https://github.com/jacek-kurlit/pik |
|pipesz|binary|	util-linux 2.40|	|	 
|prlimit|	binary|	util-linux 2.40|  |	
|procps, etc|	binary|	3.3.17 | see the <a href="#procps">details below</a>	|  
|procs|	binary|	0.14.12|	a replacement for ps written in Rust 	|
|pstree|	binary|	22.14 |	|	
|ranlib|binary|	BinUtils 2.45.50 | generate an index to an archive (*.a)	 |
|readelf|	binary|	BinUtils 2.45.50 | display information about ELF files	|
|rev|	binary|	util-linux 2.40|		|
|repgrep | binary | 0.17.1 | an interactive wrapper for ripgrep<br>rgr is a symbolic link to this binary
|ripgrep|	binary|	16.0|	a better grep <br>rg is a symbolic link for ripgrep |
|script|	binary|	util-linux 2.40|	copy STDOUT and STDERR of an CLI session to a file|	
|sfdisk|	binary|	util-linux 2.40|	a disk partition manager 	|
|sqlite3|	binary|	3.53.4|	|	
|strace|	binary|	7.3|	trace system calls and signals|
|strip|	binary|	BinUtils 2.40 |	discard symbols and other data from object files|
|sudo|	script||wrapper script for "su -c "|	
|swapon|	binary|	BinUtils 2.42.1|	| 	
|tcpdump|	binary|	4.99.1|	dump traffic on a network | 
|tmux|	binary|	3.8a|	screen multiplexer ; see the <a href="#tmux">details below</a> |
|uname26|	binary|	util-linux 2.40|	|	
|umount|	binary|	util-linux 2.40 |	this is a statically linked binary |
|waitpid|	binary|	util-linux 2.40|	|
|wipefs|	binary|	util-linux 2.40|	|
|xcp|	binary|	0.24.8|	a companion for the cp command |
|zramctl|	binary|	zramctl from util-linux 2.42.1 (android-1)|	|	see [this guide](http://bnsmb.de/My_HowTos_for_Android.html#How_to_use_a_compressed_zram_device_as_swap_device_in_Android) for the documentation for zramctl |

## Notes

Keep in mind, that **statically linked binaries** in Android can NOT use hostname resolution via DNS.




Tools for troubleshooting network issues are available in the [Magisk Module with Network Tools](http://bnsmb.de/Magisk_Modules.html#Documentation_for_the_Magisk_Module_with_the_network_tools).

Further scripts for maintaining Android are available in the [Magisk Module with my scripts](http://bnsmb.de/Magisk_Modules.html#Documentation_for_the_Magisk_Module_with_my_scripts).

-----

# Details for some of the tools

----
## procs

<a name=procps></a>

The executables from **procps** are in the directory **/system/usr/procps-3.3.17** after installing the Magisk module:
```
[xtrnaw7@t15g /data/develop/android/ModuleSrc/DebugTools]$ date
Sun Sep  6 10:07:40 AM CEST 2026
[xtrnaw7@t15g /data/develop/android/ModuleSrc/DebugTools]$

[xtrnaw7@t15g /data/develop/android/ModuleSrc/DebugTools]$ ls system/usr/procps-3.3.17/
free  kill  pgrep  pidof  pkill  pmap  ps  pwait  pwdx  slabtop  sysctl  tload  top  uptime  vmstat  w  watch
[xtrnaw7@t15g /data/develop/android/ModuleSrc/DebugTools]$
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
Sat Oct  3 20:46:54 CEST 2026
ASUS_I006D:/ $

ASUS_I006D:/ $  ls -l /system/bin/*linux_utils 
lrwxrwxrwx 1 root root 15 1970-01-20 14:55 /system/bin/chrt.linux_utils -> ../usr/bin/chrt
lrwxrwxrwx 1 root root 16 1970-01-20 14:55 /system/bin/dmesg.linux_utils -> ../usr/bin/dmesg
lrwxrwxrwx 1 root root 18 1970-01-20 14:55 /system/bin/losetup.linux_utils -> ../usr/bin/losetup
lrwxrwxrwx 1 root root 16 1970-01-20 14:55 /system/bin/mount.linux_utils -> ../usr/bin/mount
lrwxrwxrwx 1 root root 17 1970-01-20 14:55 /system/bin/swapon.linux_utils -> ../usr/bin/swapon
lrwxrwxrwx 1 root root 17 1970-01-20 14:55 /system/bin/umount.linux_utils -> ../usr/bin/umount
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
|xcp |	https://github.com/tarka/xcp | | 	
| zramctl | https://github.com/bnsmb/Tools-for-Android/tree/main/zramctl | | 

