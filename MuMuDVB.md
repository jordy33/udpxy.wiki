# Stingray & MuMuDVB

Download Raspbian image and format SD card
```
cd ~/Downloads
ls -lha | grep jessie
unzip 2017-01-11-raspbian-jessie-lite.zip
sudo dd bs=1m if=2017-01-11-raspbian-jessie-lite.img of=/dev/rdisk2
```
Boot raspberry pi, connect hdmi monitor and keyboard, once boot log with:  
user: pi  
password: raspberry  
Introduce the following commands:
```
raspi-config --expand-rootfs
sudo reboot
raspi-config

```
Enter sudo raspi-config in a terminal window.  
Select Interfacing Options.  
Navigate to and select SSH.  
Choose Yes.  
Select Ok.  
Choose Finish.  

Install Requirements
```
lsb_release
sudo apt-get update
sudo apt-get upgrade
sudo apt-get -y install git
sudo git clone https://github.com/jordy33/stin_mumudvb.git
sudo apt-get -y install build-essential
sudo apt-get -y install dvb-apps
```
Compile tune-s2
```
cd tune-s2
sudo make
cd ..
```
Compile udproxy
```
cd udpxy
sudo make
sudo make install
```
To support 8psk for prof7500:
Download the folowing file with sftp and then get:
```
/lib/modules/<currentversion>/kernel/drivers/media/dvb-frontends/stv0900.ko
```
Modify the file with [Hex Editor](https://mh-nexus.de/en/hxd/)

```
Open a copy of the stv0900.ko file in your preferred hex editor and search for:  
  
73 f5 c0 00 73 f3 c0 00  
  
Change the two c0 bytes to 00 . (Example Below):

73 f5 00 00 73 f3 00 00 . 
  
Save and replace the stv0900.ko file wherever it was . 
```
Upload the file to the same location

```
```
