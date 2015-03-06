Here's the overall cluster architecture we're targeting:

<p align="center"><img src="https://raw.githubusercontent.com/geerlingguy/raspberry-pi-dramble/master/images/raspberry-pi-dramble-lemp-redis-architecture.png" alt="Raspberry Pi Dramble - Server Architecture Diagram" /></p>

Once all the Pis are online and operational, all you need to do to get them provisioned is run the command below (in the root directory of this project), then sit back for a few minutes while all the software is installed and configured (note that you may need to run `ansible-galaxy -r playbooks/requirements.txt` to install Ansible role dependencies if they're not already on your system):

    $ ansible-playbook -i inventory main.yml

After 5-10 minutes, you should see a summary of the completed tasks:

    PLAY RECAP ****************************************************************
    10.0.1.60               : ok=4   changed=7    unreachable=0    failed=0
    10.0.1.61               : ok=3   changed=8    unreachable=0    failed=0
    10.0.1.62               : ok=3   changed=8    unreachable=0    failed=0
    10.0.1.63               : ok=3   changed=8    unreachable=0    failed=0
    10.0.1.64               : ok=3   changed=5    unreachable=0    failed=0
    10.0.1.65               : ok=4   changed=9    unreachable=0    failed=0

At this point, all the software that will support your Drupal site is installed.

> To un-provision a Pi, you can either use `apt-get remove --purge [package]` and `apt-get autoremove` to remove installed packages/configuration, then reboot... or you can reimage the microSD cards from a fresh copy of Raspbian or `diet-raspbian`. I prefer the latter, but for quick testing/experimentation will do the former (or create Ansible playbooks to back out all the changes).