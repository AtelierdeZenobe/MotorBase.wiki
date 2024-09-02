TODO: Update to use shared mbed instance
TODO: Check if the instructions for cloning are correct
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
sudo apt-get -y install gcc-arm-none-eabi #This doesn't work for me for some reason -> Manual install
```
#### Manual install of the toolchain
Here I am sure to point to toolchain refed by mbed
```
wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2 
tar -xvf gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2
```
Prepend the manual install path to the $PATH variable
```
sudo nano ~/.bashrc
```
Add this to the end of the file, save & exit
```
export PATH=gcc-arm-none-eabi-10.3-2021.10/bin:$PATH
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
### New project
```
mbed-tools new <NEWPATH>
cd !$
mbed-tools deploy
```
### Existing (git) project
````
git clone ...
cd ...
mbed-tools new .
```

## Configure, compile (clean), flash 
````
mbed-tools compile -m NUCLEO_F446RE -t GCC_ARM --clean -f
```