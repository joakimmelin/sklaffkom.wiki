1. Install developer tools: `dnf install -y gcc make libusb1-devel curl tar bzip2`

2. Enter the following:   
```
builddir=$(mktemp -d)
cd "$builddir"
```

3. Download this: `curl -fLO https://www.draisberghof.de/usb_modeswitch/usb-modeswitch-2.6.2.tar.bz2`
4. Download that: `curl -fLO https://www.draisberghof.de/usb_modeswitch/usb-modeswitch-data-20191128.tar.bz2`

5. Unpack this: `tar -xjf usb-modeswitch-2.6.2.tar.bz2`
6. Unpack that: `tar -xjf usb-modeswitch-data-20191128.tar.bz2`

7. Build it: `cd usb-modeswitch-2.6.2 & make & sudo make install`

8. Build that: `cd ../usb-modeswitch-data-20191128 & make install`

9. Verify:

```
usb_modeswitch --version
ls /etc/usb_modeswitch.d
```