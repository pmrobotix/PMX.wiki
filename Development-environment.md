Voici ce que nous avons choisi comme environnement de développement.

# Utiliser un environnement virtuel VMWare Player

Nous utilisons actuellement le Player VMWare
https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/12_0

## installation VMware Tools

* Install g++
```
$ sudo apt-get install g++ automake
```
* copier VMwareTools-10.0.6-3595377.tar.gz
* dezipper le
*  executer la commande suivante
```
./vmware-install.pl
```
* répondez aux questions

# Utiliser un environnement virtuel VirtualBox
Nous avions utilisé VirtualBox https://www.virtualbox.org/ qui est gratuit et qui fonctionne sur différents environnements (Windows, Linux, ...).
Cependant il ya un bug concernant l'option "Hardware 3D acceleration" qui ne fonctionne pas, même en l'activant. 

## Virtualbox tools - VBOXADDITIONS
* Install g++

        $ sudo apt-get install g++ automake

* The virtualbox-additions package and CD are apparently missing some pieces

        $ sudo apt-get install virtualbox-guest-dkms

* mount the media and execute

        $ sudo ./VBoxLinuxAdditions.run

## Virtualbox shared folder
* add user permission

        $ sudo adduser pmx vboxsf

* reconfigure dash

        $ sudo dpkg-reconfigure -plow dash



# Version Ubuntu utilisée
*  (old) Ubuntu + MATE + CINNAMON = [cubuntu 14.04](http://www.cubuntu.fr/)
*  (new) Ubuntu-Mate 14.04.2

# Installation des packages

## Installation des packages nécessaires

```sh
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
```
## Autres
* TODO Installer les packages doxygen et graphviz pour permettre la génération de la documentation.
* TODO Installer Nautilus

## Java
* Version Java - jre-8u45-linux-i586
```sh
$ sudo apt-get install default-jre
```
## Eclipse
* [Eclipse IDE for C/C++ Developers (version Mars)](http://www.eclipse.org/downloads/packages/)
* Les plugins
 * [eGit](http://marketplace.eclipse.org/content/egit-git-team-provider)
 * [Tuto installation Egit](https://openclassrooms.com/courses/egit-quand-git-s-invite-dans-eclipse)
* Les plugins spécifiques
 * [Arduino pour Eclipse ](http://marketplace.eclipse.org/content/arduino-eclipse-ide)


# Créer un montage additionnel dans la VM
## Lister les disques

    $ sudo fdisk -l

## Ajout d'un disque dur dans la machine virtuelle

    $ sudo fdisk /dev/sdb

* then type o press enter # creates a new table
* then type n press enter # creates a new partition
* then type p press enter # makes a primary partition.
* then type 1 press enter # creates it as the 1st partition
* finally type w #this will right any changes to disk.

        $ sudo mkfs.ext4 /dev/sdb1
        $ sudo mkdir /install
        $ sudo chmod 777 /install

* accès à la partition de compilation armadeus (ancienne VM):

        $ sudo mount -t ext4 /dev/sdb1 /install

* Then edit /etc/fstab

        #device      mountpoint  fstype  options     dump   fsck
        /dev/sdb1    /install    ext4    defaults    0      1

#Simulateur - 2D/3D engine

## Installation package Cocos2d-x

 * Suivre le tuto [Linux_Installation_and_Setup](http://www.cocos2d-x.org/wiki/Linux_Installation_and_Setup)

 * Changement de permission +x pour les fichiers *.sh et *.py
```
find ./ -name "*.sh" -exec chmod +x {} \;
find ./ -name "*.py" -exec chmod +x {} \;
```

 * Si vous avez un problème de fichier libfmod.so.6 non trouvés lors de l’exécution des tests, faite une copie dans usr/local/lib comme indiqué ici : [error-while-building-for-linux-libfmod-so-6](http://discuss.cocos2d-x.org/t/error-while-building-for-linux-libfmod-so-6/26553/12)


 * Si vous avez un problème avec cmake : installer la dernière version
```
sudo add-apt-repository ppa:george-edison55/cmake-3.x --yes
sudo apt-get update
sudo apt-get install cmake
```

 * Intégration au code PMX



## Installation package SDL2 
* les packages disponibles
```
sudo apt-cache search sdl2
```
* les packages à installer
```
sudo apt-get install libsdl2-2.0-0 libsdl2-image-2.0-0 libsdl2-mixer-2.0-0 libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev xorg-dev libsdl2-ttf-2.0-0 libsdl2-ttf-dev
sudo apt-get install libsdl2-gfx-dev
```
* installation version 2.0.4
Aller dans le rep SDL2 2.0.4
```
./configure
make all
sudo make install
```


# Rappel - Les chemins à utiliser
## Emplacement sur la VM hôte
* compilation SDL2

        /install/SDL/SDL2-2.0.4

* sources et compilation armadeus (attention 10 Go d'espace libre sont nécessaires)

        /install/armadeus-git/

* fichiers compilés pouvant être uploadé dans la carte Armadeus

        /home/pmx/tftpboot/

## Sur la carte linux Armadeus embarquée:
* emplacement SDcard où se situe le programme PMX.

        /pmx


***


Vous pouvez maintenant accéder aux informations plus spécifiques:
* [Configuration pour Armadeus - compilation du noyau linux](DevEnv-Armadeus-Configuration)
* [Configuration pour Arduino](DevEnv-Arduino-Configuration)
* [Configuration pour Lego EV3](DevEnv-EV3-Configuration)
* [Configuration pour Lego NXT](DevEnv-NXT-Configuration)