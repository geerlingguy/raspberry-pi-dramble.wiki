## Format a USB-connected drive on the Raspberry Pi in Raspbian

  1. Get the drive's path using `$ sudo fdisk -l`
  2. Enter `fdisk` to edit the disk's partition table: `$ sudo fdisk /dev/sda1`*
    1. `d`, `n`, `p`, `1`, `<enter>`, `<enter>`, `w`
  3. Format the partition: `$ sudo mkfs -t ext4 /dev/sda1`*
  4. Create a directory (e.g. `/ssd`) and mount the partition: `$ sudo mount /dev/sda1 /ssd`
  5. (If you want the disk mounted on boot) Edit fstab and add the drive: `$ sudo nano /etc/fstab`

See [this post](http://askubuntu.com/a/384063) for more tips.

*We're assuming the device is `sda1`. It could be something else, depending on your system's configuration/hardware.*