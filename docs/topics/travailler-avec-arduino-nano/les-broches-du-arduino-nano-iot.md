---
title: "Les broches du Arduino Nano IoT"
---

# Les broches du Arduino Nano IoT

![Arduino Nano 33 IoT](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNano33IoT-Dessous.png)À première vue, les broches du Arduino Nano IoT sont équivalentes à celles du [Arduino Nano Classic](les-broches-du-arduino-nano-classic.md). Mais quand on y regarde de plus près, on aperçoit quelques différences importantes.

- La version IoT ne contient que deux séries de 15 broches. La section des 6 broches ICSP ( *In Circuit Serial Programming* ) n'est présente que sur le Classic.
- Sur le Arduino Nano 33 IoT, il n'y a pas de mention 5V imprimée. C'est parce que la broche 5V est désactivée par défaut. Pour l'activer, il faut que la source de tension provienne du câble USB et qu'une soudure soit réalisée entre les deux plaques identifiées VUSB.
  - **N'UTILISEZ PAS LA BROCHE 5V**
- Selon la documentation officielle[<sup>1</sup>](https://docs.arduino.cc/hardware/nano-33-iot): Voir aussi [https://support.arduino.cc/hc/en-us/articles/360014779679-About-Nano-boards-with-disabled-5-V-pins](https://support.arduino.cc/hc/en-us/articles/360014779679-About-Nano-boards-with-disabled-5-V-pins).
  > 5V on that pin is available only when two conditions are met: you make a solder bridge on the two pads marked as VUSB and you power the NANO 33 IoT through the USB port.

Tout comme pour le Arduino Nano Classic, le rôle de chaque broche du Arduino Nano IoT est imprimé. Par contre, sur la version IoT, on retrouve ces informations sous la carte alors que sur le Classic, elles sont sur le dessus.

**ATTENTION** : Arduino Nano 33 IoT travaille avec du 3.3V (d'où le 33 dans le nom) alors que la version Classic travaille avec du 5V.  Si vous avez besoin d'une source de 5V avec le Nano 33 IoT, vous devez l'obtenir de l'extérieur, la broche 5V n'est pas fonctionnelle.

Signification des codes imprimés :

- Les codes qui débutent par un A identifient les broches programmables analogiques. Elles permettent de travailler avec une tension entre 0 et 3.3V.
- Les codes qui débutent par un D identifient les broches programmables digitales. Elles peuvent être utilisées en entrée ou en sortie. Deux valeurs sont possibles : 0V (LOW) ou 3.3V (HIGH).
  - ATTENTION - la quantité de courant disponible en sortie de ces broche est très limitée (7mA max) - ne jamais tenter d'allumer des DEL sans la résistance appropriée ou alimenter directement des moteurs.  Le Nano risque d'être rendu inutilisable.
- 3.3V identifie la broche qui peut fournir une alimentation de 3.3V. ATTENTION - cette broche peut fournir un courant maximal d'environ ~300mA
- GND indique la mise à terre (GrouND).
- VIN indique une entrée de voltage (Voltage INput). Permet d'alimenter Arduino avec une source externe de 4.5 à 21 Volts.
- RST permet de réinitialiser le microcontrôleur (ReSeT).
- REF (ou AREF) est utilisée pour fournir un voltage de référence pour les entrées analogiques à l'aide de la fonction [analogReference()](https://www.arduino.cc/reference/en/language/functions/analog-io/analogreference/) .
- RX0 (Receive) et TX1 (Transmit), quelque fois référés comme D0 et D1, peuvent jouer deux rôles. Elles peuvent être utilisées comme des broches programmables digitales ou être utilisées pour brancher un périphérique en série (broche TX du périphérique sur RX0 et broche RX sur TX1.

![Arduino Nano 33 IoT pinout](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNano33IoTPinout-Officiel.png)

Source : [https://docs.arduino.cc/static/d77fe4114922e80804b6ebfd2e586316/ABX00027-pinout.png](https://docs.arduino.cc/static/d77fe4114922e80804b6ebfd2e586316/ABX00027-pinout.png)

## Schémas officiels pour les différentes versions de Arduino Nano

Arduino Nano Classic : [https://content.arduino.cc/assets/Pinout-NANO_latest.pdf](https://content.arduino.cc/assets/Pinout-NANO_latest.pdf)

Arduino Nano 33 IoT : [https://content.arduino.cc/assets/Pinout-NANO33IoT_latest.pdf](https://content.arduino.cc/assets/Pinout-NANO33IoT_latest.pdf)

Arduino Nano 33 BLE : [https://docs.arduino.cc/static/0877c2bf863b3473e961b0b72c8e68ec/ABX00030-full-pinout.pdf](https://docs.arduino.cc/static/0877c2bf863b3473e961b0b72c8e68ec/ABX00030-full-pinout.pdf)

Arduino Nano 33 BLE Sense : [https://content.arduino.cc/assets/Pinout-NANOsense_latest.pdf](https://content.arduino.cc/assets/Pinout-NANOsense_latest.pdf)

## Source

1. « Nano 33 IoT ». Arduino. [https://docs.arduino.cc/hardware/nano-33-iot#:~:text=5V%20on%20that%20pin%20is%20available%20only%20when%20two%20conditions%20are%20met](https://docs.arduino.cc/hardware/nano-33-iot#:~:text=5V%20on%20that%20pin%20is%20available%20only%20when%20two%20conditions%20are%20met)

## Pour plus d'information

« Arduino-Nano-33-IoT-Ultimate-Guide ». GitHub/ostaquet. [https://github.com/ostaquet/Arduino-Nano-33-IoT-Ultimate-Guide](https://github.com/ostaquet/Arduino-Nano-33-IoT-Ultimate-Guide)
