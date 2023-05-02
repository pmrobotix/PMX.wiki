# How to update (from U-Boot) the Flash's partitions of your APF module storing the Linux, rootfs and U-Boot software images. 


 * Pour modifier les paramètres du bios : [Armadeus:Configure\_U-Boot](http://www.armadeus.com/wiki/index.php?title=Target_Software_Installation#Configure_U-Boot)


## use the network (CABLE RJ45 is mandatory)
```
BIOS> dhcp
```

## Configuration :

```
BIOS> 
setenv ipaddr 192.168.0.120
setenv netmask 255.255.255.0
setenv serverip 192.168.0.218
setenv gatewayip 192.168.0.253
setenv bootdelay 3
saveenv 
```

```
BIOS> 
setenv ipaddr 192.168.0.120
setenv netmask 255.255.255.0
setenv serverip 192.168.0.236
setenv gatewayip 192.168.0.253
setenv bootdelay 3
saveenv 
```

(Deprecated for APF9328
```
BIOS> 
setenv ipaddr 192.168.2.204
setenv netmask 255.255.255.0
setenv serverip 192.168.0.220
setenv gatewayip 192.168.2.253
setenv bootdelay 5
setenv bootcmd "run unlock_regs; run jffsboot"
saveenv 
```
)
## Installation et configuration tftp sur Ubuntu

[Installation et configuration tftp](http://www.armadeus.org/wiki/index.php?title=Communicate_with_your_board_from_a_Linux_Host_(Basics)#TFTP_server)

 * Editer /etc/default/tftpd-hpa
```
sudo nano /etc/default/tftpd-hpa
```
```
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/tftpboot"
TFTP_ADDRESS=":69"
TFTP_OPTIONS="--secure"
```

puis
```
sudo service xinetd restart
tftp localhost
```

## Update U-Boot

 * Update APF9328 u-boot : Installation du fichier '''apf9328-u-boot.bin''' [Armadeus:U-Boot\_installation](http://www.armadeus.com/wiki/index.php?title=Target_Software_Installation#Update_U-Boot)

```
BIOS> run update_uboot
```

## Update all

```
BIOS> run update_all
```

 * Update APF9328 kernel : Installation du fichier '''apf9328-linux.bin''', voir [Armadeus:Target\_Software\_Installation](http://www.armadeus.com/wiki/index.php?title=Target_Software_Installation)


## Update rootfs APF9328 #
 * Installation du fichier '''apf9328-rootfs.jffs2''' compilé avec le kernel [Armadeus:rootfs\_installation](http://www.armadeus.com/wiki/index.php?title=Target_Software_Installation#rootfs_installation)


Aller sur la [Configuration linux embarquée](DevEnv-OPOS6UL-Configuration)

Revenir sur la [Compilation du noyau linux](DevEnv-OPOS6UL-Compilation)

