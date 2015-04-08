Below are some benchmarks for comparing networking performance on the Raspberry Pi.

Connection  | Pi  | Download   | LAN - from Pi | LAN - to Pi | `iperf`
----------- | --- | ---------- | ------------- | ----------- | ---------
USB 802.11n | B+  | 2.94 MB/s  | 2.59 MB/s     | 2.87 MB/s   | 44.5 Mbps
Onboard LAN | B+  | 2.69 MB/s  | 2.66 MB/s     | 3.43 MB/s   | 94.4 Mbps
Onboard LAN | 2 B | 8.54 MB/s  | 7.77 MB/s     | 9.12 MB/s   | 94.8 Mbps
USB3 GigE   | B+  | 6.32 MB/s  | 2.95 MB/s     | 3.44 MB/s   | 222 Mbps
USB3 GigE   | 2 B | 6.11 MB/s  | 8.39 MB/s     | 6.36 MB/s   | 214 Mbps
MBA GigE*    | (Mac) | 11.15 MB/s | 90.38 MB/s  | 90.35 MB/s  | 923 Mbps

(Macbook Air benchmark added for simple comparison... just to show how far the Pi can go from here. Hopefully by the Pi 3 we'll see onboard Gigabit Ethernet!)

## Benchmarks

### Download

```
wget -O /tmp/test100.zip http://speedtest.wdc01.softlayer.com/downloads/test100.zip
```

Rationale: Downloading a file over the Internet—if you have a fast connection—is a good test for raw throughput on the Pi; in our case, we're downloading the file to a location on the microSD card, so we can see how downloads perform while also saving the data to disk. This can have an impact on the overall download speed. If you have < 100 Mbps reliable Internet, this may not be as helpful a benchmark as the others.

### LAN - to/from Pi

```
rsync --progress pi@10.0.1.39:/tmp/test100.zip ~/Downloads/test100.zip
rsync --progress ~/Downloads/test100.zip pi@10.0.1.39:/tmp/test100.zip
```

Rationale: Copying a large file over the network gives a decent idea of how well the Pi can handle high data rates while also reading and/or writing a file to the internal microSD card.

### `iperf`

```
iperf -c 10.0.1.39
```

Rationale: `iperf` is a simple tool to test the raw throughput of your network and interface. If you have a Gigabit network, the maximum theoretical throughput is 1000 Mbps. If you have a 10/100 network, the maximum theoretical throughput is 100 Mbps. In the real world, these speeds will vary, though a decent network connection (over a fast system bus) should yield numbers in the high 90%s of the theoretical maximum.

WiFi speeds are always highly dependent on signal strength, the quality of your router, the wireless environment, etc., so they typically will vary much more from place to place.

Setup:

  1. Install iperf: `sudo apt-get install -y iperf`
  2. (On the Pi): `iperf -s`
  3. (On another machine on the same network): `iperf -c 10.0.1.39`