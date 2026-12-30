---
title: "Erreur « could not open port /dev/ttyUSB0 »"
---

# Erreur « could not open port /dev/ttyUSB0 »

## Problème :

Lorsque vous tentez de lancer un programme qui utilise le port série, vous obtenez le message « serial.serialutil.SerialException: [Errno 2] could not open port /dev/ttyUSB0: [Errno 2] No such file or directory: '/dev/ttyUSB0' ».

## Contexte :

- Python 3.7.3

## Cause possible :

Le périphérique que vous tentez de rejoindre n'est pas branché au port série.

## Solution proposée :

Effectuez le branchement requis.
