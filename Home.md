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


Install development tools

sudo dnf group -y install "Development Tools"
sudo dnf -y install git wget












































































