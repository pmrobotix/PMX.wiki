Si vous n'avez pas effectué l'installation d'Eclipse, c'est ici, [Installation de l'environnement de développement](Development-environment)

Voici la problématique et la proposition de solution.

Objectifs de base:
- chaque robot doit avoir le même programme (au moins l'essentiel).
- le programme doit fournir : l'IA, les actions, l'information des capteurs, l'asservissement/odométrie
- chaque robot doit pouvoir être configuré (IA spécifique, paramètres d'asservissement spécifiques, actions spécifiques, capteurs spécifiques)
- il doit être possible de simuler un ou plusieurs robots, avec sa/ses configurations.
- la simulation d'un match doit pouvoir etre graphique
- utiliser un seul environnement de développement
- il ne doit pas y avoir de duplication de code
- il doit être possible de créer relativement facilement un 3ème, 4ème robot avec sa configuration, son compilateur, et la simulation associée
- garder des tests unitaires possibles à différents niveaux

Hypothèses:
- chaque robot utilise un cerveau différent (ARM, Lego, etc) et donc chaque robot utilise un compilateur cpp différent
- on utilise que du C++ ou du C, pour rester simple.
- en option : un autre langage peut être mixé avec le cpp

Prémisses d'une solution utilisant que du c/c++:
On définit plusieurs couches:

1. le launcher de la simulation d'un ou plusieurs robots
1. les robots et leurs configurations
1. les composants génériques et leurs interfaces ( IA, Actions, Capteurs, Asserv/odo)
1. les drivers spécifiques de chaque type de robot, ainsi que les drivers de la simulation

Il faut maintenant définir à quel niveau (entre très bas niveau et le langage haut niveau de l'IA), on détermine les interfaces afin d'avoir une communication propre et identique avec le simulateur ou les drivers.

Après le brainstorming avec Faz, voici l'idée d'organisation avec l'environnement de développement Eclipse:
- on crée autant de projet que de type de drivers avec leurs tests unitaires et avec le type d'executable necessaire
- on crée autant de projet que de composants avec leurs tests unitaires
- on crée autant de projet que de robots + configuration avec leur executable (pour l'homogations et les matchs). La configuration peut contenir plusieurs configurations par paramètres au lancement par exemple.
- on crée le projet de simulation le launcher (partie graphique), les robots, les composants et les drivers de simulation.

Au niveau de l'organisation du code, les répertoires contiennent les classes et seraient à plat comme suit:
/Sources/Asserv.Driver.TestsMain
/Sources/Asserv.TestsMain
/Sources/Asserv
/Sources/Asserv.Driver
/Sources/Asserv.Driver.arm/ (1er robot)
/Sources/Asserv.Driver.ev3/ (2ème robot)
/Sources/Asserv.Driver.armv2/ (3ème robot)
/Sources/Asserv.Driver.simu/
..(de même pour IA, Actions, Sensors)
/Sources/GrosBot
/Sources/PetitBot
/Sources/AutreBot
/Sources/SimuLauncher

Ainsi chaque projet peut être créé qu'avec les liens vers les répertoires qui l'interessent pour la couche adéquat, ce qui donne:

Projet Drivers-arm =>compilo armadeus
/Sources/Asserv.Driver.TestsMain
/Sources/Asserv.Driver.arm/

Projet Drivers-ev3 =>compilo lego ev3
/Sources/Asserv.Driver.TestsMain
/Sources/Asserv.Driver.ev3/

Projet Drivers-armv2 =>compilo armadeus
/Sources/Asserv.Driver.TestsMain
/Sources/Asserv.Driver.armv2/

Projet GenericSimu =>compilo cpp x86
/Sources/Asserv.TestsMain
/Sources/Asserv
/Sources/Asserv.Driver
/Sources/Asserv.Driver.simu/

Projet GrosBot-arm =>compilo armadeus
/Sources/GrosBot
/Sources/Asserv
/Sources/Asserv.Driver
/Sources/Asserv.Driver.arm/

Projet GrosBot-simu =>compilo cpp x86
/Sources/GrosBot
/Sources/Asserv
/Sources/Asserv.Driver
/Sources/Asserv.Driver.simu/

Projet PetitBot-ev3 =>compilo lego ev3
...
Projet PetitBot-simu =>compilo cpp x86
...

Projet AutreBot
...
Projet AutreBot-simu
...

Projet SimuLauncher =>compilo cpp x86
/Sources/SimuLauncher
/Sources/GrosBot
/Sources/PetitBot
/Sources/AutreBot
/Sources/Asserv
/Sources/Asserv.Driver
/Sources/Asserv.Driver.simu/
