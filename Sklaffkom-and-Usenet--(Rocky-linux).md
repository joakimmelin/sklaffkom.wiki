WORK IN PROGRESS

# Installing software (Rocky Linux 10)
Since Inn as of Rocky Linyx 10 is no longer part of any official repos we have to install it manually. 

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
```

Download latest version from ```https://ftp.isc.org/isc/inn/```
Unpack somewhere sensible (like ```/usr/local/src```)

compile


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