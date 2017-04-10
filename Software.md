# Raspberry Pi Setup
## Distribution: Minibian
### Prepare SD card (Mac OS X instructions)
* Download [ApplePi-Baker] (https://www.tweaking4all.com/software/macosx-software/macosx-apple-pi-baker/) (I used ver. 1.9.4)
* Extract the .app file, copy to Applications
* Download [MiniBian](https://minibianpi.wordpress.com/download/) (I used 2016-03-12-jessie-minibian.tar.gz)
* Double click the tar.gz file to extract MiniBian .img
* insert SD Card
* Run ApplePi-Baker, "Restore Backup"... WARNING: All the data in your SD card will be lost!

### Connect to the RPi 

* Disconnect Power from RPi
* insert SD into your RPi
* Connect Power
* Check your Router which IP the RPi got (for example: 192.168.1.10)
* login with SSH `ssh root@192.168.1.10` (default password: raspberry) (Note: you will get a prompt along the lines of "The authenticity of host '192.168.1.10 (192.168.1.10)' can't be established. ECDSA key fingerprint is SHA256:xxx. Are you sure you want to continue connecting (yes/no)?" This is normal, type yes and continue.
 
### Configure the RPi

* Change the default password: `passwd` - put a root password of your choice and REMEMBER it
* Change the SSH server keys because the ones that come with the image file make it easy to impersonate your system (since everybody has access to those keys): `rm /etc/ssh/ssh_host_*` then `dpkg-reconfigure openssh-server`
* update apt sources: `apt-get update`
* upgrade packages: `apt-get upgrade`
* install raspbian config tool: `apt-get --yes --force-yes install raspi-config` (this will take a while)
* `raspi-config` (configure everything: 1. Password (if you didn't before), 2. Hostname (something you can remember, better than minibian), 3. Boot options (you can leave as-is), 4. Localisation (select locale [otherwise you'll get some errors later], timezone [should get it automatically], select wifi country), 5. Interfacing options: P1 - enable camera, P3 - enable VNC, P5 - enable I2C*, P8 - enable remote GPIO* [*unless you are simply using the Arduino for all sensor and watering functions], 6. Overclock (I go for medium), 7. Advanced options: A1. Expand filesystem, A3. memory split (we won't use the GPU so choose 16MB for it))
* Finish - Reboot now
 
### Create a user
* connect again
* install sudo: `apt-get --yes --force-yes install sudo`
* create a user:  `adduser gardenerbear` and set a password
* install nano (or your favourite linux text editor): `apt-get --yes --force-yes install nano`
* edit sudoers file: `nano /etc/sudoers` and add this line: "gardenerbear    ALL=(ALL:ALL) ALL" under the line "root    ALL=(ALL:ALL) ALL" - Ctrl+X to exit, yes to save
* logout from ssh `exit` and then login again using `gardenerbear@192.168.1.10`

### Configure Google Go

* install golang 1.8.1 (or check the latest version at [Go Language] (https://golang.org/dl/)): `wget https://storage.googleapis.com/golang/go1.8.linux-armv6l.tar.gz` then `tar -C /usr/local -xzf go1.8.1.linux-armv6l.tar.gz`
* add to PATH: `sudo nano ~/.bashrc`, then add `export PATH=$PATH:/usr/local/go/bin` - Ctrl+X to exit, yes to save
* reboot with `sudo reboot`, then check with `go version` after logging in again
* A simpler option is to use apt-get: `sudo apt-get --yes --force-yes install golang` (this will take a while)
* this installs Go 1.3.3: check with `go version`

### Install PiPass (I'm using my Gardener Bear as a Nintendo 3DS HomePass as well)

* download installer script: `wget https://www.dropbox.com/sh/pe2v63t476pmg9n/AAA02w118faNNkmI0xMMUDR9a/install_pipass.sh`
* change permissions: `sudo chmod 755 install_pipass.sh`
* Run installer (this will take a while): `./install_pipass.sh`
* Note PiPass will install some important packages for your Pi Minibian: namely Python, wireless drivers and the web server
* The RPi will reboot. Use your browser on your computer to access http://192.168.1.10 - you should get the default Apache2 webpage.
* Now you can connect your wireless adapter to the RPi!
* Connect with SSH again. Run `sudo rm -rf /var/www/html/index.html`, `sudo mv /var/www/assets /var/www/html`, sudo mv /var/www/*.html /var/www/html. Access http://192.168.1.10 again.
#### Configure PiPass
* Go to your Nintendo 3DS and open up your connection settings to find out your 3DS' MAC address. Once you have your MAC address, you can add it to the authenticated list by doing the following:
** Click "PiPass".
** Click "Settings".
** Enter your 3DS' MAC address on a separate line and in the format of XX:XX:XX:XX:XX:XX.
** Edit the default folder for PiPass to /var/www/html/
** Click "Save"
** Click "PiPass".
** Click "Start".
** Click "Start PiPass".

### Configure remot3.it

Use [www.remot3.it] (http://forum.weaved.com/t/upgrade-your-pi-to-remot3-it-from-weaved/1154/6) to make secure, private connections to your Pi across the Internet and automate repetitive bulk operations using a "one-to-many" command line interface to 10s, 100s, or 1000s of Pi in the field.
* Download and install the weavedconnectd deb package that includes support for remot3.it: `sudo apt-get --yes --force-yes install weavedconnectd`
* Register for a (free) remot3.it account while the above is working
* Run weavedinstaller: sudo weavedinstaller
* Attach SSH and HTTP services
* Now you can remotely access your RPi

### Configure Node.js

* You could get the 6.x package for ARMv6 (original Pi): `https://nodejs.org/dist/v6.10.2/node-v6.10.2-linux-armv6l.tar.xz` (for ARMv7 (Pi2), ARMv8 (Pi3) there are different packages), then install dependencies to decompress: `sudo apt-get install xz-utils` and finally install: `tar -xvf node-v6.10.2-linux-armv6l.tar.xz`, `sudo mv node-v6.10.2-linux-armv6l /opt/node`, `sudo mkdir /opt/bin `, `sudo ln -s /opt/node/bin/* /opt/bin/` and add to path: `sudo nano ~/.bashrc` and add /opt/bin.
* Reboot. Check with `node -v` (should be v6.10.2) and `npm --version` (should be 3.10.10) 
* Or simply install 4.2.1: `wget http://node-arm.herokuapp.com/node_latest_armhf.deb`
* Then install: `sudo dpkg -i node_latest_armhf.deb`

### Configure MongoDB

* MongoDB is a popular NOSQL database that is often used with Node.js - we will use this instead of AWS DynamoDB
* Install with: `sudo apt-get install mongodb-server`
* Start the service with: `sudo service mongod start`, then add the same line to the .bashrc file

### Wrap things up

* This must have taken a while! 
* update apt sources again, upgrade, autoremove, autoclean: `sudo apt-get update && sudo apt-get -y upgrade && sudo apt-get autoremove && sudo apt-get autoclean`


## Project files
### auth.py
### gardenerbear_full.py
### gardenerbear_moisturesensor.py
### gardenerbear_startwater.py
### gardenerbear_stopwater.py
### gardenerbear_twitter.py
### gardenerbear.sh

# Arduino Setup