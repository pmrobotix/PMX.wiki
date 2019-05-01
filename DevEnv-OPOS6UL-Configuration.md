
# RT_PREEMPT / Xenomai

```
$ make opos6ul-preempt-rt_defconfig
```

[http://www.armadeus.org/wiki/index.php?title=Preempt-rt](http://www.armadeus.org/wiki/index.php?title=Preempt-rt)

NB : [http://www.armadeus.org/wiki/index.php?title=Xenomai](http://www.armadeus.org/wiki/index.php?title=Xenomai)


# Network eth0
```
ifconfig eth0 up
udhcpc 
```

# Network wifi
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

## config Wifi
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
wpa_supplicant -Dwext -i wlan0 -c /etc/wpa_supplicant.conf -B
dhclient wlan0
ifconfig
```

# extend emmc
http://www.armadeus.org/wiki/index.php?title=EMMC_OPOS6UL

By default, when flashed from U-Boot, rootfs and boot are only occupying the size of the .ext4 images used during flashing. If you want to increase the rootfs/boot size to all available free space then, after Linux has booted, use the following commands:
```
# resize2fs /dev/mmcblk0p2        # for Rootfs
```


# set CPU
http://www.armadeus.org/wiki/index.php?title=Linux_Dynamic_Frequency_Scaling

```
CPU Power Management  --->
    [*] CPU Frequency scaling
    [*]   Enable CPUfreq debugging
    <*>   CPU frequency translation statistics
    [ ]     CPU frequency translation statistics details
          Default CPUFreq governor (performance)  --->
    -*-   'performance' governor
    <*>   'powersave' governor
    <*>   'userspace' governor for userspace frequency scaling
    <*>   'ondemand' cpufreq policy governor
    <*>   'conservative' cpufreq governor
    <*>   CPUfreq driver for i.MX CPUs  or  <*> i.MX27 frequency driver
```


# eMMC
http://www.armadeus.org/wiki/index.php?title=EMMC_OPOS6UL

 * By default, when flashed from U-Boot, rootfs and boot are only occupying the size of the .ext4 images used during flashing. If you want to increase the rootfs/boot size to all available free space then, after Linux has booted, use the following commands:
```
# resize2fs /dev/mmcblk0p2        # for Rootfs
```

# Start PMX Config

```
 ln  /root/S90opos6ulstart.sh  /etc/init.d/S90opos6ulstart
```

Revenir sur la [Compilation](DevEnv-OPOS6UL-Compilation)