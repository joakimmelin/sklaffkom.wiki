# Finger? Wtf? 

[Finger](https://en.wikipedia.org/wiki/Finger_(protocol)) is one of those old cool protocols that have been forgotten. I suggest you read more [here](https://en.andros.dev/blog/54572bc7/finger-the-1971-social-network-that-never-died/). John Carmack of id Software fame used [Plan files to tell the world what he was working on](https://github.com/ESWAT/john-carmack-plan-archive) at the time. Very cool. 

Anyway - Since you can change your .plan file from within Sklaffkom, it would be cool to allow others to read that Plan file via the Finger command. Example: you can from any "Unix" box (Linux, BSD, MacOS etc) and even Windows 11 enter ```finger <username@host>``` and you will get this kind of output back: 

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

We have [patched it for you](https://github.com/joakimmelin/sklaffkom/blob/master/additional_software/bsd-finger-0.17_compiled_for_rocky_linux_10_x64.tar.gz) for Rocky Linux 10 x64.  Unpack the archive in ```/usr/local/src``` or anywhere sane and then go into the directory and run these commands: 

```
make clean
./configure
make CFLAGS="-O2 -D_DEFAULT_SOURCE -Wno-implicit-function-declaration"
install -m 0755 finger/finger /usr/local/bin/finger
install -m 0755 fingerd/fingerd /usr/local/sbin/fingerd
```
To block Finger enquiries for the Root user, please modify the code for ```fingerd.c```: 

```
if (!forwarding) {
    t = strchr(s, '@');
    if (t) {
        fprintf(stderr,
                "fingerd: forwarding not allowed\r\n");
        syslog(LOG_WARNING, "rejected %s\n", s);
        exit(1);
    }
}

if (!strcmp(s, "root")) {
    fprintf(stderr, "fingerd: access to root denied\r\n");
    syslog(LOG_WARNING, "rejected finger request for root\n");
    printf("Login incorrect\r\n");
    fflush(stdout);
    exit(0);
}

if (heavylogging) {
    if (*s=='-') syslog(LOG_INFO, "option %s\n", s);
    else syslog(LOG_INFO, "fingered %s\n", s);
}

```

You may also want to strip other information, for example which shell the user has setup.  Comment out this line in lprint.c: 
```
xprintf("\tShell: %-s\n", *pn->shell ? pn->shell : _PATH_BSHELL); 
```

Create /etc/systemd/system/finger.socket: 
```
[Unit]
Description=Finger Protocol Socket

[Socket]
ListenStream=79
Accept=yes

[Install]
WantedBy=sockets.target
```

Create the systemd service at /etc/systemd/system/finger@.service: 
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
