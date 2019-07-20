# Intro et objectifs

L'objectif est de simuler sur la table de jeu le programme exact de chaque robot afin d'analyser son comportement et d'utiliser une librairie graphique afin de visualiser ce qui se passe et d'interagir avec les robots (simulation de presence de l'adversaire).

# Le choix de la lib :  [Cocos2d-x](https://cocos2d-x.org/cocos2dx)

Nous avons choisi cocos2D-x.
Cocos2d-x is an open-source game framework written in C++, with a thin platform dependent layer. It is widely used to build games, apps and other cross platform GUI based interactive programs.

Cette librairie à plusieurs avantages:
 * Cross Platform
 * Open Source
 * Lightweight & Fast Running, Completely written in C++
 * Simple & Easy to Learn APIs

# Installation sous linux

[Follow the installation guide](https://docs.cocos2d-x.org/cocos2d-x/en/installation/Linux.html)

## Ubuntu 14.02 prerequires

[libglfw3 libglfw3-dev issue](https://github.com/filipwasil/fillwave/issues/58)

```
echo "deb http://ppa.launchpad.net/keithw/glfw3/ubuntu trusty main" | sudo tee -a /etc/apt/sources.list.d/fillwave_ext.list
            echo "deb-src http://ppa.launchpad.net/keithw/glfw3/ubuntu trusty main" | sudo tee -a /etc/apt/sources.list.d/fillwave_ext.list
```
```
sudo apt-get install g++ libgdk-pixbuf2.0-dev python-pip cmake libx11-dev libxmu-dev libglu1-mesa-dev libgl2ps-dev libxi-dev libzip-dev libpng-dev libcurl4-gnutls-dev libfontconfig1-dev libsqlite3-dev libglew-dev libssl-dev libgtk-3-dev  xorg-dev
sudo apt-get install libglfw3 libglfw3-dev mesa-common-dev libglu1-mesa-dev libgl1-mesa-dev
sudo apt install libglew-dev
```
Warning: 
[https://github.com/cocos2d/cocos2d-x/issues/17150](https://github.com/cocos2d/cocos2d-x/issues/17150)

## installation cocos 

* Change permissions
```
find ./ -name "*.sh" -exec chmod +x {} \;
find ./ -name "*.py" -exec chmod +x {} \;
```

* Install dependencies
```
cd cocos2d-x-root # where your cocos2d-x directory is located.
./setup.py
./download-deps.py
./build/install-deps-linux.sh
```

* Run cmake to generate makefile
```
cd build
mkdir linux-build
cd linux-build
cmake ../..
```

* When cmake finishes, many files & folders will be generated in coocs2dx_root/build/linux-build

* Run make to compile:
```
make -j 4
```

 * or run with cocos (include cmake) : to be added in Eclipse external build command
```
/install/cocos2d-x-3.17.2/tools/cocos2d-console/bin/cocos compile -s /home/pmx/git/PMX/SimuCocos3 -p linux
```

## Fixes for cocos2d-x.3.17.2

 * libglfw3  issue

[https://github.com/cocos2d/cocos2d-x/issues/17150](https://github.com/cocos2d/cocos2d-x/issues/17150)

```
sudo apt-get purge libglfw3 libglfw3-dev
```

 * cocos2d-x compile broken on Ubuntu 17、18 : freetype2

[https://github.com/cocos2d/cocos2d-x/issues/19246](https://github.com/cocos2d/cocos2d-x/issues/19246)


**step1:**
Compile the freetype library by yourself from: https://github.com/cocos2d/cocos2d-x-3rd-party-libs-src

```
./build.sh -p=linux --libs=freetype --arch=x86_64 --mode=release

```
Output file: cocos2d-x-3rd-party-libs-src/build/linux/freetype/prebuilt/x86_64/libfreetype.a

**step2:**
Create or use an existing project and replace the file libfreetype.a with the output file of step1. Now link again and it works in my case.

File to replace: _YourProject_/cocos2d/external/freetype2/prebuilt/linux/64-bit/libfreetype.a

The file in repo 'https://github.com/cocos2d/cocos2d-x-3rd-party-libs-bin' must be replaced with a correct binary.


* libfmod issue

[https://discuss.cocos2d-x.org/t/error-while-building-for-linux-libfmod-so-6/26553/14](https://discuss.cocos2d-x.org/t/error-while-building-for-linux-libfmod-so-6/26553/14)

[https://github.com/cocos2d/cocos2d-x/issues/18882](https://github.com/cocos2d/cocos2d-x/issues/18882)

**copy**
```
sudo cp <COCOS FOLDER LOCATION>/external/linux-specific/fmod/prebuilt/64-bit/libfmod.so /usr/local/lib/
sudo cp <COCOS FOLDER LOCATION>/external/linux-specific/fmod/prebuilt/64-bit/libfmodL.so /usr/local/lib/
```

**create symbolic link in /usr/local/lib/** in cocos2d/external/linux-specific/fmod/prebuilt/64-bit/ and don't do symlink for libfmodL.so

```
ln -sf libfmod.so libfmod.so.6
```

**run**
./install-deps-linux again


* Run cpp-tests
```
cd cocos2dx_root/build/linux-build/bin/Debug/cpp-tests/
./cpp-tests
```


