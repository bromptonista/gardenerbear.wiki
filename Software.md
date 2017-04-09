# Raspberry Pi Setup
## Distribution: Minibian
### Prepare SD card (Mac OS X instructions)
* Download [ApplePi-Baker] (https://www.tweaking4all.com/software/macosx-software/macosx-apple-pi-baker/) (I used ver. 1.9.4)
* Extract the .app file, copy to Applications
* Download [MiniBian](https://minibianpi.wordpress.com/download/) (I used 2016-03-12-jessie-minibian.tar.gz)
* Double click the tar.gz file to extract MiniBian .img
* insert SD Card
* Run ApplePi-Baker, "Restore Backup"... WARNING: All the data in your SD card will be lost!

### Connect to the Pi 

* Disconnect Power from RPi
* insert SD into your RPi
* Connect Power
* Check your Router which IP the RPi got (for example: 192.168.1.10)
* login with SSH `ssh root@192.168.1.10` (default password: raspberry) (Note: you will get a prompt along the lines of "The authenticity of host '192.168.1.x (192.168.1.x)' can't be established. ECDSA key fingerprint is SHA256:xxx. Are you sure you want to continue connecting (yes/no)?" This is normal, type yes and continue.
 
### Configure

* update apt sources: `apt-get update`
* install raspbian config tool: `apt-get install raspi-config`
* `raspi-config` (configure everything, expand file system etc ...)
 
### Create a user

* install sudo: `apt-get install sudo`
* create a user:  `adduser <username>` and set a password
* edit sudoer file: `nano /etc/sudoer` and add this line: "<username> ALL=(ALL) ALL" under the line "root ALL=(ALL) ALL"
* logout from ssh `exit` and then login again using `<username>@192.168.1.10`

### Configure Go

* install golang: `sudo apt-get install golang`
* add `export GOARM=5` to `.bashrc` or `.zshrc` and `source` it (to make `go build` use ARMv5)

### Direct ethernet connect with internet

* System preferences > sharing, set it on with, "Share your connection from Wifi" > "To computers using ethernet"
* Connect the Pi and the mac using their ethernet ports and then turn on the Pi
* In System preferences > network, the ethernet connection should be green with some random address assigned. Wait a few seconds until the Pi finished its boot process
* Use `arp -a` to check arp table entries and get the Pi IP. You should see something similar to :

````bash
➜  ~  arp -a
? (192.168.2.1) at XX:XX:XX:XX:62:a5 on en1 ifscope [ethernet]         #ether interface
? (192.168.2.255) at ff:ff:ff:ff:ff:ff on en1 ifscope [ethernet]       #ether interface broadcast
? (192.168.3.2) at XX:XX:XX:XX:7b:63 on bridge100 ifscope [bridge]     #bridge (internet sharing) with Pi assigned IP addr
? (192.168.3.255) at ff:ff:ff:ff:ff:ff on bridge100 ifscope [bridge]   #bridge broadcast
````

* Go ahead and ssh to *192.168.3.2*  which is the IP that get assigned to the raspberry pi


## Project files
### auth.py
### gardenerbear_full.py
### gardenerbear_moisturesensor.py
### gardenerbear_startwater.py
### gardenerbear_stopwater.py
### gardenerbear_twitter.py
### gardenerbear.sh

# Arduino Setup