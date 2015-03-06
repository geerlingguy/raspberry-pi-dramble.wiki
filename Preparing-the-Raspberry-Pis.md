Assuming you've cloned a `diet-raspbian`-based image, you shouldn't need to configure the Pis directly (via terminal session with a connected display/keyboard). However, if you use the default Raspbian image, and still need to perform the initial configuration steps (e.g. `raspi-config`), you can still do so headless via SSH:

  1. Find the Raspberry Pi's IP address (I use the [Fing](https://itunes.apple.com/us/app/fing-network-scanner/id430921107?mt=8) app for this purpose), and connect via SSH: `ssh pi@[IP-ADDRESS]`
  2. Default username is `pi` and default password is `raspberry`.
  3. Once logged in, run `sudo raspi-config`, and follow the prompts.

Even if you *did* use the `diet-raspbian` image, you should expand the filesystem to fill the entire microSD card on each Pi using the first option in `sudo raspi-config` (this requires a reboot). This process is covered in detail in the `diet-raspian` [guide](https://github.com/geerlingguy/diet-raspbian#creating-a-new-diet-raspbian-disk-image-for-cloning).