
# Ubuntu/Debian installation prerequisites

[Ubuntu/Debian_installation_prerequisites](http://www.armadeus.org/wiki/index.php?title=Ubuntu/Debian_installation_prerequisites)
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

 # gtest https://www.eriksmistad.no/getting-started-with-google-test-on-ubuntu/
 $ sudo apt-get install libgtest-dev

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


----------------------------------------
 * 2018 Dernier Snapshot GIT (6.1git)
```
$ cd /install
$ git clone git://git.code.sf.net/p/armadeus/code opos6ul-git
$ cd opos6ul-git
$ git checkout buildroot-update

$ make opos6ul_defconfig

```
-------------------------------------



# Notre configuration pour la compilation PMX

## RT_PREEMPT / Xenomai

```
$ make opos6ul-preempt-rt_defconfig
```

[http://www.armadeus.org/wiki/index.php?title=Preempt-rt](http://www.armadeus.org/wiki/index.php?title=Preempt-rt)

NB : [http://www.armadeus.org/wiki/index.php?title=Xenomai](http://www.armadeus.org/wiki/index.php?title=Xenomai)


## Add the Wifi tools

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

## As_Devices
```
Target packages
 -> Armadeus specific tools/utilities  --->  
  [*] as_devices
```

## f2fs-tools pour la carte SD externe
```
Target packages                                                                                                          
-> Filesystem and flash utilities
 [*] f2fs-tools
```

## Activer GpioLED et LED flash (like a heartbeat)
```
$ make linux-menuconfig
```
http://www.armadeus.org/wiki/index.php?title=GPIO_LEDS
```
Device Drivers  --->
     --- LED support
         [*] LED Class Support
              *** LED drivers *** 
         <*> LED Support for GPIO connected LEDs
              [*] Platform device bindings for GPIO LEDs
              *** LED Triggers ***
         [*]   LED Trigger support
         <*>     LED Timer Trigger
         <*>     LED Heartbeat Trigger
         <*>     LED backlight Trigger
         <*>     LED Default ON Trigger
```

## set CPU
http://www.armadeus.org/wiki/index.php?title=Linux_Dynamic_Frequency_Scaling
```
$ make linux-menuconfig
```
```
CPU Power Management  --->
    [*] CPU Frequency scaling
    [*]   Enable CPUfreq debugging
    <*>   CPU frequency translation statistics
    [ ]     CPU frequency translation statistics details
          Default CPUFreq governor (performance)  --->
    -*-   'performance' governor
    <*>   'powersave' governor
    <*>   'userspace' governor for userspace frequency scaling
    <*>   'ondemand' cpufreq policy governor
    <*>   'conservative' cpufreq governor
    <*>   CPUfreq driver for i.MX CPUs  or  <*> i.MX27 frequency driver
```



## Update i2c bus frequency

* Utiliser le device tree : Les informations à modifier pour les 2 bus i2c (vitesse à 400kHz par defaut) sont dans 
buildroot/output/build/linux-4.8.10/arch/arm/boot/dts/imx6ul-opos6uldev.dts
```
...
clock_frequency = <400000>;
...
```
```
$ make linux
```

* Ensuite recopier buildroot/output/images/imx6ul-opos6uldev.dtb dans le rep /boot de la carte opos6ul



## FLASHER LA CARTE OPOSUL
Les fichiers générés se trouvent dans 
```
/install/opos6ul_armadeus7/armadeus-7.0/buildroot/output/images
```

# How to update (from U-Boot) the Flash's partitions of your APF module storing the Linux, rootfs and U-Boot software images. 


 * Pour modifier les paramètres du bios : [Armadeus:Configure\_U-Boot](http://www.armadeus.com/wiki/index.php?title=Target_Software_Installation#Configure_U-Boot)


## use the network
```
BIOS> dhcp
```

## Configuration :
```
BIOS> 
setenv ipaddr 192.168.2.204
setenv netmask 255.255.255.0
setenv serverip 192.168.0.220
setenv gatewayip 192.168.2.253
setenv bootdelay 5
setenv "bootcmd run unlock_regs; run jffsboot"
saveenv 
```


## Update U-Boot

 * Update APF9328 u-boot : Installation du fichier '''apf9328-u-boot.bin''' [Armadeus:U-Boot\_installation](http://www.armadeus.com/wiki/index.php?title=Target_Software_Installation#Update_U-Boot)

```
BIOS> run update_uboot
```

## Update all

```
BIOS> run update_uboot
```

 * Update APF9328 kernel : Installation du fichier '''apf9328-linux.bin''', voir [Armadeus:Target\_Software\_Installation](http://www.armadeus.com/wiki/index.php?title=Target_Software_Installation)


## Update rootfs APF9328 #
 * Installation du fichier '''apf9328-rootfs.jffs2''' compilé avec le kernel [Armadeus:rootfs\_installation](http://www.armadeus.com/wiki/index.php?title=Target_Software_Installation#rootfs_installation)


## change password
```
passwd
```



Aller sur la [Configuration](DevEnv-OPOS6UL-Configuration)