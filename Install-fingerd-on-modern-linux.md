# Finger? Wtf? 

[Finger](https://en.wikipedia.org/wiki/Finger_(protocol)) is one of those old cool protocols that have been forgotten. I suggest you read more [here](https://en.andros.dev/blog/54572bc7/finger-the-1971-social-network-that-never-died/). John Carmack of id Software fame used [Plan files to tell the world what he was working on](https://github.com/ESWAT/john-carmack-plan-archive) at the time. Very cool. 

Anyway - Since you can change your .plan file from within Sklaffkom (if you are running it on FreeBSD, mind you. We are working on it for Linux...), it would be cool to allow others to read that Plan file via the Finger command. Example: you can from any "Unix" box (Linux, BSD, MacOS etc) and even Windows 11 enter ```finger username@host``` and you will get this kind of output back: 

```
me@host# finger joakim@sklaffkom.se
Login: joakim         			Name: Joakim Melin
Directory: /home/joakim             	Shell: /bin/bash
No mail.
Plan:
This is my plan. 
```
## How to install Fingerd

As mentioned - Finger is old and more dead as disco. Finger got a bad rep after the [Robert Norris worm back in the late 1980s](https://en.wikipedia.org/wiki/Morris_worm) that utilized a bug in fingerd and other Unix system components. The vulnability that enabled denial-of-service attacks in bsd-finger was patched in version 0.16.  The latest (last?) version of bsd-finger is 0.17 which is the one this guide is based on. There are plenty of other fingerd implementations to try. Please tell us if you did. 

Please note you need to open port TCP/79 to the Internet to allow anyone to check these plans. Also - As demonstrated in our above example, Finger displays information about the user, the shell, login times, etc. If this concerns you, **do not** enable or open Finger to the Internet. 

We have [patched the source code](https://github.com/joakimmelin/sklaffkom/blob/master/additional_software/bsd-finger-0.17_compiled_for_rocky_linux_10_x64.tar.gz) for Rocky Linux 10 x64 and removed a lot of the information displayed when running finger to get information.  

[The patched source code is available here](https://github.com/joakimmelin/sklaffkom/blob/master/additional_software/bsd-finger-0.17_sanitized_patched_for_rocky_linux_10_x64.tar.gz) ([source if you want to do a PR](https://github.com/joakimmelin/sklaffkom/tree/master/additional_software/bsd-finger-0.17_sanitized_patched_for_rocky_linux_10_x64/bsd-finger-0.17)) and now it displays the following when someone runs ```finger@username```: 

```
me@host# finger joakim@sklaffkom.se
Login: joakim         			Name: Joakim Melin
On since Thu Aug 20 09:52 (CEST) on pts/0 from 10.0.2.65
   1 minute 32 seconds idle
On since Thu Aug 20 09:53 (CEST) on pts/1 from 10.0.2.65
   1 minute 32 seconds idle
On since Thu Aug 20 10:15 (CEST) on pts/2 from 10.0.2.65
   15 minutes 24 seconds idle
No mail.
Plan:
This is my plan. 
```
You are of course free to run whichever version of bsd-fingerd you prefer but if you are to offer this to the Internet, we strongly recommend using the sanitized version. 

Unpack the archive in ```/usr/local/src``` or anywhere sane and then go into the directory and run these commands: 

```
make clean
./configure
make CFLAGS="-O2 -D_DEFAULT_SOURCE -Wno-implicit-function-declaration"
install -m 0755 finger/finger /usr/local/bin/finger
install -m 0755 fingerd/fingerd /usr/local/sbin/fingerd
```

Create ```/etc/systemd/system/finger.socket```: 
```
[Unit]
Description=Finger Protocol Socket

[Socket]
ListenStream=79
Accept=yes

[Install]
WantedBy=sockets.target
```

Create the systemd service at ```/etc/systemd/system/finger@.service```: 
```
[Unit]
Description=Finger Server
After=network.target

[Service]
Type=simple
User=fingerd
Group=fingerd
ExecStart=/usr/local/sbin/fingerd
StandardInput=socket
StandardOutput=socket
StandardError=journal

NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=no

[Install]
WantedBy=multi-user.target
```

Run these commands to register and enable the systemd service: 

```
systemctl daemon-reload
systemctl enable --now finger.socket
```
Check if the service is running by entering ```systemctl status finger.socket```. 

Please note that **you need to add ACL read permissions to each users home directory and .plan file** for fingerd to be able to read it over the network: 

```
setfacl -m u:fingerd:r /home/username/.plan
setfacl -m u:fingerd:--x /home/username
```



