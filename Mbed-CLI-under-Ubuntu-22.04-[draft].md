TODO: Update to use shared mbed instance
TODO: Update showing where to clone the git repo (example: MotorBase)
# Install
https://os.mbed.com/docs/mbed-os/v6.16/build-tools/install-or-upgrade.html
## Dependencies
### Python and pip
Python3 is probably installed on your system already
```
sudo apt-get install python3-dev
sudo apt-get install python3-pip
```
### Cmake
Follow this:  
https://gist.github.com/UbuntuEvangelist/afd13e6fba7ffc5dbf7c5da31b55dff6  
But point to latest source distribution:  
https://cmake.org/download/  
And pkg-config is the best way to handle link to openssl:  
```
sudo apt install pkg-config
```

### Toolchain
```
sudo apt-get -y install gcc-arm-none-eabi
```

## Install mbed
```
pip3 install mbed-tools
```
Check if ~/.local/bin is in $PATH
```
echo $PATH
```
If not, add it
```
export PATH="~/.local/bin:$PATH"
```
# Use
https://os.mbed.com/docs/mbed-os/v6.16/build-tools/use.html
## Create project
```
mbed-tools new <NEWPATH>
cd !$
mbed-tools deploy
```

## Configure, compile, flash 
````
mbed-tools compile -m NUCLEO_F446RE -t GCC_ARM -f
```