---
title: "Téléverser un programme sur l'ESP8266 à l'aide de Arduino"
---

# Téléverser un programme sur l'ESP8266 à l'aide de Arduino

Lorsque la carte ESP8266 est utilisée seule dans un projet, il faut la brancher à l'ordinateur afin de lui téléverser son programme.

Il est possible de le faire de différentes façons, par exemple :

- À l'aide d'un adaptateur série. Les broches du ESP8266-01S seront insérée directement sur cet adaptateur et la prise USB permettra de le brancher à l'ordinateur afin de téléverser le fichier. ![USB to ESP8266 Serial Module](../../assets/2021/12/USBToESP8266SerialModule-277x300.jpg) Source : https://www.amazon.ca/-/fr/dp/B09RB1WXJZ/ref=sr_1_69 Notez qu'il existe différents adaptateur. Certains ne sont pas conçus pour recevoir directement les broches du ESP8266. Des câbles Dupont devront être utilisés et vous devrez connaître la configuration requise.
- À l'aide d'un Arduino Nano. C'est cette technique que nous allons explorer ici.

## Branchements

Pour mettre l'ESP8266-01S en mode téléversement, il faut brancher sa broche RX sur la RX du Arduino et sa broche TX sur la TX du Arduino. Les broches ne sont donc pas croisées.

Afin de protéger l'ESP8266 contre une surcharge de tension, il faut convertir la tension de 5V fournie par la broche RX du Nano en une tension de 3.3V supportée par l'ESP8266. Dans le montage proposé, ceci est réalisé à l'aide d'un [diviseur de voltage](https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros#:~:text=Diviseur%20de%20tension) composé de résistances.

Les broches GPIO0 et RST jouent un rôle important pour le mode téléversement. Elles devront toutes deux être branchées à la terre. Cependant, ceci ne sera que temporaire pour la broche RST qui devra être déconnectée dès que le programme est téléversé sur l'ESP.

De plus, il faut brancher la broche RST du Nano sur sa propre broche de mise à terre. Ceci permet de désactiver le microcontrôleur (puce ATMega) du Arduino afin qu'il n'intercepte pas les communications série.

(Je n'ai pas eu le temps de tester ces branchements...)

![Branchements Arduino Nano - ESP8266-01S pour flasher l'ESP](../../assets/2021/12/ArduinoNanoPourFlashESP8266-01S.png)

## Configuration de l'IDE Arduino

Les gestionnaires des cartes Arduino sont déjà inclus dans l'IDE Arduino. Pour avoir celui de l'ESP8266, il faut ajouter un gestionnaire.

Rendez-vous dans le menu Fichier / Préférences (Windows) ou  Arduino / Préférences (Mac).

Dans la zone URL de gestionnaire de cartes supplémentaires, entrez l'URL suivant : [http://arduino.esp8266.com/stable/package_esp8266com_index.json](http://arduino.esp8266.com/stable/package_esp8266com_index.json)

![Gestionnaire de cartes supplémentaires](../../assets/2021/12/Arduino-GestionnaireDeCartesSupplementairesPourESP8266.png)

Rendez-vous maintenant dans le menu Outils / Type de carte / Gestionnaire de cartes. Grâce à l'URL entré précédemment, vous aurez accès au gestionnaire de carte pour l'ESP8266.

Dans la zone de recherche, tapez `ESP8266`. Installez le gestionnaire esp8266 by ESP8266 Community.

![esp8266 by ESP8266 Community](../../assets/2021/12/Arduino-GestionnaireDeCartesESP8266.png)

Rendez-vous maintenant dans Outils / Type de carte / ESP8266 Boards puis choisissez Generic ESP8266 Module.

Toujours dans le menu Outils, vérifiez que la vitesse de téléversement (Upload Speed) est à `115 200`.

## Réinitialisation de la carte

Pour réinitialiser la carte, branchez le câble USB entre l'ordinateur et

## Commandes AT

## Programmation

...

## Pour plus d'information

« Flash Program ESP-01 using USB Serial Adapter ». DIY Hobbi. [https://www.diyhobi.com/flash-program-esp-01-using-usb-serial-adapter/](https://www.diyhobi.com/flash-program-esp-01-using-usb-serial-adapter/)

« ESP8266 Troubleshooting Guide ». Random Nerd Tutorials. [https://randomnerdtutorials.com/esp8266-troubleshooting-guide/](https://randomnerdtutorials.com/esp8266-troubleshooting-guide/)
