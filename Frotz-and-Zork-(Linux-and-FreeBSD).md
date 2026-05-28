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
