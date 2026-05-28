![](https://private-user-images.githubusercontent.com/44073696/479106971-1dd65e81-8acd-4f18-800a-e49234fc9a39.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODAwMDA0MjUsIm5iZiI6MTc4MDAwMDEyNSwicGF0aCI6Ii80NDA3MzY5Ni80NzkxMDY5NzEtMWRkNjVlODEtOGFjZC00ZjE4LTgwMGEtZTQ5MjM0ZmM5YTM5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjA1MjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwNTI4VDIwMjg0NVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTcwZDkxNDg0NGRlZjI3NTM2OWJlZDFlNDg0OWY0MTU5ODQyZjIwYjM4ZmVjZDIyYTM2YTEwYTc2NWMxYzRkZWEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.wW_zSHbhkvZnBpeeig7_fIhkmXDzRE4D4z92SUEaYos)

(These instructions will probably work fine with FreeBSD 14 and above with a few modifications. The code for Frotz will compile fine under FreeBSD 14.)

# Install in Ubuntu

Do this: 
``` 
git clone https://github.com/loppanloppis/frotz-sklaffkom.git
cd frotz-sklaffkom
apt install pkg-config libncurses-dev
make
``` 

# Install in Rocky Linux 10

``` 
git clone https://github.com/loppanloppis/frotz-sklaffkom.git
cd frotz-sklaffkom
yum install ncurses-compat-libs -y
make
``` 
# Common instructions

Copy the ```frotz``` executable to ```/usr/local/bin```. 

Modify ```sklaff.h``` to make sure the path to Frotz is correct: 

```
#define FROTZ_BIN       "/usr/local/bin/frotz" 
```

Download the Zork executables [here](https://github.com/joakimmelin/sklaffkom/tree/master/extprogs/infocom). Installed in the path specified in ```sklaff.h```. As standard this is ```/doors/frotz```. Please give this directory generous permissions (0755 or above) and change the owner to sklaff:sklaff with ```chown -R sklaff:sklaff /doors```. 
