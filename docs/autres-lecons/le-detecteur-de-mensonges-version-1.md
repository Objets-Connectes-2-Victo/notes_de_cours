---
title: "Le détecteur de mensonges - version 1"
---

# Le détecteur de mensonges - version 1

1. Montez un détecteur de mensonges selon les instructions données ici : [https://create.arduino.cc/projecthub/BuildItDR/arduino-lie-detector-a0b914](https://create.arduino.cc/projecthub/BuildItDR/arduino-lie-detector-a0b914) . Dans un premier temps, ce détecteur ne sera pas un objet connecté. Nous le modifierons plus tard pour qu'il envoie ses valeurs à notre serveur HTTP.
2. Modifiez le programme pour que dans chaque `if` , il affiche un message de débogage. Notez que l'instruction `Serial.println()` peut afficher soit sur le traceur série, soit sur le moniteur série mais pas sur les deux en même temps.
