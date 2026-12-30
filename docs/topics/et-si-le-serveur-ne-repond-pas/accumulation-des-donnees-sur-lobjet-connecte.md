---
title: "Accumulation des données sur l'objet connecté"
---

# Accumulation des données sur l'objet connecté

Afin de ne pas risquer de perdre des données en cas d'interruption de la communication sans fil, il est intéressant d'accumuler certaines données sur l'objet connecté en plus de les envoyer au serveur.

Un mécanisme de synchronisation pourra être mis en place pour récupérer les données manquantes lorsque la transmission sans fil n'aura pas fonctionné.

Sur les différentes modèles de cartes Arduino, 3 types de mémoires sont disponibles :

- Mémoire SRAM pour accumuler des données pendant le traitement (volatile)
- Mémoire flash pour stocker le programme (non-volatile)
- EEPROM pour stocker de l'information (non-volatile). C'est elle qui est conçue pour notre besoin actuel.

Malheureusement, il n'y a pas de EEPROM sur les Arduino IoT, et la quantité de mémoire EEPROM est négligeable sur les autres membres de la famille Arduino Nano (Classic, BLE)

La bibliothèque [*FlashStorage*](https://www.arduino.cc/reference/en/libraries/flashstorage/) permet de simuler la mémoire EEPROM à partir de la mémoire flash mais:

1. Elle est effacée à chaque mise à jour du programme via le flash

2. La durée de vie de la flash est réduite à chaque écriture

Il faut donc se tourner vers une autre solution, par exemple :

- Brancher le Nano à un Raspberry Pi via un câble USB. C'est le Pi qui se chargera de stocker les données reçues du Nano.
- Utiliser un [module lecteur de carte Micro SD](arduino-et-module-lecteur-de-carte-micro-sd.md) qui sera branché directement sur le Nano.

## Fichier plat vs base de données

Deux approches sont possibles pour stocker de l'information :

- utiliser un fichier plat
- utiliser une base de données

Puisque le volume de données enregistrées grossira rapidement, il est plus avantageux d'utiliser une base de données.

SQLite offre l'avantage de ne pas nécessiter l'installation d'un serveur. De plus, une base de données SQLite est un simple fichier qui peut être déplacé facilement. C'est le meilleur des deux mondes!

## Pour plus d'information

« Interfacing Micro SD Card Module with Arduino ». Last Minute Engineers. [https://lastminuteengineers.com/arduino-micro-sd-card-module-tutorial/](https://lastminuteengineers.com/arduino-micro-sd-card-module-tutorial/)
