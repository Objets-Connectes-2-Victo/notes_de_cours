---
title: "Contrôler un récepteur"
---

# Contrôler un récepteur

**Exercice 5A**

Faites le nécessaire pour qu'une DEL branchée au Arduino s'allume quand le capteur ultrasonique détecte un objet à moins de 2 pouces.  L'état de la DEL doit être communiqué à chaque 20 secondes au Pi via HTTP

Créez une page Web qui rapporte l'état le plus récent de la DEL et offre un bouton pour forcer la DEL à s'éteindre immédiatement via une requête HTTP dans la direction Pi -> Arduino

**Exercice 5B**

Même chose que 5A mais vous devez utiliser la communication série en PHP au lieu d'une requête HTTP pour forcer la DEL à s'éteindre.

**Exercice 5C**

Un peu plus corsé maintenant! Supposons qu'un servomoteur soit utilisé pour ouvrir le toit d'une serre de plantation.

  - À vous de déterminer quelle position du servo indique que le toit est ouvert ou fermé.
  - Le toit doit s'ouvrir automatiquement quand un capteur de température indique qu'il fait plus de 30 degrés.
  - Il se refermera dès qu'il fait 20 degrés ou moins.
  - Vous pouvez utiliser d'autres valeurs pour faire vos tests afin que le toit s'ouvre quand vous réchauffez le capteur à l'aide de votre main.
  - Un bouton sur une page Web permettra également d'ouvrir ou de refermer le toit. Cependant, il ne sera pas possible de l'ouvrir s'il fait moins de 20 degrés ni de le refermer s'il fait plus de 30 degrés.
  - Vous devez garder une trace permanente de ce qui s'est passé. Une page Web doit pouvoir afficher les actions, par exemple :
    - Le toit s'est ouvert à 14h parce qu'il faisait 30 degrés.
    - Le toit s'est refermé à 14h15 parce qu'il faisait 29 degrés.
    - Le toit s'est ouvert à 14h45 par une demande Web alors qu'il faisait 25 degrés.
    - etc.
  - Copiez sur votre poste de travail votre site Web de même que votre fichier Caddyfile. Le senseur de température dans le kit Freenove du ESP32 est le **DHT11** Librairie Arduino: *DHT sensor library by Adafruit* Branchement: ![](../../assets/2021/12/Connection-of-Arduino-Nano-with-DHT11-sensor.png)
