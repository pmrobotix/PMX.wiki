# Asservissement

Le principe de l'asservissement est un système bouclé, c'est à dire qu'à chaque itération nous avons besoin d'un feedback sur certaines grandeurs. Dans notre cas, il s'agit de la variation de la distance, et la variation du cap, qui nous permettent de contrôler avec précision les déplacements linéaires et angulaires du robot.

[Voir les explications dans notre article **Asservissement et pilotage de robot autonome** ici](https://www.pm-robotix.eu/2022/02/02/asservissement-et-pilotage-de-robot-autonome/)

Nous utilisons un asservissement polaire, via une carte dédiée connectée au codeurs et à la carte de puissance moteur MD25, elle s'occupe de faire tous les calculs.

L'asservissement est composée de plusieurs parties :

 * l'[Odométrie ](http://esialrobotik.fr/wiki/doku.php?id=asservissement_mbed#odometrie), qui mesure les déplacements du robot,
 * le [CommandManager](http://esialrobotik.fr/wiki/doku.php?id=asservissement_mbed#commandmanager), qui gère une file d'ordre de déplacement,
 * le [ConsignController](http://esialrobotik.fr/wiki/doku.php?id=asservissement_mbed#consigncontroller), qui gère l'exécution de la commande courante,
 * le [MotorController](http://esialrobotik.fr/wiki/doku.php?id=asservissement_mbed#motorcontroller), qui donne des ordres aux moteurs,
 * le [Régulateur](http://esialrobotik.fr/wiki/doku.php?id=asservissement_mbed#regulateur) qui calcule la consigne des moteurs en fonction de la consigne filtrée à atteindre et de l'erreur filtrée,
 * le [filtre QuadRampDérivée](http://esialrobotik.fr/wiki/doku.php?id=asservissement_mbed#quadrampderivee), qui traduit la consigne à exécuter en fonction de différs paramètres,
 * le [filtre PID](http://esialrobotik.fr/wiki/doku.php?id=asservissement_mbed#pid), qui traduit l'erreur entre la position réelle et la position cible en fonction des paramètres d'asservissement

On pourrait se poser une question simple : « Et si on prenait 2 moteurs identiques, et qu'on les alimentait avec la même puissance, cela devrait permettre d'avancer tout droit, non ? »

La réponse est oui, mais uniquement dans le pays des Bisounours ! En réalité, les cartes de puissance n'envoient jamais exactement la même puissance aux moteurs, et même si cela était le cas, les moto-réducteurs n'opposeraient pas les mêmes frottements, les surfaces pourraient être différentes sous chaque roue…


## Les calculs

[Voir les explications dans notre article **Asservissement et architecture pour notre robot autonome** ici](https://www.pm-robotix.eu/2022/12/07/asservissement-et-architecture-pour-notre-robot-autonome/)

(et la 2ème partie **Instancier et régler l’asservissement de son robot autonome**](https://www.pm-robotix.eu/2022/01/19/ameliorer-vos-regulateurs-pid/)

[Voir les explications dans notre article **Améliorer vos régulateurs PID** ici](https://www.pm-robotix.eu/2022/01/19/ameliorer-vos-regulateurs-pid/)


Références:

 * [Aversive](https://wiki.droids-corp.org/articles/a/v/e/Aversive.html)
 * [QuadRamp](https://wiki.droids-corp.org/articles/a/v/e/Aversive/Modules/Control_system/Filters/Quadramp_derivate.html)
 * [PID improvements](http://brettbeauregard.com/blog/2011/04/improving-the-beginners-pid-introduction/)
 * [FIR filter-based online jerk-constrained trajectory
generation](https://hal.archives-ouvertes.fr/hal-01575057/document)

## Collaboration avec EsialRobotik

 * [Wiki ESIAL Robotik](http://esialrobotik.fr/wiki/doku.php)
 * [Définition de l'asservissement utilisé](http://esialrobotik.fr/wiki/doku.php?id=asservissement_mbed)
 * [Réglage de l'asservissement](http://esialrobotik.fr/wiki/doku.php?id=reglagle_de_l_asserv)

