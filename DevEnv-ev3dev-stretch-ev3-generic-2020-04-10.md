# 1. EV3DEV Installation

  * Download the ev3dev image file : [/ev3dev-stretch-2020-04-10](https://github.com/ev3dev/ev3dev/releases/download/ev3dev-stretch-2020-04-10/ev3dev-stretch-ev3-generic-2020-04-10.zip)


  * Copy ev3dev image on the SDcard

   * For linux: http://www.ev3dev.org/docs/tutorials/writing-sd-card-image-ubuntu-disk-image-writer
   * For Windows : http://www.ev3dev.org/docs/tutorials/writing-sd-card-image-win32diskimager

  * Then Boot ev3dev

# 2. Update system and last kernel

 * Upgrading Ev3dev (https://www.ev3dev.org/docs/tutorials/upgrading-ev3dev/)

```
sudo apt update
sudo apt upgrade
sudo apt install linux-image-ev3dev-ev3

**linux-image-ev3dev-ev3 is already the newest version (54.3).**
```

# 3. USB Connection
  * For Windows : http://www.ev3dev.org/docs/tutorials/setting-up-ethernet-over-usb-on-windows

  * For linux : http://www.ev3dev.org/docs/tutorials/setting-up-ethernet-over-usb-on-linux-networkmanager


# 4. Network Config

```
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null
```

# 5. USB Connection (Windows or linux) - Connect to the EV3 using ssh

 * [connecting-to-the-internet-via-usb](http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-usb/)
 * user : robot / passw: maker
```
user@host:~$ ssh robot@10.42.0.71
```

# 6. F2FS

 * install tools
```
sudo apt-get install f2fs-tools
```

* list system check
```
sudo lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL
```

# Debug

```
sudo apt-get install gdb

sudo apt-get install make build-essential
```

```
wget https://sourceware.org/pub/valgrind/valgrind-3.16.1.tar.bz2

tar xvf valgrind-3.16.1.tar.bz2
cd valgrind-3.16.1
./configure --prefix=$HOME/valgrind
make
make install
```

append 2 lines in ~/.bashrc:
```
export PATH=$PATH:$HOME/valgrind/bin

export VALGRIND_LIB="$HOME/valgrind/lib/valgrind"
```