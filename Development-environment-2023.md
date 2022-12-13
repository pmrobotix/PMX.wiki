Voici ce que nous avons choisi comme environnement de développement.

# Utiliser un environnement virtuel VMWare Player

Nous utilisons actuellement le Player VMWare
https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/17_0


# Version Ubuntu utilisée
*  (new) [Kubuntu 22.04.1 LTS (Jammy Jellyfish)](https://cdimage.ubuntu.com/kubuntu/releases/22.04/release/)

## Optimisations ubuntu pour accélérer Ubuntu 22.04
 
 * [https://www.linuxbabe.com/ubuntu/4-tips-speed-up-ubuntu-16-04](https://www.linuxbabe.com/ubuntu/4-tips-speed-up-ubuntu-16-04) 
 * Removing Mitigations

[How to disable the mitigations?](https://www.ceondo.com/ecte/2022/01/vmware-slow/)

Very simple, edit as administrator the file /etc/default/grub. Find the line with:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```
and replace it with:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash mitigations=off"
```
Then run in the console/terminal:
```
$ sudo update-grub
```
And reboot your system.

You now have an unsecure system with respect to the Spectre class of attacks (and some more), but in my case a bit more usable system.
This is not recommended if you run untrusted code on your system. In my case, the less trusted code is running in a virtual machine, it means the code could use side channel attacks to gain knowledge of the main host software, but this is acceptable for my workload.


* compaction_proactiveness
I received a solution on another thread, and it's working for me.  [All credit to neves-0 on Github.] 
See: (https://gist.github.com/2E0PGS/2560d054819843d1e6da76ae57378989)
As root, execute the following command:
```
echo 0 > /proc/sys/vm/compaction_proactiveness
```
So far, this fix seems to completely disable kcompactd0.  There may be side effects, but so far I haven't noticed any.  After 12 hours, on Ubuntu 20.04 with VMware Workstation 16.2.1 build-18811642 running a Windows 10 vm, kcompactd0 has accumulated zero cpu time:
```
# ps -ef | grep kcompactd0
root         165       2  0 Dec04 ?        00:00:00 [kcompactd0]
gene       24364   20919  0 10:05 pts/0    00:00:00 grep kcompactd0
```
If you would like to apply the fix every time you boot, add the following line to **/etc/sysctl.conf** : Disable kcompactd0 to work around a conflict with VMWare Workstation by adding:
```
vm.compaction_proactiveness=0
```
* [Swappiness ou comment utiliser au maximum sa Ram](https://geekeries.de-labrusse.fr/?p=1806); edit **/etc/sysctl.conf** and add:
```
vm.swappiness = 5 
```

* high CPU usage from process khugepaged

If you run VMware and you may encounter high CPU usage from process khugepaged on Ubuntu 15.04+
The fix is to disable transparent hugepages. It seems Ubuntu has it enabled by default.
You can check the current status on your system by running:
```
cat /sys/kernel/mm/transparent_hugepage/enabled
cat /sys/kernel/mm/transparent_hugepage/defrag
```
outputs: always [madvise] never


So I suggest not using madvise and just disable it totally.
To disable it run the following commands as root:
```
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
```
That will only disable it for the current session.

To have it persistant across reboots I suggest adding this to your /etc/rc.local:
```
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
```
Ensure this goes above the line:
```
exit 0
```
More info and references:
https://communities.vmware.com/thread/505923
https://docs.mongodb.com/manual/tutorial/transparent-huge-pages/




## Optimisations vmware

* Make VM only use physical memory

 * Solution: Click "Edit" in menu and find Preference.
 * In "Memory" tab:
 * Select “Fit virtual machine memory into reserved host RAM"
 * In "Priority" tab:
 * Select "High" in “Input grabbed"
 * Tick "Disable memory page trimming"





## Backup VM to protect the data !!

Ne pas oublier le backup de la vm !!



## installation VMware Tools

* Install
```
# Updating the package repositories
 sudo apt update 

# Installing the open-VM-tools package for the ubuntu server
 sudo apt install open-vm-tools 

# Installing the open-VM-tools package for ubuntu-desktop
 sudo apt install open-vm-tools-desktop
```



# Installation des packages

## Installation des packages nécessaires

```sh
sudo apt-get install g++ automake
sudo apt-get install build-essential gcc  g++ autoconf  automake libtool bison flex gettext     
sudo apt-get install patch subversion texinfo wget git-core
sudo apt-get install libncurses5 libncurses5-dev
sudo apt-get install zlib1g-dev liblzo2-2 liblzo2-dev
sudo apt-get install libacl1 libacl1-dev
sudo apt-get install uuid-dev
sudo apt-get install ckermit
sudo apt-get install tftpd xinetd
sudo apt-get install lrzsz
sudo apt-get install expect
```

## google gtest 
Référence: (https://www.eriksmistad.no/getting-started-with-google-test-on-ubuntu/)

```
sudo apt-get install libgtest-dev
```

```
sudo apt-get install cmake # install cmake
cd /usr/src/gtest
sudo cmake CMakeLists.txt
sudo make
 
# copy or symlink libgtest.a and libgtest_main.a to your /usr/lib folder
sudo cp *.a /usr/lib
```

## Autres
```
$ sudo apt-get install nemo
```

* TODO Installer les packages doxygen et graphviz pour permettre la génération de la documentation.

## Java
* Version Java - jre
[https://computingforgeeks.com/install-oracle-java-openjdk-14-on-ubuntu-debian-linux/]

```sh
$ sudo apt-get install default-jre

```
## Eclipse - le problème de 4k

* Utiliser la version de 2018-09 [Eclipse IDE for C/C++ Developers (2018-09 (4.9.0))](http://www.eclipse.org/downloads/packages/)
version qui permet d'utiliser les icones dans Eclipse en taille non zoomée en résolution > 3k

* Utiliser la dernière version avec la commande suivante (sans toucher au eclipse.ini) ou créer un raccourci:
```
GDK_DPI_SCALE=0.5 GDK_SCALE=2 /home/pmx/APROGRAMS/eclipse-cpp-2022-12-R-linux-gtk-x86_64/eclipse
```

# Les plugins Eclipse
 * Sloeber pour Arduino

L'objectif est ici d'avoir un environnement complet pour tout le robot, que ce soit le code C++ sous une carte linux, mbed ou meme sur Arduino ou une Teensy.
En essayant d'installer le tout avec les dernières versions, Eclipse 2022-12 et Sloeber V4.4.1 pour Arduino, il a fallu insister un peu.
Voici la démarche utilisée et il faut redemarrer  presque à chaque fois:


TODO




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




## Qt
 * Installation web Qt6.4

Install it with [online installer](https://www.qt.io/download-qt-installer).
Once downloaded, 
```
chmod +x qt-unified-linux-<arch>-<version>-online.run then ./qt-unified-linux-<arch>-<version>-online.run
```

 * Installation Qt5
```
sudo apt install -y qtcreator qtbase5-dev qt5-qmake cmake mercurial
sudo apt-get install qt5-doc qtbase5-examples qtbase5-doc-html
sudo apt install libqwt-qt5-dev qtdeclarative5-dev qtquickcontrols2-5-dev  libqt5websockets5-dev
sudo apt-get install binutils-dev
sudo apt-get install libqt5svg5-dev qtdeclarative5-dev qtmultimedia5-dev libqt5multimedia5-plugins
sudo apt install libqt5serialport5-dev 
sudo apt-get install libqt5x11extras5-dev
```

* Créer un projet 

(https://vitux.com/compiling-your-first-qt-program-in-ubuntu/)

## Cocos2d-x

### Installation sous linux Ubuntu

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

### Intégration au code PMX en C++ / configuration dans Eclipse C++

 * (http://www.cocos2d-x.org/wiki/How_to_Start_A_New_Cocos2D-X_Game)[Création de la structure SimuCocos] à la racine de PMX
```
cocos new SimuCocos -p pmx.SimuCocos -l cpp -d ~/git/PMX
```

 * Création du projet Eclipse dans le répertoire SimuCocos/proj.linux avec "Makefile Project with Existing Code"
```
Choose "Makefile Project with existing code"
Existing code location :/home/pmx/git/PMX/SimuCocos/proj.linux
Toolchain : Cross GCC
```

 * C++ Build configuration
```
Buid command : cocos compile -s ${workspace_loc:/SimuCocos}/linux-build -p linux
Build directory : ${workspace_loc:/SimuCocos}/linux-build
```

 * Environment configuration : Ajouter le PATH de la bibliothèque Cocos: 
```
PATH : /install/cocos2d-x-3.13.1/tools/cocos2d-console/bin/:...
```

 * C/C++ General configuration / Paths and Symbols

  ** Add following includes:
```
${ProjDirPath}/../cocos2d
${ProjDirPath}/../cocos2d/cocos/2d
${ProjDirPath}/../cocos2d/cocos
${ProjDirPath}/../cocos2d/cocos/physics
${ProjDirPath}/../cocos2d/cocos/base
${ProjDirPath}/../cocos2d/cocos/math/kazmath
${ProjDirPath}/../cocos2d/cocos/ui
${ProjDirPath}/../cocos2d/cocos/network
${ProjDirPath}/../cocos2d/cocos/audio/include
${ProjDirPath}/../cocos2d/cocos/editor-support
${ProjDirPath}/../cocos2d/extensions
${ProjDirPath}/../cocos2d/external
${ProjDirPath}/../cocos2d/external/chipmunk/include/chipmunk
```

   ** Add following Symbols (permet d'importer les includes pour linux):
```
Symbol     |      Value
LINUX      |      1
```

   ** Add following source location:
```
/project
/project/Classes
/project/cocos2d
```

   ** Résoudre les problèmes d'indexation dans Eclipse lié à C++11

At this point you should be able to rebuild your project and get it to run. But CDT still may show errors for C++11 includes. Here's how you can resolve that:

Right click your project and click Properties
Under C/C++ General click "Preprocessor Include Paths, Macros"
Select the Providers tab
There should be an item in the list that says something like "GCC Built in Compiler Settings". Select this entry.
Uncheck the "Use global provider..." option
Under the list there's an box that says "Command to get compiler specs." Append "-std=c++0x" or c++11 to this.
Move the "GCC Built in Compiler Settings" provider at the top of the list using the 'Move Up' button on the right.
Click Apply and then OK.
Back in your Eclipse workspace, select the Project Menu, C/C++ Index, and click "Re-resolve unresolved includes."

 * Run / Run Configurations
```
Project: SimuCocos
C/C++ Application: ${workspace_loc:/SimuCocos}/../linux-build/bin/SimuLauncherCocos
Arguments: Use default
```

 * Création des liens symboliques 
Dans le répertoire Classes, il faut amener les répertoires virtuels suivant pour la simulation
```
ln -sfn ../../src/Thread Thread
ln -sfn ../../src/Log Log
ln -sfn ../../src/Common Common
ln -sfn ../../src/Driver.SIMUCOCOS Driver.SIMUCOCOS
ln -sfn ../../src/Bot-APF9328 Bot-APF9328
ln -sfn ../../src/Bot-LegoEV3 Bot-LegoEV3
```

 * Créer le fichier LoggerInitialize.cpp dans le répertoire Classes

```
#include "Log/Appender/ConsoleAppender.hpp"
#include "Log/Level.hpp"
#include "Log/LoggerFactory.hpp"

void logs::LoggerFactory::initialize()
{
	add("console", new ConsoleAppender());
	add(logs::Level::ERROR, "", "console");
	add(logs::Level::DEBUG, "HelloWorld", "console");
}
```

 * Modifier le fichier CMakeLists.txt  et remplacer GAME_SRC et GAME_HEADERS par:
```
#set(GAME_SRC
#  Classes/AppDelegate.cpp
#  Classes/HelloWorldScene.cpp
#  ${PLATFORM_SPECIFIC_SRC}
#)

#set(GAME_HEADERS
#  Classes/AppDelegate.h
#  Classes/HelloWorldScene.h
#  ${PLATFORM_SPECIFIC_HEADERS}
#)

file(GLOB_RECURSE GAME_SRC 
	Classes/*.cpp
	Classes/Log/*.cpp
	Classes/Thread/*.cpp
	Classes/Common/*.cpp
	Classes/Driver.SIMUCOCOS/*.cpp
	Classes/Bot-LegoEV3/*.cpp
	Classes/Bot-APF9328/*.cpp
	${PLATFORM_SPECIFIC_SRC}
)
file(GLOB_RECURSE GAME_HEADERS 
	Classes/*.h 
	Classes/*.hpp
	Classes/Log/*.hpp
	Classes/Thread/*.hpp
	Classes/Common/*.hpp
	Classes/Driver.SIMUCOCOS/*.hpp
	Classes/Bot-LegoEV3/*.hpp
	Classes/Bot-APF9328/*.hpp
	${PLATFORM_SPECIFIC_HEADERS}
)
```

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
* installation version 2.0.9
Aller dans le rep SDL2 2.0.9
```
./configure
make all
sudo make install
```
# installation de sublime-text

 * (https://www.how2shout.com/linux/2-ways-to-install-sublime-text-3-on-ubuntu-22-04-20-04/)

#1. Check updates and install sublime-text via your system package manager: or by running commands:
```
sudo apt update && sudo apt upgrade

#3. Add a GPG key: Linux system requires a GPG key that helps it to authenticate the packages we are about to install using the package repository of Sublime.

wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/sublimehq-archive.gpg

#4. Add Sublime Text editor repositoy : Well, the packages to install Sublime Text editor are not available through the system repository of Ubuntu using the APT package manager. Hence, we have to add the one officially provided by the developers of Sublime. Here are the commands to follow.

echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
sudo apt update -y
sudo apt-get install sublime-text
```

#Installation de minicom
```
sudo apt install minicom
```

# Rappel - Les chemins à utiliser sur notre instance

## Emplacement sur la VM hôte
* compilation SDL2

        /install/SDL2-2.0.9

* sources et compilation armadeus (attention 10 Go d'espace libre sont nécessaires)

        /install/armadeus-7.0/

* fichiers compilés pouvant être uploadé dans la carte Armadeus

        /home/pmx/tftpboot/

## Sur la carte linux Armadeus embarquée:
* emplacement SDcard où se situe le programme PMX.

        /pmx


***


Vous pouvez maintenant accéder aux informations plus spécifiques:
* [Configuration pour Armadeus](Board-Armadeus-OPOS6UL)
* [Configuration pour Arduino](DevEnv-Arduino-Configuration)
* [Configuration pour Lego EV3](DevEnv-EV3-Configuration)
* [Configuration pour Lego NXT](DevEnv-NXT-Configuration)
