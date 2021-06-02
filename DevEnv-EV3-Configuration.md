# Environnement Eclipse
## Le compilateur ARM
Plusieurs versions peuvent être utilisées, [voir ici ARMCompilers](http://elinux.org/ARMCompilers)

* [copy of Sourcery CodeBench Lite 2014.05-29  arm-2014.05-29-arm-none-linux-gnueabi.bin](https://sourcery.mentor.com/GNUToolchain/package12813/public/arm-none-linux-gnueabi/arm-2014.05-29-arm-none-linux-gnueabi-i686-pc-linux-gnu.tar.bz2)

* Sourcery CodeBench Lite 2013.11-33 arm-2013.11-33-arm-none-linux-gnueabi.bin


* prerequis Codebench

[Tutorial d'installation Code_Sourcery_ARM_toolchain_2009q1-203](https://developer.ridgerun.com/wiki/index.php/Code_Sourcery_ARM_toolchain_2009q1-203)

```
sudo apt-get install libgtk2.0-0:i386 libxtst6:i386 gtk2-engines-murrine:i386 libstdc++6 libxt6:i386
sudo apt-get install libdbus-glib-1-2:i386 libasound2:i386
```

* Les développements C++ [ev3dev-lang](https://github.com/ev3dev/ev3dev-lang) demande les nouvelles possibilités C++ 11.


 * [using-docker-to-cross-compile](https://www.ev3dev.org/docs/tutorials/using-docker-to-cross-compile/
)
Malheureusement les liens Sourcery CodeBench ne sont plus disponibles.
Ev3dev conseille d'utiliser cette méthode avec docker

# Environnements de la Brick EV3

* 2021 [ev3dev-stretch-ev3-generic-2020-04-10](DevEnv-ev3dev-stretch-ev3-generic-2020-04-10)
Last version : **Linux ev3dev 4.14.117-ev3dev-2.3.5-ev3**

* 2019 [ev3dev-stretch-ev3-generic-2019-03-03](DevEnv-ev3dev-stretch-ev3-generic-2019-03-03)
(version utilisée pour la coupe de Belgique, Suisse et France 2019)

* 2016 [ev3-ev3dev-jessie-2015-12-30](DevEnv-ev3-ev3dev-jessie-2015-12-30)
(version utilisée pour la coupe de France 2016)

* 2015 [ev3dev-jessie-2015-02-24](DevEnv-EV3-ev3dev-jessie-2015-02-24)
(version utilisée pour la coupe de France 2015)

# Optimisations


## Changement de l'écran TFT par un écran couleur Adafruit 18" déporté de la brique

 * [Voir la vidéo ici](https://www.ev3dev.org/news/2015/07/24/Color-LCD-on-the-EV3/)
 * [PIN configuration](https://github.com/ev3dev/ev3dev/issues/938)

From AdaFruit | To flex pin | 
--------------|-------------|
LITE          | 6           | 
SCK           | 2           | 
MOSI          | 3           | 
TFT_CS + Gnd  | 10 + 11     | 
D/C           | 4           | 
RESET         | 5           | 
VCC           | 8 + 12      | 

|LEGO FPC | LEGO NB|  ADdafruit NB |AdaFruit
|---|---|---|---
|CSDIS     |6       |   1 |BackLight
|N/C       |       |   2 |MISO
|SCKDISR   |2       |   3 |SCK
|MOSIDISR  |3       |   4 |MOSI
|GND      |10,11    |   5 |TFT_CS
|N/C       |        |   6 |CARD_CS
|MISODIS   |4       |   7 |D/C
|RSTDIS    |5       |   8 |RESET
|VCC3V3    |8,12    |   9 |VCC
|GND      |10,11    |  10 |GND


 * Editer le fichier uEnv.txt pour activer l'écran TFT et son sens

```
# écran TFT non inversé
fdtfile=da850-lego-ev3-color.dtb
# écran TFT inversé
fdtfile=da850-lego-ev3-adafruit18.dtb
```

 * FrameBuffer pour l'écran couleur
```
robot@ev3dev:~/pmx$ fbset -i

mode "160x128"
    geometry 160 128 160 128 16
    timings 0 0 0 0 0 0 0
    accel true
    rgba 5/11,6/5,5/0,0/0
endmode

Frame buffer device information:
    Name        : 
    Address     : 0xc4882000
    Size        : 40960
    Type        : PACKED PIXELS
    Visual      : TRUECOLOR
    XPanStep    : 1
    YPanStep    : 1
    YWrapStep   : 0
    LineLength  : 320
    Accelerator : No

```


## [How to stop the process bluetoothd?](https://github.com/ev3dev/ev3dev/issues/886)

```
sudo systemctl stop bluetooth
sudo systemctl disable bluetooth
```

## [Boot speed of ev3dev-stretch](https://github.com/ev3dev/ev3dev/issues/1254)

You can disable services with **sudo systemctl disable x.service** or mask them with **sudo systemctl mask x.service**

```

# List all services 
systemctl list-units --type=service
# OR
systemctl --type=service

sudo systemctl stop bluetooth
sudo systemctl stop fake-hwclock.service
sudo systemctl stop systemd-fsck-root.service
sudo systemctl stop systemd-journal-flush.service
sudo systemctl stop nfs-config.service

sudo systemctl disable bluetooth
sudo systemctl disable fake-hwclock.service
sudo systemctl disable systemd-fsck-root.service
sudo systemctl disable systemd-journal-flush.service
sudo systemctl disable nfs-config.service

#sudo systemctl stop keyboard-setup.service
#sudo systemctl disable keyboard-setup.service
#sudo systemctl stop systemd-journald.service
#sudo systemctl disable systemd-journald.service
#sudo systemctl stop console-setup.service
#sudo systemctl disable console-setup.service
#sudo systemctl stop networking.service
#sudo systemctl disable networking.service
```

[Edit, probably better to not try to disable journald] (https://ask.fedoraproject.org/en/question/63985/how-to-correctly-disable-journald/)

## Debian Stretch overclock
[https://lechnology.com/2018/06/overclocking-lego-mindstorms-ev3-part-2/](Overclocking LEGO MINDSTORMS EV3)

So, at the usual 300MHz, this number will be ~150. At 375MHz it will be ~187 and at 456MHz it will be ~228.
```
$ lscpu | grep Bogo
BogoMIPS: 227.32
```

## F2FS

[https://github.com/ev3dev/ev3dev/issues/1106](https://github.com/ev3dev/ev3dev/issues/1106)

Le plus simple est donc de créer une partition F2FS uniquement pour notre programme et pour nos logs

System check:
```
sudo lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL
```

Create a specific 3rd partition in f2fs with the following steps

 * mount the sdcard
 * copy all data with "cp -a" in the 2nde partition
 * delete the second partition in ext4
 * recreate a new ext4 partition with space at the end (or begining ? is there a difference using sdcard?)
 * create a new partition at the end, and format it in f2fs
 * create the folder and mount it
 * modify the fstab as above to take it in account during boot.
 * and I can use it for my program and logs.

```
mkdir /home/robot/pmx
sudo chown robot:robot pmx
sudo mount -t f2fs /dev/mmcblk0p3 pmx
cd pmx
```

 * edition du fichier fstab

See here
[https://www.funtoo.org/F2FS_Install_Guide](https://www.funtoo.org/F2FS_Install_Guide)

The file /etc/fstab need to be fixed with default f2fs options :
```
...
/dev/mmcblk0p3   /home/robot/pmx   f2fs    rw,acl,active_logs=6,background_gc=on,user_xattr           0 1
...
```

## Activer la priorité sur les Threads

 * [1. Autoriser les priorités sur les threads](https://stackoverflow.com/questions/10704983/operation-not-permitted-while-setting-new-priority-for-thread)

Editer le fichier _/etc/security/limits.conf_ et ajouter une ligne _<username> hard rtprio 99_
```
robot hard rtprio 99
robot soft rtprio 99
```

Redémarrer puis exécuter les commandes suivantes pour confirmer

```
ulimit -Hr # show hard limit
ulimit -Sr 1 # set soft limit
ulimit -r
```

 * [2. Increasing thread priority in Linux en C++](http://www.yonch.com/tech/82-linux-thread-priority)

 


## pour lancer avec le LCD depuis ssh

```
sudo systemctl stop brickman
sudo ./Bot_LegoMindstorm_EV3 m > /dev/tty0
```


