
# Rappel - Les chemins à utiliser
## Sur la VM hôte
* emplacement de compilation (attention 10 Go d'espace libre sont nécessaires)
`/install/armadeus-git/`
* emplacement des fichiers compilés pouvant être uploadé dans la carte Armadeus
`/home/pmx/tftpboot/` 

## Sur la carte linux Armadeus embarquée:
* emplacement SDcard où se situe le programme PMX.
`/pmx` 

# Installation des packages
## Virtualbox tools
* install g++

`sudo apt-get install g++ automake`

* mount the media and execute

`sudo ./VBoxLinuxAdditions.run`

## Autres
* Installer les packages doxygen et graphviz pour permettre la génération de la documentation.
* Installer Nautilus

# Créer un montage additionnel dans la VM
## Ajout d'un disque dur dans virtualbox

`sudo fdisk /dev/sdb`

* then type o press enter # creates a new table
* then type n press enter # creates a new partition
* then type p press enter # makes a primary partition.
* then type 1 press enter # creates it as the 1st partition
* finally type w #this will right any changes to disk.

`sudo mkfs.ext4 /dev/sdb1`

`sudo mkdir /install`

`sudo chmod 777 /install`

* accès à la partition de compilation armadeus (ancienne VM):

`sudo mount -t ext4 /dev/sdb1 /install`

* Then edit /etc/fstab

`#device        mountpoint             fstype    options  dump   fsck`

`/dev/sdb1    /install    ext4    defaults    0    1`