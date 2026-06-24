WORK IN PROGRESS

# Installing Inn (Rocky Linux 10)

Since Inn as of Rocky Linyx 10 is no longer part of any official repos we have to install it manually. Please note you probably should disable SELinux on your system for Inn to work without issues. You can probably get it to work properly with SELinux if you can figure out how the goddamn thing works.  You also have to allow incoming and outgoing traffic for tcp/119 (nntp) and tcp/563 (nntps). 

Please note: this is written from partial notes and memory after working on this for about eight hours straight. Some things may not work but I hope it will help someone crazy enough to install a nntp server in 2026. 

## Install required repos: 
```
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --set-enabled crb
sudo dnf install -y epel-release
sudo dnf makecache
```

Install some more (some of these may already be installed since you probably already compiled Sklaffkom): 

```
sudo dnf install -y \
    gcc gcc-c++ make perl \
    ncurses-devel openssl-devel \
    libuuid-devel zlib-devel \
    perl-ExtUtils-MakeMaker \
    python3 \
    curl \
    wget \
    tar \
    gzip \
    bzip2\
    perl-CPAN \
    perl \
    perl-Encode \ 
    perl-Storable \ 
    perl-IO-Socket-INET6 \ 
    perl-MIME-tools \
    sendmail \
```
Enable CRD: 
```
sudo dnf config-manager --set-enabled crb
```

Download latest version from [https://ftp.isc.org/isc/inn/](https://ftp.isc.org/isc/inn/).
Unpack somewhere sensible (like ```/usr/local/src```)

## Configure and compile

```
./configure \
    --prefix=/usr \
    --sysconfdir=/etc/news \
    --localstatedir=/var/spool/news
```
Build Inn: 

```
make -j$(nproc)
```
Install Inn: 
```
sudo make install
```
The compiler may complain about ```libinn.so.9``` not being found. Just run ```sudo ldconfig``` and it should work fine. Re-run ```sudo main install``` again. 

Create ```news``` user and the required directories: 
```
sudo useradd -r -s /sbin/nologin news
sudo mkdir -p /var/spool/news
sudo mkdir -p /var/log/news
sudo chown -R news:news /var/spool/news
sudo chown -R news:news /var/log/news
```
## Configure Inn

Edit ```/etc/news/inn.conf``` and change the following lines 
```
organization:                "Name of your system"
pathhost:                    name of your system, without .tld
domain:                      your system with .tld
patharchive:                 /var/spool/archive
patharticles:                /var/spool/articles
pathbin:                     /usr/bin
pathcontrol:                 /usr/bin/control
pathetc:                     /etc/news
pathfilter:                  /usr/bin/filter
pathhttp:                    /usr/http
pathincoming:                /var/spool/incoming
pathlog:                     /var/log/news
pathoutgoing:                /var/spool/outgoing
pathrun:                     /run/news
pathtmp:                     /usr/tmp
pathdb:                      /var/lib/news
pathspool:                   /var/spool/news
pathoverview:                /var/spool/news/overview
pathnews:                    /var/spool/news
```

## Configure Sklaffkom

You need to modify sklaff.h and change the following lines to the paths shown here (unless you are using some other path, then you're on your own. :) )
```
#define NEWS_SPOOL      "/var/spool/articles"
#define NEWS_GROUPS     "/var/lib/news/active"
```
Recompile and install the new Sklaffkom binary as usual. 


## Initialize Inn 

```
sudo su - news

/usr/lib/news/bin/inncheck
/usr/lib/news/bin/makedbz -i
```


## Systemd control file 

```
[Unit]
Description=INN2 Usenet News Server
After=network-online.target
Wants=network-online.target

[Service]
Type=forking
User=news
Group=news

ExecStart=/usr/bin/rc.news
ExecStop=/usr/bin/ctlinnd shutdown "systemd stop"

Restart=on-failure
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

Save as ```inn.service``` in ```/etc/systemd/system```. Read the new file with ```systemctl daemon-reload``` and then start the service with ```systemctl start inn```. 

## Create a bunch of directories needed

```
sudo mkdir -p /var/lib/news
sudo mkdir -p /var/spool/news
sudo mkdir -p /var/spool/news/overview
sudo mkdir -p /var/log/news
sudo mkdir -p /run/news
sudo chown -R news:news /var/lib/news
sudo chown -R news:news /var/spool/news
sudo chown -R news:news /var/log/news
sudo chown -R news:news /run/news
```

## Create databases needed

```
cd /var/lib/news

sudo -u news /usr/bin/makedbz -i
```

## Create newsgroups needed and build a minimal database 

```
cd /var/lib/news

sudo -u news touch history active newsgroups
sudo -u news sh -c 'echo "control 0000000001 0000000001 y" > active'
sudo -u news sh -c 'echo "control.cancel 0000000001 0000000001 n" >> active'
sudo -u news sh -c 'echo "junk 0000000001 0000000001 y" >> active'
```

## Make sure ownership is correct

```
sudo chown news:news /var/lib/news/active
```

## Fix the tradspool directory

```
sudo -u news touch /var/spool/news/tradspool.map 
```

## Allow access to Inn

After this you will need to edit files like /etc/news/readers.conf to allow anyone to actually connect to your system. This is one example where localhost, the entire 10.0.2.0/24 subnet and a remote IP can connect to Inn. Please make sure you read up on how this file works since you will expose Inn to the entire Internet: 
 
```
### --------------------------------------------------
### Localhost (full access)
### --------------------------------------------------

auth "localhost" {
    hosts: "localhost, 127.0.0.1, ::1"
    default: "<LOCAL>"
}

access "localhost" {
    users: "<LOCAL>"
    newsgroups: "*"
    access: RPA
}

### --------------------------------------------------
### LAN network 10.0.2.0/24 (full access)
### --------------------------------------------------

auth "lan" {
    hosts: "10.0.2.*"
    default: "<LAN>"
}

access "lan" {
    users: "<LAN>"
    newsgroups: "*"
    access: RPA
}

### --------------------------------------------------
### Trusted remote peer (full access)
### 172.234.120.199
### --------------------------------------------------

auth "peer-172" {
    hosts: "172.234.120.199"
    default: "<PEER>"
}

access "peer-172" {
    users: "<PEER>"
    newsgroups: "*"
    access: RPA
} 
```
## Which newsgroups should you add? 

Let's not kid ourselves - Usenet and Newsgroups are more or less dead. Most of them anyway. But there is still action in some of them. But how do you know which?   You can, of course, browse the newsgroups available at the Eternal-September website and check which newsgroups that has the most articles available, but they can be several years old.  Once you have a working feed with your feed supplier, you can check one of the Inn logs and see what Newsgroups that the feed offers: 

```tail -f /var/log/news/errlog | grep Unwanted```

The logs will show lines like this: 

```feeder.eternal-september.org <JchJjZg8WvEqFAzy@perry.uk> 439 Unwanted newsgroup "uk.railway"```

The unwanted newsgroup is a newsgroup your server does not accept because you haven't created it on your server yet.  This is simply done by entering ```ctlinnd newgroup <name of newsgroup>```. 

## Status page via http

Inn produces a html page with current stats which may be of interest. Change where this page is written by altering this setting in 
```ìnn.conf```: 

```
pathhttp:                    /usr/http
```
Just change ```/usr/http``` to what works for your system. Make sure Inn can write to this directory, which can be the root directory for your web server software which also needs to be installed. Any web server software (Apache HTTPD, Nginx, etc) works fine. 

## Automate import of new Usenet articles

Create a script and put something like this in it: 

```
/usr/bin/sudo -u sklaff /usr/local/bin/newstoss alt.2600
```
Create a new line for each Usenet group you want to import to Sklaffkom. Run the script every five minutes or so. 

