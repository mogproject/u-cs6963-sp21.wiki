## 3/11/2021

### Before

```
benchmarking search opening/ɑ-β: depth 1
time                 48.14 ms   (47.48 ms .. 49.11 ms)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 48.49 ms   (48.16 ms .. 48.81 ms)
std dev              642.6 μs   (495.5 μs .. 826.0 μs)

benchmarking search opening/ɑ-β: depth 2
time                 2.166 s    (2.154 s .. 2.172 s)
                     1.000 R²   (NaN R² .. 1.000 R²)
mean                 2.174 s    (2.170 s .. 2.181 s)
std dev              7.303 ms   (240.5 μs .. 8.845 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarking search end-game/ɑ-β: depth 1
time                 48.81 ms   (48.48 ms .. 49.13 ms)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 48.45 ms   (48.19 ms .. 48.80 ms)
std dev              544.2 μs   (354.7 μs .. 942.9 μs)

benchmarking search end-game/ɑ-β: depth 2
time                 2.161 s    (2.116 s .. 2.188 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 2.165 s    (2.160 s .. 2.171 s)
std dev              6.239 ms   (2.158 ms .. 8.313 ms)
variance introduced by outliers: 19% (moderately inflated)
```

### After

```
$ stack run bench -- --output log/bench.html
benchmarking search opening/ɑ-β: depth 1
time                 48.87 ms   (48.49 ms .. 49.25 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 48.61 ms   (48.38 ms .. 48.96 ms)
std dev              526.4 μs   (346.1 μs .. 789.5 μs)

benchmarking search opening/ɑ-β: depth 2
time                 2.104 s    (NaN s .. 2.113 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 2.093 s    (2.089 s .. 2.098 s)
std dev              5.152 ms   (2.157 ms .. 6.363 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarking search opening/ɑ-β: depth 3
time                 52.58 s    (48.85 s .. 56.93 s)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 50.28 s    (49.03 s .. 51.50 s)
std dev              1.409 s    (1.163 s .. 1.527 s)
variance introduced by outliers: 19% (moderately inflated)

benchmarking search end-game/ɑ-β: depth 1
time                 50.12 ms   (49.25 ms .. 50.90 ms)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 51.02 ms   (50.57 ms .. 51.64 ms)
std dev              1.052 ms   (828.2 μs .. 1.372 ms)

benchmarking search end-game/ɑ-β: depth 2
time                 2.230 s    (1.620 s .. 2.752 s)
                     0.991 R²   (0.968 R² .. 1.000 R²)
mean                 2.222 s    (2.171 s .. 2.317 s)
std dev              93.09 ms   (5.048 ms .. 112.8 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarking search end-game/ɑ-β: depth 3
time                 52.75 s    (50.73 s .. 57.22 s)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 51.19 s    (50.71 s .. 52.05 s)
std dev              830.1 ms   (61.88 ms .. 1.052 s)
variance introduced by outliers: 19% (moderately inflated)
```