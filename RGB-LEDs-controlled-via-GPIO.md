Since the main purpose of the Dramble is to demonstrate Ansible deployments, it's nice to be able to visualize the process. Since the Raspberry Pi has a 40-pin GPIO header with many software-controlled pins, it's relatively easy to interface with external circuits to indicate status visually. One of the simplest circuits is an LED, which requires a resistor, an LED, and a connection between the LED and ground/3.3V on the Pi.

In our case, we can wire up a little board with a bright RGB LED so the Pi can display its status or other information using any color in the rainbow, and can even fade the LED in and out so the Pi looks like it's 'breathing' (using Pulse-Width Modulation, or PWM for short)!

<p align="center"><img src="https://raw.githubusercontent.com/geerlingguy/raspberry-pi-dramble/master/images/led-boards/led-board-detail.jpg" alt="Raspberry Pi Dramble - RGB LED GPIO board" /></p>

For my own Dramble, I've built six such RGB LED boards (one is pictured above), and I used the following parts to make each board:

  - 6x [RGB LED (5mm common cathode)](http://www.amazon.com/gp/product/B006S21SAK/ref=as_li_tl?ie=UTF8&camp=1789&creative=390957&creativeASIN=B006S21SAK&linkCode=as2&tag=httpwwwmidw06-20&linkId=UBHKST4PK75SM4HB)
  - 6x [2x4 pin female headers](http://www.amazon.com/gp/product/B00QL0G124/ref=as_li_tl?ie=UTF8&camp=1789&creative=390957&creativeASIN=B00QL0G124&linkCode=as2&tag=httpwwwmidw06-20&linkId=HTH5BSQOPCBL75MQ)
  - 2x [4x6cm double-sided prototype PCB](http://www.amazon.com/gp/product/B00CGV6TZG/ref=as_li_tl?ie=UTF8&camp=1789&creative=390957&creativeASIN=B00CGV6TZG&linkCode=as2&tag=httpwwwmidw06-20&linkId=QKCSF34FCSLQSW7T) (each cut in half, twice, so I had 8 to work with)
  - 18x [470Ω resistors](http://www.amazon.com/gp/product/B00PC9K48W/ref=as_li_tl?ie=UTF8&camp=1789&creative=390957&creativeASIN=B00PC9K48W&linkCode=as2&tag=httpwwwmidw06-20&linkId=XJABLI3F4AOUJIZB)
  - 1x [Roll of 22AWG hook up wire](http://www.amazon.com/gp/product/B004XESVA0/ref=as_li_tl?ie=UTF8&camp=1789&creative=390957&creativeASIN=B004XESVA0&linkCode=as2&tag=httpwwwmidw06-20&linkId=BQ4AEYG436DS4ZBS) (for a couple trickier connections)

For each board, I designed the circuit using a breadboard, then diagrammed it in [Fritzing](http://fritzing.org/):

<p align="center"><img src="https://raw.githubusercontent.com/geerlingguy/raspberry-pi-dramble/master/images/rgb-led-wiring.jpg" alt="Raspberry Pi Dramble - RGB LED breadboard circuit diagram in Fritzing" /></p>

Once I had the basic circuit design, I cut up a prototyping board and started playing around with a layout that would let the board plug directly into the GPIO using a 2x4 pin header, and have the LED facing directly out the front of the Pi. This way the 'front' of the Dramble could have all the LEDs nicely lined up vertically with each Pi. Here's a picture of the beginnings of the circuit, from the underside (the female header plugs into the Pi directly):

<p align="center"><img src="https://raw.githubusercontent.com/geerlingguy/raspberry-pi-dramble/master/images/led-boards/led-board-underside-assembly.jpg" alt="Raspberry Pi Dramble - RGB LED PCB bottom side - female headers" /></p>

Using the assortment of tools pictured below (the most important tools are a soldering iron and solder, a wire stripper, and a needle-nose pliers), I soldered together all the boards in a couple hours, then tested them on an older Pi B+ (I didn't want to learn that I bridged the wrong connection on one of the boards and fry a Pi 2!):

<p align="center"><img src="https://raw.githubusercontent.com/geerlingguy/raspberry-pi-dramble/master/images/led-boards/soldering-station.jpg" alt="Raspberry Pi Dramble - RGB LED PCB assembly station - soldering kit" /></p>

When complete, I had six nearly-identical boards (two were a little narrower, so connections were a little tighter), which I plugged into one of the Dramble Pis in the proper location on the GPIO port:

<p align="center"><img src="https://raw.githubusercontent.com/geerlingguy/raspberry-pi-dramble/master/images/led-boards/led-boards-six-assembled.jpg" alt="Raspberry Pi Dramble - RGB LED PCBs - all six fully assembled" /></p>

Once I had these boards wired up and ready to go, I wrote a few small Python scripts to control the LEDs (mostly for fun—the main one I'm using for the Dramble demonstrations is the simple `rgb` script that turns on one color at a time).

See the scripts in the repository:

  - [rgb - for setting one of the RGB colors](https://github.com/geerlingguy/raspberry-pi-dramble/blob/dfe8b763513566e664506ee06378b261673ab831/playbooks/roles/leds/templates/rgb.j2)
  - [colors - for setting arbitrary colors using PWM](https://github.com/geerlingguy/raspberry-pi-dramble/blob/dfe8b763513566e664506ee06378b261673ab831/playbooks/roles/leds/templates/colors.j2)
  - [fade - fade a color in and out for a 'breathing' effect](https://github.com/geerlingguy/raspberry-pi-dramble/blob/dfe8b763513566e664506ee06378b261673ab831/playbooks/roles/leds/templates/fade.j2)
  - [led-log-monitor - for toggling an LED on each write to Nginx's access log](https://github.com/geerlingguy/raspberry-pi-dramble/blob/master/playbooks/roles/leds/templates/led-log-monitor.j2)

Ansible then copies these scripts into the user's path as executables on each of the Dramble servers, so Ansible playbooks can call them with something as simple as `command: rgb red` to switch the LED to 'red' mode, or `command: rgb off` to switch the LED off.

Here's a video of the LEDs in action (click the image to watch on YouTube):

<p align="center"><a href="http://www.youtube.com/watch?v=rRJQiHydVG4"><img src="http://img.youtube.com/vi/rRJQiHydVG4/0.jpg" alt="Raspberry Pi Dramble RGB LEDs in action" /></a></p>