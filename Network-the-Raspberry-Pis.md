There is an included playbook (inside `setup/networking`) which will set up all the Pi networking configuration following the below network layout:

  - `bal1.pidramble.com` (10.0.1.60)
  - `www1.pidramble.com` (10.0.1.61)
  - `www2.pidramble.com` (10.0.1.62)
  - `www3.pidramble.com` (10.0.1.63)
  - `cache1.pidramble.com` (10.0.1.64)
  - `db1.pidramble.com` (10.0.1.65)

To use it, you will need to know the IP addresses and MAC addresses for all six Pis as they are currently set up. Map each MAC address to the new structures inside the networking `vars.yml`, and add all the Pi IP addresses under the `[pis]` group inside the networking `inventory` file. Then run (within the `setup/networking` directory):

    $ ansible-playbook -i inventory main.yml

After this, you will need to reboot all the Pis, which can be done from inside the same directory (since those IP addresses will still be active until after the reboot) using:

    $ ansible -i inventory -a "shutdown -r now" -s

Once rebooted, you should be able to follow the next steps to set up the Pis.

> This networking configuration works for me and my local network setup. If you'd like to adjust the private network range used, or the IP addresses, etc., you'll need to do that on your own :)

## General Networking Information

Generally speaking, networking setup is done via `/etc/network/interfaces`, and WiFi specific configuration in `/etc/wpa_supplicant/wpa_supplicant.conf`.

### Setting up WiFi

See: [Setting up the Edimax EW-7811Un or Tenda W311Mi 802.11b/g/n WiFi Adapter on a Raspberry Pi](http://www.midwesternmac.com/blogs/jeff-geerling/edimax-ew-7811un-tenda-w311mi-wifi-raspberry-pi).

### Gigabit Networking

See: [Getting Gigabit Networking on a Raspberry Pi 2 and B+](http://www.midwesternmac.com/blogs/jeff-geerling/getting-gigabit-networking).

### Switching Network Interfaces

When switching network interfaces, you should follow the process below to make sure you can connect over the new network interface and it has its routing configured correctly:

  1. Log into the interface you want to test (e.g. IP .35 for Wifi, .36 for Ethernet, in my case).
  2. `$ sudo ifdown [eth0|wlan0]` (whichever one you are *not* connected through).
  3. `$ sudo ifconfig -a` to list all interfaces and verify current status.
  4. `$ ping 8.8.8.8` to test Internet connectivity, and if it's down:
    1. `$ ip route show` to make sure there's a `default` route configured.
    2. If not, `$ sudo ip route add default via 10.0.1.1 dev [eth0|wlan0]` (whichever one you *are* connected through).
    3. `$ ping 8.8.8.8` again to test Internet connectivity.
  5. Profit!