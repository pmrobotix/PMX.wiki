# Pour compiler le noyau linux
[DevEnv-Armadeus-Compilation](DevEnv-Armadeus-Compilation)


# Configuration de la microSD (APF9328) 

  * Accès à la microSD (voir [Armadeus:MultiMediaCard](http://www.armadeus.com/wiki/index.php?title=MultiMediaCard))
```
# mkdir /pmx
# mount -t vfat /dev/mmcblk0p1 /pmx
```

  * montage automatique de la microSD, ajout dans le /etc/fstab :
```
/dev/mmcblk0p1  /pmx       vfat     defaults          0      0
```

# Mise à jour de la date et heure (APF9328)
```
# date -s MMDDhhmm[[YY]YY][.ss] 
# date -s 011723542010(Sun Jan 17 23:54:00 CET 2010)
```


