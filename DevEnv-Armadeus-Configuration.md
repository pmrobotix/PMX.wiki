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
Package Selection for the target  --->
  *** Armadeus specific packages ***
  Armadeus specific tools/utilities  --->   
    [*] as_devices 
    [*] imxregs 
    [*] max5821ctrl   
```

```
Target packages --->
  Armadeus specific tools/utilities  --->   
    [*] as_devices 
    [*] imxregs 
    [*] max5821ctrl   
    [*] Armadeus Test Suite 
```