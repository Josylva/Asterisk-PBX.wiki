Welcome to the Asterisk-PBX wiki!
This wiki expands on the README with detailed installation, configuration, and troubleshooting notes.
Use it as a guide to replicate the lab or as a reference for your own VoIP projects

This lab was executed with Linux, VirtualBox and networks.

computer and operating systems:
Windows 11 with 4GB of RAM and about 50GBs of hard disk space, softphones was installed on Windows and Asterisk in the VirtualBox using Ubuntu 16.04.7 LTS

# Instruction followed

Step 1: Install Ubuntu 16.04.7 Server in a virtual machine (you may use 32 or 64bits), for the examples I have used the 64 bit version for this training.
you may download the image from [releases.ubuntu.com/16.04.7](http://releases.ubuntu.com/16.04.7).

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

Configure the general options in the file /etc/asterisk/sip.conf


Use your favorite editor (nano or vim) to include the following lines in the beginning of the file

[general]

bindport = 5060

bindaddr = 0.0.0.0

allowguest = no

disallow = all

allow = ulaw

Configure your SIP extensions  

[john]

type=friend

secret=mark090#

host=dynamic

context=from-internal

[uche]  

type=friend  

secret=mark090#  

host=dynamic  

context=from-internal

[mark]  

type=friend  

secret=mark090#  

host=dynamic  
 
context=from-internal

Configure the softphones by using your server IP address and the SIP secret.

Check the creation of the extensions and trunks using

sip reload

sip show peers

sip show registry

Configuring the extensions

Move the current file extensions.conf to extensions.conf.default

mv extensions.conf extensions.conf.default

[from-internal]

exten => 5000,1,Dial(SIP/john,20)

exten => 5001,1,Dial(SIP/uche,20)

exten => 5002,1,Dial(SIP/mark,20)

Dial between phones

Now test a call between 5000 and 5001

Record two messages

In this lab we will use the Record() command to record a few audio messages. The first message for the autoattendant and the second for the IVR.

At /etc/asterisk/extensions.conf, in the context [from-internal] include the following lines

[from-internal]

exten => _4.,1,Record(${EXTEN:1}:gsm)

exten => _4.,n,wait(1)

exten => _4.,n,Playback(${EXTEN:1})

exten => _4.,n,Hangup()

After editing don't forget to reload the dialplan (CLI>dialplan reload)

From one of the softphones dial 4menu1 and record the following message "Welcome. Please dial the extension number, or stay on the line to be connected to an operator.". Press # at the end to hear what you've just recorded.

Repeat the process now, for the file menu2 (dial 4menu2) and record the following message “For Sales, press 1. For Technical Support, press 2. For Financial Services, press 3.” Press # at the end to hear what you've just recorded.

[from-internal]

;Extension to simulate an incoming call

exten=>8,1,goto(aasiptrunk,9999,1)

[from-siptrunk]

include=aasiptrunk

[aasiptrunk]

exten=>9999,1,answer()

exten=>9999,n,background(menu1)

exten=>9999,n,waitexten(10)

exten=>9999,n,Dial(${OPERATOR})

exten=>5000,1,Dial(SIP/john)

exten=>5001,1,Dial(SIP/uche)

exten=>5002,1,Dial(SIP/mark)

voicemail.conf

[general]

format=wav49|gsm|wav

[default]

5000=>5000,Caixa do PAP2,root@localhost,,|attach=yes|delete=0

5001=>5001,Xlite, root@localhost,,|attach=yes|delete=0

extensions.conf

[stdexten]

exten=>s,1,Dial(${ARG1},20,tT)

exten=>s,n,Goto(${DIALSTATUS})

exten=>s,n,hangup()

exten=>s,n(BUSY),voicemail(${ARG2},b)

exten=>s,n,hangup()

exten=>s,n(NOANSWER),voicemail(${ARG2},u)

exten=>s,n,hangup()

exten=>s,n(CANCEL),hangup

exten=>s,n(CHANUNAVAIL),hangup

exten=>s,n(CONGESTION),hangup

Then change the [from-internal to

[from-internal]

exten=>5000,1,Gosub(stdexten,s,1(SIP/john,${EXTEN}))

exten=>5001,1,Gosub(stdexten,s,1(SIP/uche,${EXTEN}))

exten=>5002,1,Gosub(stdexten,s,1(SIP/mark,${EXTEN}))

exten=>8,1,voicemailmain()

Reload the dialplan (CLI>dialplan reload) and dial 8 to test the voicemail menu.

Step 5: Conference Room

To configure a conference room, is just one step

exten=5,1,Confbridge(main)

Music On Hold

To test music on hold type commands below

Edit the file /etc/asterisk/extensions.conf and add the following configuration in the context [from-internal]

; Music on Hold test

exten => 8100,1,Answer()

exten => 8100,n,MusicOnHold(default,30)

`Note: CLI>dialplan reload`

Call Parking

Prepare your dialplan for call parking

in the file /etc/asterisk/extensions.conf in the context [from-internal] add

; Call Parking

include => parkedcalls

To test, call from one phone to the other, transfer to the 700, record the parked extensions. hangup the phone and call the parked extension a few seconds later, you should get the same call.

Call Pickup

Prepare Asterisk for call pickup.

Edit the file /etc/asterisk/features.conf and remove the semicolon (;) from the following line

;pickupexten = *8

Note: Use module reload features to reload the features.conf

Prepare your extensions adding callgroups and pickupgroups in the sip.conf file

callgroup=1 pickupgroup=1 directmedia=no

 Follow Me

To test follow me, you will have to change two files, followme.conf and extensions.conf

Edit the file /etc/asterisk/followme.conf and add these lines to the end of the file

[5001]

context=from-internal

number=5000

[5000]

context=from-internal

number=5002

Then edit the file /etc/asterisk/extensions.conf and add the bold line in the MACRO.

[stdexten]

exten=>s,1,Dial(${ARG1},20,tT)

**exten=>s,n,FollowMe(${ARG2})**

exten=>s,n,Goto(${DIALSTATUS})

exten=>s,n,hangup()

exten=>s,n(BUSY),voicemail(${ARG2},b)

exten=>s,n,hangup()

exten=>s,n(NOANSWER),voicemail(${ARG2},u)

exten=>s,n,hangup()

exten=>s,n(CANCEL),hangup

exten=>s,n(CHANUNAVAIL),hangup

exten=>s,n(CONGESTION),hangup

## Using PJSIP

SIP using the new channel driver PJSIP.
Disable chan_sip and load chan_pjsip

Edit /etc/asterisk/modules.conf and change the following lines.

;noload => chan_pjsip.so

noload =>chan_sip.so

Go to the Linux command line and restart Asterisk

#/etc/init.d/asterisk restart

Save the original pjsip.conf to pjsip.conf.default

Configure the new pjsip.conf

[transport-udp-main]

type=transport

protocol=udp

bind=0.0.0.0:5060

[transport-udp-alternative]

type=transport

protocol=udp

bind=0.0.0.0:5080

[john]

type=endpoint

transport=transport-udp-main

context=from-internal

disallow=all

allow=ulaw

aors=john

auth=john

[john]

type=auth

auth_type=userpass

username=john

password=mark090#

[john]

type=aor

max_contacts=2

[uche]
type=endpoint

transport=transport-udp-main

context=from-internal

disallow=all

allow=ulaw

aors=uche

auth=uche

[uche]

type=auth

auth_type=userpass

username=uche

password=mark090#

[uche]

type=aor

max_contacts=2

[mark]

type=endpoint

transport=transport-udp-main

context=from-internal

disallow=all

allow=ulaw

aors=mark

auth=mark

[mark]

type=auth

auth_type=userpass

username=mark

password=mark090#

[mark]

type=aor

max_contacts=2

auth_type=userpass

For extension.conf

## Change the naming of the SIP channels in extensions.conf

[globals]

OPERATOR=PJSIP/uche

[from-internal]

exten => _4.,1,Record(${EXTEN:1}:gsm)

exten => _4.,n,wait(1)

exten => _4.,n,Playback(${EXTEN:1})

exten => _4.,n,Hangup()

include => parkedcalls



exten=>5000,1,Gosub(stdexten,s,1(PJSIP/john,${EXTEN}))

exten=5001,1,Gosub(stdexten,s,1(PJSIP/uche,${EXTEN}))

exten=5002,1,Gosub(stdexten,s,1(PJSIP/mark,${EXTEN}))

exten=5,1,Confbridge(main)

exten=8,1,voicemailmain()

exten => 8100,1,Answer()

exten => 8100,n,MusicOnHold(default,30)



;exten=>_9.,1,dial(SIP/siptrunk/${EXTEN:1},20)

;exten=8,1,goto(aasiptrunk,9999,1)

for PJSIP Use these commands on the cli:

pjsip show endpoints

pjsip show contacts

pjsip show aors


<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/2cd7241f-4fe6-4443-a99c-fbeb4d40df85" />

