---
title: "Câble USB pour Arduino"
---

# Câble USB pour Arduino

Pour téléverser un programme sur un Arduino Nano, il faut que ce dernier soit branché à l'ordinateur à l'aide d'un câble USB et ce, même si votre modèle de Arduino peut communiquer sans fil.

Ce câble est également une façon simple d'alimenter le Arduino Nano.

## Mini-USB vs micro-USB

Le type de câble dépend du modèle de Arduino que vous avez en main.

Avec un Arduino Nano Classic, vous aurez besoin d'un câble USB vers mini-USB.

![Câble USB vers mini-USB](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/CableMiniUSB.png)

Avec les autres versions de Arduino Nano, vous aurez besoin d'un câble USB vers micro-USB.

![Câble USB vers micro-USB](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/CableMicroUSB.png)

## Chargement vs données

Le câble utilisé doit pouvoir transférer des données. Certains câbles USB ne permettent que le chargement.

Malheureusement, il n'y a pas de caractéristique physique qui permet de déterminer de façon certaine si le câble peut transférer des données. La seule façon de le savoir est de le tester.

Voici une technique simple pour y arriver.

- Ouvrez l'IDE Arduino.
- Avant de brancher le Arduino Nano à votre ordinateur, rendez-vous dans le menu Tools / Port . Remarquez les ports qui sont présents lorsque l'Arduino Nano n'est pas branché. ![Ports sans le Arduino Nano](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNanoNonReconnuParIDE.png)
- Branchez le Arduino Nano à l'ordinateur à l'aide du câble micro-USB.
- Retournez dans le menu Tools / Port . Si vous avez utilisé un câble qui permet de transférer des données et qui fonctionne correctement, l'IDE Arduino le reconnaîtra et il y aura une entrée de plus dans la liste des ports disponibles. ![Port du Arduino Nano](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNanoReconnuParIDE.png)
