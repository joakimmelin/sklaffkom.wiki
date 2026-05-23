This is written for Rocky Linux 10 and the procedure differs from other distros and BSD versions. Please adjust accordingly. 

1. Make sure you have a RS-232 connection in your server: ```grep securetty /etc/pam.d/login```
2. Install utils: ```dnf install minicom setserial -y```
3. Connect modem to the server. Power on and make sure RS-232 cables etc are working properly. 
4. Start Minicom: ```minicom -D /dev/SERIAL-PORT```
5. Test the modem. Enter "AT" and you should get "OK" back. If not, try entering "ATZ" and then "ATE1" and then "AT". Make sure you have the correct baud rate set.  If you are using POTS, you should be able to use the maximum speed the modem supports, if you are trying to use an IP telephony connection you will most likely have to settle for 1200-2400bps.  Also, make sure you have the correct codec (G711a) set for the connection.  
6. Configure baudrate. Run ```systemctl edit serial-getty@ttyUSB0``` (replace ttyUSB0 with the port you are using) and enter this:
```
[Service]
ExecStart=
ExecStart=-/sbin/agetty 115200 ttyS0 vt102
```
Save the file. 
 
7.  Enable the login prompt for the serial connection: ```systemctl daemon-reload``` and then ```systemctl enable serial-getty@ttyS0.service```. If you are using a USB modem or RS-232 adapter (ie /dev/ttyUSB0 or similar) then replace this with systemctl enable ```serial-getty@ttyUSB0.service```. 

Start the service with ```systemctl start serial-getty@ttyUSB0.service```. 

8. Disable root login on the server. You should already have done this via SSH but you need to make sure root cannot login via the modem connection: ```passwd -l root```. 


