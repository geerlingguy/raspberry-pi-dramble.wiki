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