---
title: "Erreur « avrdude: stk500_recv(): programmer is not responding »"
---

# Erreur « avrdude: stk500_recv(): programmer is not responding »

## Problème :

Lorsque vous tentez de téléverser un programme C++ sur Arduino Nano, vous obtenez le message « avrdude: stk500_recv(): programmer is not responding ».

## Contexte :

- Arduino Nano Classic
- Arduino IDE 1.8.19

## Cause possible :

Vous n'avez pas sélectionné le bon processeur.

## Solution proposée :

Dans l'IDE Arduino, Rendez-vous dans le menu Outils / Processeur puis sélectionnez le processeur qui correspond à votre version de Arduino Nano.

Notez qu'avec certains clones du Arduino Nano Classic, vous devrez choisir ATmeca328P (Old Bootloader).
