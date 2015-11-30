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

| Pi Model | Pi State                        | Power Consumption |
| -------- | ------------------------------- | ----------------- |
| model 2 B | Bare, idle                     | 420 mA (2.1W)     |
| model 2 B | Bare, idle, USB WiFi           | 480 mA (2.4W)     |
| model 2 B | Bare, boot                     | TODO              |
| model 2 B | BYODKM, boot, USB WiFi         | TODO              |
| model 2 B | BYODKM, idle                   | TODO              |
| Zero     | Bare, idle, HDMI off, LED off   | 30 mA (0.2W)      |
| Zero     | Bare, idle, HDMI off            | 40 mA (0.2W)      |
| Zero     | Bare, idle                      | 65 mA (0.3W)      |
| Zero     | Bare, boot                      | 140 mA (0.7W)     |
| Zero     | Bare, idle, HDMI off, USB WiFi  | 130 mA (0.7W)     |
| Zero     | BYODKM, idle, USB WiFi          | 620 mA (2.1W)     |
| Zero     | BYODKM, boot, USB WiFi          | 800 mA (2.7W)     |
| A+       | Bare, idle, HDMI off            | 55 mA (0.3W)      |
| A+       | Bare, idle                      | 80 mA (0.4W)      |
| A+       | Bare, idle, HDMI off, USB WiFi  | 200 mA (1W)       |
| B+       | Bare, idle                      | 240 mA (1.2W)     |
| B+       | Bare, idle, USB WiFi            | 320 mA (1.5W)     |
| B+       | Bare, boot                      | TODO              |

Also, as a point of reference, when you power off a Raspberry Pi (any model), it typically uses 20-30 mA (0.1W) until you physically disconnect the power.