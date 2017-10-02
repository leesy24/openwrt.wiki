```
$ sudo apt-get install build-essential subversion libncurses5-dev zlib1g-dev gawk gcc-multilib flex git-core gettext libssl-dev
$ sudo apt-get install ccache
$ wget https://downloads.openwrt.org/chaos_calmer/15.05.1/x86/generic/OpenWrt-SDK-15.05.1-x86-generic_gcc-4.8-linaro_uClibc-0.9.33.2.Linux-x86_64.tar.bz2
$ tar -xvf OpenWrt-SDK-15.05.1-x86-generic_gcc-4.8-linaro_uClibc-0.9.33.2.Linux-x86_64.tar.bz2 
$ cd OpenWrt-SDK-15.05.1-x86-generic_gcc-4.8-linaro_uClibc-0.9.33.2.Linux-x86_64/
$ ln -s feeds/base/package/utils feeds/packages/utils
```

```
$ ./scripts/feeds update -a
$ ./scripts/feeds install -a
$ make menuconfig
```

```
$ vi feeds.conf.default
```

src-git packages https://github.com/openwrt/packages.git;for-15.05

->

src-git packages https://github.com/openwrt/packages.git


```
$ make package/feeds/packages/ser2net/download
$ make package/feeds/packages/ser2net/prepare
$ make package/feeds/packages/ser2net/compile V=99
$ ls bin/x86/packages/packages/ser2net_*
bin/x86/packages/packages/ser2net_3.2-1_x86.ipk
```