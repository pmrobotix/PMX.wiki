# La version Armadeus
* Dernier Snapshot GIT

```sh
$ cd /install
$ git clone git://git.code.sf.net/p/armadeus/code armadeus-git
```

* Download Armadeus 6.0

https://sourceforge.net/projects/armadeus/files/armadeus/

# Configuration du noyau linux pour APF9328
## Configuration initiale du compilateur

```sh
$ cd /install/armadeus-git/
$ make apf9328_defconfig
```

## Notre configuration pour PMX

```sh
$ make menuconfig
```

* Transfert SSH [Armadeus:SSH](http://www.armadeus.com/wiki/index.php?title=SSH) et Transfert série [Armadeus:serial_transfer ](http://www.armadeus.com/wiki/index.php?title=Serial_Transfer)
```
Package Selection for the target  --->
    [*] Networking  --->
        [*]   dropbear
        [*]   lrzsz
```
```
Target packages --->
    [*] Networking applications  --->
        [*]   dropbear
        [*]   lrzsz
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