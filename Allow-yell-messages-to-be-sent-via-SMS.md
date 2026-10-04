This is a wild one.  [Peter](https://github.com/loppanloppis/) found a strange piece of code in the SKlaffkom repo named "[forwardtoyell](https://github.com/joakimmelin/sklaffkom/blob/master/forwardtoyell.c)" and after some discussions I remembered that Söderkom, the BBS that SKlaffkom was written for, used to have an old GSM phone connected to it via RS-232 (probably) and with this setup people could send SMS messages from their mobile phones to Söderkom, and the messages was then displayed as "yell" messages.  

Very funny. 

But Peter didn't stop there. He found an old 4G USB modem, got a SIM card from Telia (the carrier the 4G USB modem was tied to) and then proceeded to fix the code and started to experiment. This is an attempt to explain how to get this to work, and since this still isn't really packaged properly there is some dirty hacks involved to get it to work. 

The modem used is a Huawei E3276. I (Joakim) decided to get exact that model which I did for 99SEK (~€10) 