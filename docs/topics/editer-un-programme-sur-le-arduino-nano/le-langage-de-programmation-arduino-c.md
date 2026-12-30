---
title: "Le langage de programmation Arduino (C++)"
---

# Le langage de programmation Arduino (C++)

Avec une carte Arduino, les langages de programmation disponibles dépendent du modèle de la carte et plus particulièrement du microcontrôleur que la carte utilise.

## Langage Arduino (C++)

La plupart des modèles de cartes Arduino sont programmables à l'aide du [langage Arduino](https://www.arduino.cc/reference/en/), un dialecte basé sur le C++.

## Python sur toutes les cartes Arduino?

Quelques modèles de cartes Arduino supportent également le [MicroPython](https://micropython.org/). Il s'agit des cartes [Arduino Nano 33 BLE](https://store-usa.arduino.cc/products/arduino-nano-33-ble-with-headers), [Arduino Nano 33 BLE Sense](https://store-usa.arduino.cc/products/nano-33-ble-sense-rev2-with-headers), [Arduino Nano RP2040 Connect](https://store-usa.arduino.cc/products/arduino-nano-rp2040-connect) et [Arduino Portenta H7](https://store-usa.arduino.cc/products/portenta-h7).

[Certains tutoriels](https://realpython.com/arduino-python#hello-world-with-arduino-and-python) vantent la possibilité d'utiliser Python ou un autre langage de votre choix avec Arduino.

En fait, ces sites montrent comment faire rouler le programme sur l'ordinateur pour contrôler la carte.

Dans le cas où vous souhaitez que le programme roule directement sur la carte sans nécessiter qu'elle soit branchée à un ordinateur, vous n'avez pas le choix. Si votre carte ne supporte pas nativement le MicroPython, vous devrez la programmer en langage Arduino (C++).

## setup() et loop()

Le principe du programme qui roule sur un microcontrôleur est le suivant : une fonction d'initialisation est lancée lorsque le microcontrôleur est mis sous tension. Par la suite, une seconde fonction roule en boucle et ce, tant que le microcontrôleur est sous tension.

Voilà pourquoi vous retrouvez ceci comme squelette de base d'un programme :

**Arduino (C++)**

```
Arduino (C++)void setup() {
  // put your setup code here, to run once:}void loop() {
  // put your main code here, to run repeatedly:}
```

## Pour plus d'information

« Language Reference ». Arduino. [https://www.arduino.cc/reference/en/](https://www.arduino.cc/reference/en/)

« Everything you need to know about Arduino code ». https://www.circuito.io/. [https://www.circuito.io/blog/arduino-code/](https://www.circuito.io/blog/arduino-code/)

« Google C++ Style Guide ». GitHub - Google. [https://google.github.io/styleguide/cppguide.html](https://google.github.io/styleguide/cppguide.html)
