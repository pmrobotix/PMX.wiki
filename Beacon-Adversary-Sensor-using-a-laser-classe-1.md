# Balise laser de détection de l'adversaire

Alors voilà, l'objectif est de créer une balise simple, nan vraiment simple, et fiable afin de détecter l'adversaire autour de notre robot, donc de 30 cm à environ 2 mètres, en terme de distance et d'angle.
L'objectif serait d'avoir une précision de 5 cm maximum.

# L'idée

Prenons un module laser (classe 1 bien-sûr) et une balise catadioptre. Dès que le laser passe devant le catadioptre, il indique que le signal est bien réfléchi.
 * Si l'on fait tourner le laser sur 360°, il peut donc détecter le ou les catadioptres qui se trouveraient tout autour, en supposant que l'on arrive a obtenir le départ du tour, bref un compte tour, on pourrait calculer l'angle.
 * Deuxièmement, on obtient également une largeur d'impulsion pour chaque catadioptre détecté. En supposant que l'on connait la vitesse de rotation, on pourrait en déduire à quelle distance se trouve le catadioptre.
 * Etant donné que le but est de détecter un autre robot avec une balise, celle-ci ne peut donc pas être un simple catadioptre plat, même à l'aide de micro-cube. Il nous faut trouver une matière réfléchissante en micro-cube, mais flexible pour pouvoir se coller sur un cylindre.

# Le matériel

* Laser

Nous avons choisi le [laser IFM OJ5114](http://www.ifm.com/products/fr/ds/OJ5114.htm) qui est de classe 1.

* Moteur DC

La première version était faite avec un gros moteur, qu'il faut maintenant miniaturiser. Pour cela, nous allons opter pour un moteur de CD/DVDROM. Et oui, nous en avons un stock complet. Ils sont petits, sous 5V, et la vitesse max devrait largement nous suffir pour faire tourner un miroir.

[CL-RF300FA DC Motor](http://www.chinaseniorsupplier.com/Machinery/Motors/60002406058/rf_300ea_1d390_rf300ea_1d390_motor_rf_300ea_8z485_dvd.html)

* Compte tour /optocoupleur fourche
Nous allons utiliser un optocoupleur fourche, en le récupérant dans les vieilles imprimantes et scanner. Un ergo avec le bout de miroir (aussi récupérer dans un vieux scanner) permettra la detection dans la fourche de l'optocoupleur.

[Exemple Optocoupleur en fourche](http://www.mon-club-elec.fr/pmwiki_mon_club_elec/pmwiki.php?n=MAIN.ArduinoInitiationEntreesOnOffOptoFourcheCompteTourTerminal)

[Calcul des résistances](http://www.mon-club-elec.fr/pmwiki_mon_club_elec/pmwiki.php?n=MAIN.MaterielCapteurIRoptofourcheLTH301-07)

* Arduino
Nous avons fait les premiers tests avec une arduino Mega, nous allons pour cette 2ème version utilisé une [Arduino pro micro 5v](http://www.zem.fr/deekrobot-arduino-pro-micro-atmega32u4-clone/)



