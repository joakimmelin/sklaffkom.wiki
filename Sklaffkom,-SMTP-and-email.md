# Preface

This is a very opinionated guide. It's this way for a reason. You'll probably figure out why shortly but if you know what you're doing and can handle the technology, please don't be offended. 

Since Sklaffkom is running in a Unix/Linux environment, it's quite easy to get SMTP and email running. At least if you don't take into account the mess that surrounds smtp and email these days with spam, DMARC, SPF, DKIM, sending email to other hosts on the Internet, and so on.  If you do not know what this is, it is **highly suggested you read up on all of this first** because by enabling smtp and email in Sklaffkom means **you are effectively running an internet facing email server**. 

Visually, email in Sklaffkom is very much like reading email with Mutt or from the command line in a Unix system - it's text only.  There are no way to view or deal with attached files and HTML email will look like crap. Therefor should email in Sklaffkom be regarded as a novelty at best.

A very, very cool novelty that, when it works, will bring you back to the days of a better Internet free from junk. 

Please note: Sklaffkom does not offer POP3/IMAP4 access to user mail. If you want to offer that, you have to install and configure the software needed for it. But please don't. 

# Running a "email server" from your home

As previously mentioned, running internet email via SMTP to your Sklaffkom server is effectively running an internet facing email server with all the baggage that comes with it. 

I'm stressing this because if you get this wrong you will most likely be banned by your ISP. 

[My Sklaffkom installation](https://www.sklaffkom.se) is running in a virtual server under Proxmox in my apartment over a consumer grade internet connection. And as everybody know, these days port 25 (SMTP) is blocked for incoming and most likely also for outgoing traffic. This is one way your ISP is trying to stop you from either running a misconfigured email server (aka open relay) from your home, or making sure that your hacked Windows box doesn't send millions of spam emails to people around the world resulting in your ISP getting a bad reputation.  This is all good. 

So I did what every normal person would do: I decided to run my email server at home, side by side with my Sklaffkom server.  

To accomplish this I have a email relay server running the [Proxmox mail gateway](https://www.proxmox.com/en/products/proxmox-mail-gateway/overview), a fine and proper piece of software in a VPS somewhere in Europe. This allows me to route email for all my domains to any target server I want, over any port I want.  

This is also all good. 

My email server, and my Sklaffkom server, gets their incoming email via this relay server, and they both send their outgoing email via this same relay server. 

This is, without question, all good. 

With this little preface out of the way, let's get cracking shall we? 

# MTA (FreeBSD)

First of all, you will need a message transfer agent (MTA). There is none installed as standard in FreeBSD 14 but common sense and good taste suggests you use [Postfix](https://www.postfix.org).   Install it with ```pkg install postfix```.  Since Postfix is a slot-in replacement for [Sendmail](https://en.wikipedia.org/wiki/Sendmail) this will also work fine with Sklaffkom. 

Edit ```/usr/local/etc/postfix/main.cf``` and make sure the following is configured: 

```
myhostname = hostname.domain.tld
mydomain = domain.tld
myorigin = domain.tld
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
local_recipient_maps = unix:passwd.byname $alias_maps
mynetworks_style = subnet
smtpd_relay_restrictions = permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination
```
```hostname.domain.tld``` is the real actual public hostname and domain name Your Sklaffkom server uses.  

Example: 

```sklaffkom.foo.bar```

Where it says ```domain.tld``` in the above example, replace it with your real actual domain name. 

There are two more lines that may need altering if you are using an email relay server like I do: 

```mynetworks = 127.0.0.0/8 10.0.2.0/24 relayserverip/subnet```

The networks here should be localhost, your local subnet in which the server runs and, if used, the email server that forwards email to your sklaffkom server.  This is also the server you relay outgoing email via: 

```relayhost = hostname.domain.tld:port```

The next thing you need to check is if these lines are as listed here: 

```
#home_mailbox = Mailbox
#home_mailbox = Maildir/
#mail_spool_directory = /var/mail
#mail_spool_directory = /var/spool/mail
```

Yes, they should all be commented out.   The explanation comes via ```sklaff.h```: 

```#define MBOX_DB         SKLAFFDIR "/mbox"```

Sklaffkom and ```mailtoss``` reads email in the users mbox directory in their home directory.  Maybe this can be changed to something more modern in the future but it works so let's stick with it for now. 

If you dig around some more in ```sklaff.h``` you may notice this line: 

```#define MAILPRGM        "/usr/sbin/sendmail --"```

Sklaffkom was written when Sendmail was king and Postfix wasn't invented yet. But luckily this works fine even if you don't have sendmail installed on your Sklaffkom server. So please don't touch it for now. 

# MTA (Linux)

The procedure is pretty much the same as in FreeBSD.  In Rocky Linux 10, these changes needs to be done in ```/etc/postfix/main.cf```: 

```
postconf -e 'alias_maps=lmdb:/etc/aliases'
postconf -e 'alias_database=lmdb:/etc/aliases'
```

Run ```postalias lmdb:/etc/aliases```. 

Then, check ```sklaff.h``` for the following lines and make sure they look like this: 

```
#define MAIL_LIB        "/var/mail"
```

To import incoming email to Sklaffkom, just run ```mailtoss <username>``` every five minutes or so. See below for more information. 

# Automating import of incoming email

By monitoring ```/var/log/maillog``` you can check if incoming email is recieved and stored properly: 

```
Aug  4 23:16:36 sklaffkom postfix/smtpd[42950]: connect from my_relayserver[IP-address]
Aug  4 23:16:36 sklaffkom postfix/smtpd[42950]: 751143722C5: client=my_relayserver[IP-address]
Aug  4 23:16:36 sklaffkom postfix/cleanup[42952]: 751143722C5: message-id=<F3DC461B-B7E9-4FE4-8D7B-0269FE8A6528@mac.com>
Aug  4 23:16:36 sklaffkom postfix/smtpd[42950]: disconnect from my_relayserver[IP-address] ehlo=1 mail=1 rcpt=1 data=1 quit=1 commands=5
Aug  4 23:16:36 sklaffkom postfix/qmgr[859]: 751143722C5: from=<sender_email@mac.com>, size=4590, nrcpt=1 (queue active)
Aug  4 23:16:36 sklaffkom postfix/local[42953]: 751143722C5: to=<reciever_email@sklaffkom.se>, relay=local, delay=0.05, delays=0.04/0.01/0/0, dsn=2.0.0, status=sent (delivered to mailbox)
Aug  4 23:16:36 sklaffkom postfix/qmgr[859]: 751143722C5: removed
```

Sklaffkom does not yet know that email has been received and stored properly. So let's tell it by running a script via ```crontab``` every five minutes or so for each and every user that has a sklaffkom account: 

```
sudo -u sklaff /usr/local/bin/mailtoss mranderson
sudo -u sklaff /usr/local/bin/mailtoss mrsmith
```

Tip: If you want to get an email in Sklaffkom every time someone applies for an account, edit the fine ```/etc/aliases``` and add this line: 

```
sklaff:     username who should receive the applications
```

For example:

```
sklaff:    bob
```

run ```newaliases``` and ```postalias /etc/aliases``` and then reload Postfix with ```postfix reload```. 


It's not pretty, but it works. 

That's it!  
