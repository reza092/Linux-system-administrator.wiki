# Welcome to the Linux-system-administrator wiki!

Major modules of this programs are
## User accounts: Log in into linux systems
* ### local graphical user interface: 
allows logging in to the local machine, use gun, apps & terminal emulator

* ### remote machine through windows machine: 
using windows RDP and the linux machine's IP address you can log in and use the linux system. This method allows accessing the remote linux using command line.

* ### remote SSH connection:
text based user access
SSH username@ip_address_to_remote_linux_machine

## System documentations
### Basics
* Command line switches: 

>command --help

Manual pages for every commands
>man command

There may be multiple options for a command or almost same command (e.g printf and printf()). For those linux system reference manuals or in-short man page of manual is a great help

>man man
![image](https://github.com/user-attachments/assets/efd2c1ff-3010-4cbf-b055-cd5f849490af)

For executable functions, we need to use 1 in the above options

>man 1 printf
![image](https://github.com/user-attachments/assets/90cf271b-8995-4686-909d-2d4a72c65751)

* In case of forgotten command for a certain function. 

then use apropos to find the relevant command where the part of word matches with the query texts--

>apropos director
![image](https://github.com/user-attachments/assets/50f0ce88-3b14-4248-8801-3bbe14234db7)

in case of manual database is not ready yet, use sudo mandb
However, the apropos command output is complicated and includes various linux system manual's section#
To narrow it to specific useful section we need to include that as options. e.g.

>apropos -s 1,8 director
![image](https://github.com/user-attachments/assets/7ef45dde-45ab-4820-bec1-732edd6aafa0)

* Autocompletion and double tab after a command to get some options (longaname, folder, file etc. not all inclusive)
>systemc tab
>systemctl
>systemctl tab tab
![image](https://github.com/user-attachments/assets/991f9242-556e-400e-9e45-3207ee584c75)

>systemctl list-dep tab (also work for file name and folder names with Tab+Tab+Tab)

![image](https://github.com/user-attachments/assets/abbdeebf-be46-4268-b22d-8e50b9d878a1)

## Files and Directories
### Files and folder access & reading attributes

>ls -a -l /any_dir/next
>ls -alh (h for human readable format)
>ls -rtl
Get help for other functions
>ls --help

### File system
* File system tree
file folder accessed through absolute and relative paths
>







