# La version Armadeus
* Dernier Snapshot GIT

```sh
$ cd /install
$ git clone git://git.code.sf.net/p/armadeus/code armadeus-git
```

* Download Armadeus 6.0

https://sourceforge.net/projects/armadeus/files/armadeus/


# Installation des packages nécessaires (sur l'hôte en machine virtuelle)
```
$ sudo apt-get install build-essential gcc  g++ autoconf  automake libtool bison flex gettext 
$ sudo apt-get install patch subversion texinfo wget git-core
$ sudo apt-get install libncurses5 libncurses5-dev
$ sudo apt-get install zlib1g-dev liblzo2-2 liblzo2-dev
$ sudo apt-get install libacl1 libacl1-dev
$ sudo apt-get install uuid-dev

$ sudo apt-get install ckermit
$ sudo apt-get install tftpd xinetd
$ sudo apt-get install lrzsz

$ sudo apt-get install expect

$ sudo apt-get install default-jre
```

# Configuration du noyau linux pour APF9328
## Configuration initiale du compilateur

```sh
$ cd /install/armadeus-git/
$ make apf9328_defconfig
```

  * Xenomai [http://www.armadeus.com/wiki/index.php?title=Xenomai]

Starting from armadeus-6.0, some configurations are available to build Xenomai without configuring anything:
```sh
 $ make apf9328xenomai_defconfig
```

## Notre configuration pour PMX

```sh
$ make menuconfig
```

* Transfert SSH [Armadeus:SSH](http://www.armadeus.com/wiki/index.php?title=SSH) et Transfert série [Armadeus:serial_transfer ](http://www.armadeus.com/wiki/index.php?title=Serial_Transfer)
```
Target packages --->
    [*] Networking applications  --->
        [*]   dropbear
        [*]   lrzsz
```

```
Target packages --->
    Hardware handling  --->  
         [*] i2c-tools  
```
* As_device Armadeus:AsDevices: permet d'utiliser les librairies Asdevices C et C++, le MAX5821 (DAC) en code C, activer imxreg pour configurer la fréquence du bus I2C.

```
Target packages --->
  Armadeus specific tools/utilities  --->   
    [*] as_devices 
       [*]   as_devices test tool
       [*]   C++ wrapper 
       [*]     as_devices C++ wrapper test tool 
    [*] imxregs 
    [*] max5821 control (setDAC)   
    [*] Armadeus Test Suite 
```

```
Target packages --->
  Real-Time  ---> 
 -*- Xenomai Userspace    
            (2.4.9) Custom Xenomai version  
            (--enable-arm-mach=imx) Additionnal configuration options 
 [*]   Install testsuite   
 [*]   Native skin library  
 [*]   POSIX skin library   
```

```
Target packages --->
 Debugging, profiling and benchmark  --->  
 [*] gdb 
 -*-   gdbserver 
```

```
Target packages --->
  Graphic libraries and applications (graphic/text)  --->
 -*- SDL    
 [*]   SDL framebuffer console video driver  
 [ ]   SDL_gfx        
 -*-   SDL_image      
   SDL_image file format support  --->  
       [*] enable BMP file format support
       [ ] enable GIF file format support 
       [ ] enable JPEG file format support 
       [ ] enable PNG file format support  
 [ ]   SDL_mixer    
 [ ]   SDL_net   
 [ ]   SDL_sound    
 [ ]   SDL_TTF    
*** Demos ***    
 [ ] SDL_water         
```

```
 Toolchain  --->  
 [ ] Enable IPv6 support 
```


```sh
$ make uclibc-menuconfig
```

```
General Library Settings ---> 
   Thread support (Native POSIX Threading (NPTL))  --->
       (X) Native POSIX Threading (NPTL) 
   [*] Build pthreads debugging support
```


```sh
$ make busybox-menuconfig
```
```
Shells ---> 
  [*] Builtin getopt to parse positional parameters
```
```sh
$ make busybox && make
```

```sh
$ make linux26-menuconfig
```
```
Kernel features --> 
   Real-time sub-system  --->
     [*] Xenomai 
   Kernel Features  --->
     [*] High resolution Timer Support
```
```sh
$ make linux26 && make
```

## Resultat
Les fichiers générés se trouvent dans 
```
/install/armadeus-git/buildroot/output/images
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
setenv ipaddr 192.168.2.150
setenv netmask 255.255.255.0
setenv serverip 192.168.2.100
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

