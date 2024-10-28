# Small setup and MPI
The setup is small (42 x 54 x 30 grid points). On Martin's MacBook with an ARM M1 chip it runs in less that 2min for 39 day run with a 600sec timestep (5616 time steps). Parallisation speeds this up a by almost a factor of 3 (for 2x2 tiles); for 2x3 tiles, the additional speedup is minimal:
```
(base) bkli04m056::run (main)> gettime all stdout.*
                             stdout.1cpu: User/System/Wall clock time:     106.79 sec      0.89 sec    108.53 sec
                             stdout.4cpu: User/System/Wall clock time:      38.53 sec      0.43 sec     39.86 sec
                             stdout.6cpu: User/System/Wall clock time:      32.64 sec      0.37 sec     33.07 sec
```

On `albedo` we found that the models runs for 133 seconds and with 4cpu about twice as fast:
```
(base) albedo0::run (main)> gettime_s all STDOUT.4cpu STDOUT.1cpu
                             STDOUT.1cpu: User/System/Wall clock time (sec):     129.26      0.00    133.34
                             STDOUT.ecpu: User/System/Wall clock time (sec):      67.70      0.00     69.69
```