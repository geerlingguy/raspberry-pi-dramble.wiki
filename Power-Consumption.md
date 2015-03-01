I use both the Kill A Watt* and the Mini USB Charger Doctor to measure power consumption with the Dramble and individual Raspberry Pis. I will be adding power consumption statistics to this page as time goes on.

## Raspberry Pi 2 Baseline

| Pi State | Power Consumption |
| ---------- | ----------- | ------------ |
| Idle | 420 mA (2.1W) |
| `ab -n 100 -c 10` (uncached) | 900-1200 mA (~4.5W) |
| 400% CPU load | 800-1100 mA (~4W) |

## Raspberry Pi 2 with external USB 3.0 SSD

| Pi State | Power Consumption |
| ---------- | ----------- |
| Powering on, 1x USB 64GB SSD | 900-1400 mA (~4.5W) |
| Idle, 1x USB 64GB SSD | 960 mA (~4.8W) |
| `ab -n 100 -c 10` (uncached), 1x USB 64GB SSD | 1100 mA (~5.5W) |
| 400% CPU load, 1x USB 64GB SSD | 1250 mA (~6.25W) |

* Note on the Kill A Watt: As a general reference for the entire cluster, the Kill A Watt is a decent way to monitor consumption over time, but point readings can be wildly inaccurate; most of the time, under light loads, my KAW meter would be reading about 25-50% off what I know the actual power consumption was. See https://github.com/geerlingguy/raspberry-pi-dramble/issues/14.