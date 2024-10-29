Welcome to the Asterisk-study wiki!

My Installation steps:

Refer to Asterisk installation:
https://docs.rockylinux.org/pl/guides/communications/asterisk_installation/

# ### Update Rocky Linux and install wget

sudo dnf -y update

This will keep your server up-to-date with all packages released or updated since the last update or installation. Then run:
sudo dnf install wget

Add needed repositories
First, install the EPEL (Extra Packages for Enterprise Linux):


sudo dnf -y install epel-release
Next, enable Rocky Linux' PowerTools:


sudo dnf config-manager --set-enabled powertools => sudo dnf config-manager --enable crb

#####
Red Hat has Linux CodeReady Builder. For legal reasons the name of that repo differs in Rocky.

Rocky 8 has powertools
Rocky 9 has crb
For that reason one cannot enable “powertools” in Rocky 9.
#####

Install development tools


sudo dnf group -y install "Development Tools"
sudo dnf -y install git wget

Downloading and configuring the Asterisk build[¶]
Before you download this script, ensure you have the latest version. To do so, navigate to [the Asterisk download link here](http://downloads.asterisk.org/pub/telephony/asterisk/) and look for the latest build of Asterisk. Then copy the link location. As of the writing of this document, the following was the latest build:

wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-20-current.tar.gz 
tar xvfz asterisk-20-current.tar.gz
cd asterisk-20.0.0/

Before running the install_prereq below (and the remaining commands), you are going to need to be the superuser or root. It is much easier at this point to get into sudo permanently for a while. You will exit out of sudo later in the process:


sudo -s
contrib/scripts/install_prereq install
You should see the following when the script completes:

#############################################
## install completed successfully
#############################################

Now that you have all of the required packages, our next step is to configure and build Asterisk:


./configure --libdir=/usr/lib64 --with-jansson-bundled=yes
Assuming that the configuration runs without issue, you will get a large ASCII Asterisk emblem, followed by the following on Rocky Linux:


configure: Package configured for:
configure: OS type  : linux-gnu
configure: Host CPU : x86_64
configure: build-cpu:vendor:os: x86_64 : pc : linux-gnu :
configure: host-cpu:vendor:os: x86_64 : pc : linux-gnu :

Set Asterisk menu options [For more options]¶
This is one of the steps where the administrator will need to do his homework. Many menu options exist that you might not need. Running the following command:


make menuselect

Build and install Asterisk¶
To build, you want to run the following commands in succession:


make
make install

Next, install the basic PBX and configure it. The basic PBX is just that, very basic! You will probably need to make changes going forward to get your PBX to function as you want it to.

make basic-pbx
make config

[me@localhost asterisk-18.11.3]# make config
/bin/sh: line 7: /sbin/chkconfig: No such file or directory
make: *** [Makefile:898: config] Error 127






























































