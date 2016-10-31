## 1. Obtain
### 1) Clone OpenWRT git repository
`$ git clone https://github.com/leesy24/openwrt.git -b v15.05-bbb openwrt-v15.05-bbb`
***
## 2. Build
### 1) Change directory
`$ cd openwrt-v15.05-bbb`
### 2) Run make
`$ make`
### 3) Select target system
> - When the menu appear, select "Target System" as (TI OMAP3/4/AM33xx),
> - Then select <Exit> and <Yes>.
> - Building will take time.
***
## 3. Images
### 1) Change directory
`$ cd bin/omap/`
### 2) Check image files
> `$ ls -al`
> `total 63476`
> `drwxr-xr-x 8 leesy24 leesy24 4096 Oct 29 17:27 .`
> `drwxr-xr-x 3 leesy24 leesy24 4096 Oct 29 17:08 ..`
> `drwxr-xr-x 2 leesy24 leesy24 4096 Oct 29 17:27 dtbs`
> `-rw-r--r-- 1 leesy24 leesy24 238 Oct 31 11:10 md5sums`
> `-rw-r--r-- 1 leesy24 leesy24 67108864 Oct 31 11:10 openwrt-omap-combined-vfat-ext4.img`
> `-rw-r--r-- 1 leesy24 leesy24 4247482 Oct 31 11:10 openwrt-omap-Default-rootfs.tar.gz`
> `-rwxr-xr-x 1 leesy24 leesy24 1984704 Oct 31 11:10 openwrt-omap-zImage`
> `drwxr-xr-x 8 leesy24 leesy24 4096 Oct 29 17:27 packages`
> `-rw-r--r-- 1 leesy24 leesy24 398 Oct 31 11:10 sha256sums`
> `drwxr-xr-x 2 leesy24 leesy24 4096 Oct 29 17:14 uboot-omap-am335x_evm`
> `drwxr-xr-x 2 leesy24 leesy24 4096 Oct 29 17:15 uboot-omap-omap3_beagle`
> `drwxr-xr-x 2 leesy24 leesy24 4096 Oct 29 17:15 uboot-omap-omap3_overo`
> `drwxr-xr-x 2 leesy24 leesy24 4096 Oct 29 17:16 uboot-omap-omap4_panda`
### 3) Write the image to micro-SD card (openwrt-omap-combined-vfat-ext4.img)
_- Refer to "[BeagleBone Black] Update eMMC to latest image" document._
***
## 4. End
***
