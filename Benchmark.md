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

### After refactoring `GameState#makeNextLevelMap()`

```
$ stack run bench -- --output log/bench.html
benchmarking search opening/ɑ-β: depth 1
time                 36.92 ms   (36.36 ms .. 37.43 ms)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 36.26 ms   (36.07 ms .. 36.52 ms)
std dev              468.2 μs   (330.5 μs .. 701.5 μs)

benchmarking search opening/ɑ-β: depth 2
time                 1.818 s    (1.805 s .. 1.831 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 1.817 s    (1.816 s .. 1.819 s)
std dev              2.323 ms   (271.6 μs .. 3.059 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarking search opening/ɑ-β: depth 3
time                 40.51 s    (38.13 s .. 42.45 s)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 38.79 s    (38.13 s .. 39.46 s)
std dev              846.0 ms   (453.5 ms .. 1.018 s)
variance introduced by outliers: 19% (moderately inflated)

benchmarking search end-game/ɑ-β: depth 1
time                 37.38 ms   (36.91 ms .. 38.11 ms)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 38.62 ms   (38.18 ms .. 39.22 ms)
std dev              1.034 ms   (586.6 μs .. 1.403 ms)

benchmarking search end-game/ɑ-β: depth 2
time                 2.028 s    (742.3 ms .. 3.057 s)
                     0.956 R²   (NaN R² .. 1.000 R²)
mean                 2.007 s    (1.903 s .. 2.204 s)
std dev              195.0 ms   (5.798 ms .. 231.3 ms)
variance introduced by outliers: 22% (moderately inflated)

benchmarking search end-game/ɑ-β: depth 3
time                 41.15 s    (32.28 s .. 47.68 s)
                     0.995 R²   (0.982 R² .. 1.000 R²)
mean                 43.38 s    (41.93 s .. 44.98 s)
std dev              1.924 s    (947.9 ms .. 2.600 s)
variance introduced by outliers: 19% (moderately inflated)
```

### After limiting search width

```
benchmarking search opening/ɑ-β: depth 1
time                 36.07 ms   (35.64 ms .. 36.75 ms)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 35.99 ms   (35.80 ms .. 36.29 ms)
std dev              507.2 μs   (342.2 μs .. 728.2 μs)

benchmarking search opening/ɑ-β: depth 2
time                 443.7 ms   (439.9 ms .. 448.4 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 447.2 ms   (445.5 ms .. 449.9 ms)
std dev              2.588 ms   (445.6 μs .. 3.391 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarking search opening/ɑ-β: depth 3
time                 23.30 s    (NaN s .. 25.47 s)
                     0.999 R²   (0.995 R² .. 1.000 R²)
mean                 23.26 s    (23.05 s .. 23.66 s)
std dev              401.8 ms   (318.5 μs .. 465.4 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarking search end-game/ɑ-β: depth 1
time                 36.00 ms   (35.63 ms .. 36.41 ms)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 35.57 ms   (35.35 ms .. 35.81 ms)
std dev              465.5 μs   (363.5 μs .. 623.2 μs)

benchmarking search end-game/ɑ-β: depth 2
time                 435.6 ms   (427.7 ms .. 443.5 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 446.8 ms   (441.3 ms .. 453.2 ms)
std dev              7.418 ms   (364.4 μs .. 9.236 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarking search end-game/ɑ-β: depth 3
time                 24.05 s    (22.99 s .. 26.20 s)
                     0.999 R²   (NaN R² .. 1.000 R²)
mean                 23.27 s    (23.05 s .. 23.68 s)
std dev              401.9 ms   (10.29 ms .. 484.2 ms)
variance introduced by outliers: 19% (moderately inflated)
```