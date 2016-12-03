[First steps](#first-steps)<br>
[Clone the git repo of the radio software](#clone-the-git-repo-of-the-radio-software)<br>
[Disable 2 cores and GPU](#disable-2-cores-and-gpu)<br>
[Enable I2S audio Interface](#enable-i2s-audio-interface)<br>
[Install Wiring Pi and Python support](#install-wiring-pi-and-python-support)<br>
[Python Input Event Interface](#python-input-event-interface)<br>
[Configuring digital volume control in ALSA](#configuring-digital-volume-control-in-alsa)<br>
[MPD and python support](#mpd-and-python-support)<br>
[Configure mpd audio output](#configure-mpd-audio-output)<br>
[Install adafruit SSD1306 python libs](#install-adafruit-ssd1306-python-libs)<br>
[Python WIFI lib](#python-wifi-lib)<br>
[Shairport](#shairport)<br>
[Spotify Connect](#spotify-connect)<br>

This page will describe how you get from an "empty" Orange Pi Lite to a device which is fully configured for this streaming client. All config files we are editing are also in the git repository under os-files. But I show the relevant changes here to get a better understanding. 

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
apt-get install git
reboot
```

### Clone the git repo of the radio software
```
cd /install
git clone https://github.com/thk4711/orangepi-radio
```

### Disable 2 cores and GPU
Since we do not connect a monitor and since the radio will not need more that 2 cores we can disable the not needed components. This also will make sure to keep the power consumption well below the 1A. First download the h3 consumption tool and make it executable.
```
wget -q -O /usr/local/bin/h3consumption "https://raw.githubusercontent.com/igorpecovnik/lib/master/scripts/h3consumption"
chmod 755 /usr/local/bin/h3consumption
```

To get a list with all the options you can type:
```
h3consumption -H
```

To disable the GPU and 2 cores:
```
h3consumption -g off -c 2
reboot
```

### Enable I2S audio Interface
In order to do that you have to change the boot configuration in /boot/script.bin

- make a backup copy of the file  
```
cd /boot
cp script.bin script.backup
```

- convert the bin to human readable fex file  
```
bin2fex script.bin script.fex
```

- open script.fex file in editor and do the following changes  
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
now we have to convert the fex file back to the binary format
```
fex2bin script.fex script.bin
```
After a reboot I2S audio is enabled. The following pins will be used for it:
- 27: BCK
- 28: LRCK
- 37: DATA

### Install Wiring Pi and Python support
These are somehow the equivalent to Wiring Pi on the raspberry. These are needed to talk to the GPIO's in python.
- install build requirements
```
sudo apt-get install python-dev python-setuptools swig -y
cd /install
```
- download fork of the wiringpy-python build that contains submodile to wiringOP library
```
git clone --recursive https://github.com/lanefu/WiringPi-Python-OP.git
```
- build C and install both Wiring Pi C library and Python
```
cd WiringPi-Python-OP
cd WiringPi/
sudo ./build
cd ..
export CFLAGS="-lwiringPi -lwiringPiDev"
swig2.0 -python wiringpi.i
sudo python setup.py install
```
- enable gpio kernel module
```
sudo sed -i 's/\#gpio_sunxi/gpio_sunxi/g' /etc/modules
sudo modprobe gpio_sunxi
```

### Python Input Event Interface
That is the python library to interact with /dev/input* devices. That is needed for the infrared control. 
```
pip install evdev
```

### Configuring digital volume control in ALSA
Since the I2S DAC does not allow to control the volume with software we need to configure ALSA to do that for us. Therefore we need to change /etc/asound.conf file.
```
# the I2S sound device
    pcm.real {
      type hw
      card 1
      device 0
    }

    #support  the ipc stuff is needed for permissions, etc.
    pcm.dmixer {
      type dmix
      ipc_key 1024
      ipc_perm 0666
      slave.pcm "real"
      slave {
        period_time 0
        period_size 1024
        buffer_size 8192
        rate 44100
      }
      bindings {
        0 0
        1 1
      }
    }

    ctl.dmixer {
      type hw
      card 1
      }

    # software volume
    pcm.softvol {
      type softvol
      slave.pcm "dmixer"
      control {
        name "Software"
        card 1
      }
    }
    # mpd volume control
    pcm.mpdvol {
      type softvol
      slave.pcm "dmixer"
      control {
        name "MPD"
        card 1
      }
    }
    # ctrl for mpd volume
    ctl.mpdvol {
      type hw
      card 1
    }

    # input
    pcm.input {
            type dsnoop
            ipc_key 3129398
            ipc_key_add_uid false
            ipc_perm 0660
            slave.pcm "810"
    }
    # duplex device
    pcm.duplex {
            type asym
            playback.pcm "softvol"
            capture.pcm "input"
    }

    # default devices
    pcm.!default {
      type plug
      slave.pcm "duplex"
    }

    # for oss devices
    pcm.dsp0 {
      type plug
      slave.pcm "duplex"
    }

```

### MPD and python support
MPD is used for the internet radio streams
```
apt-get install mpd
apt-get install mpc
apt-get install python-mpd
```

### Configure MPD audio output
We need to configure mpd to use the output device with software volume control. For some reason the I2S audio output on the Orange Pi seems to have a problem with 24bit audio (which seems to be the default of mpd). We need to force mpd to generate 32bit 2 channel audio in order to avoid that. Edit the audio_output section on /etc/mpd.conf like this:
```
audio_output {
        type            "alsa"
        name            "Sound Card"
        options         "dev=dmixer"
        mixer_type      "software"
        format          "*:32:2"
}
```

### Install adafruit SSD1306 python libs
This lib is a output driver for python-imaging. Python imaging is a library where you can draw lines, circles, text, etc. 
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
This is needed to display the WiFi signal strength.
```
apt-get install libiw-dev
pip install iwlib
```

### Shairport
That is a software that is a Apple AirPlay audio target. It will show up in the AirPlay section on your I devices.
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
Now we have to modify the config of shairport at /etc/default/shairport
The important entries are:
```
USER=root
GROUP=nogroup

AP_NAME=orange

OUTPUT=alsa
OUTPUT_OPTS=-d dmixer
```

### Spotify Connect
Spotify connect is a functionality of the Spotify service where you can redirect the audio output to another device like the one where you control the playback. These might be the app on your phone or the desktop client. Some time back Spotify released an ARM library which does that (especially all the DRM stuff). Unfortunately they somehow seam to no longer actively work on that. But it still works. Bellow are the steps to install it.

In order to use the Spotify Connect software you need to have a Spotify Premium account. You also need to obtain an application key at [https://devaccount.spotify.com/my-account/keys/](https://devaccount.spotify.com/my-account/keys/). Download the binary key.

There are several ways to get Spotify connect installed on a Raspberry PI. If you want to get the details you can have a look at the [GipHub page](https://github.com/Fornoth/spotify-connect-web) of the project.
I decided to use the packaged release. This does nor require to install docker for the docker release. The installation from source somehow did not work for me. Here are the steps I used:

- setup Zeroconf
If you do not want to start the Spotify Connect with your Spotify credentials there is a way to automate that with Zeroconf.
```
apt-get install avahi-utils
```
In order to get that working you have to install the install avahi-utils package and create a systemd unit file which is announcing the service. This unit file is /etc/systemd/system/spotify-avahi.service
```
[Unit]
Description=Spotify Connect Zeroconf
After=network.target

[Service]
User=root
ExecStart=/usr/bin/avahi-publish-service orange _spotify-connect._tcp 4000 VERSION=1.0 CPath=/login/_zeroconf
Restart=always
RestartSec=10
StartLimitInterval=30
StartLimitBurst=20

[Install]
WantedBy=multi-user.target
```
- now we have to enable it
```
systemctl enable spotify-avahi.service
```
- Next step is installing the spotify connect software. There we use a pre-built chroot.
```
cd /install
wget https://github.com/Fornoth/spotify-connect-web/releases/download/0.0.3-alpha/spotify-connect-web_0.0.3-alpha.tar.gz
tar zxvf spotify-connect-web_0.0.3-alpha.tar.gz
```
- A spotify-connect-web directory will be created, and you'll need to put your spotify_appkey.key in that directory
- Now we need a systemd unit file as well for this. It is /etc/systemd/system/spotify-connect.service and look like:
```
[Unit]
Description=Spotify Connect
After=network.target

[Service]
User=root
WorkingDirectory=/install/spotify-connect-web/
ExecStart=/install/spotify-connect-web/spotify-connect-web --bitrate 320 --name orange --playback_device softvol
Restart=always
RestartSec=10
StartLimitInterval=30
StartLimitBurst=20

[Install]
WantedBy=multi-user.target
```

