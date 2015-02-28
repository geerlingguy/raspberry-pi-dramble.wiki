Generally speaking, networking setup is done via `/etc/network/interfaces`, and WiFi specific configuration in `/etc/wpa_supplicant/wpa_supplicant.conf`.

## Setting up WiFi

See: [Setting up the Edimax EW-7811Un or Tenda W311Mi 802.11b/g/n WiFi Adapter on a Raspberry Pi](http://www.midwesternmac.com/blogs/jeff-geerling/edimax-ew-7811un-tenda-w311mi-wifi-raspberry-pi).

## Gigabit Networking

See: [Getting Gigabit Networking on a Raspberry Pi 2 and B+](http://www.midwesternmac.com/blogs/jeff-geerling/getting-gigabit-networking).

## Switching Network Interfaces

When switching network interfaces, you should follow the process below to make sure you can connect over the new network interface and it has its routing configured correctly:

  1. Log into the interface you want to test (e.g. IP .35 for Wifi, .36 for Ethernet, in my case).
  2. `$ sudo ifdown [eth0|wlan0]` (whichever one you are *not* connected through).
  3. `$ sudo ifconfig -a` to list all interfaces and verify current status.
  4. `$ ping 8.8.8.8` to test Internet connectivity, and if it's down:
    1. `$ ip route show` to make sure there's a `default` route configured.
    2. If not, `$ sudo ip route add default via 10.0.1.1 dev [eth0|wlan0]` (whichever one you *are* connected through).
    3. `$ ping 8.8.8.8` again to test Internet connectivity.
  5. Profit!