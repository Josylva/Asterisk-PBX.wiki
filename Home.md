Welcome to the Asterisk-PBX wiki!
This wiki expands on the README with detailed installation, configuration, and troubleshooting notes.
Use it as a guide to replicate the lab or as a reference for your own VoIP projects

This lab was executed with Linux, VirtualBox and networks.

computer and operating systems:
Windows 11 with 4GB of RAM and about 50GBs of hard disk space, softphones was installed on Windows and Asterisk in the VirtualBox using Ubuntu 18.04 LTS

# Instruction followed

Step 1: Install Ubuntu 18.04 Server in a virtual machine (you may use 32 or 64bits), for the examples I have used the 64 bit version for this training.
you may download the image from [releases.ubuntu.com/18.04](http://releases.ubuntu.com/18.04).

Step 2: Download and extract
cd /usr/src
wget https://downloads.asterisk.org/pub/telephony/asterisk/old-releases/asterisk-16.30.0.tar.gz
tar -xzvf asterisk-16.30.0.tar.gz
cd asterisk-16.30.0
./configure --with-jansson-bundled
make menuselect
make && sudo make install && sudo make config && sudo make samples

Test if Asterisk is running
asterisk –vvvvvvvvgc

Stop the Asterisk process using:

cli>core stop now

To connect to the Asterisk Console running on background use
asterisk -r

Remove chan_pjsip to avoid conflicts
cd /etc/asterisk
nano modules.conf

Add noload=chan_pjsip.so
Remove the ; from noload=chan_sip.so

This will make the chan_sip the standard SIP channel. While it is deprecated chan_sip is by far the most used SIP channel for Asterisk