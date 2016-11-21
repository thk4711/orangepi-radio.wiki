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

