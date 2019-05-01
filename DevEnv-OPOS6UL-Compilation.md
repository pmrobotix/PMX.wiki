
# Ubuntu/Debian installation prerequisites
```
 sudo apt-get install -y build-essential gcc g++ autoconf automake libtool bison flex gettext
 sudo apt-get install -y patch subversion texinfo wget git-core
 sudo apt-get install -y libncurses5 libncurses5-dev
 sudo apt-get install -y zlib1g-dev liblzo2-2 liblzo2-dev
 sudo apt-get install -y libacl1 libacl1-dev gawk cvs curl lzma
 sudo apt-get install -y uuid-dev mercurial unzip
 sudo apt-get install -y libftdi-dev
 sudo apt-get install -y bc
 # for Linaro external toolchain of APF6 on 64bits Host
 sudo apt-get install -y lib32stdc++6 lib32z1
 # to use recover tool if board is bricked
 sudo apt-get install -y python-serial python-usb libusb-1.0-0-dev

 $ sudo dpkg-reconfigure locales

 # On Debian/Jessie, these packages seems to be required (on 64 bits Host):
 $ sudo apt-get install libx32stdc++6 libx32stdc++-4.9-dev lib64stdc++6


```

# La version Armadeus utilisée

 * 2019 
```
Version Armadeus 7.0
https://sourceforge.net/projects/armadeus/files/armadeus/
$ cd opos6ul_armadeus7
extract
$ make opos6ul_defconfig
```

```
Your Armadeus BSP (version 7.0 for opos6ul) was successfully built !
    Buildroot: 2017.02.11
    gcc: 6.4.1
    libc: glibc X.Y
    busybox: 1.27.2
    U-Boot: ed432e132cf358593dd3aca5abc2024adf2d9288
    Linux: 4.17.4
```



 * 2018 Dernier Snapshot GIT (6.1git)
```
$ cd /install
$ git clone git://git.code.sf.net/p/armadeus/code opos6ul-git
$ cd opos6ul-git
$ git checkout buildroot-update

$ make opos6ul_defconfig

```


# Notre configuration PMX

# extend emmc
http://www.armadeus.org/wiki/index.php?title=EMMC_OPOS6UL

By default, when flashed from U-Boot, rootfs and boot are only occupying the size of the .ext4 images used during flashing. If you want to increase the rootfs/boot size to all available free space then, after Linux has booted, use the following commands:
```
# resize2fs /dev/mmcblk0p2        # for Rootfs
```

## Add the Wifi

http://www.armadeus.org/wiki/index.php?title=Wireless_Tools

```
Package Selection for the target  --->
    [*] Networking  --->
        [*]   wireless tools
```
## Add the Wifi 8812au 5Ghz Wifi AC600


```
Target Packages --->
    [*] Hardware handling --->
        [*] rtl8821au 
```

 * Then modify /install/opos6ul/buildroot/package/rtl8821au/rtl8821au.mk
 * change the package github 9f09c7627bda0ab5a577c1ad0337666ca2951132
 * or download in github  https://github.com/abperiasamy/rtl8812AU_8821AU_linux/tree/9f09c7627bda0ab5a577c1ad0337666ca2951132

## Activer GpioLED et LED flash (like a heartbeat)

http://www.armadeus.org/wiki/index.php?title=GPIO_LEDS

## Update i2c bus frequency

* Utiliser le device tree : Les informations à modifier sont dans 
buildroot/output/build/linux-4.8.10/arch/arm/boot/dts/imx6ul-opos6uldev.dts
```
$ make linux
```

* Ensuite recopier buildroot/output/images/imx6ul-opos6uldev.dtb dans le rep /boot de la carte opos6ul

Retourner sur la [Configuration](DevEnv-OPOS6UL-Configuration)