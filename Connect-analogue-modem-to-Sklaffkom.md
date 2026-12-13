This is written for Rocky Linux 10 and the procedure differs from other distros and BSD versions. Please adjust accordingly. 

1. Make sure you have a RS-232 connection in your server: ```grep securetty /etc/pam.d/login```
2. Install utils: ```dnf install minicom setserial -y```
3. Connect modem to the server. Power on and make sure RS-232 cables etc are working properly. 
4. Start Minicom: ```minicom -D /dev/SERIAL-PORT```
5. Test the modem. Enter "AT" and you should get "OK" back. If not, try entering "ATZ" and then "ATE1" and then "AT". Make sure you have the correct baud rate set.  If you are using POTS, you should be able to use the maximum speed the modem supports, if you are trying to use an IP telephony connection you will most likely have to settle for 1200-2400bps.  Also, make sure you have the correct codec (G711a) set for the connection.  You should set commands like ```ats0=1``` (force modem to auto-answer incoming calls), ```atm0``` (turn off speaker), etc.  Check your modems documentation for which settings you want to change. 
6. Configure baudrate. Run ```systemctl edit serial-getty@ttyUSB0``` (replace ttyUSB0 with the port you are using) and enter this:
```
[Unit]
Description=Dial-in terminal on ttyUSB0
After=dev-ttyUSB0.device
BindsTo=dev-ttyUSB0.device

[Service]
ExecStart=-/usr/sbin/agetty -8 -h -m -w 2400 ttyUSB0 vt100
Restart=always
RestartSec=2
TTYPath=/dev/ttyUSB0
TTYReset=yes
TTYVHangup=yes
TTYVTDisallocate=yes
DeviceAllow=/dev/ttyUSB0 rw

[Install]
WantedBy=multi-user.target

```
Save the file. 
 
7.  Enable the login prompt for the serial connection: ```systemctl daemon-reload``` and then ```systemctl enable serial-getty@ttyS0.service```. If you are using a USB modem or RS-232 adapter (ie /dev/ttyUSB0 or similar) then replace this with systemctl enable ```serial-getty@ttyUSB0.service```. 

Start the service with ```systemctl start serial-getty@ttyUSB0.service```. 

8. Disable root login on the server. You should already have done this via SSH but you need to make sure root cannot login via the modem connection: ```passwd -l root```. 


