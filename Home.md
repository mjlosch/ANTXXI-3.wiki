Welcome to the ANTXXI-3 wiki!

# Interpolate initial conditions

create a common grid with [create_grid.m](https://github.com/mjlosch/ANTXXI-3/blob/ying_work/create_grid.m)

## Temperature and salinity
[ctd2init.m](https://github.com/mjlosch/ANTXXI-3/blob/ying_work/CTDall/ctd2init.m)
### interpolate vertically
`inpter1(...,'linear')`

### interpolate horizontally
```
    tmp1 = griddata(xx(i0),yy(i0),tt(i0),llonc,llatc,'nearest');
    tmp2 = griddata(xx(i0),yy(i0),tt(i0),llonc,llatc,'linear');
    inan=isnan(tmp2); tmp2(inan)=tmp1(inan);
    tinit(:,:,k) = tmp2;
```

There seems to be incomplete data so that the horizontal inter/extrapolation leads to funny corners. This is now fixed by adjusting the domain boundaries in [create_grid.m](https://github.com/mjlosch/ANTXXI-3/blob/ying_work/create_grid.m) (make domain a little smaller, so that GRID-5 casts are (hopefully still) within grid cell but enclose all C-points of the grid. Further, vertical interpolation includes extrapolation.

## Velocity
Based on Boris Cisewski's stream function we first
### interpolate horizontally
with `griddata(...,'linear')
and then
### interpolate vertically
```
    u2 = interp1(zstrf,squeeze(utmp(j,i,:)),zc,gmethod,NaN);
    i0 = find(isnan(u2));
    u2(i0) = u1(i0);
    uini(:,j,i) = u2;
```
- Correction was done for 'vini' and it is now interpolated in the same way as 'uini'.
- Use [create_grid.m](https://github.com/mjlosch/ANTXXI-3/blob/ying_work/create_grid.m) and add extra horizontal interpolation with method=`nearest` to avoid NaNs along the boundaries

## Forcing fields
https://github.com/mjlosch/ANTXXI-3/metdata/antxxi-3.poldat contains 10m wind velocity, 2m air temperature, specific humidity,, air pressure, downward shortwave radiation and precipitation. Cloud cover is saved in https://github.com/mjlosch/ANTXXI-3/metdata/antxxi-3.dat. Downward longwave radiation is calculated based on cloud cover and air temperature with prep_forcing.m (https://github.com/mjlosch/ANTXXI-3/blob/ying_work/prep_forcing.m).

## BGC-parameters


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