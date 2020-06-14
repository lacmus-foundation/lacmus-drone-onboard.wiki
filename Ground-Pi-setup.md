## Install mavlink-router

https://github.com/intel/mavlink-router

`$ sudo apt install python-future python3-future libtool autoconf`

`$ ./autogen.sh && ./configure CFLAGS='-g -O2' \`
    `--sysconfdir=/etc --localstatedir=/var --libdir=/usr/lib64 \`
    `--prefix=/usr`

`$ make`

`$ sudo make install`

## Install wifibroadcast-bridge

## Setup WiFi Access Point on built-in iface

https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md

`sudo apt install hostapd dnsmasq iptables-persistent`

`sudo systemctl unmask hostapd`

`sudo systemctl enable hostapd`

`sudo nano /etc/dhcpcd.conf`

Go to the end of the file and add the following:

`interface wlan0
    static ip_address=192.168.4.1/24
    nohook wpa_supplicant`



