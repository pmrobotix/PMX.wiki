
# RT_PREEMPT / Xenomai

TODO

# Thread NTPL

TODO

# set CPU
http://www.armadeus.org/wiki/index.php?title=Linux_Dynamic_Frequency_Scaling

# Update i2c bus frequency

* Utiliser le device tree

* Les informations à modifier sont dans 
buildroot/output/build/linux-4.8.10/arch/arm/boot/dts/imx6ul-opos6uldev.dts

$ make linux

* Ensuite recopier buildroot/output/images/imx6ul-opos6uldev.dtb dans le rep /boot de la carte opos6ul

# eMMC
http://www.armadeus.org/wiki/index.php?title=EMMC_OPOS6UL

