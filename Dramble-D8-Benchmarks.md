This page will contain a listing of Dramble D8 benchmarks, as run on a Raspberry Pi 2 cluster.

### Redis caching benchmarks

Redis in Use? | Page | Req/s
------------- | ---- | -----
No  | /home page  | 9.97
Yes | /home page  | 11.82 (17% faster)
No  | /about page | 8.19
Yes | /about page | 9.42 (14% faster)

  - Example benchmark used: `wrk -t4 -c50 -d5 http://pidramble.com/?nocache=true`
  - Performance gain from using Redis as default cache backend: **~15% faster**

### MySQL benchmarks

MySQL DB Location | Type of test | Extra info | Time or Req/s
----------------- | ------------ | ---------- | -------------
OWC Envoy USB SSD | Page load    | /          | 11.10 req/s
OWC Envoy USB SSD | DB export    | 4.5 MB     | 0:02
OWC Envoy USB SSD | DB import    | 4.5 MB     | 0:05
SanDisk Ultra Fit USB | Page load    | /          | 9.98 req/s
SanDisk Ultra Fit USB | DB export    | 4.5 MB     | 0:03
SanDisk Ultra Fit USB | DB import    | 4.5 MB     | 0:10
SanDisk Extreme microSD | Page load    | /          | 10.15 req/s
SanDisk Extreme microSD | DB export    | 4.5 MB     | 0:03
SanDisk Extreme microSD | DB import    | 4.5 MB     | 0:10

  - Example benchmark used: `wrk -t4 -c50 -d5 http://pidramble.com/?nocache=true`
  - Redis caching was enabled for all these tests.
  - Benchmarks all run three times.

### Raspberry Pi 2 vs DigitalOcean Droplet Dramble

I used the DO provisioning playbook in `testing/digitalocean/provision.yml` to bootstrap the Dramble on DigitalOcean's SSD-based cloud servers (1GB instances with 1 CPU core, 30GB SSD, and Debian 7 x64). Here is the comparison for uncached page loads, Pi 2 vs. DO:

Dramble location | Requests/second
---------------- | ---------------
Raspberry Pi 2 | 15.83
DigitalOcean Droplets | 25.66 (62% faster)

The Pi 2 cluster really holds its own; the 4 cores can't quite make up for the raw speed of the DO hosts, but it's not too far off!

### Other benchmarks

TODO

## Example benchmarks

### Cached HTTP requests

```
wrk -t4 -c100 -d30 http://pidramble.com/about
ab -n 10000 -c 100 http://pidramble.com/about
```

Rationale: TODO

### Uncached HTTP requests

```
wrk -t4 -c4 -d10 http://pidramble.com/about?nocache=true
ab -n 100 -c 10 http://pidramble.com/about?nocache=true
```

Rationale: TODO

### Authenticated HTTP requests

```
ab -n 100 -c 10 -C "SESSxxxxxxxxxxx=xxxxxxxxxxxx" http://pidramble.com/about
```

Rationale: TODO