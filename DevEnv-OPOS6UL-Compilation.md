
# Ubuntu/Debian installation prerequisites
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

Dernier Snapshot GIT (6.1git)
```
$ cd /install
$ git clone git://git.code.sf.net/p/armadeus/code opos6ul-git
$ cd opos6ul-git
$ git checkout buildroot-update

$ make opos6ul_defconfig

```


# Notre configuration PMX
## Add the Wifi
http://www.armadeus.org/wiki/index.php?title=Wireless_Tools

```
Package Selection for the target  --->
    [*] Networking  --->
        [*]   wireless tools
```


