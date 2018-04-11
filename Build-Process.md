Yocto builds everything from source. When building for the first time, source code will automatically be downloaded so make sure you have a stable and fast internet connection. 

A full build will require anywhere from 20-80 GB of hard disk space, depending on the number of target platforms and supported features. Even on a fast computer the initial build can take an hour or more. However, subsequent builds will be much faster, typically minutes or just seconds.

This layer supports only one target image (__core-image-mtk__) and currently 2 [target hardware platforms](1\.\)-Supported-Platforms).

After [setting up your build environment](2\.\)-Build-Environment-Setup), follow these steps:

Initialize Yocto and specify your target hardware:
```
cd yocto-rocko
source oe-init-build-env
```
```export MACHINE=mt7623-evb``` or ```export MACHINE=mt7623-bpi-r2```

Start the build and wait...:
``` 
[cd yocto-rocko/build]
bitbake core-image-mtk-swu
```
This will create the _core-image-mtk_ image files, followed by the generation of a __.swu__ software update file which can be used with the _swupdate_ framework.

When completed, the resulting image files will be in the following directory:
```
yocto-rocko/build/tmp-glibc/deploy/images/$MACHINE
```


Follow the instructions here to [program your target's eMMC](eMMC programming)

In case of the BananaPi-R2 (_mt7623-bpi-r2_)
