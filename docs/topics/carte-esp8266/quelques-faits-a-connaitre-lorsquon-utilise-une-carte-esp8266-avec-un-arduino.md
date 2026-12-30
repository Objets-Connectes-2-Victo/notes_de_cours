---
title: "Quelques faits à connaître lorsqu'on utilise une carte ESP8266 avec un Arduino"
---

# Quelques faits à connaître lorsqu'on utilise une carte ESP8266 avec un Arduino

Le branchement entre un Arduino et un ESP8266 peut être nécessaire dans différentes situation, par exemple :

- Dans un projet où l'ESP8266 est une carte autonome, l'Arduino pourra faire le pont entre l'ordinateur et l'ESP8266 afin d'effectuer la programmation de ce dernier.
- Dans un projet où le Arduino ou autre carte à circuit intégré n'a pas le Wi-Fi, l'ESP8266 pourra lui fournir cette fonctionnalité.

Voici quelques informations en vrac que vous devez connaître avant de vous lancer dans l'aventure.

## Alimentation

Une carte ESP8266 a besoin d'une source d'alimentation 3.3V.

Selon la façon dont le Arduino est alimenté, il est possible qu'il ne fournisse pas une tension suffisante au ESP8266. Si vous constatez cela, vous devrez brancher l'ESP à une source de tension externe, par exemple une pile, plutôt que d'utiliser la broche 3.3V du Arduino.

## Voltage pour de la communication série

Pour la communication série entre le Arduino et l'ESP8266, vous devez être prudents afin de ne pas griller l'ESP8266. En effet, ses broches doivent recevoir une tension de 3.3V mais le Arduino Nano fournit une tension de 5V.

En effet, selon la documentation officielle de Arduino Nano Classic<sup>[1](https://www.arduino.cc/en/pmwiki.php?n=Main/ArduinoBoardNano#:~:text=The%20ATmega328%20provide%20UART%20TTL)</sup>:

> The ATmega328 provide UART TTL (5V) serial communication, which is available on digital pins 0 (RX) and 1 (TX).

Il faut donc utiliser un [diviseur de voltage](https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros#:~:text=Diviseur%20de%20tension) afin d'ajuster la tension.

## Broches RX et TX

La communication entre l'ESP8266 et l'Arduino est réalisée via le port série, généralement à l'aide des broches physiques RX et TX.

Les broches RX et TX des deux cartes doivent être croisées pour que la communication série ait lieu. En effet, ce qu'une carte envoie (TX), l'autre carte la reçoit (RX). Ainsi, la broche TX du Arduino sera branchée à la broche RX de l'ESP et vice-versa.

Certains modèles de Arduino Nano comportent plusieurs ports série physiques. C'est le cas notamment du Arduino Nano 33 IoT. Ceci permet d'utiliser les broches RX et TX même lorsque l'Arduino communique en série avec l'ordinateur via son câble USB.

D'autres modèles ne comportent qu'un seul port série physique. C'est le cas notamment du Arduino Nano Classic. Dans le cas où son port série est déjà utilisé, il est possible d'utiliser une bibliothèque, par exemple [SoftwareSerial](https://www.arduino.cc/en/Reference/softwareSerial), qui permettra d'utiliser d'autres broches pour effectuer une communication série.

C'est pourquoi on voit parfois ceci sur un schéma de branchement :

- La broche D10 du Arduino est configurée comme une broche RX et est branchée sur la broche TX de l'ESP.
- La broche D11 du Arduino est configurée comme une broche TX et est branchée sur la broche RX de l'ESP.

## Arduino utilisé pour téléverser le programme sur l'ESP

Si vous utilisez Arduino pour téléverser le programme sur l'ESP, les broches RX et TX ne seront plus croisées. Il faudra alors brancher la RX sur la RX et la TX sur la TX.

De plus, la broche GPIO 0 doit être reliée à la mise à terre (pull down) afin de placer l'ESP8266 en mode chargement du programme (*flashing*).

Du côté du Arduino, il faudra brancher la broche RST à la broche GND. Ceci aura pour effet de désactiver le microcontrôleur du Arduino afin qu'il ne tente pas d'intercepter les communications série.

Ce commentaire explique ce fait[<sup>2</sup>](https://arduino.stackexchange.com/questions/69782/why-should-i-connect-gnd-to-rst-to-send-data-through-rx-using-usb-ttl#:~:text=By%20connecting%20the%20RESET%20pin,communicating%20with%20the%20UART%20chip.):

> By connecting the RESET pin to GND you are effectively turning off the on-board ATMega. It's like you removed it from the board. It's not allowed to do anything - including communicating with the UART chip.

## Débit

Selon la configuration initiale du ESP8266, la communication série doit être réalisée à une vitesse de 115 200 baud. Ceci ne sera possible que si vous utilisez les broches RX et TX physiques.

Dans le cas où vous faites appel à la bibliothèque SoftwareSerial, vous devrez [reprogrammer l'ESP8266](https://create.arduino.cc/projecthub/ahmedibrrahim/iot-using-esp8266-01-and-arduino-afa35e#toc-changing-the-esp8266-01-communication-speed-6) afin de respecter la vitesse maximale permise par la bibliothèque, soit 9600 baud.

## Commandes AT

Par défaut, l'ESP8266 est livré avec un micrologiciel (*firmware*) qui permet de communiquer à l'aide de [commandes AT](https://en.wikipedia.org/wiki/Hayes_command_set), aussi appelées *Hayes Command set*.

Si un autre micrologiciel y a été installé, et que vous avez besoin des commandes AT, vous pouvez remettre le micrologiciel de commandes AT à l'aide de ces instructions : [https://www.electronicshub.org/update-flash-esp8266-firmware](https://www.electronicshub.org/update-flash-esp8266-firmware).

## Sources

1. « Arduino Nano ». Arduino. [https://www.arduino.cc/en/pmwiki.php?n=Main/ArduinoBoardNano](https://www.arduino.cc/en/pmwiki.php?n=Main/ArduinoBoardNano#:~:text=The%20ATmega328%20provide%20UART%20TTL)

2. « Why should I connect GND to RST to send data through Rx using USB-TTL? ». StackExchange. [https://arduino.stackexchange.com/questions/69782/why-should-i-connect-gnd-to-rst-to-send-data-through-rx-using-usb-ttl](https://arduino.stackexchange.com/questions/69782/why-should-i-connect-gnd-to-rst-to-send-data-through-rx-using-usb-ttl#:~:text=By%20connecting%20the%20RESET%20pin,communicating%20with%20the%20UART%20chip.)

## Pour plus d'information

« IoT Using ESP8266-01 and Arduino ». Project Hub. [https://create.arduino.cc/projecthub/ahmedibrrahim/iot-using-esp8266-01-and-arduino-afa35e](https://create.arduino.cc/projecthub/ahmedibrrahim/iot-using-esp8266-01-and-arduino-afa35e)

« How to Program an ESP8266 ESP-01 with an Arduino Nano ». Georges Vlahavas. [https://vlahavas.com/posts/20190703-program-esp8266-with-arduino-nano/](https://vlahavas.com/posts/20190703-program-esp8266-with-arduino-nano/)
