In my experience, one of the highest-impact upgrades you can perform is to buy the fastest possible microSD card—especially for applications where you need to do a lot of random reads and writes.

There is an **order-of-magnitude difference** between most cheap cards and the slightly-more-expensive ones (even if both are rated as being in the same class)—especially in small-block random I/O performance. As an example, if you use a normal, cheap microSD card for your database server, normal database operations can literally be _100x slower_ than if you used a standard microSD card.

Because of this, I went and purchased over a dozen different cards and have been putting them through their paces. Here are the results of those efforts, in a nice tabular format:

Card Make/Model     | Pi  | `hdparm` buffered | `hdparm` cached | `dd` write  | 4K rand read | 4K rand write
------------------- | --- | ----------------- | --------------- | ----------- | ------------ | -------------
OWC Envoy SSD (USB) | B+  | 23.59 MB/s        | 231.31 MB/s     | TODO        | 4.55 MB/s    | 4.94 MB/s
OWC Envoy SSD (USB) | 2 B | 30.91 MB/s        | 440.65 MB/s     | 54.8 MB/s   | 7.06 MB/s    | 9.80 MB/s
SanDisk Ultra Fit (USB) | 2 B | 29.44 MB/s    | 428.07 MB/s     | 21.0 MB/s   | 4.61 MB/s    | 1.05 MB/s
Kingston (C10)      | B+  | 12.57 MB/s        | 244.02 MB/s     | TODO        | 4.25 MB/s    | 0.08 MB/s
SanDisk Ultra       | B+  | 17.59 MB/s        | 229.54 MB/s     | TODO        | 4.25 MB/s    | 0.76 MB/s
SanDisk Extreme     | B+  | 18.30 MB/s        | 425.94 MB/s     | TODO        | 6.60 MB/s    | 1.99 MB/s
SanDisk Extreme     | 2 B | 21.18 MB/s        | 431.37 MB/s     | 28.8 MB/s   | 6.87 MB/s    | 1.95 MB/s
SanDisk Extreme Pro | 2 B | 18.27 MB/s        | 423.66 MB/s     | TODO        | 6.60 MB/s    | 1.21 MB/s
Samsung EVO         | 2 B | 17.39 MB/s        | 424.32 MB/s     | TODO        | 5.36 MB/s    | 1.06 MB/s
Samsung EVO+        | 2 B | 18.45 MB/s        | 518.28 MB/s     | 22.1 MB/s   | 8.02 MB/s    | 3.00 MB/s
PNY Turbo (C10 90MB/s) | 2 B | 17.46 MB/s     | 403.46 MB/s     | 15.2 MB/s   | 6.25 MB/s    | 0.62 MB/s
Transcend Premium 300x | B+ | 17.38 MB/s      | 249.00 MB/s     | TODO        | 4.28 MB/s    | 0.93 MB/s
Transcend Premium 300x | 2 B | 17.58 MB/s     | 432.48 MB/s     | TODO        | 5.51 MB/s    | 0.99 MB/s
No-name (C4)        | B+  | 13.37 MB/s        | 214.55 MB/s     | TODO        | Painful      | Excruciating

## Benchmarks

### `hdparm` buffered/unbuffered

```
sudo hdparm -t /dev/mmcblk0
sudo hdparm -T /dev/mmcblk0
```

Rationale: `hdparm` gives a couple of basic raw throughput stats for reads, both buffered (by the disk/device itself) and cached (which allows the OS to dramatically speed up certain read operations).

Setup:

  1. Install hdparm: `sudo apt-get install -y hdparm`

### `dd` write

```
sudo dd if=/dev/zero of=/drive/output bs=8k count=50k; sudo rm -f /drive/output
```

Rationale: `dd` simply copies data from one place (`if`) to another (`of`). If your filesystem caches are big enough, this is a pretty poor disk speed comparison test. Because of that, make sure that `count` is set to a parameter large enough to cause the OS to actually write data to the drive (e.g. `50k` `8k` blocks ~= 400 MB, which shouldn't be able to be cached on a microSD card in a Pi!.

### `iozone` 4K Random read/write

```
iozone -e -I -a -s 100M -r 4k -r 512k -r 16M -i 0 -i 1 -i 2 [-f /path/to/file]
```

Rationale: `iozone` is a very robust filesystem benchmark tool, which does a lot of useful tests that make sure you're getting a broad overview of read and write performance for a variety of block sizes and situations. I like the lower block size random I/O tests especially, because many operations (like logging data, writing a row to an ACID-compliant database, or bulk loading of data) require as fast of small-block-size random I/O as possible.

Most cheap microSD cards, even if rated as being 100MB/sec+ class 10 cards, can't sustain anywhere near that rate when writing random data—especially on the Raspberry Pi's measly data bus. (Note that most of the above benchmarks, when run on a USB 3.0 card reader on my MacBook Air, show 5, 10, or 15 times greater performance in that environment).

Setup:

  1. Download the [latest version](http://www.iozone.org/): `wget http://www.iozone.org/src/current/iozone3_434.tar`
  2. Expand the tarfile: `cat iozone3_434.tar | tar -x`
  3. Go into the `src` folder: `cd iozone3_434/src/current`
  4. Build the executable: `make linux-arm`
  5. Symlink the executable into your local bin folder: `sudo ln -s /home/pi/iozone_434/src/current/iozone /usr/local/bin/iozone`