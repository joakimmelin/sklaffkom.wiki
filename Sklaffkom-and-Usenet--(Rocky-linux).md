WORK IN PROGRESS

# Installing software (Rocky Linux 10)

Since Inn as of Rocky Linyx 10 is no longer part of any official repos we have to install it manually. Please note you probably should disable SELinux on your system for Inn to work without issues. You can probably get it to work properly with SELinux if you can figure out how the goddamn thing works.  You also have to allow incoming and outgoing traffic for tcp/119 (nntp) and tcp/563 (nntps). 

Install required repos: 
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

Download latest version from ```https://ftp.isc.org/isc/inn/```
Unpack somewhere sensible (like ```/usr/local/src```)

#Configure and compile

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
#Configure Inn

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
You need to modify sklaff.h and change the following lines to the paths shown here (unless you are using some other path, then you're on your own. :) )
```
#define NEWS_SPOOL      "/var/spool/articles"
#define NEWS_GROUPS     "/var/lib/news/active"
```
Recompile and install the new Sklaffkom binary as usual. 


Initialize Inn: 
```
sudo su - news

/usr/lib/news/bin/inncheck
/usr/lib/news/bin/makedbz -i
```


#Systemd control file: 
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
 
``` ```