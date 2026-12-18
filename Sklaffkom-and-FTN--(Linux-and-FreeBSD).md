FTN (Fidonet Technology Networks) is the collective name of different messaging networks, in many ways similar to Usenet, that is based on a specific base of standards collectively known as FTN. 

Sklaffkom now has support for these technologies and thus making it possible for Sklaffkom to become a node in one of the many different messaging networks still (semi) active. 

This guide describes to make this work. This guide does however not describe how you apply for membership and a node number in each of these messaging networks since the application process is different for each one.  You'll figure it out. 

Examples of message networks includes [FsxNet](https://github.com/fsxnet), [Fidonet](https://www.fidonet.org/), [AmigaNet](https://amiganet.vlzn.nl/index.php), and so on. There are plenty to choose from, however most of them are dormant or nearly abandoned - much like Usenet. If you would take our advice - start with FsxNet, it's friendly and easy to get started with. If you are looking for a daily dose of pain and abuse, choose Fidonet and participate in the Fidonews echo. You have been warned. 

## Additional software

You need some more software to get this working. The first thing you need to figure out is how to get [Binkd](https://github.com/pgul/binkd) to work. Binkd (or "The Binkley Daemon") is what is called a "mailer" - it's the transport mechanism to recieve and send messages to and from your Sklaffkom system and it operates via it's own protocol (the Binkd protocol). Back in ye olden days (*sits down on the back porch and lights up a pipe*) mailers like [FrontDoor](https://defsol.com/) and [BinkleyTerm](http://www.bbsdocumentary.com/library/PROGRAMS/FRONTENDS/BINKLEYTERM/) used analogue modems and the POTS ("Plain Old Telephone System") to transmit this data and even while you technically can get both these software packages to work over TCP/IP, they do not support Linux. 

Binkd supports both Linux and FreeBSD, it's well tested and solid as a rock. So we'll go with Binkd. Hell, Binkd is ported to everything from AmigaOS and OS/2 to Windows NT and onwards. 

(Rumor has it there is a [Linux version of FrontDoor in the works](https://reboot.defsol.com). We'll update this guide when it becomes available.)

You also require a "Tosser" - this is a piece of software that takes the incoming message packages recieved by Binkd, sorts them and puts them in the right directory and also collects outgoing messages and puts them in the correct directory for Binkd to send out to the world. Any sane person will use Crashmail, and so will we. Please note that Sklaffkom does not support the otherwise excellent JAM message database - we can only deal with files in the plain old .MSG format so any tosser that does not support that will not work. 

Last but not least, you need software to unpack and pack the message packages. Some FTN networks still require this, some don't. This is a legacy thing from when these transfers was made via POTS and phone calls was expensive.  Zip and Unzip are readily available in most Linux distributions, Lharc is not.  More on compiling Lharc in the end of this guide. 

### Compile Binkd on Rocky Linux 

If you are one of the unfortunate souls who thinks using Ubuntu Linux is a good idea, then you can simply install Binkd from the regular apt repo. FreeBSD also has Binkd in it's package repo (```pkg install net/binkd```). 

If you however value stability, order, stability and thinks long beards are a good thing, then you can use Rocky Linux 10 and you have to compile the damn thing yourself. 

This is however not very hard. 

Start by cloning the Binkd repo by running ```git clone https://github.com/pgul/binkd``` to somewhere reasonable. ```/usr/local/src``` for example. 

Go into the Binkd directory and copy the correct config files for the Unix like operating systems by entering ```cp mkfls/unix/* .```.  Then run ```./configure``` and unless you have messed up something in your Sklaffkom system, this stage will pass without any drama.  Then run ```make``` and check for any errors, again - this should run without any drama - maybe a warning or two but you can probably ignore them for now. Then run ```make install```. 

## Configure Binkd

Create a directory for the Binkd configuration file. I recommend ```/etc/binkd```. Copy ```/usr/local/etc/binkd.conf-dist``` to ```/etc/binkd/bind.conf```. Create a directory structure for incoming and outgoing messages - we recommend putting this in ```/ftn```. Check ```/etc/binkd.conf``` for all directories required and check and double check you have removed the ```~``` from each path in ```/etc/binkd.conf```. 

This is a working example of a binkd.conf file. **Make sure you change all settings (paths, node numbers, etc) to match your own. Do not use this file as-is!**

```
log /var/log/binkd
loglevel 6

domain fsxnet /ftn/outbound 21
address your-node-number@fsxnet
sysname "Sklaffkom"
location "Vallentuna, Sweden"
sysop "Joakim Melin"
nodeinfo 115200,TCP,BINKP
conlog 4
try 10
hold 10m
send-if-pwd
percents
printq
backresolv
pid-file /ftn/binkd.pid
inbound /ftn/inbound
inbound-nonsecure /ftn/inbound
temp-inbound /ftn/inbound-temp
minfree 2048
minfree-nonsecure 2048
kill-dup-partial-files
kill-old-partial-files 1d
kill-old-bsy 12h
exec "crashmail toss settings /etc/binkd/crashmail.prefs" *
prescan
# passwords ~/ftn/binkd/passwords
defnode -nd *
```

**Please make note of this line in the above binkd.conf example**: 

```
exec "crashmail toss settings /etc/binkd/crashmail.prefs" *
```
This means that any time Binkd recieves a message package, it will run Crashmail and "toss" the messages into the correct directory. 

You also need to make sure Crashmail scans for outgoing packages regurarely by putting something like this in Crontab: 

```*/5 * * * * sh /usr/bin/crashmail scan settings /etc/binkd/crashmail.prefs >/dev/null 2>&1```

More on configuring Crashmail later in this guide. 

### systemd file for Binkd. Modify for your system if needed. 

```
[Unit]
Description=binkd
Documentation=man:binkd(8)
After=network.target

[Service]
Restart=on-failure
ExecStart=/usr/local/sbin/binkd /etc/binkd/binkd.conf -q -C
ExecReload=/bin/kill -HUP $MAINPID
User=root
Group=root

[Install]
WantedBy=multi-user.target
```
## Install and compile Crashmail

Crashmail was written in ye olden times by Johan Billing for the Amiga. Later it was ported to Linux and sometimes goes under the name "Crashmail II".  If you are using Ubuntu Crashmail II will probably still be available in the official Ubuntu repo (at least that was the case in Ubuntu 22.04.5 LTS).  If you are using some other Linux distribution (i.e any RHEL derivate) then you need to compile Crashmail. 



Clone this Git repo: 

```
git clone https://github.com/loppanloppis/crashmail
``` 
Move in to the ``` crashmail```  directory and run ``` make linux```.  This will place the binary files in ```/bin``` in the crashmail directory. Copy all those files to wherever you want to run them (```/usr/local/bin``` is usually a good idea). 

### Configure Crashmail

This is a working ```crashmail.prefs``` file.  Again: **Make sure you change all settings (paths, node numbers, etc) to match your own. Do not use this file as-is!**.  Also note:  Sklaffkom reads the information about your node numbers in every FTN network you are a member of from ```crashmail.prefs```. 

```
SYSOP "Joakim Melin"

LOGFILE /var/log/crashmail.log
LOGLEVEL 6

DUPEFILE /ftn/crashmail.dupes 200
DUPEMODE BAD

LOOPMODE IGNORE

MAXPKTSIZE 0
MAXBUNDLESIZE 0

DEFAULTZONE 21

DEFAULTORIGIN "Sklaffkom (sklaffkom.se, Vallentuna Sweden)"

; Paths

INBOUND /ftn/inbound
OUTBOUND /ftn/outbound
STATSFILE /etc/binkd/CrashMail.stats
TEMPDIR /ftn/tmp/
CREATEPKTDIR /ftn/tmp/
PACKETDIR /ftn/packets/

STRIPRE
FORCEINTL
ANSWERRECEIPT
ANSWERAUDIT
CHECKSEENBY
PATH3D
MSG_HIGHWATER
IMPORTAREAFIX
BOUNCEPOINTS
IMPORTSEENBY
AREAFIXREMOVE
ADDTID
ALLOWRESCAN
GROUPNAME A Default
PACKER LHA "/usr/local/bin/lha a %a %f" "lha x -m -M %a #?.pkt" ??-lh?-
PACKER LZH "/usr/local/bin/lha -0 a %a %f" "lha x -m -M %a #?.pkt" ??-lh?-
PACKER ZIP "/usr/bin/zip %a %f" "/usr/bin/unzip -j %a" PK
AKA YOUR-NODE-NUMBER
DOMAIN "Fsxnet"
NODE YOUR-HUB-NODE-NUMBER "" "" PACKNETMAIL AUTOADD CRASH
NODE YOUR-NODE-NUMBER "" "" AUTOADD
AREAFIXHELP /etc/ftn/areafixhelp.doc
AREAFIXMAXLINES 0
AREAFIXNAME AreaFix
AREAFIXNAME AreaMgr
AREAFIXNAME CrashMail

ROUTE 21:*/*.* YOUR-HUB-NODE-NUMBER YOUR-NODE-NUMBER

NETMAIL "NETMAIL" YOUR-NODE-NUMBER MSG /ftn/netmail LATIN-1 DEFAULT

AREA "FSX_GEN" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_GEN LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_DAT" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_DAT LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_MAG" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_MAG LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_NET" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_NET LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_BOT" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_NET LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_GAMING" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_GAMING LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_VIDEO" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_VIDEO LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_RETRO" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_RETRO LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_BBS" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_BBS LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_MUSIC" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_MUSIC LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_MYS" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_MYS LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_HAM" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_HAM LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_ENG" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_ENG LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_CRY" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_CRY LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_TST" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_TST LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER

AREA "FSX_ADS" YOUR-NODE-NUMBER MSG /ftn/echomail/FSX_ADS LATIN-1 DEFAULT
EXPORT YOUR-HUB-NODE-NUMBER
```
Note that the directory for each echo (example: ```/ftn/echomail/FSX_ADS```) needs to named exactly like the echo is named for Sklaffkom to be able to import any messages. More on that later. 

## Configure Sklaffkom for FTN-based networks

Make sure you have downloaded the latest code for Sklaffkom from [this repo](https://github.com/joakimmelin/sklaffkom). 

Edit ```sklaff.h``` accordingly and take note of this line: 
```
#define FTN_SPOOL   "/ftn/echomail"
#define FTN_NETMAIL_SPOOL "/ftn/netmail" 
```
Change this path to wherever you intend to store the FTN message files.  As you may note in our ```crashmail.prefs``` example above, we store each FTN based conferance in ```/ftn/echomail/conferance_name``` and these two settings are therefor connected and must both be correct. 

After you have compiled and installed the new version of Sklaffkom (make sure to copy the updated ```help.swe``` and ```help.eng``` directories to ```/usr/local/sklaff/etc``` or wherever you have installed Sklaffkom) it's time to get some more stuff done. 

Create these directories and make sure the sklaff user owns them: 
```
sudo mkdir -p /usr/local/sklaff/ftnqueue/tmp
sudo mkdir -p /usr/local/sklaff/ftnqueue/pending
sudo chown -R sklaff /usr/local/sklaff/ftnqueue
sudo chmod -R og-rwx /usr/local/sklaff/ftnqueue
```
Fix file permissions (this will be fixed later in the automated install process): 
```
sudo chown -R sklaff:sklaff /usr/local/sklaff/db
sudo find /usr/local/sklaff/db -type d -exec chmod 0700 {} +
sudo find /usr/local/sklaff/db -type f -exec chmod 0600 {} +
sudo chown sklaff:root /usr/local/sklaff/etc/conf
sudo chmod 600 /usr/local/sklaff/etc/conf
```

Also create these directories for Netmail: 

```
sudo mkdir -p /usr/local/sklaff/ftnqueue/netmail/tmp
sudo mkdir -p /usr/local/sklaff/ftnqueue/netmail/pending
sudo chown -R sklaff:sklaff /usr/local/sklaff/ftnqueue/netmail
sudo chmod 700 /usr/local/sklaff/ftnqueue/netmail
sudo chmod 700 /usr/local/sklaff/ftnqueue/netmail/tmp
sudo chmod 700 /usr/local/sklaff/ftnqueue/netmail/pending
```

Insert these lines in your crontab file: 
```
5 * * * * /usr/local/bin/ftnqueue-runner >/dev/null 2>&1
5 * * * * /usr/local/bin/ftntoss --import-all-areas --include-unsafe >/dev/null 2>&1
```
A complete crontab file will look something like this: 
```
5 * * * * /etc/newstoss.sh >/dev/null 2>&1
5 * * * * /etc/mailtoss.sh >/dev/null 2>&1
5 * * * * /usr/local/bin/crashmail toss settings /etc/binkd/crashmail.prefs >/dev/null 2>&1
5 * * * * /usr/local/bin/ftnqueue-runner > /dev/null 2>&1
5 * * * * /usr/local/bin/ftntoss --import-all-areas --include-unsafe >/dev/null 2>&1
5 * * * * /usr/local/bin/ftntoss --import-netmail all >/dev/null 2>&1
5 * * * * /usr/local/bin/crashmail scan settings /etc/binkd/crashmail.prefs >/dev/null 2>&1

```
[/etc/newstoss.sh](https://github.com/joakimmelin/sklaffkom/wiki/Sklaffkom-and-Usenet--(Rocky-linux)#automate-import-of-new-usenet-articles) and [/etc/mailtoss.sh](https://github.com/joakimmelin/sklaffkom/wiki/Sklaffkom,-SMTP-and-email#automating-import-of-incoming-email) are two scripts that we run to import Usenet news and incoming email for each user. 

If you are executing Crashmails tossing of new incoming packages via Binkd the "crashmail toss" line does not need to be run via Crontab. 

## Create a FTN meeting in Sklaffkom

Create a new conference as usual and select FTN as the conference type. Make sure you name the meeting exactly like it's named in the network you participate in. Example: If the echo is named ```FSX_GEN```, you need to name the meeting ```FSX_GEN``` and this name need to match the name of the directory you configured in Crashmail. 

With Sklaffkom version 1.33rc2 creating a FTN meeting is nicer. Create a new meeting and answer the questions, like this: 

```
(Se) tiden -> ska mö

Mötets namn: Fidonews
Beskrivning: Nyhetsbrev om Fidonet
Typ av möte, (l)okalt, (n)ews, (f)tn: f
(ö)ppet, (s)lutet, (h)emligt: ö
FTN-domän: Fidonet
Echo-tag: FIDONEWS

Mötet Fidonews skapat.

Du är nu medlem i Fidonews.
```

If you created FTN meetings before this version of Sklaffkom, you can still fix this. The file ```ftnconf``` is automatically created with Sklaffkom v1.33rc2 or later and if you want to be able to rename any older existing FTN based meeting you need to do this: 

Now, naming these conferences like their tags may or may not be to your liking. So once the FTN conferences are created, you can perform this little "hack" to get them to look nicer (this setting will be available later from within Sklaffkom. Promise!): 

1. Run ```sklaffadm conflist```. This lists all your conferences in Sklaffkom.  Make note of the number of the conference you want to rename. In this example, we want to rename ```FSX_VIDEO``` something more descriptive. 

2. Navigate to ```/usr/local/sklaff/db/<number of the conference you want to rename>```

In our example, ```FSX_VIDEO``` is listed in the conference list as number 68. Thus, we navigate to ```/usr/local/sklaff/db/68```. 

3. Create a file called ```ftnconf```. Make sure the user Sklaff and the group Sklaff owns this file. In the file you enter the following lines: 

```
![version]
1
![type]
echomail
![domain]
fsxnet
![tag]
FSX_VIDEO
```

Save this file. Then run ```sklaffadm conflist``` again to make sure that Sklaffkom can see all the conferences. 

Then you login to Sklaffkom and change the name of ```FSX_VIDEO``` to something more nice like ```FSX Movies and TV``` for example. 

Run ```sklaffadm conflist``` again to make sure the conference is listed correctly.  Last but not least, try to run an import with ```ftntoss``` to make sure it doesn't crash or complains: 

```sudo -u sklaff /usr/local/bin/ftntoss --import-all-areas --include-unsafe```

If all is good, you can then repeat the process for each FTN based conference you want to rename. Make sure you set the correct tag in the ```ftnconf``` file for each FTN based conference. You cannot use the same tag in two different conferences as this will import messages for one conference into the other and vice-versa. Not good. 

### Supporting several FTN networks

If you are going to support and connect to several FTN networks (Fidonet, FSXNet, Amiganet, etc), there are a number of things you really need to do for outbound netmail and echomail to work properly. This is because Binkd for some reason has a problem with all outbound packets for different network ending up in the same directory (ie ```/outbound```). 

To get this to work you both need to create a complete version of ```crashmail.prefs``` (because Sklaffkom reads this file) as well as separate versions of the Crashmail preference file for each network (Fidonet get ```fido_crashmail.prefs```, FSXNet get ```fsx_crashmail.prefs```, for example) where you just have info about that one network.  

In the ```crashmail.prefs``` you include ALL networks, paths to netmail directories for each network and all the FTN echos you subscribe to, etc.  Make sure you update ```crashmail.prefs``` whenever you update a preference file for any of the other networks. 

In ``´fsx_crashmail.prefs```, for example, you specify the outbound directory for that network: 

```
INBOUND /ftn/inbound
OUTBOUND /ftn/outboundfsx
STATSFILE /etc/binkd/CrashMail.stats
TEMPDIR /ftn/tmp/
CREATEPKTDIR /ftn/tmp/
PACKETDIR /ftn/packets/
```

You also need to configure Binkd like this so each network gets it's own outbound directory: 

```
domain fidonet /ftn/outbound 2
domain fsxnet /ftn/outboundfsx 21
domain amiganet /ftn/outboundamy 39
```

My script for tossing and exporting messages from all network looks something like this: 

```
sudo -u sklaff /usr/local/bin/crashmail toss settings /etc/binkd/fido_crashmail.prefs
sudo -u sklaff /usr/local/bin/crashmail toss settings /etc/binkd/fsx_crashmail.prefs
sudo -u sklaff /usr/local/bin/crashmail toss settings /etc/binkd/amy_crashmail.prefs
sudo -u sklaff /usr/local/bin/ftnqueue-runner
sudo -u sklaff /usr/local/bin/ftntoss --import-netmail
sudo -u sklaff /usr/local/bin/ftntoss --import-all-areas --include-unsafe
sudo -u sklaff /usr/local/bin/crashmail scan settings /etc/binkd/fido_crashmail.prefs
sudo -u sklaff /usr/local/bin/crashmail scan settings /etc/binkd/fsx_crashmail.prefs
sudo -u sklaff /usr/local/bin/crashmail scan settings /etc/binkd/amy_crashmail.prefs
```

### Compiling additional software

Lharc (or "Lhasa") on Rocky Linux 10:
```
sudo dnf groupinstall "Development Tools"
sudo dnf install autoconf automake libtool

git clone https://github.com/fragglet/lhasa.git
cd lhasa

autoreconf -fi
./configure
make
make install
```