FTN (Fidonet Technology Networks) is the collective name of different messaging networks, in many ways similar to Usenet, that is based on a specific base of standards collectively known as FTN. 

Sklaffkom now has support for these technologies and thus making it possible for Sklaffkom to become a node in one of the many different messaging networks still (semi) active. 

This guide describes to make this work. This guide does however not describe how you apply for membership and a node number in each of these messaging networks since the application process is different for each one.  You'll figure it out. 

Examples of message networks includes [FsxNet](https://fsxnet.nz/), [Fidonet](https://www.fidonet.org/), [AmigaNet](https://amiganet.vlzn.nl/index.php), and so on. There are plenty to choose from, however most of them are dormant or nearly abandoned - much like Usenet. If you would take our advice - start with FsxNet, it's friendly and easy to get started with. If you are looking for pain and abuse, choose Fidonet and participate in the Fidonews echo. You have been warned. 

## Additional software

You need some more software to get this working. The first thing you need to figure out is how to get [Binkd](https://github.com/pgul/binkd) to work. Binkd is what is called a "mailer" - it's the transport mechanism to recieve and send messages to and from your Sklaffkom system and it operates via it's own protocol (the Binkd protocol). Back in ye olden days (*sits down on the back potrch and lights up a pipe*) mailers like [Frontdoor](https://defsol.com/) and [BinkleyTerm](http://www.bbsdocumentary.com/library/PROGRAMS/FRONTENDS/BINKLEYTERM/) used analogue modems and the POTS ("Plain Old Telephone System") to transmit this data and even while you technically can get both these software packages to work over TCP/IP, they do not support Linux. 

Binkd supports Linux, it's well tested and solid as a rock. So we'll go with Binkd. 


