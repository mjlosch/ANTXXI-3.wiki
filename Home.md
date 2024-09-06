Welcome to the ANTXXI-3 wiki!

# Interpolate initial conditions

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

There seems to be incomplete data so that the horizontal inter/extrapolation leads to funny corners.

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
Correction was done for 'vini' and it is now interpolated in the same way as 'uini'.

## BGC-parameters