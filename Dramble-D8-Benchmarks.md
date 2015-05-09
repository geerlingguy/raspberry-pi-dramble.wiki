This page will contain a listing of Dramble D8 benchmarks, as run on a Raspberry Pi 2 cluster.

Unless otherwise stated, the benchmarks were run using **Drupal 8 beta 7**.

### General Drupal 8 benchmarks

Drupal Version | Notes | Page | Req/s
-------------- | ------------- | ---- | -----
Drupal 8 beta7 | Minimal profile defaults | `/` page  | 9.97
Drupal 8 beta7 | Redis enabled | `/` page  | 11.82 (17% faster)
Drupal 8 beta10 | Minimal profile defaults | `/` page | 143.56
Drupal 8 beta10 | Minimal profile defaults, authenticated | `/` page | 114.90

  - Example benchmark used (non-auth requests): `wrk -t4 -c48 -d10 http://pidramble.com/?nocache=true`
  - Example benchmark used (authed requests): `ab -n 750 -c 10 -C "SESS1234:XYZ" http://pidramble.com/?nocache=true`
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
  - Benchmarks all run three times.

### Raspberry Pi 2 vs MacBook Air vs DigitalOcean

I used the local Vagrant profile in `testing/vagrant/Vagrantfile` to bootstrap the Dramble locally on a set of 6 VMs on my MacBook Air (1.7 Ghz i7 quad-core, 8GB RAM, Mac OS X 10.10.2).

I used the DO provisioning playbook in `testing/digitalocean/provision.yml` to bootstrap the Dramble on DigitalOcean's SSD-based cloud servers (1GB instances with 1 CPU core, 30GB SSD, and Debian 7 x64).

Here is the comparison for uncached page loads, Pi 2 vs. MBA vs. DO:

Dramble location | Requests/second
---------------- | ---------------
Raspberry Pi 2 | 15.83
MacBook Air i7 | 18.55 (15% faster)
DigitalOcean Droplets | 25.66 (62% faster)

The Pi 2 cluster really holds its own; the 4 cores can't quite make up for the raw speed of the single i7 or the set of DO hosts, but it's not too far off, for a CPU-bound benchmark!

### Drupal 7 vs Drupal 8

I'm doing some testing of D7 vs D8 performance, but please note this *strong caveat*: Drupal 8 is still in beta as of this writing, and many performance issues are still undergoing work at this stage. Don't read too much into the following benchmarks/comparisons.

Drupal version | Environment | Requests/second
-------------- | -------- | ---------------
Drupal 7 | drupal-dev-vm (uncached simple home page node) | 84.98
Drupal 8 | drupal-dev-vm (uncached simple home page node) | 15.28
Drupal 7 | Dramble (uncached simple home page node) | TODO
Drupal 8 | Dramble (uncached simple home page node) | TODO

**Benchmarks used**:

  - `$ wrk -t4 -c48 -d10 http://drupaltest.dev/` (For less-optimized-than-the-dramble [drupal-dev-vm](https://github.com/geerlingguy/drupal-dev-vm)).
  - `$ wrk -t4 -c48 -d10 http://pidramble.com/` (For Dramble on the Pis).

## Example benchmarks

### Cached HTTP requests

```
wrk -t4 -c100 -d30 http://pidramble.com/
ab -n 10000 -c 100 http://pidramble.com/
```

**Rationale**: Test the raw throughput of the Nginx reverse proxy. This test should only hit the first Pi, acting as a cache in front of the rest of the stack, and should just be a matter of Nginx serving as many requests per second as possible (typically 1,000+, but this depends mostly on the size of the page in question).

This test does nothing to test the entire infrastructure, as, after the first request is cached by Nginx locally, all the rest of the requests are served from that local cache.

**Current Bottleneck**: Network I/O. If you use a Gigabit adapter, you can push through as many requests/sec that a ~200 Mbps connection can support. If you use the built-in Pi 2 LAN, you can get about 95 Mbps max.

### Uncached HTTP requests

```
wrk -t4 -c4 -d10 http://pidramble.com/?nocache=true
ab -n 100 -c 10 http://pidramble.com/?nocache=true
```

**Rationale**: Test the full stack for typical uncached responses. Setting the URL parameter `nocache=true` flags the request as uncachable according to our Nginx proxy/balancer configuration. Requests will be distributed to the backend webservers, which in turn will load some data from the MySQL database server.

**Current Bottleneck**: Pi 2 CPU (specifically PHP processes on the webservers). If you run this test, you'll notice that all the webserver Pis max out their CPU usage almost immediately. The other servers have a tiny bit of load, but nothing major. This is because Drupal 8 is (currently) a pretty CPU-heavy framework that requires a good deal of PHP processing for a standard request (even when using an opcode cache and retrieving data from Redis, which makes requests 10-15% faster than querying through MySQL).

### Authenticated HTTP requests

```
ab -n 100 -c 10 -C "SESSxxxxxxxxxxx=xxxxxxxxxxxx" http://pidramble.com/
```

**Rationale**: This is the heaviest kind of request possible for a Drupal 8 site. Many sites don't have much authenticated traffic, but if your site does, every request goes through the full stack, and often results in some database writes, reads, potentially some caching layer updates, etc. In all my performance optimization, I was able to squeeze about 15-16 requests/second with a 6 Pi cluster. This number should see a linear increase with the number of webservers added, until resource limits of the cache and database server are reached.

**Current Bottleneck**: CPU (see previous *Uncached HTTP requests* benchmark). However, depending on the modules enabled and functionality provided to authenticated users, the cache or database servers could see more activity. But that is not the current bottleneck with 6 Raspberry Pi 2 nodes.