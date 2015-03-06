**If you used the default Raspbian image**, you need to:

  1. Find the Raspberry Pi's IP address (I use the [Fing](https://itunes.apple.com/us/app/fing-network-scanner/id430921107?mt=8) app for this purpose), and connect via SSH: `ssh pi@[IP-ADDRESS]` (default username is `pi` and default password is `raspberry`).
  2. Default username is `pi` and default password is `raspberry`.
  3. Once logged in, run `sudo raspi-config`, and follow the prompts.

**If you are using the `diet-raspbian` image, you need to:

  1. Find the Raspberry Pi's IP address (I use the [Fing](https://itunes.apple.com/us/app/fing-network-scanner/id430921107?mt=8) app for this purpose), and connect via SSH: `ssh pi@[IP-ADDRESS]` (default username is `pi` and default password is `raspberry`).
  2. Select 'Expand Filesystem' and then 'Ok' when it's complete.
  3. Select 'Change User Password' if you would like to set a different password for the 'pi' account.
  4. Set Overclocking options if you so desire.
  5. Select 'Finish' and restart the Pi so the filesystem is expanded.

> You may also need to run `sudo swapoff --all && sudo rm -rf /var/swap` if you get an 'out of disk space' error in any of the preceding steps.

After doing this, you should have a Pi that's ready to be provisioned!