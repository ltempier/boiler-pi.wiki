## Raspbian
[download raspbian image](http://www.raspberrypi.org/downloads/)
[installing image](http://www.raspberrypi.org/documentation/installation/installing-images/README.md)

use the config interface to configure
the space storage
the keyboard

startx
go to wpa_gui and configure your wifi
sudo apt-get update
sudo apt-get upgrade
// to access with boiler-pi.local
sudo apt-get install avahi-daemon

## Install Node js

wget http://node-arm.herokuapp.com/node_latest_armhf.deb 
sudo dpkg -i node_latest_armhf.deb

## Install deps

git clone git://github.com/quick2wire/quick2wire-gpio-admin.git ~/gpio-admin && cd ~/gpio-admin
make
sudo make install

sudo npm install -g forever

## Install Boiler-pi
git clone https://github.com/ltempier/boiler-pi.git
cd boiler-pi
npm install

