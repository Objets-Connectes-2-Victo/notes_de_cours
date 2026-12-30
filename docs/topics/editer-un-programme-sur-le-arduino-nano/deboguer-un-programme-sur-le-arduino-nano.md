---
title: "Déboguer un programme sur le Arduino Nano"
---

# Déboguer un programme sur le Arduino Nano

Lorsqu'un programme sur le Arduino Nano ne réagit pas comme prévu, il faut trouver un moyen de le déboguer.

Voici quelques techniques pour vous aider.

## Bouton "reset" sur le Nano

Le bouton blanc près du connecteur micro-USB a deux usages:

  - Pressé une fois:  "reset" -> relance le programme actuellement chargé sur le Nano
  - Pressé deux fois rapidement: "bootstrap" -> met le Nano dans un état où il n'exécute plus le programme actuel et attend le téléversement d'un nouveau programme

## Débogueur

Si vous travaillez avec Arduino IDE 2.x, et que vous utilisez une carte Arduino compatible, par exemple Arduino Nano 33 IoT, vous avez accès à un débogueur.

Malheureusement, le débogueur nécessite une composante physique additionnelle, par exemple une sonde [Segger J-link](https://www.segger.com/products/debug-probes/j-link/models/j-link-edu-mini/), qui sera [soudée au Arduino](https://wiki.segger.com/Arduino_Nano_33_IOT).

Ceci dépasse le but de cet article.

## Port série

Une autre technique de débogage consiste à inscrire des informations sur le moniteur série. Ceci fonctionnera seulement si Arduino est branché à l'ordinateur via son câble USB.

Pour utiliser le moniteur série, il faut d'abord l'initialiser.

**Arduino (C++)**

```
Arduino (C++)void setup()
{
    Serial.begin(9600); // initialisation du moniteur série
    while (!Serial); // Pour s'assurer que le moniteur série est prêt avant de l'utiliser    Serial.println("Démarrage");
}
```

Ensuite, dans le programme principal, il faut utiliser l'instruction `Serial.println()` pour afficher une information de débogage sur le moniteur série.

**Arduino (C++)**

```
Arduino (C++)void loop()
{
    if (...)
    {
        Serial.println("...");
        ...
    }
}
```

Branchez Arduino Nano à l'ordinateur à l'aide du câble USB, téléchargez la dernière version du programme puis rendez-vous dans le menu Tools / Serial Monitor.

Les informations apparaîtront alors à l'écran.

## Pour plus d'information

« Debugging with the Arduino IDE 2.0 ». Arduino. [https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-debugger](https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-debugger)
