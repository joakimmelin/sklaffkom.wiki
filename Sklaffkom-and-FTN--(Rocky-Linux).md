FTN (Fidonet Technology Networks) is the collective name of different messaging networks, in many ways similar to Usenet, that is based on a specific base of standards collectively known as FTN. 

Sklaffkom now has support for these technologies and thus making it possible for Sklaffkom to become a node in one of the many different messaging networks still (semi) active. 

This guide describes to make this work. This guide does however not describe how you apply for membership and a node number in each of these messaging networks since the application process is different for each one.  You'll figure it out. 

Examples of message networks includes [FsxNet](https://fsxnet.nz/), [Fidonet](https://www.fidonet.org/), [AmigaNet](https://amiganet.vlzn.nl/index.php), and so on. There are plenty to choose from, however most of them are dormant or nearly abandoned - much like Usenet. If you would take our advice - start with FsxNet, it's friendly and easy to get started with. If you are looking for pain and abuse, choose Fidonet and participate in the Fidonews echo. You have been warned. 

## Additional software

You need some more software to get this working. The first thing you need to figure out is how to get [Binkd](https://github.com/pgul/binkd) to work. Binkd (or "The Binkley Daemon") is what is called a "mailer" - it's the transport mechanism to recieve and send messages to and from your Sklaffkom system and it operates via it's own protocol (the Binkd protocol). Back in ye olden days (*sits down on the back porch and lights up a pipe*) mailers like [Frontdoor](https://defsol.com/) and [BinkleyTerm](http://www.bbsdocumentary.com/library/PROGRAMS/FRONTENDS/BINKLEYTERM/) used analogue modems and the POTS ("Plain Old Telephone System") to transmit this data and even while you technically can get both these software packages to work over TCP/IP, they do not support Linux. 

Binkd supports Linux, it's well tested and solid as a rock. So we'll go with Binkd. Hell, Binkd is ported to everything from AmigaOS and OS/2 to Windows NT and onwards. 

### Compile Binkd on Rocky Linux 

If you are one of the unfortunate souls who thinks using Ubuntu Linux is a good idea, then you can simply install Binkd from the regular apt repo. 

If you however value stability, order, stability and thinks long beards are a good thing, then you can use Rocky Linux 10 and you have to compile the damn thing yourself. 

This is however not very hard. 

Start by cloning the Binkd repo by running ```git clone https://github.com/pgul/binkd``` to somewhere reasonable. ```/usr/local/src``` for example. 

Go into the Binkd directory and copy the correct config files for the Unix like operating systems by entering ```cp mkfls/unix/* .```.  Then run ```./configure``` and unless you have messed up something in your Sklaffkom system, this stage will pass without any drama.  Then run ```make``` and check for any errors, again - this should run without any drama - maybe a warning or two but you can probably ignore them for now. Then run ```make install```. 

### Configure Binkd

Create a directory for the Binkd configuration file. I recommend ```/etc/binkd```. Copy ```/usr/local/etc/binkd.conf-dist``` to ```/etc/binkd/bind.conf```. Create a directory structure for incoming and outgoing messages - we recommend putting this in ```/ftn```. Check ```/etc/binkd.conf``` for all directories required and check and double check you have removed the ```~``` from each path in ```/etc/binkd.conf```. 

### systemd file for Binkd (nicked from Ubuntu and modified to work with Rocky Linux 10.)

```
[Unit]
Description=binkd
Documentation=man:binkd(8)
After=network.target

[Service]
Restart=on-failure
ExecStart=/usr/local/sbin/binkd /etc/binkd/binkd.cfg -q -C
ExecReload=/bin/kill -HUP $MAINPID
User=root
Group=root

[Install]
WantedBy=multi-user.target
```

