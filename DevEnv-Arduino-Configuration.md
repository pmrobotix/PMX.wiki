# Installation arduino IDE

[https://www.locoduino.org/spip.php?article15](https://www.locoduino.org/spip.php?article15)

# Eclipse plugins

* Eclipse.baeyens.it / io.sloeber "Product version"

[Dernière version stable](http://eclipse.baeyens.it/stable.php?OS=Linux)

[Version nightly](http://eclipse.baeyens.it/nightly.php)

[Comment installer la version speciale ArduinoEclipse V4 ](http://eclipse.baeyens.it/how_to.shtml#/d1)


* Eclipse.baeyens.it / io.sloeber "plugin version" à ajouter sur son Eclipse existant

[Comment installer le plugin sur Eclipse](http://eclipse.baeyens.it/how_to.shtml#/c1)



[Github project](https://github.com/Sloeber/arduino-eclipse-plugin)


# Configuration arduino sur Linux
```
sudo usermod -a -G tty pmx
sudo usermod -a -G dialout pmx
```
puis delogguer puis relogguez-vous.

# Configuration du plugin Eclipse Sloeber (V4)

## Ajouter les bibliothèques des projets PMX

 * Aller dans "Windows > Preferences "
 * Puis dans la section "Arduino"
 * Ajouter le projet PMX "[...]/git/EYES/Libraries" dans "Private Library path"

## la version du core AVR

Voir  ici : [https://docs.arduino.cc/learn/starting-guide/cores](https://docs.arduino.cc/learn/starting-guide/cores)


## Ajouter les Arduino Sparkfun

 * Aller dans "Windows > Preferences "
 * Puis dans la section "Arduino > Third party index url's"
 * Ajouter l'url du fichier json suivant:
```
https://raw.githubusercontent.com/sparkfun/Arduino_Boards/master/IDE_Board_Manager/package_sparkfun_index.json
```
 * Cocher la case "Update local json files"
 * Appliquer et valider la configuration.

 * Aller dans la section "Platforms and Boards", normalement "Arduino AVR Boards" est déjà sélectionné par défaut.
 * Cocher "Sparkfun AVR Boards > 1.1.5"

Maintenant, il sera possible de configurer ces types d'Arduino Sparkfun dans les paramètres des projets.

## pb avec les bibliothèques standards et les arduino SparkFun

[Arduino::Arduino is not supported]( the board.txt in my case it is there eclipseArduino\arduinoPlugin\pack)

```
the complete work arround involve the following step :

    locate the board.txt in my case it is there eclipseArduino\arduinoPlugin\packages\SparkFun\hardware\avr\1.1.5
    find "arduino:arduino" and replace it by "arduino"
    locate platform.txt in the same folder, verify if there an "# AVR compile variables" if not copy that section from the plateform.txt found in the platform.txt of the uno here : eclipseArduino\arduinoPlugin\packages\arduino\hardware\avr\1.6.5
    copy the cores folder from eclipseArduino\arduinoPlugin\packages\arduino\hardware\avr\1.6.5 to your specific package folder, in my case it is eclipseArduino\arduinoPlugin\packages\SparkFun\hardware\avr\1.1.5
    hit the compile button and enjoy that amazing plugin.
    copy the libraries folder also, if you do not copy it you will have compile errors any time you add a lib for exemple wire.h
```

## Error on library Adafruit_GFX_Library-1.1.5

Il y a une erreur sur le fichier fontconvert.c, pour corriger :

 * editer le fichier fontconvert.c
 * ajouter sur tout le code
```
#ifndef ARDUINO

...

#endif /* !ARDUINO */
```