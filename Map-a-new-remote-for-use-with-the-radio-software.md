### Hardware setup
The orange pi already does come with a infrared receiver. There is no need for additional Hardware on the receiver side. As a remote you can use most infrared remotes. They should have at least 6 buttons. Also old ones from a broken device would mostly work.

The Armbian image does already have all necessary software. To verify wether everything is working as needed you can do the following:

1. Verify if kernel modul is loades
```
lsmod | grep sunxi_cir
```

2. Verify if lirc daemon is running
```
systemctl status lirc
``` 

### First test with a remote
First we want to make sure that the lirc device is receiving data. Therefore we first stop the lircd.
```
systemctl stop lirc
```
Then use the following command to show what raw data lirc is receiving
```
mode2 -d /dev/lirc0
```
Now press some buttons on the remote and you should see something like this
```
bla bal bla
```



