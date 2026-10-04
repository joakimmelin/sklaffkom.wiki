This is a wild one.  [Peter](https://github.com/loppanloppis/) found a strange piece of code in the SKlaffkom repo named "[forwardtoyell](https://github.com/joakimmelin/sklaffkom/blob/master/forwardtoyell.c)" and after some discussions I remembered that Söderkom, the BBS that SKlaffkom was written for, used to have an old GSM phone connected to it via RS-232 (probably) and with this setup people could send SMS messages from their mobile phones to Söderkom, and the messages was then displayed as "yell" messages.  

Very funny. Also: very cool. So of course we needed to get this working. 

Peter found an old 4G USB modem, got a SIM card from Telia (the carrier the 4G USB modem was tied to) and then proceeded to fix the code and started to experiment. This is an attempt to explain how to get this to work, and since this still isn't really packaged properly there is some dirty hacks involved to get it to work. 

The modem used is a Huawei E3276. I (Joakim) decided to get exact that model which I did for 99SEK (~€10). New and sealed. 

**Configuring the modem**

I inserted the SIM card, connected the modem to one of my Proxmox servers that's running Sklaffkom. I then configured a USB passthrough in Proxmox for the modem, logged in on the Sklaffkom server and ran `lsusb`.  This line showed up: 

`Bus 002 Device 006: ID 12d1:14fe Huawei Technologies Co., Ltd. Modem (Mass Storage Mode)`

This is of course not entirely correct. I fixed this by running `usb_modeswitch -v 0x12d1 -p 0x14fe -J`. After this, I had to go into Proxmox and re-configure the USB passthrough since the modem now had a different ID. After doing this and running `lsusb` I now got this output instead: 

`Bus 002 Device 013: ID 12d1:1506 Huawei Technologies Co., Ltd. Modem/Networkcard`

Much better. 

Running `mmcli -L` now shows the modem: 

`/org/freedesktop/ModemManager1/Modem/0 [huawei] E3276`

**Please note**: the `/Modem/0` part of the above line. The number zero (0) is the ID of the modem. This will change to a one (1) the next time you reboot your Sklaffkom box. After that, it will be a two (2), and so on. This number is used a lot as you will see later in this documentation. 

Running `mmcli -m 0` gives this output: 

` --------------------------------`\
  `General  |                 path: /org/freedesktop/ModemManager1/Modem/0`\
           `|            device id: bbee4af91b13bbb3a2fc1cf28ea471a27925a74d`\
  `--------------------------------`\
  `Hardware |         manufacturer: huawei`\
           `|                model: E3276`\
           `|    firmware revision: 21.263.03.01.07`\
           `|            supported: gsm-umts`\
           `|              current: gsm-umts`\
           `|         equipment id: 863781016261274`\
  `--------------------------------`\
  `System   |               device: /sys/devices/pci0000:00/0000:00:1e.0/0000:02:1b.0/usb2/2-2`\
           `|              physdev: /sys/devices/pci0000:00/0000:00:1e.0/0000:02:1b.0/usb2/2-2`\
           `|              drivers: huawei_cdc_ncm, option`\
           `|               plugin: huawei`\
           `|         primary port: cdc-wdm0`\
           `|                ports: cdc-wdm0 (at), ttyUSB1 (at), ttyUSB2 (at), wws27u2i2 (net)`\
  `--------------------------------`\
  `Status   |       unlock retries: sim-pin (3), sim-puk (10), sim-pin2 (3), sim-puk2 (10)`\
           `|                state: disabled`\
           `|          power state: on`\
  `--------------------------------`\
  `Modes    |            supported: allowed: 2g; preferred: none`\
           `|                       allowed: 3g; preferred: none`\
           `|                       allowed: 4g; preferred: none`\
           `|                       allowed: 2g, 3g, 4g; preferred: none`\
           `|              current: allowed: 2g, 3g, 4g; preferred: none`\
  `--------------------------------`\
  `IP       |            supported: ipv4`\
  `--------------------------------`\
  `3GPP     |                 imei: <redacted>`\
  `--------------------------------`\
  `3GPP EPS | ue mode of operation: csps-2`\
  `--------------------------------`\
  `SIM      |     primary sim path: /org/freedesktop/ModemManager1/SIM/0`\

Enable the modem by running `mmcli -m 0 --enable`, then force the modem into primarely using 2G: `mmcli -m 0 --set-allowed-modes=2g`. Enter the SIM card pin code with `mmcli -i 0 --pin=1234`.   

Please note that I had disabled the pin code for the SIM card. I did this with the command `mmcli -i 0 --disable-pin--pin=1234`  

Run `mmcli -m 0` again to check everything is fine.  If so, try sending a SMS message to the number of the SIM card in the USB modem. Then run `mmcli -s 0` to see if the message arrived safely. If so, you can read the message by running `mmcli -s 0`. 

**Configuring Sklaffkom**

So, now the modem hopefully works and you can receive messages. 

First and foremost - you may have an issue wherein the SMS messages aren't deleted after being delivered to Sklaffkom: 

`PolicyKit authorization failed:`
`not authorized for 'org.freedesktop.ModemManager1.Messaging'`

This is solved by creating `/etc/polkit-1/rules.d/50-sklaff-sms.rules` with the following lines: 

`polkit.addRule(function(action, subject) {`\
    `if (action.id == "org.freedesktop.ModemManager1.Messaging" &&`\
        `subject.user == "sklaff") {`\
        `return polkit.Result.YES;`\
    `}`\
`});`\

Create these directories: 

```
sudo mkdir -p /usr/local/sklaff/db/sms/{incoming,processed,failed}
sudo chown -R sklaff:sklaff /usr/local/sklaff/db/sms
sudo chmod 750 /usr/local/sklaff/db/sms/{incoming,processed,failed}
```



