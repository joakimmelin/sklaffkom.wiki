# Finger? Wtf? 

Finger is one of those old protocols that have been forgotten. I suggest you read more [here](https://en.andros.dev/blog/54572bc7/finger-the-1971-social-network-that-never-died/). John Carmack of id Software fame used [Plan files to tell the world what he was working on](https://github.com/ESWAT/john-carmack-plan-archive) at the time. Very cool. 

Anyway - Since you can change your .plan file from within Sklaffkom, it would be cool to allow others to read that Plan file via the Finger command. Example: you can from any Unix box or even Windows 11 enter ```finger <username@host>``` and you will get this kind of output back: 

```
me@host# finger joakim@sklaffkom.se
Login: joakim         			Name: Joakim Melin
Directory: /home/joakim             	Shell: /bin/bash
No mail.
Plan:
This is my plan. 
```
# How to install Fingerd

As mentioned - Finger is old and more dead as disco. Not to worry, we have [patched it for you](https://github.com/joakimmelin/sklaffkom/blob/master/additional_software/bsd-finger-0.17_compiled_for_rocky_linux_10_x64.tar.gz) for Rocky Linux 10 x64.  Unpack the archive in ```/usr/local/src``` or anywhere sane and then go into the directory and run these commands: 

```
make clean
./configure
make CFLAGS="-O2 -D_DEFAULT_SOURCE -Wno-implicit-function-declaration"
install -m 0755 finger/finger /usr/local/bin/finger
install -m 0755 fingerd/fingerd /usr/local/sbin/fingerd
```

