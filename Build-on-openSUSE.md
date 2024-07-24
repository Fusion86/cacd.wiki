Work in progress, as spice3 doesn't want to build.

## Install dependencies

```sh
sudo zypper in libXt-devel libXaw-devel motif-devel
```

## Modify Config.mk (unsure if needed)
```
OCFLAGS=-fPIC -g -fcommon
LDFLAGS=-fPIC -L/usr/lib64 -z muldefs
```
