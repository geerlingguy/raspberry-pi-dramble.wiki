In my experience, one of the highest-impact upgrades you can perform is to buy the fastest possible microSD card—especially for applications where you need to do a lot of random reads and writes.

There is an **order-of-magnitude difference** between most cheap cards and the slightly-more-expensive ones (even if both are rated as being in the same class)—especially in small-block random I/O performance. As an example, if you use a normal, cheap microSD card for your database server, normal database operations can literally be _100x slower_ than if you used a standard microSD card.

Because of this, I went and purchased over a dozen different cards and have been putting them through their paces. Here are the results of those efforts, in a nice tabular format:

Card Make/Model     | `hdparm` buffered | `hdparm` cached | `dd` write  | 4K rand read | 4K rand write | Pi Model
------------------- | ----------------- | --------------- | ----------- | ------------ | ------------- | --------
OWC Envoy SSD (USB) | 23.59 MB/sec      | 231.31 MB/sec   | TODO        | 4.55 MB/sec  | 4.94 MB/sec   | B+
SanDisk Ultra Fit (USB) | 29.44 MB/sec  | 428.07 MB/sec   | TODO        | 4.61 MB/sec  | 1.04 MB/sec   | Pi 2 B
Kingston (C10)      | 12.57 MB/sec      | 244.02 MB/sec   | TODO        | 4.25 MB/sec  | 0.08 MB/sec   | B+
SanDisk Ultra       | 17.59 MB/sec      | 229.54 MB/sec   | TODO        | 4.25 MB/sec  | 0.76 MB/sec   | B+
SanDisk Extreme     | 18.30 MB/sec      | 425.94 MB/sec   | TODO        | 6.60 MB/sec  | 1.99 MB/sec   | B+
SanDisk Extreme Pro | 18.27 MB/sec      | 423.66 MB/sec   | TODO        | 6.60 MB/sec  | 1.21 MB/sec   | Pi 2 B
Samsung EVO         | 17.39 MB/sec      | 424.32 MB/sec   | TODO        | 5.36 MB/sec  | 1.06 MB/sec   | Pi 2 B
Transcend Premium 300x | 17.38 MB/sec   | 249.00 MB/sec   | TODO        | 4.28 MB/sec  | 0.93 MB/sec   | B+
Transcend Premium 300x | 17.58 MB/sec   | 432.48 MB/sec   | TODO        | 5.51 MB/sec  | 0.99 MB/sec   | Pi 2 B
No-name (C4)        | 13.37 MB/sec      | 214.55 MB/sec   | TODO        | Painful      | Excruciating  | B+
No-name (C4)        | 13.37 MB/sec      | 214.55 MB/sec   | TODO        | Painful      | Excruciating  | B+

## Benchmarks

### `hdparm` buffered/unbuffered

Test(s) performed:

```
sudo hdparm -t /dev/mmcblk0
sudo hdparm -T /dev/mmcblk0
```

Rationale: TODO

### `dd` write

Test(s) performed:

```
sudo dd if=/dev/zero of=/drive/output bs=8k count=50k; sudo rm -f /drive/output
```

Rationale: TODO

### `iozone` 4K Random read/write

Test(s) performed:

```
./iozone -e -I -a -s 100M -r 4k -r 512k -r 16M -i 0 -i 1 -i 2 [-f /path/to/file]
```

Rationale: TODO