# Introduction

Sklaffkom has had built in support for email via SMTP and news via [Usenet](https://en.wikipedia.org/wiki/Usenet) since the mid 90's but the documentation on how both actually works has been non-existent.  The absolute majority of the work found here has been done by [Peter London](https://github.com/loppanloppis/) who has gone through the source code, fixed a few bugs and together with [me](https://github.com/joacimmelin) testing his findings on FreeBSD, made the whole thing work in Linux, reading my complaints when it doesn't work and finally figuring things out together. Without Peters work this would not be possible. 

Inn is a fine piece of software but also a pig to configure so please follow our instructions to the letter to get this to work. If you have suggestions and/or corrections please create an [issue](https://github.com/joakimmelin/sklaffkom/issues). 

# Installing software (FreeBSD)

As root install [inn](https://github.com/InterNetNews/inn) with command ```pkg install inn-2.7.3```, You also need ```sudo``` so please install that with ```pkg install sudo```. 

Next, you need to edit ```sklaff.h``` and change a few lines: 

```
#define NEWS_SPOOL      "/var/spool/news/articles"
#define NEWS_GROUPS     "/usr/local/news/db/active"
#define NEWSPRGM        "/usr/local/news/bin/inews -h"
```

Compile with ```make```, then run ```make install```. 

Edit /usr/local/news/etc/inn.conf and change the following lines: 

```
organization: "The name of your BBS" 
pathhost: hostname.yourdomain.tld  
ovmethod: tradindexed  
domain: yourdomain.tld 
artcutoff: 1825
```

```artcutoff: 1825``` means you will try to collect and import news articles up to five years old. Don't worry, there will not be a lot of them. 

Make sure your configuration is correct by running ```sudo -u news /usr/local/news/bin/./inncheck -av -pedantic```. Unless it screams bloody murder you are good to go. 

Create a missing directory with ```mkdir -p /usr/local/news/db/```. Then run ```/usr/local/news/bin/makehistory```. 

Last, edit ```/etc/rc.conf``` and add this line: 

```
innd_enable="yes"
```

This will ensure that innd is started at system boot. 

# Configure news feeds (FreeBSD)

There are two (known to us) free news feed providers: [BlueWorld Hosting](https://usenet.blueworldhosting.com) and [Eternal September](https://www.eternal-september.org/). For this exercise we are using BlueWorld Hosting but both are fine Usenet providers. BlueWorld Hosting does not require a login and password, while Eternal September does. 

In the root home directory please create a file called ```pullnews.marks```: ```touch /root/pullmarks.news```

The file must have the following formatting (including four (4) spaces for each line where a news group is named. Not a tab, but spaces): 
```
#Format: (date is epoch seconds)
#hostname[:port][_tlsmode] [username password]
#     group date high
news.blueworldhosting.com
    comp.bbs.misc
```
(Yes, that is four (4) spaces between the beginning of each line and the name of the news group.) 

Here we are downloading the news group ```comp.bbs.misc```. If you want to download more news groups just add them on subsequent lines: 

```
# Format: (date is epoch seconds)
# hostname[:port][_tlsmode] [username password]
#     group date high
news.blueworldhosting.com
    alt.2600
    alt.os.linux.mint
    comp.bbs.misc
    comp.lang.misc
    comp.mobile.android
    comp.os.linux.advocacy
    comp.os.linux.misc
```

Save the file and exit your editor of choice. Unless you are using [Emacs](https://techrights.org/wp-content/uploads/2019/10/emacs-meme.jpg), then you have to reboot your computer to exit. 


>Please note: ```/root/pullnews.marks``` is primarily used for the initial sync of older Usernet posts. If you are serious about running Usenet on your Sklaffkom server you should consider peering with a proper usenet provider. [Wolfgang over at Eternal-september has good info on how to setup inn for peering](https://www.eternal-september.org/index.php?showpage=peering) but make sure to contact him to get it properly setup. 

Next step is to start innd. This done by running ```service innd onestart```.  After that, you need to add each news group to your active file for inn. For some reason you can't simply run this command with a complete path so you have to move to the correct directory to do so: ```cd /usr/local/news/bin```. Then run ```sudo -u news ./ctlinnd newgroup <name_of_newsgroup>```. The software will respond with a simple "OK" but there is no error checking here so make sure you enter each news group name correct. 

# Downloading news articles (FreeBSD)

Now it's time to start download news articles. Please note: this will take **a lot of time** the first time you run this command so either run this in a screen session or via a ssh session you don't plan to exit any time soon.  Running from a laptop? Make sure it doesn't go into power save mode... 

As root, run ```/usr/local/news/bin/./pullnews -k50```. Now, you sit back and wait as this can take a day or even more depending on how many news groups you are downloading. 

# Usenet in Sklaffkom (FreeBSD)

In Sklaffkom, create a new conference ("möte" in Swedish) and name it *exactly* as it's called. If it's called ```alt.2600``` then don't name it ```alt.2600 rulez!``` in Sklaffkom.  Make sure to set the conference type to ```news```. 

# Automation (FreeBSD)

Naturally, you want to automate the import of news articles to Sklaffkom.  Create a script that looks something like this: 
```
/usr/local/news/bin/./pullnews -k50
sudo -u sklaff /usr/local/bin/newstoss comp.bbs.misc
sudo -u sklaff /usr/local/bin/newstoss alt.2600
```

You get the idea - each news group need to be imported (or "tossed") by ```newstoss``` individually and it need to be run by the ```sklaff```, otherwise Sklaffkom will crash when a user tries to read a news group article. 

Run this every couple of hours or so once your initial run of ```/usr/local/news/bin/./pullnews -k50``` is completed. 

# Enable posting to newsgroups (FreeBSD)

To allow your users to actually post to newsgroups, there are a few things that need tweaking. 

First, edit ```/usr/local/news/etc/inn.conf``` and check that these values make sense: 

```
# General Settings

domain:                      yourdomain.tld
#innflags:
mailcmd:                     /usr/local/news/bin/innmail
server:                      hostname.yourdomain.tld
#syntaxchecks:               [ no-laxmid ]
```

Second, edit ```sklaff.h``` and make sure these values are as follows: 

```
 /* Allow news postings in news-conferences */
#define POSTING_OK 
/* Machine name for news postings */
#define MACHINE_NAME    "hostname.yourdomain.tld"
#define NEWSPRGM        "/usr/local/news/bin/inews -h"
```

Third, make sure Inews can actually post to newsgroups by editing ```/usr/local/news/etc/readers.conf``` : 

```
auth "localhost" {
    hosts: "<sklaffkom host IP>, localhost, 127.0.0.1, stdin"
    default: "<localhost>"
}

access "localhost" {
    users: "<localhost>"
    newsgroups: "*"
    access: RPA
    addcanlockuser: none
}
```

Yes, you read that right: you need to add the local IP address Sklaffkom host to the auth part of ```/usr/local/news/etc/readers.conf```. 
This is because when Sklaffkom connects to Inews, it identifies as whatever you have configured in the ```#define MACHINE_NAME``` in ```sklaff.h```. For some reason, Inews does not check ```/etc/hosts``` for anything so adding ```hostname.yourdomain.tld``` there will not do the trick.  Not doing this will result in Sklaffkom not being able to post news items to Inews. 

# Keep spam away

To peer with a usenet provider you often need to install some sort of spam protection to make them happy. 

Install ```cleanfeed``` with the command ```pkg install cleanfeed```.  At this point I'm not sure additional configuration is needed. 
To get statistics, run ```sudo -u news /usr/local/news/bin/ctlinnd mode``` and you will get some sort of output: 

```
Server running
Allowing remote connections
Parameters c 365 i 50 (1) l 1000000 o 1010 t 300 H 2 T 60 X 0 normal specified
Not reserved
Readers follow enabled
Perl filtering enabled
Perl filter stats: Pass: 4  Reject: 0  Refuse: 0  MD5: 4  PHL: 2  PHN: 4  PHR: 0  FSL: 4
Python filtering enabled
```

# Monitoring status via http (FreeBSD)

<a href="https://github.com/user-attachments/assets/8e4372cc-235d-46de-ac8a-b9936d23eaf7"><img width="auto" height="450" alt="inn_http_example" src="https://github.com/user-attachments/assets/8e4372cc-235d-46de-ac8a-b9936d23eaf7" /></a>

Inn has a static status web page (/usr/local/news/http/inn_status.html) that updates automatically every couple of minutes. You can view this with Curl or Wget but a much more interesting way of viewing it is via a proper web server. Install your favorite web server in FreeBSD and create the vhost required for it. This example is for Nginx: 

```
server {
    server_name hostname.domain.tld;
    listen 80;
    root /usr/local/news/http;
    index inn_status.html;
    access_log /path/to/access.log;
    error_log /path/to/error.log;
location = /nginx_status {
        if ($http_user_agent ~* "Netdata") {
            return 403; }
}
}
```

# Keep conferences under control

If you choose to subscribe to news groups with lots of traffic (comp.mobile.android and comp.os.linux.advocacy, I'm looking at you...) sooner or later you need to start removing older posts.  Due to a bug, the conference list in Sklaffkom will not reflect the total number of posts in a news conference that has been pruned. [We're working on it](https://github.com/joakimmelin/sklaffkom/issues/44). 

Anyway, this is a three-step process.  

1. Find out which conferences you need to prune by running ```sklaffadm conflist```. You will now be presented with a list of your conferences. Make sure to note the number for each conference on the far left side.  

2. Purge old messages by running ```sklaffadm purge <conference number> <number of posts you want to save>```. Example: ```sklaffadm purge 10 1000``` will save the 1000 latest posts in that conference.  

A good idea is to run this every 5-10 days or so if there are news groups that have lots of traffic.  Write a script that you run via crontab to do it for you.  

Example: 

```0 5 */5 * * /bin/sh /etc/sklaffpurge.sh >/dev/null 2>&1``` will run a script called sklaffpurge.sh every five days at 05:00 in the morning.  The script looks like this: 

```
/usr/local/bin/sklaffadm purge 15 1000
/usr/local/bin/sklaffadm purge 13 1000
/usr/local/bin/sklaffadm purge 24 1000
/usr/local/bin/sklaffadm purge 25 1000
```

# Fixing issues

1. If you are starting to see ```innd: tradindexed: index inode mismatch for 0966A706EC595C940869491B19845AFF``` or similar in ```/var/log/news/errlog``` then don't be alarmed.  Please run this command from ```/usr/local/news/bin```: 

```sudo -u news ./tdx-util -F```

2. If you're seeing this, then there is a problem: 

```
innbind: cannot bind socket for 15,2,0.0.0.0,119: Permission denied
innd: innbind failed for 0.0.0.0, port 119
innd: SERVER cant listen on any sockets
```

This is due to incorrect permissions set for ```/usr/local/news/bin/innbind```.  To fix it, as root run ```chown root:news innbind``` and then ```chmod u+s innbind```.  Then restart innd with ```service innd onerestart```. 

# Installing software (Rocky Linux 10)

Download 
compile
install perl modules: dnf install -y perl-CPAN dnf install -y perl perl-Encode perl-Storable perl-IO-Socket-INET6 perl-MIME-tools
















