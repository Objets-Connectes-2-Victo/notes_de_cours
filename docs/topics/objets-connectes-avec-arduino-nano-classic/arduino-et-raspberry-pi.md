---
title: "Arduino et Raspberry Pi"
---

# Arduino et Raspberry Pi

Arduino et Raspberry Pi sont deux petites bêtes qui se ressemblent à première vue. Mais dans les détails, on se rend compte qu'ils ont chacun leur spécialité et qu'ils peuvent même se compléter dans un même projet.

![Raspberry Pi](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/RaspberryPi4B-VueProfil.png)   ![Arduino Nano Classic](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNanoClassic-Dessus-200px.png)

D'entrée de jeu, il faut préciser que les caractéristiques d'Arduino et de Raspberry Pi diffèrent selon le modèle choisi. Par exemple, si la communication sans fil est généralement absente du Arduino, certains modèles intègrent le Wi-Fi ou le Bluetooth.

La plus grande différence entre ces deux mondes, c'est qu'Arduino est une carte électronique programmable munie d'un microcontrôleur alors que Raspberry Pi est un ordinateur monocarte (en anglais : *Single Board Computer* ou *SBC*). Ceci nécessite des explications!

L'ordinateur monocarte est un ordinateur à part entière, avec un processeur, un système d'exploitation, de la RAM, des interfaces d’entrée-sortie, etc. Il est capable de faire du traitement de signaux mais pas dans tous les contextes. Par exemple, il faudra lui ajouter des composantes pour traiter des signaux analogiques ou pour simuler de la programmation en temps réel (*Real Time Processing*).

Une carte électronique programmable dispose de beaucoup moins de ressources qu'un ordinateur monocarte. Sa force, c'est le traitement de signaux. La carte électronique est munie d'un microprocesseur donc elle peut être programmée (programme écrit sur un ordinateur puis transféré sur la carte). Cependant, elle ne peut rouler qu'un seul programme à la fois, avec un seul fil d'exécution (*single-thread*) et ce programme fonctionne généralement en boucle.

Dans certains projets, le Arduino sera branché au Raspberry Pi. Le Pi se chargera des tâches qui nécessitent beaucoup de traitement et le Arduino, de celles qui requièrent du contrôle de signaux. On aura alors le meilleur des deux mondes!

Cette spécialisation des tâches est bien résumée dans cette phrase que j'ai lue dans un tutoriel[<sup>1</sup>](https://www.instructables.com/Sending-Temperature-Humidity-Data-From-Arduino-to-/):

> use the Arduino for control intensive tasks and use the RPi for compute intensive tasks

## Source

1. « Temperature & Humidity From Arduino to Raspberry Pi». Instructables Circuits. [https://www.instructables.com/Sending-Temperature-Humidity-Data-From-Arduino-to-/](https://www.instructables.com/Sending-Temperature-Humidity-Data-From-Arduino-to-/)
