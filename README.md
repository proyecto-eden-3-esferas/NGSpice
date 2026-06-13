# NGSpice

## Models:
Some models are to be found in compressed files in this directory:
- *basic_models.7z*
- *MicroCap-LIBRARY.7z*
- *models_ugr.7z*
On linux, uncompress with `7z x FILE.7z`, where the `x` command
keeps the directory structure in the *FILE.7z* file.


## Fullwave bridge rectifier with resistance as load:
```
fullwave bridge rectifier

*Specifying circuit components:
v1 1 0 sin(0 15 60 0 0)
rload 2 3 17k
d1 1 2 mod1
d2 0 2 mod1
d3 3 1 mod1
d4 3 0 mod1
.model mod1 d
.tran .5m 25m
.plot tran v(1,0) v(2,3)
.end
```


# Compatibility Mode
To select compatibility with PSpice write
```
set ngbehavior = ps
```
in file `.spiceinit` in your working directory
