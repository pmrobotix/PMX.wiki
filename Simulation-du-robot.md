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

* Run cpp-tests
```
cd cocos2dx_root/build/linux-build/bin/Debug/cpp-tests/
./cpp-tests
```


