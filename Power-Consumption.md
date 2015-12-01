I use the [USB Charger Doctor](http://www.amazon.com/gp/product/B00GC9I61I/ref=as_li_tl?ie=UTF8&camp=1789&creative=390957&creativeASIN=B00GC9I61I&linkCode=as2&tag=httpwwwmidw06-20&linkId=LZQTTZWYWQFW5Z2M) to measure power consumption with the Dramble and individual Raspberry Pis. I will be adding power consumption statistics to this page as time goes on.

## Raspberry Pi 2 Baseline

| Pi State | Power Consumption |
| -------- | ----------------- |
| Idle | 420 mA (2.1W) |
| `ab -n 100 -c 10` (uncached) | 900-1200 mA (~4.5W) |
| 400% CPU load | 800-1100 mA (~4W) |

## Raspberry Pi 2 with external USB 3.0 SSD

| Pi State | Power Consumption |
| -------- | ----------------- |
| Powering on, 1x USB 64GB SSD | 900-1400 mA (~4.5W) |
| Idle, 1x USB 64GB SSD | 960 mA (~4.8W) |
| `ab -n 100 -c 10` (uncached), 1x USB 64GB SSD | 1100 mA (~5.5W) |
| 400% CPU load, 1x USB 64GB SSD | 1250 mA (~6.25W) |

## Other Raspberry Pi models

For the below power tests, stock Rasbpian Lite was installed, and the measurement was taken after the Pi had been running idle for 1 minute, with nothing connected except USB WiFi as noted.

| Pi Model  | Pi State                      | Power Consumption |
| --------- | ----------------------------- | ----------------- |
| model 2 B | HDMI off, LEDs off            | 200 mA (1.0W)     |
| model 2 B | HDMI off, LEDs off, USB WiFi  | 240 mA (1.2W)     |
| Zero      | HDMI off, LED off             | 80 mA (0.4W)      |
| Zero      | HDMI off, LED off, USB WiFi   | 120 mA (0.7W)     |
| B+        | HDMI off, LEDs off            | 180 mA (0.9W)     |
| B+        | HDMI off, LEDs off, USB WiFi  | 220 mA (1.1W)     |
| A+        | HDMI off, LEDs off            | 80 mA (0.4W)      |
| A+        | HDMI off, LEDs off, USB WiFi  | 160 mA (0.8W)     |

Also, as a point of reference, when you power off a Raspberry Pi (any model), it typically uses 20-30 mA (0.1W) until you physically disconnect the power.