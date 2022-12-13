# Sommaire

1. [L'électronique utilisée dans nos robots](#l%C3%A9lectronique-utilis%C3%A9e-dans-nos-robots)

1. a. [Les cartes et technologies](#les-cartes-et-technologies)
1. b. [Les cartes shield et autres composants](#les-cartes-shield-et-autres-composants)
1. c. [La détection adverse et les capteurs](#la-détection-adverse-et-les-capteurs)
1. d. [Les leds et les yeux](#les-leds-et-les-yeux)

1. [Environnement de développement](#Environnement de développement)
1. [Les techniques utilisées en robotique](#les-techniques-utilis%C3%A9es-en-robotique)
1. [Impression 3D](#impression-3d)


# L'électronique utilisée dans nos robots
## Les cartes et technologies
* une carte [Armadeus OPOS6UL](Board-Armadeus-OPOS6UL)
* Des kits [LEGO Mindstorm EV3 et NXT](Board-Lego-Mindstorm-EV3-NXT)
* Des cartes [Arduino](Board-Arduino)

[anciennement]
* Une carte [Armadeus APF9328](Board-Armadeus-APF9328-(Deprecated))

## Les cartes shield et autres composants
* La carte Shield pour [Armadeus OPOS6UL](Board-Armadeus-OPOS6UL) (faite maison)
* Motorisation et base roulante via des cartes MBED et MD25 et codeurs 1024
* Les servomoteurs (standards, Robotis AX-12, etc.)
* Les cartes électroniques achetées (GPIO, etc.)
* Les batteries (Plomb, Lipo, etc.)

[anciennement]
* La carte Shield pour Armadeus9328 (faite maison)

## Les leds et les yeux
* [Rainbowduino + Matrix led 8x8](http://wiki.seeedstudio.com/Rainbowduino_v3.0/)

## La détection adverse et les capteurs

[Article par Digikey.fr - Principes fondamentaux de la mesure de distance](https://www.digikey.fr/fr/articles/techzone/2018/nov/fundamentals-distance-measurement-gesture-recognition-tof-sensors) 

* [Le système de détection de l'adversaire par balise laser classe 1](Beacon-Adversary-Sensor-using-a-laser-classe-1)
* les GP2D2 et GP2Y0E02B
* les ToF [vl53l0x](https://www.generationrobots.com/fr/402983-capteur-de-distance-tof-adafruit-vl53l0x-30-1000-mm.html)

# Environnement de développement
Description de l'installation de l'environnement de développement pour nos robots:
* [L'environnement de développement sur Ubuntu 18.04 (ancien)](Development-environment)
* [L'environnement de développement sur Ubuntu 22.04 (nouveau)](Development-environment-2023)
 * pour la carte linux [Armadeus OPOS6UL](Board-Armadeus-OPOS6UL), la [Compilation du noyau linux](DevEnv-OPOS6UL-Compilation) et la [Configuration](DevEnv-OPOS6UL-Configuration)
 * pour utiliser nos cartes [Arduino](DevEnv-Arduino-Configuration)
 * pour nos [LEGO Mindstorm EV3](Board-Lego-Mindstorm-EV3-NXT), la [Configuration EV3](DevEnv-EV3-Configuration) et la [Configuration NXT](DevEnv-NXT-Configuration)
 * [Utiliser Eclipse, avec plusieurs compilateurs et un seul programme C++ pour tous nos robots](DevEnv-Eclipse-fusion-Configuration)

[anciennement]
 * pour la carte linux [Armadeus APF9328](Board-Armadeus-APF9328-(Deprecated)), la [Compilation du noyau linux](DevEnv-APF9328-Compilation-(deprecated)) et la [Configuration](DevEnv-APF9328-Configuration-(deprecated))

# Les techniques utilisées en robotique
* [Asservissement](Dev-MotionSystem)
* [La simulation du robot](Simulation-du-robot)
* Le "Path Finding" ou comment trouver son chemin
* L'intelligence artificielle
* Le recalage en une seule mesure
* _ensuite il y en aura d'autres à venir..._

# Impression 3D
* [Retrouver toute les informations sur l'impression 3D avec nos imprimantes PrintrBot sur le projet dédié](/pmrobotix/PrintrBot/wiki).

