---
title: "La communication série sous Arduino"
---

# La communication série sous Arduino

Lorsque, dans le code du Arduino Nano, vous lancez l'instruction [Serial.print()](https://www.arduino.cc/reference/en/language/functions/communication/serial/print/) ou [Serial.println()](https://www.arduino.cc/reference/en/language/functions/communication/serial/println/), vous envoyez de l'information du Arduino vers un autre périphérique à l'aide du port série matériel (en anglais : *hardware serial port*) à l'aide du protocole UART (*Universal Asynchronous Reception and Transmission*)*.*

Il est possible de brancher un périphérique sur le port série du au Arduino à l'aide d'une de ces techniques :

- via un câble USB (USB vers mini-USB pour le Arduino Nano Classic, USB vers micro-USB pour les autres versions du Arduino Nano)
- via les broches 0 (RX) et 1 (TX). Attention : certaines versions du Nano communiquent en 5V donc si vous un branchez à un Raspberry Pi de cette façon, il faudra convertir l'impulsion en 3.3V.

La communication série permet de transférer les informations de façon séquentielle, un bit à la fois.

Avec la bibliothèque [Serial](https://www.arduino.cc/reference/en/language/functions/communication/serial/) de Arduino, l'instruction `Serial.println()` envoie les données sur le port série suivies des caractères `\\r\\n` (retour de chariot, nouvelle ligne). L'instruction `Serial.print()` quand à elle envoie les données sans caractères supplémentaires.

Contrairement à certains de ses grands frères comme le Arduino Mega, le Arduino Nano comprend un seul port série matériel. Il ne peut donc communiquer par défaut qu'avec un seul périphérique. Il est cependant possible d'utiliser d'autres broches pour effectuer une communication série grâce à une bibliothèque spécialisée telle que [SoftwareSerial](https://www.arduino.cc/en/Reference/softwareSerial).

La communication série matérielle est programmée directement dans la puce du Arduino. Lorsqu'on utilise d'autres broches, on dira qu'on utilise un *port série logiciel* (software serial port).

## Pour plus d'information

« Serial ». Arduino. [https://www.arduino.cc/reference/en/language/functions/communication/serial/](https://www.arduino.cc/reference/en/language/functions/communication/serial/)

« Raspberry Pi Arduino Serial Communication – Everything You Need To Know ». The Robotics Back-End. [https://roboticsbackend.com/raspberry-pi-arduino-serial-communication/](https://roboticsbackend.com/raspberry-pi-arduino-serial-communication/)

« Chapter 4. Serial Communications ». O'Reilly. [https://www.oreilly.com/library/view/arduino-cookbook/9781449399368/ch04.html](https://www.oreilly.com/library/view/arduino-cookbook/9781449399368/ch04.html)

« Librairie Serial pour la communication série ». Arduino Get Started. [https://arduinogetstarted.com/fr/reference/arduino-serial](https://arduinogetstarted.com/fr/reference/arduino-serial)

« Arduino : comment obtenir un deuxième port série sur Arduino Uno ? ». Developpez.com. [https://arduino.developpez.com/cahiers-pratiques/emulation-port-serie/](https://arduino.developpez.com/cahiers-pratiques/emulation-port-serie/)
