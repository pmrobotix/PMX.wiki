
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
    Linux: 4.8.10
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

## RT_PREEMPT

```
$ make opos6ul-preempt-rt_defconfig
```

[http://www.armadeus.org/wiki/index.php?title=Preempt-rt](http://www.armadeus.org/wiki/index.php?title=Preempt-rt)

Précédement, nous avions testé avec xenomai : [http://www.armadeus.org/wiki/index.php?title=Xenomai](http://www.armadeus.org/wiki/index.php?title=Xenomai)

# Configuration du menuconfig

```
$ make menuconfig
```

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

```
$ make 
```

# Configuration specifique linux-menuconfig

```
$ make linux-menuconfig
```

## f2fs reconnu par le systeme



```
-> Filesystem
  │ │    <M> F2FS filesystem support                                             │ │  
  │ │    [*]   F2FS Status Information (NEW)                                     │ │  
  │ │    [*]   F2FS extended attributes (NEW)                                    │ │  
  │ │    [*]     F2FS Access Control Lists (NEW)                                 │ │  
  │ │    [ ]     F2FS Security Labels (NEW)                                      │ │  
  │ │    [*]   F2FS consistency checking feature                                 │ │  
  │ │    [ ]   F2FS Encryption (NEW)                                             │ │  
  │ │    [ ]   F2FS fault injection facility (NEW)   
```

## Activer GpioLED et LED flash (like a heartbeat)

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

## Ajouter 4 i2c et 2 ports serie

 * [Definition des pins](https://elixir.bootlin.com/linux/latest/source/arch/arm/boot/dts/imx6ul-pinfunc.h)

 * supprimer le LCD dans le linux-menuconfig
Location:   
```                                                                           │  
  │     -> Device Drivers                                                                    │  
  │       -> Graphics support     
[ ] Backlight & LCD device support  ---- 
[ ] Bootup logo  ----
```

 * Editer le fichier **imx6ul-opos6uldev.dts
/install/armadeus-7.0/buildroot/output/build/linux-4.8.10/arch/arm/boot/dts/imx6ul-opos6uldev.dts**

 * Commenter les parties suivantes
```
/*
	lcd_backlight {
...};
*/
```
```
/*
&pwm3 {
	pinctrl-names = "default";
	pinctrl-0 = <&pinctrl_pwm3>;
	status = "okay";
};
*/
```
```
/*
&lcdif {
...};
*/
```
```
/*
	pinctrl_pwm3: pwm3grp {
		fsl,pins = <
			MX6UL_PAD_NAND_ALE__PWM3_OUT          0x1b0b0
		>;
	};
*/
```
```
/*
	pinctrl_lcdif: lcdifgrp {
		fsl,pins = <
			MX6UL_PAD_LCD_CLK__LCDIF_CLK	    0x100b1
			MX6UL_PAD_LCD_ENABLE__LCDIF_ENABLE  0x100b1
			MX6UL_PAD_LCD_HSYNC__LCDIF_HSYNC    0x100b1
			MX6UL_PAD_LCD_VSYNC__LCDIF_VSYNC    0x100b1
			MX6UL_PAD_LCD_DATA00__LCDIF_DATA00  0x100b1
			MX6UL_PAD_LCD_DATA01__LCDIF_DATA01  0x100b1
			MX6UL_PAD_LCD_DATA02__LCDIF_DATA02  0x100b1
			MX6UL_PAD_LCD_DATA03__LCDIF_DATA03  0x100b1
			MX6UL_PAD_LCD_DATA04__LCDIF_DATA04  0x100b1
			MX6UL_PAD_LCD_DATA05__LCDIF_DATA05  0x100b1
			MX6UL_PAD_LCD_DATA06__LCDIF_DATA06  0x100b1
			MX6UL_PAD_LCD_DATA07__LCDIF_DATA07  0x100b1
			MX6UL_PAD_LCD_DATA08__LCDIF_DATA08  0x100b1
			MX6UL_PAD_LCD_DATA09__LCDIF_DATA09  0x100b1
			MX6UL_PAD_LCD_DATA10__LCDIF_DATA10  0x100b1
			MX6UL_PAD_LCD_DATA11__LCDIF_DATA11  0x100b1
			MX6UL_PAD_LCD_DATA12__LCDIF_DATA12  0x100b1
			MX6UL_PAD_LCD_DATA13__LCDIF_DATA13  0x100b1
			MX6UL_PAD_LCD_DATA14__LCDIF_DATA14  0x100b1
			MX6UL_PAD_LCD_DATA15__LCDIF_DATA15  0x100b1
			MX6UL_PAD_LCD_DATA16__LCDIF_DATA16  0x100b1
			MX6UL_PAD_LCD_DATA17__LCDIF_DATA17  0x100b1
		>;
	};
*/
```

* et ajouter ce qui suit
TODO


## Update i2c bus frequency

* Utiliser le device tree : Les informations à modifier pour les 2 bus i2c (vitesse à 400kHz par defaut) sont dans 
buildroot/output/build/linux-4.8.10/arch/arm/boot/dts/imx6ul-opos6uldev.dts
```
...
clock_frequency = <400000>;
...
```




puis

```
$ make linux
$ make
```


## FLASHER LA CARTE OPOSUL

 * Les fichiers générés se trouvent dans 
```
/install/opos6ul_armadeus7/armadeus-7.0/buildroot/output/images
```

 * [Flasher la carte avec le nouveau kernel et rootfs](DevEnv-OPOS6UL-BIOS)

Aller sur la [Configuration linux embarquée](DevEnv-OPOS6UL-Configuration)