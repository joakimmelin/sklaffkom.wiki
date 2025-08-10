Installation instructions for SklaffKOM v1.32.1, March 9 1996, February 22 2022, June - August 2025.   

What is SklaffKOM?
------------------ 
SklaffKOM is a computer-based conference system, much like KOM. It's a
command-driven, simple groupware for interuser communication.  For
rules and stuff regarding distribution of the program, see file
COPYING.  This program is dedicated to the memory of Staffan
Bergström, a BBS-user who died much too young.

How to install SklaffKOM on your favorite UN*X system
----------------------------------------------------- 
SklaffKOM was never intended to be portable to every possible UN*X
system around, but it seems to work nice with vanilla BSD and SysV
systems. The program compiles ok with gcc and cc on SunOS, Interactive
Unix, 386BSD, MT_XINU, DG/UX, LINUX, UNIXWARE and ULTRIX. I haven't
tested it on any other systems, but I think it would be quite easy to
get it up and running. Since I don't know very much about what differs
between UNIX-systems, the various #defines are quite braindead. You
probably have to change the #defines in some places for new systems.

Sklaffkom currently compiles without too much fuss on 32-bit FreeBSD 12 or later (recommended!), 64-bit Linux (Alma Linux 9 and Ubuntu) 
and 64-bit macOS 15.5 on ARM. 

Please make sure you read **all these instructions** before attempting to put a Sklaffkom system online. 

**1**. Create a user named "sklaff" on your system. This is the user that
should own all files used by SklaffKOM and it's also the only person
that is allowed to run the "sklaffadm" program for SklaffKOM
administration. You should be able to login as sklaff and get a shell
prompt.

**2**. Unpack this archive somewhere, for example in /usr/local/src.  It
is wise to do this when you are logged in as sklaff. Use for example
the command line "uncompress < sklaff.tar.Z | tar xvof -".

**3**. Configure SklaffKOM. There are a few files you must edit.  First
edit the makefile in the sklaffkom-1.32 directory. If you're not using
gcc, change CC to something else (cc) and modify "-O2" to "-O" in
CFLAGS.  If you compiling Sklaffkom in FreeBSD, please remove 
the ```-lbsd```flag from the following line: 

```LIBS=-lsklaff -lbsd -lm```

Define where you want the sklaff database to reside (default
/usr/local/sklaff, it you change this, you must change in sklaff.h
also) and where you want the exectables to go (default
/usr/local/bin). Also define LIBS as the extra libraries you need.
You must almost certainly change this for untested systems.

The next file to edit is sklaffkom-1.32/sklaff.h. This file defines just
about everything in SklaffKOM. Normally, you just have to change the
following #defines:

Language desired, this is either ENGLISH or SWEDISH. The database
supports multiple languages so you can compile the system once again
after changing this define if you want two different executables, one
for each language. Remember to save to old "sklaffkom"-executable
under a different name first so it won't get overwritten.

MODEM_POOL - this variable contains the name of the terminal server
(for BSD) or tty port (for SYSV) running as a modem pool. You only
have to define this if you want to check if the people reaching
SklaffKOM via the terminal server/tty have paid their fee. If you plan
to setup SklaffKOM for free, define this as something silly (i.e.
"silly").

MODEM_GROUP - Group id for people who must pay to access SklaffKOM
from the MODEM_POOL host/tty. All other groups may access SklaffKOM
for free except INET_GROUP.

INET_GROUP - Group id for people who only can access SklaffKOM from
Internet and not from the MODEM_POOL host/tty. These people don't have
to pay a fee.

If the environment variable TERM is not set or set equal to the
#define NO_TERM the #define SKLAFF_TERM is used for clearing the
screen when SklaffKOM starts up.

All other #defines may be left "as is", but you may want to browse
through them to be sure everything looks ok. If you're planning to run
SklaffKOM from another directory than /usr/local/sklaff, you have to
change a lot of defines in this file, in the section "Files used by
SklaffKOM".

Programs used by SklaffKOM.  Check those and change them if any of
your common programs reside somewhere else or needs options.  "ls" MUST
output the filenames in ONE column, this is "ls -1" for BSD and just
"ls" for SYSV in LSOPTIONS.  The *OPT #defines are quite akward, but I
couldn't find any other way of solving the problem caused by the way
execl works.

You can browse through the "Change nothing below this line..." section
to make sure everything gets defined ok for your system and make
necessary changes.

The rest of sklaff.h contains function prototypes for all functions in
SklaffKOM, both for ANSI C and K&R C.

**4**. Edit SklaffKOMs infofiles. These files reside in sklaffkom-1.32/etc
and contains system-specific information. The files you should edit
are.

inet - File displayed if you're trying to access SklaffKOM from the
MODEM_POOL and belong to the INET_GROUP group.

pay - File displayed if you're trying to access SklaffKOM from the
MODEM_POOL and belong to the MODEM_GROUP group and haven't paid your
fee.

newacct - File displayed by the sklaffacct-program containing a short
presentation of SklaffKOM and instructions for applying for an
account.

news - Newsfile containing news about the system. Updated by "sklaff"
and displayed everytime someone logs in.

info - File displayed with the sklaffkom "information" command.
Contains information about the system in general, i.e. machine, OS,
version and so on.

**5**. Edit the Makefile and define what operating system you want to run 
Sklaffkom on. If Linux. please remove the -Werror compiler flag. Linux
support has been tested on Alma Linux 9 and Ubuntu Linux (some of the later
versions when writing this). 

**6**. Time to compile Sklaffkom. Just type "make" in /sklaffkom-1.32 and wait. You may
have to patch the source files a little to get it through the compiler
if you're running a system we haven't tested. After a few seconds,
or minutes if you are running on old hardware, you should have three 
executables: "sklaffkom","sklaffacct" and "sklaffadm". 
DON'T try to run any of them yet, because it won't work.  

NEVER STRIP SKLAFFKOM, IT NEEDS THE SYMBOL INFORMATION TO RUN.

**7**. Become root and install SklaffKOM with "make install". This copies
all executables to where you defined them to go. Don't worry about
error messages here if they are ignored. 

**8**. Install the database files (still as root). THIS DELETES ANY
PREVIOUS DATABASE FILES, SO BE CAREFUL HERE! Just type "make
installdb". This creates the directories etc, user and db and installs
relevant databases for both swedish and english executables.

**9**. Run "sklaffkom" to start the program (you can't run the program as
root so login as something else). You should get a command prompt and
should be able to end the program with "logout". If everything looks
ok, you have probably made it.

**10**. Normally, users start the program by typing "sklaffkom". If you
like to use captive accounts, set the login shell to "sklaffkom" for every user you DO NOT want to have shell access. 
To make this possible, add this line to /etc/shells (this is in FreeBSD 12 and later): 

/usr/local/bin/sklaffkom  

# Account applications

If you're using captive accounts, you may want to add an account for new users.  Do this by creating a user "account" or "konto" without a password and with "sklaffacct" as login shell. To make this work, please add this to /etc/shells (this is in FreeBSD 12 and later): 

```/usr/local/bin/sklaffacct```

"sklaffacct" allows a person to choose login name and password, then sends the account application by mail to user "sklaff". All account applications are also logged in the file etc/acctlog. Make sure you either login with the "sklaff" account regularly or setup mail forwarding for the user sklaff in /etc/aliases: 

sklaff: youremail@domain.tld

Don't forget to run ```newaliases``` and restart Postfix or Sendmail (Postfix is highly recommended and works fine on FreeBSD and is more or less the standard choice in the Linux world these days). 

See also [this guide](https://github.com/joakimmelin/sklaffkom/wiki/Sklaffkom,-SMTP-and-email) on how to enable internet email in Sklaffkom.

# Sklaffadm

"sklaffadm" if fairly easy to use. Just type "sklaffadm" to get a
list of possible commands.  Use this to delete texts and snoop around
in the database, as well as disable and enable users and change their
paydate (for how long they have paid, in format YYMMDD).

# Online documentation
The user documentation for the system is available with an
online "help" command. Detailed system documentation doesn't exists
yet, but see the file ADDING for information on adding your own
commands to SklaffKOM.

~~**14**. SklaffKOM has a mailinglist called "sklaffkom-list@skom.se".  If
you are interested in discussions about SklaffKOM, please join this
list by mailing "sklaffkom-list-request@skom.se".  For questions and
bug-reports mail "sklaff@skom.se".~~

# SSH access 
Sklaffkom was written in a time where Telnet was still an acceptable way of logging in to remote computers. Today, we'd rather
use ssh instead. If you still want to support Telnet logins for your users, please see number 20 in this document. 

Please edit/add this to /etc/ssh/sshd_config for the user konto (used for applying for a new user account in Sklaffkom. See also instruction 11 in this list): 

Match user konto  
Banner /etc/loginbanner_create_this_yourself\
PasswordAuthentication yes  
ForceCommand /usr/local/bin/sklaffacct  
AllowAgentForwarding no  
AllowTcpForwarding no  
X11Forwarding no

Restart the sshd daemon to put these changes into effect. 

# Harden your SSH access 
To secure regular usage of SSH, please enter these settings into /etc/ssh/sshd_config: 

AllowAgentForwarding no  
AllowTcpForwarding no  
X11Forwarding no

Restart the sshd daemon to put these changes into effect. 

# The .plan file 

**Important, please read this!** The user accounts in Sklaffkom are, as you have probably guessed, regular user accounts in the operating system but with "sklaffkom" set as a login shell instead of sh or bash. 

There is a caveat to that though: Sklaffkom requires a ~/.plan file for each user, i.e user "Joe" will have a /home/joe/.plan file in his home directory. This file is for storing a ".plan" which can be edited from within Sklaffkom.  

Sklaffkom will however crash if this file is not created for each user, regardless if the user actually edits the .plan file or not. 

The .plan file is not created automatically when you create a new user account, and Sklaffkom cannot create it itself. Therefore you must create this file for each user you create and give the file proper ownership (i.e to the user to which it belongs) and proper permissions (0777 should be enough). **If you do not do this, Sklaffkom will crash and the user will be kicked out and, quite possibly, ejected back to the operating systems default shell, which is not good.**

# Enable file transfers

To enable file transfers with SKlaffkom running on Linux and FreeBSD 14 and later, please install and compile ```lrzsz``` from [this repo](https://github.com/loppanloppis/lrzsz.git) and make the following changes to ```sklaff.h```: 

```#define UPLOADPRGM      "/usr/local/bin/lrz"```<br>
```#define ULOPT1          "-Eq"```<br>
```#define DOWNLOADPRGM    "/usr/local/bin/lsz"```<br>
```#define DLOPT1          "-Eq"```<br>
```#define DLOPT2          ""```<br>
```#define DLOPT3          ""```<br>

Binary files for 64-bit Linux and 32-bit FreeBSD are available [here](https://sklaff.dev/files/). 

More information is available [here](https://github.com/joacimmelin/sklaffkom-1.32/pull/28). 

# Install Nethack! 
Yes, you can run Nethack from within Sklaffkom.  Please install Nethack on your system and edit ```commands.c``` to set the correct path to Nethack: 

```char nethack_path[256] = "/usr/local/bin/nethack";  /* default path */```

# Enable Telnet access
Telnet support is a bit tricky these days. To get telnetd to accept incoming connections in Alma Linux 9 and onwards you need Xinetd installed but that has been removed from the Alma Linux 9 repository. For FreeBSD 14 it's doable but not recommended. 

To get Telnet support in FreeBSD 14, please install the telnetd daemon.  

Then edit ```/etc/inetd.conf``` and uncomment the lines for Telnet: 

```telnet  stream  tcp     nowait  root    /usr/local/libexec/telnetd      telnetd```

```telnet stream  tcp6    nowait  root    /usr/local/libexec/telnetd      telnetd```

If you want your Sklaffkom server to answer on another port than the standard port, you can add that service in ```inetd.conf```: 

```mybbs   stream  tcp     nowait  root    /usr/local/libexec/telnetd      telnetd```

Then add the service ```mybbs``` in ```/etc/services```: 

```mybbs             2323/tcp```

It is **highly recommended** (this is not an understatement) you put some sort of bot protection in front of Telnet or your server will be swamped with login attempts from bots.  We recommend the excellent [Botcheck](https://github.com/punktniklas/NiKom/tree/master/Extras/Botcheck). 

# Mandatory conferences

If you wish to force your users to become members in certain confereces (i.e conferences that are of general interest and are of interest to all users), this can be done quite easily: 

1. Run ```sklaffadm conflist```. 
In the list presented, you will see the number of each conference to the absolute left of the list: 
```
root@sklaffkom:/usr/local/sklaff/etc # sklaffadm conflist

  Num     Textintervall  Textantal Liv  M|tesnamn
-------------------------------------------------
   1       1 -      22      22     10   Sklaffkom
   2       1 -      10      10     10   M|tespresentationer
   3       0 -       0       0     10   Presentationer
   4       0 -       0       0     10   Vafan
   5       1 -       2       2     10   [lska {lska {lska
   6       1 -       1       1     10   Hata hata hata
   7       1 -       5       5     10   Information
```

2. Edit ```/usr/local/sklaff/etc/stdconfs``` and enter each number of the conferences that will be mandatory.  Example: 

```
0:
2:
3:
7:
```
Please note that ```0:``` is the users private mailbox and should NEVER be removed from ```/usr/local/sklaff/etc/stdconfs```. 
