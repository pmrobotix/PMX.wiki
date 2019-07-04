# La version Armadeus utilisée
* Dernier Snapshot GIT (6.1git)

```sh
$ cd /install
$ git clone git://git.code.sf.net/p/armadeus/code apf9328-git
```

* or Download Armadeus 6.0

https://sourceforge.net/projects/armadeus/files/armadeus/


# Installation des packages nécessaires (sur l'hôte en machine virtuelle)

http://www.armadeus.org/wiki/index.php?title=Ubuntu/Debian_installation_prerequisites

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
```

On Debian/Jessie, these packages seems to be required (on 64 bits Host):
```
sudo apt-get install libx32stdc++6 libx32stdc++-4.9-dev lib64stdc++6
```

Additionals
```
 sudo apt-get install ckermit
 sudo apt-get install tftpd xinetd
 sudo apt-get install lrzsz
 sudo apt-get install expect
 sudo apt-get install default-jre

 sudo apt-get install kernel-package
```

# Configuration du noyau linux pour APF9328
## Configuration initiale du compilateur

```sh
$ cd /install/apf9328-git/
$ make apf9328_defconfig
$ make
```

  * with Xenomai [http://www.armadeus.com/wiki/index.php?title=Xenomai]

Starting from armadeus-6.0, some configurations are available to build Xenomai without configuring anything:
```sh
 $ make apf9328xenomai_defconfig
```

  * Then to make with default

```sh
 $ make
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


```
Toolchain ---->
General Library Settings ---> 
 Thread library implementation (linuxthreads (stable/old))  ---> 
      (X) linuxthreads (stable/old)     
 [ ] Thread library debugging 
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
$ make linux-menuconfig
```
```
Kernel features --> 
   Real-time sub-system  --->
     [*] Xenomai 
   Kernel Features  --->
     [*] High resolution Timer Support
```
```sh
$ make linux && make
```


 * for SPI

```sh
$ make linux-menuconfig
```
```
Device Drivers  --->
        [*] SPI support  --->
            ...
            <*>   Freescale iMX SPI controller 
            ...
```
```
And special user device (spidev) option must be selected too :
    Device Drivers  --->
        [*] SPI support  --->
            ...
            *** SPI Protocol Masters ***
            <M>   User mode SPI device driver support
            ...
```

 * Fix FPGA / SPI CS pin on APF9328
  * Edit the following file:
```
buildroot/output/build/linux-2.6.29.6/arch/arm/mach-imx/apf9328-dev.c
```

  * change with
```
#ifdef CONFIG_SPI_SPIDEV
#define SPIDEV_CS_GPIOA	3
```



## Result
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
setenv ipaddr 192.168.0.150
setenv netmask 255.255.255.0
setenv serverip 192.168.0.220
setenv gatewayip 192.168.0.253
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

# Update FPGA firmware APF9328 for servomotors #
  * voir [Armadeus:FPGA\_Firmware](http://www.armadeus.com/wiki/index.php?title=MotionSystem#FPGA_Firmware)
  * et http://connect.ed-diamond.com/Open-Silicium/OS-003/Controleur-de-servomoteurs-FPGA-sur-plate-forme-Armadeus-partie-logicielle
  * follow
```
BIOS> tftpboot ${loadaddr} servo_top.bit

for .bin binary files
BIOS> fpga load 0 ${loadaddr} ${filesize}
for .bit binary files
BIOS> fpga loadb 0 ${loadaddr} ${filesize}

BIOS> run flash_firmware
BIOS> setenv firmware_autoload 1
BIOS> saveenv
```

  * Show the FPGA Memory Register:
```
BIOS> md.w 12000000
```

Result:
```
12000000: 7207 0003 0020 0000 0000 0000 0000 0000    .r.. ...........
12000010: 0800 0800 0800 0800 0800 0800 0800 0800    ................
12000020: 0800 0800 0800 0800 0800 0800 0800 0800    ................
12000030: 0800 0800 0800 0800 0800 0800 0800 0800    ................
12000040: 0800 0800 0800 0800 0800 0800 0800 0800    ................
12000050: 0000 0000 0000 0000 0000 0000 0000 0000    ................
12000060: 0000 0000 0000 0000 0000 0000 0000 0000    ................
12000070: 0000 0000 0000 0000 0000 0000 0000 0000    ................
```

  * Si le run flash\_firmware donne le message d'erreur suivant :
```
Erasing FLASH
- Warning: 1 protected sectors will not be erased!
. done
Erased 2 sectors
Copy to Flash... Can't write to protected Flash sectors
Flashing of Firmware failed
```
Enlever la protection comme suit :
```
BIOS> protect off ${firmware_addr} +${firmware_len}
```



# Update i2c bus frequency on APF9328 #

Par défaut, la fréquence est de 250kHz (IFDR clk divider = 0x10).
Il faut effectuer la commande "unlock registers access" pour changer le I2C IFDR register [Changing processor registers from Linux user space with imxregs](http://www.armadeus.com/wiki/index.php?title=Imxregs#Changing_processor_registers_from_Linux_user_space_with_imxregs)

Pour cela, dans le BIOS, taper :
```
BIOS> run unlock_regs
BIOS> boot
```
Ensuite il sera possible d'utiliser imxregs.

La commande unlock\_regs effectue en fait les commandes suivantes (voir printenv unlock\_regs dans le BIOS):
```
BIOS> mw.l 0x00200008 0
BIOS> mw.l 0x00210008 0
```

Définition "IFDR clk divider":
```
+       { 22,   0x20 }, { 24,   0x21 }, { 26,   0x22 }, { 28,   0x23 },
+       { 30,   0x00 }, { 32,   0x24 }, { 36,   0x25 }, { 40,   0x26 },
+       { 42,   0x03 }, { 44,   0x27 }, { 48,   0x28 }, { 52,   0x05 },
+       { 56,   0x29 }, { 60,   0x06 }, { 64,   0x2A }, { 72,   0x2B },
+       { 80,   0x2C }, { 88,   0x09 }, { 96,   0x2D }, { 104,  0x0A },
+       { 112,  0x2E }, { 128,  0x2F }, { 144,  0x0C }, { 160,  0x30 },
+       { 192,  0x31 }, { 224,  0x32 }, { 240,  0x0F }, { 256,  0x33 },
+       { 288,  0x10 }, { 320,  0x34 }, { 384,  0x35 }, { 448,  0x36 },
+       { 480,  0x13 }, { 512,  0x37 }, { 576,  0x14 }, { 640,  0x38 },
+       { 768,  0x39 }, { 896,  0x3A }, { 960,  0x17 }, { 1024, 0x3B },
+       { 1152, 0x18 }, { 1280, 0x3C }, { 1536, 0x3D }, { 1792, 0x3E },
+       { 1920, 0x1B }, { 2048, 0x3F }, { 2304, 0x1C }, { 2560, 0x1D },
+       { 3072, 0x1E }, { 3840, 0x1F }
```

Changement de la fréquence du bus i2c dans le système :
USAGE:
```
 # imxregs REGISTER_NAME  
```
//=> avec 0x17 la fréquence du bus i2c sera donc de 96000000 / 960 = '''100000kHz'''
```
 # imxregs IFDR 0x17 
```

Pour automatiser le changement dans le BIOS:
```
BIOS> setenv bootcmd run unlock_regs\; run jffsboot
BIOS> saveenv
```

'''TODO''' : then if you want something "clean" look at:
buildroot/output/build/linux-2.6.29.6/drivers/i2c/busses/i2c-imx.c
and try to use its custom IOCTL to setup bus frequency

# LCD
See http://www.armadeus.org/wiki/index.php?title=Framebuffer

