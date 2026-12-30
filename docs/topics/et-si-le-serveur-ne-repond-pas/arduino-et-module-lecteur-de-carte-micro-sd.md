---
title: "Arduino et module lecteur de carte Micro SD"
---

# Arduino et module lecteur de carte Micro SD

Il est intéressant de stocker des données directement sur l'objet connecté. Ceci assure que rien ne soit perdu en cas de problème de communication.

Les données stockées sur l'objet pourront être synchronisées avec la base de données distante dès que la communication sera rétablie.

Pour un objet connecté basé sur une carte Arduino, les données pourront être stockées sur une carte micro SD à l'aide d'un module lecteur de carte micro SD (disponible pour moins de 10$).

![Lecteur de carte Micro SD](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/LecteurDeCarteMicroSD.png)

## SPI vs SDIO

Les lecteurs de carte qui sont compatibles avec les planches de maquettage communiquent généralement avec le microcontrôleur à l'aide du protocole [SPI](https://fr.wikipedia.org/wiki/Serial_Peripheral_Interface) (*Serial Peripheral Interface*).

Les modules plus professionnels utiliseront plutôt le protocole [SDIO](https://www.easytechjunkie.com/what-is-sdio.htm) (*Secure Digital Input Output*), plus rapide mais également plus complexe à mettre en place.

## Source de tension {#tension}

En théorie, le lecteur de carte a besoin d'une source de tension de 3.3V pour fonctionner.

Certains modules sont conçus pour limiter le voltage afin de prévenir les bris. On reconnaît ce mécanisme par un petit rectangle noir avec 3 broches d'un côté.

Si votre module est muni d'un tel mécanisme, vous pouvez l'alimenter par 5V.

Selon les tests que j'ai réalisés, l'alimentation directement à partir du Arduino Nano 33 IoT via sa broche 3.3V n'était pas suffisante pour faire fonctionner ce module.

J'ai réussi à le faire fonctionner en l'alimentant avec un [module d'alimentation pour planche de maquettage,modulealimentation](../les-servomoteurs/controler-un-servomoteur-avec-arduino.md) qui fournissait 5V (ne pas oublier de relier également la mise à terre du Nano à la mise à terre du module d'alimentation afin que les deux partagent une masse commune).  L'alimentation du kit ESP32 - Freenove fait l'affaire aussi.

![Limiteur de tension](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/LecteurDeCarteMicroSD-LimiteurDeTension.png)

## Préparation de la carte micro SD

La carte micro SD doit être formatée en FAT16 ou en FAT32 (sous Mac, choisissez MS-DOS (FAT) dans l'utilitaire de disque).

Si vous éprouvez des problèmes, vous pouvez utiliser l'utilitaire officiel de formatage de carte SD : [https://www.sdcard.org/downloads/formatter/](https://www.sdcard.org/downloads/formatter/)

Pour insérer la carte micro SD dans le module, placez-la de façon à ce que son dos (le côté où l'on voit les barres métalliques) touche à la carte du module.

Généralement, il y a un ressort au fond du réceptacle. Appuyez fermement pour enfoncer la carte et appuyez à nouveau pour la ressortir.

![Sens pour insérer la carte](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/LecteurDeCarteMicroSD-InsererCarte.png)

## Branchements

Ce module comprend 6 broches :

- `GND` : Mise à la terre
- `VCC` : Doit être branchée à la source de tension ( [voir plus haut](#tension) ).
- `MISO` ( *Master In Slave Out* ) : Sur l'image, on voit MOSO!!! Pour la communication SPI. Doit être branchée sur la broche identifiée `CIPO (SC1)` . CIPO signifie *Controller In, Peripheral Out* . Sur le Arduino Nano 33 IoT, [il s'agit de la broche 12,pinout](../travailler-avec-arduino-nano/les-broches-du-arduino-nano-iot.md) .
- `MOSI` ( *Master Out Slave In* ) : Pour la communication SPI. Doit être branchée sur la broche identifiée `COPI (SC1)` . COPI signifie *Controller Out Peripheral In* . Sur le Arduino Nano 33 IoT, il s'agit de la broche 11.
- `SCK` ( *Serial Clock* ) : Pour la communication SPI. Doit être branchée sur la broche identifiée `SCK (SC1)` . Sur le Arduino Nano 33 IoT, il s'agit de la broche 13.
- `CS` ( *Chip Select* ) : Cette broche s'appelle parfois SS ( *Slave Select* ). C'est par elle que le Arduino informera le module qu'il souhaite envoyer ou recevoir des données. Sur un Arduino Nano 33 IoT, elle doit être branchée sur une broche digitale de votre choix.

Le produit final donne un pas pire arc-en-ciel ;-)

![Montage avec module d'almentation](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-BramchementsModuleCarteMicroSD-ModuleAlimentation.png)

Attention : si votre montage ne fonctionne pas même après avoir ajusté la source de tension, il se pourrait que ce soient les contacts de la planche de maquettage qui posent problème. Essayez de relier le module au Arduino directement à l'aide de câbles Dupont mâles-femelles.

## Programmation

Plusieurs exemples de programmes qui travaillent avec un lecteur de carte sont fournis avec Arduino IDE. Pour les charger dans l'éditeur, rendez-vous dans le menu File / Examples / SD.

Je vous résume ici les principales choses à savoir pour travailler avec une carte micro SD.

La communication avec le module lecteur de carte micro SD utilise la bibliothèque [SPI](https://www.arduino.cc/reference/en/language/functions/communication/spi/). Cette bibliothèque fait partie d'Arduino IDE et n'a pas à être installée.

Afin de simplifier le code, vous travaillerez avec une seconde bibliothèque : [SD](https://www.arduino.cc/reference/en/libraries/sd/). Elle fait également partie d'Arduino IDE.

Il suffit d'inclure ces bibliothèques.

**Arduino (C++)**

```
Arduino (C++)#include <SPI.h>
#include <SD.h>
```

Comme dans tout programme Arduino, il est d'usage de déclarer les broches dans des variables au début du programme.

Ici, seule la broche CS a besoin d'être déclarée.

**Arduino (C++)**

```
Arduino (C++)int broche_cs = 7;
```

Dans la méthode `setup()`, il faut initialiser la communication avec le lecteur de carte à l'aide de la méthode [SD.begin()](https://www.arduino.cc/reference/en/libraries/sd/begin/).

**Arduino (C++)**

```
Arduino (C++)if (!SD.begin(broche_cs)) {
  Serial.println("Impossible de communiquer avec le lecteur de carte.");
  while (1);
}
```

### Stockage dans un fichier plat

Si vous désirez travailler avec un fichier plat, il faut déclarer une variable de type `File`.

**Arduino (C++)**

```
Arduino (C++)File monFichier;
```

Si le programme ne travaille qu'avec un seul fichier, la méthode `setup()` est un bon endroit pour l'ouvrir ([SD.open()](https://www.arduino.cc/reference/en/libraries/sd/open/)). Il sera créé s'il n'existe pas.

Dans le cas où le programme doit travailler avec plusieurs fichiers, il faudra toujours refermer le fichier ([SD.close()](https://www.arduino.cc/reference/en/libraries/sd/close/)) avant d'en ouvrir un autre. Ces actions peuvent avoir lieu dans la méthode `setup()` ou dans la méthode `loop()` selon vos besoins.

**Arduino (C++)**

```
Arduino (C++)monFichier = SD.open("capteur.txt", FILE_WRITE);if (monFichier) {  ...  monFichier.close();} else {
  Serial.println("Impossible d'ouvrir le fichier capteur.txt.");
}
```

Entre l'ouverture et la fermeture d'un fichier, on peut le lire à l'aide de [SD.read()](https://www.arduino.cc/reference/en/libraries/sd/read/).

**Arduino (C++)**

```
Arduino (C++)// tant qu'il y a des données
while (monFichier.available()) {
  Serial.write(monFichier.read());
}
```

Plusieurs méthodes permettent d'y écrire des données, par exemple [SD.print()](https://www.arduino.cc/reference/en/libraries/sd/print/), [SD.println()](https://www.arduino.cc/reference/en/libraries/sd/println/)), [SD.write()](https://www.arduino.cc/reference/en/libraries/sd/write/).

**Arduino (C++)**

```
Arduino (C++)monFichier.println(valeur);
```

### Stockage dans une base de données SQLite

Si vous préférez travailler avec SQLite, sachez que la bibliothèque [Sqlite µLogger](base-de-donnees-sqlite-sur-la-carte-micro-sd.md) permet de manipuler une telle base de données sur Arduino.

## Pour plus d'information

« Interfacing Micro SD Card Module with Arduino ». Last minute engineers. [https://lastminuteengineers.com/arduino-micro-sd-card-module-tutorial/](https://lastminuteengineers.com/arduino-micro-sd-card-module-tutorial/)

« Arduino & Serial Peripheral Interface (SPI) ». Arduino. [https://docs.arduino.cc/learn/communication/spi](https://docs.arduino.cc/learn/communication/spi)
