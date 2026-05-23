WORK IN PROGRESS

# Installing software (Rocky Linux 10)

Download https://ftp.isc.org/isc/inn/
compile
install perl modules: dnf install -y perl-CPAN dnf install -y perl perl-Encode perl-Storable perl-IO-Socket-INET6 perl-MIME-tools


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