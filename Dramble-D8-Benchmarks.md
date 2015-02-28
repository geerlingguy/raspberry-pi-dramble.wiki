This page will contain a listing of Dramble D8 benchmarks, as run on a Raspberry Pi 2 cluster.

TODO: Add tabular data for comparison.

## Benchmarks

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