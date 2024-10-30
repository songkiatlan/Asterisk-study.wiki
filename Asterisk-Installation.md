# Install Asterisk 22 on Rocky Linux 9.4

sudo -s<br/>

vi /etc/selinux/config<br/>
selinux=disabled<br/>

systemctl stop firewalld<br/>
systemctl disable firewalld<br/>

dnf install epel-release<br/>
dnf config-manager --set-enabled crb<br/>
dnf group install “Development Tools”<br/>

wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-22-current.tar.gz<br/>
tar xvfz asterisk-22-current.tar.gz<br/>
cd asterisk-22.0.0/<br/>

dnf install -y initscripts chkconfig<br/>
./contrib/scripts/get_mp3_source.sh<br/>
contrib/scripts/install_prereq install<br/>

./configure --libdir=/usr/lib64 --with-jansson-bundled<br/>

make menuselect ### (optional)

make<br/>
make install<br/>
make samples<br/>
make basic-pbx<br/>
make config<br/>

ldconfig<br/>
reboot<br/>

asterisk -rvvv<br/>

# Install Asterisk 20.4.0 on Rocky Linux 9.2
https://community.asterisk.org/t/install-asterisk-20-4-0-on-rocky-linux-9-2/98325/2

sudo -s

vi /etc/selinux/config
selinux=disabled

systemctl stop firewalld
systemctl disable firewalld

dnf install epel-release
dnf config-manager --set-enabled crb
dnf group install “Development Tools”

wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-20-current.tar.gz<br/>
tar xvfz asterisk-20-current.tar.gz
cd asterisk-20.4.0/

dnf install -y initscripts svn chkconfig<br/>
./contrib/scripts/get_mp3_source.sh<br/>
contrib/scripts/install_prereq install<br/>

./configure --libdir=/usr/lib64 --with-jansson-bundled<br/>

make menuselect ### (optional)

make<br/>
make install<br/>
make samples<br/>
make basic-pbx<br/>
make config<br/>

ldconfig
reboot

asterisk -rvvv


# How to install Asterisk on Rocky Linux 9.2
https://www.linuxhelp.com/how-to-install-asterisk-on-rocky-linux-9-2#!#google_vignette
