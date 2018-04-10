The following steps have been tested on Ubuntu 16.04, but will most likely work on other Linux distributions as well:

Setup Yocto Rocko:
```
git clone -b rocko git://git.yoctoproject.org/poky.git yocto-rocko
```

Add other required layers including this one:
```
cd yocto-rocko
git clone -b rocko git://git.openembedded.org/meta-openembedded
git clone -b rocko https://github.com/sbabic/meta-swupdate
git clone https://github.com/wtolkien/meta-mediatek/
```

Initialize your Yocto installation to generate basic config files
```
source oe-init-build-env
```

Edit the file `yocto-rocko/build/conf/bblayers.conf` to add those three additional bitbake layers to your `BBLAYERS` variable so that it looks like this:
```
BBLAYERS ?= " \
  /[your existing path]/yocto-rocko/meta \
  /[your existing path]/yocto-rocko/meta-poky \
  /[your existing path]/yocto-rocko/meta-yocto-bsp \
  ${TOPDIR}/../meta-mediatek \
  ${TOPDIR}/../meta-swupdate \
  ${TOPDIR}/../meta-openembedded/meta-oe \
  "
```
You are now ready to start the build-process!