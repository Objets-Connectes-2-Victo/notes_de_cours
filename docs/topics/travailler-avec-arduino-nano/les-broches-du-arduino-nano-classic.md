---
title: "Les broches du Arduino Nano Classic"
---

# Les broches du Arduino Nano Classic

Le Arduino Nano Classic comprend deux séries de 15 broches ainsi qu'une série de 6 broches.

Chaque broche joue un rôle particulier. Il faut donc connaître le schéma des broches avant de se lancer dans le branchement de composantes.

**Attention :** Attention : les broches peuvent différer entre les versions de Arduino Nano (Arduino Nano Classic, Arduino Nano Every, Arduino Nano 33 IoT, Arduino Nano 33 BLE, Arduino Nano 33 BLE Sense). Si vous retrouvez un schéma sur le Web, assurez-vous qu'il corresponde à la version que vous utilisez.

Les broches du Arduino Nano peuvent être soudées ou non. Si les broches ne sont pas soudées, on aura des trous à leur place et il faudra souder les composantes dans le trou désiré.

Lorsque les broches sont soudées, on dira qu'on a un Arduino Nano avec en-têtes (*with headers*).

Ces broches sont compatibles avec les planches de maquettage (*breadboards*). Il faut donc faire attention pour ne pas les tordre sans quoi, il sera difficile de les insérer sur la planche.

![Arduino Nano sur breadboard](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-NanoSurBreadboard.png)

C'est pourquoi un Arduino Nano avec en-têtes est généralement livré avec un coussin de styromousse. Assurez-vous de remettre le coussin en place lorsque le Nano n'est pas sur la planche de maquettage.

<table><tbody><tr><td><p><img src="https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNano-ProtectionBroches-Original.png" alt="Protection du Arduino Nano" /></p><p class="legende">Arduino Nano</p></td><td><p><img src="https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNano-ProtectionBroches.png" alt="Protection des broches" /></p><p class="legende">Clone du Arduino Nano</p></td></tr></tbody></table>

Le rôle de chaque broche est imprimé sur la carte.

![Arduino Nano](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNanoClassic-Dessus.png)

- Les codes qui débutent par un A identifient les broches programmables analogiques. Elles permettent de mesurer une tension entre 0 et 5V.
- Les codes qui débutent par un D identifient les broches programmables digitales. Elles peuvent être utilisées en entrée ou en sortie. Deux valeurs sont possibles : 0V (LOW) ou 5V (HIGH).
- 3V3 et 5V indiquent respectivement une alimentation 3.3V et 5V.
- GND indique la mise à terre (GrouND).
- VIN indique une entrée de voltage (Voltage INput). Permet d'alimenter Arduino avec une source externe de 7 à 12 Volts.
- RST permet de réinitialiser le microcontrôleur (ReSeT).
- REF (ou AREF) est utilisée pour fournir un voltage de référence pour les entrées analogiques à l'aide de la fonction analogReference().
- RX0 (Receive) et TX1 (Transmit), parfois référées comme D0 et D1, peuvent jouer deux rôles. Elles peuvent être utilisées comme des broches programmables digitales ou être utilisées pour brancher un périphérique en série (broche TX du périphérique sur RX0 et broche RX sur TX1.
- Les 6 broches présentes sur le côté opposé au port micro-USB se nomment ICSP ( *In Circuit Serial Programming* ). Elles permettent de reprogrammer le programme de démarrage du Arduino ( *bootloader* ) ou encore d'effectuer une communication entre deux Arduino.

![Broches du Arduino Nano Classic](https://content.arduino.cc/assets/Pinout-NANO_latest.png)

Source : [https://store-usa.arduino.cc/products/arduino-nano?selectedStore=ca](https://store-usa.arduino.cc/products/arduino-nano?selectedStore=ca)

## Schémas officiels pour les différentes versions de Arduino Nano

Arduino Nano Classic : [https://content.arduino.cc/assets/Pinout-NANO_latest.pdf](https://content.arduino.cc/assets/Pinout-NANO_latest.pdf)

Arduino Nano 33 IoT : [https://content.arduino.cc/assets/Pinout-NANO33IoT_latest.pdf](https://content.arduino.cc/assets/Pinout-NANO33IoT_latest.pdf)

Arduino Nano 33 BLE : [https://docs.arduino.cc/static/0877c2bf863b3473e961b0b72c8e68ec/ABX00030-full-pinout.pdf](https://docs.arduino.cc/static/0877c2bf863b3473e961b0b72c8e68ec/ABX00030-full-pinout.pdf)

Arduino Nano 33 BLE Sense : [https://content.arduino.cc/assets/Pinout-NANOsense_latest.pdf](https://content.arduino.cc/assets/Pinout-NANOsense_latest.pdf)
