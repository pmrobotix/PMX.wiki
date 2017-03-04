# Pour compiler le noyau linux
[DevEnv-Armadeus-Compilation](DevEnv-Armadeus-Compilation)

# Se connecter 
## par le port série
 * utiliser kermit
 * (http://www.armadeus.com/wiki/index.php?title=Kermit)

## par tftp (connexion de l'APF9328 vers la VM linux)
 * (http://www.armadeus.com/wiki/index.php?title=Communicate_with_your_board_from_a_Linux_Host_(Basics)#TFTP_server)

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

# lien symbolique
```
$ ln -s /pmx/S60apf9328start.sh  /etc/init.d/S60apf9328start
```

# Mise à jour de la date et heure (APF9328)
```
# date -s MMDDhhmm[[YY]YY][.ss] 
# date -s 011723542010(Sun Jan 17 23:54:00 CET 2010)
```

#Led configuration

```
paths[0]->openIoctl('A', 4);
paths[1]->openIoctl('A', 5);
paths[2]->openIoctl('A', 6);
paths[3]->openIoctl('A', 9);
paths[4]->openIoctl('A', 8);
paths[5]->openIoctl('A', 7);
paths[6]->openIoctl('A', 10);
paths[7]->openIoctl('A', 11);
```
