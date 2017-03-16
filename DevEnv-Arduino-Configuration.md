

# Eclipse plugins

* Eclipse.baeyens.it / io.sloeber

[Comment installer le plugin sur Eclipse](http://eclipse.baeyens.it/how_to.shtml#/c1)

[Comment installer la version speciale ArduinoEclipse V4 ](http://eclipse.baeyens.it/how_to.shtml#/d1)

[Github project](https://github.com/Sloeber/arduino-eclipse-plugin)

* Autre plugin Arduino sur Eclipse

[Arduino sur Eclipse ](http://marketplace.eclipse.org/content/arduino-eclipse-ide)

# Configuration du plugin Eclipse Sloeber (V4)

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

Maintenant, il sera possible de configurer ces types d'Arduino dans les paramètres des projets.

