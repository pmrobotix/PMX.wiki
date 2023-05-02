
# add a password
```
passwd
```

# Network eth0
```
echo set eth0 network
ifconfig eth0 up
udhcpc -n 
```


# [eMMC](http://www.armadeus.org/wiki/index.php?title=EMMC_OPOS6UL)


 * By default, when flashed from U-Boot, rootfs and boot are only occupying the size of the .ext4 images used during flashing. If you want to increase the rootfs/boot size to all available free space then, after Linux has booted, use the following commands:
```
# resize2fs /dev/mmcblk0p2        # for Rootfs
```

# data partition en f2fs 

* [https://www.funtoo.org/F2FS_Install_Guide](https://www.funtoo.org/F2FS_Install_Guide)
* commenter la ligne dans /etc/fstab
```
#/dev/mmcblk0p3 /home           ext4    defaults        0       0
```
* formater /dev/mmcblk0p3 en f2fs
```
mkfs.f2fs /dev/mmcblk0p3
```
* Monter manuellement la partition
```
mkdir /root/pmx
mount -t f2fs /dev/mmcblk0p3 /root/pmx
```
* Ajouter la ligne suivante
```
/dev/mmcblk0p3   /root/pmx   f2fs    rw,acl,active_logs=6,background_gc=on,user_xattr           0 1
```

# ou data partition en ext4
```
$ mkdir /media/data/
$ mount  /dev/mmcblk0p3 /media/data/
```

# Start PMX Config

* Copier le fichier d'init pmx
```
scp git/PMX/sh/S90opos6ulstart.sh   root@192.168.3.104:/root/.
```
* Créer un lien virtuel pour chaque demarrage
```
ln -s /root/S90opos6ulstart.sh /etc/init.d/.
```
* Lancer l'executable du robot
```
cd /root/pmx
/root/pmx/Bot_ArmadeusOPOS6UL_ARM m
#Avec log
#/root/pmx/Bot_ArmadeusOPOS6UL_ARM m > log.txt &
```

# Network Wifi 5Ghz
* editer le fichier /etc/wpa_supplicant.conf
```
network={
        ssid="votre-ssid"       
        psk="votre-mot-de-passe"
}
```

* les commandes au démarrage
```
echo activate rtl8812au WIFI module
modprobe rtl8812au
echo set WIFI conf
iwconfig
ifconfig wlan0 up
#lister les reseaux disponible
#iwlist wlan0 s 
wpa_supplicant -Dwext -i wlan0 -c /etc/wpa_supplicant.conf -B
#pour eviter une connexion à internet.. les DNS sont ajoutés après l'activation du wifi...
echo "nameserver 127.0.0.1" > /etc/resolv.conf
#dhcp
#dhclient wlan0
#wifi 5g PMX                
ifconfig wlan0 192.168.3.104 netmask 255.255.255.0 up
echo ifconfig
ifconfig
```

# [Use i2c](http://www.armadeus.org/wiki/index.php?title=I2C#Detect)
```
echo check I2c address
#I2C UART4
i2cdetect -y -a 0
#I2C UART5
i2cdetect -y -a 1

i2cdetect -y -a 2

i2cdetect -y -a 3
```

# [Use SPI](http://www.armadeus.org/wiki/index.php?title=SPI)
```
modprobe spidev
ls /dev/spidev*
```

# [Use ADC](http://www.armadeus.org/wiki/index.php?title=I.MX6UL_internal_ADC)

```
cat /sys/bus/iio/devices/iio:device0/in_voltage1_raw
cat /sys/bus/iio/devices/iio:device0/in_voltage2_raw
cat /sys/bus/iio/devices/iio:device0/in_voltage3_raw
cat /sys/bus/iio/devices/iio:device0/in_voltage4_raw
```

# [Use GPIO](http://www.armadeus.org/wiki/index.php?title=GPIOlib)

* APF51, APF6, OPOS6UL and OPOS6UL_SP: ((Bank number - 1) x 32) + pin number

Example : GPIO1_2 = (0 x 32) + 2 = 2

* Play with GPIO
```
export LED=129
echo $LED > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio$LED/direction
echo 0 > /sys/class/gpio/gpio$LED/value
echo 1 > /sys/class/gpio/gpio$LED/value
cat /sys/class/gpio/gpio$LED/value
```

# [Use Serial](http://www.armadeus.org/wiki/index.php?title=Serial_ports_usage_on_Linux)

# Change info processor to performance
```
echo performance > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_cur_freq
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

# Network wifi 2.4 GHz (deprecated / n'est plus utilisé en 2020)
http://www.armadeus.org/wiki/index.php?title=OPOS6UL#Workaround
http://www.armadeus.org/wiki/index.php?title=WiFi
http://www.armadeus.org/wiki/index.php?title=WPA_supplicant

## Workaround

When you get that kind of error at Wi-Fi initialisation:
```
brcmfmac: brcmf_sdio_htclk: HT Avail timeout (1000000): clkctl 0x50
You can try to unload/reload the driver:
```

```
# modprobe -r brcmfmac
# modprobe brcmfmac
[ 1881.792273] brcmfmac: brcmf_c_preinit_dcmds: Firmware version = wl0: Aug 29 2016 20:48:16 version 7.45.41.26 (r640327) FWID 01-4527cfab
[ 1881.850588] brcmfmac: brcmf_cfg80211_reg_notifier: not a ISO3166 code (0x30 0x30)
```

## Configuration Wifi 2.4Ghz intégrée à la carte OPOS6UL
* Wi-Fi adapter is ready 
```
iwconfig
iwlist wlan0 s 
```

* wpa_supplicant config with /etc/wpa_supplicant.conf

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=wheel
update_config=1
network={
	ssid="''SSID''"
	scan_ssid=1  # only if ssid is hidden
	proto=WPA
	key_mgmt=WPA-PSK
	pairwise=TKIP
	psk="''PASSPHRASE''"
}
```
Then,
```
ifconfig wlan0 up
#wpa_supplicant -Dwext -i wlan0 -c /etc/wpa_supplicant.conf -B
wpa_supplicant -i wlan0 -c /etc/wpa_supplicant.conf -B
dhclient wlan0
ifconfig
```

Revenir sur le [pinouts PMX](Board-Armadeus-OPOS6UL)

Revenir sur la [Compilation](DevEnv-OPOS6UL-Compilation)

Revenir sur le [flash du kernel](DevEnv-OPOS6UL-BIOS)