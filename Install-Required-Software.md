### First steps
- Start with a JESSIE server image from the [Armbian download page](https://www.armbian.com/orange-pi-lite/)
- configure the network 
- create a install directory and cd into it
```
mkdir /install
cd /install
```
- Bring everything up to date
```
apt-get update
apt-get upgrade
reboot
```

### Enable I2S audio Interface
In order to do that you have to change the boot configuration in /boot/script.bin

#### make a backup copy of the file  
```
cd /boot
cp script.bin script.backup
```

#### convert the bin to human readable fex file  
```
bin2fex script.bin script.fex
```

#### open script.fex file in editor and do the following changes  
Now change the following Entries (this will disable the 2nd i2c bus):
```
[twi1]
twi_used = 1
```
to
```
[twi1]
twi_used = 0
```
and
```
[pcm0]
daudio_used = 0
```
to
```
[pcm0]
daudio_used = 1
```
now we have to convert the fix file back to the binary format
```
fex2bin script.fex script.bin
```
After a reboot I2S audio is enabled. The following pins will be used for it:
- 27: BCK
- 28: LRCK
- 37: DATA

### Install Wiring-Pi + Python support
```
# install build requirements
sudo apt-get install python-dev python-setuptools swig -y

cd /install

# download fork of the wiringpy-python build that contains submodile to wiringOP library
git clone --recursive https://github.com/lanefu/WiringPi-Python-OP.git

# build C and install both Wiring Pi C library and Python
cd WiringPi-Python-OP
cd WiringPi/
sudo ./build
cd ..
export CFLAGS="-lwiringPi -lwiringPiDev"
swig2.0 -python wiringpi.i
sudo python setup.py install

# enable gpio kernel module
sudo sed -i 's/\#gpio_sunxi/gpio_sunxi/g' /etc/modules
sudo modprobe gpio_sunxi
```

### Python Input Event Interface
```
pip install evdev
```

### MPD and python support
```
apt-get install mpd
apt-get install mpc
apt-get install python-mpd
```

### Install adafruit SSD1306 python libs
```
cd /install
apt-get install build-essential python-pip
pip install Adafruit_BBIO
apt-get install python-imaging python-smbus
apt-get install git
git clone https://github.com/adafruit/Adafruit_Python_SSD1306.git
cd Adafruit_Python_SSD1306
python setup.py install
```

### Python WIFI lib
```
apt-get install libiw-dev
pip install iwlib
```

### Shairport
```
cd /install
apt-get install libssl-dev libavahi-client-dev libasound2-dev avahi-daemon
git clone https://github.com/abrasive/shairport.git
cd shairport
./configure
make
make install
cp scripts/debian/init.d/shairport /etc/init.d/
cp scripts/debian/default/shairport /etc/default/
```


