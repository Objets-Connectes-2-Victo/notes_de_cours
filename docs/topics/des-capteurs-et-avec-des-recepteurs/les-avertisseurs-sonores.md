---
title: "Les avertisseurs sonores"
---

# Les avertisseurs sonores

L'avertisseur sonore, en anglais *buzzer*, est un autre composant électronique intéressant dans un système domotique.

Il pourrait être utilisé, par exemple, pour faire entendre un son lorsque la température chute en-dessous d'une valeur ciblée.

Attention : sur certains modèles d'avertisseurs sonores actifs ou passifs, le courant de 7mA fourni par exemple par Arduino Nano 33 IoT n'est pas suffisant pour qu'il émette un son audible.

Le courant de 19 mA fourni par exemple par un Arduino Nano Classic donnera quant à lui les résultats escomptés.

## Avertisseur actif vs passif

Quand on regarde un avertisseur sonore du dessus, il n'est pas possible de déterminer s'il est actif ou passif. Il faut le retourner pour faire la différence.

![Buzzer](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Buzzer.png)

### Avertisseur sonore actif

Physiquement, on reconnaît l'avertisseur sonore actif par son dessous lisse.

De plus, il y a une patte plus courte que l'autre, la patte la plus courte étant celle qu'on relie à la mise à terre.

La patte la plus longue doit, quant à elle, être reliée à une broche programmable digitale d'un Arduino ou d'un Raspberry Pi. Dès qu'un signal sera envoyé sur cette broche, un son sera émis.

![Buzzer actif](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/BuzzerActif-Dessous.png)

On retrouve parfois un autocollant avec la mention « Remove seal after washing » lors de l'achat d'un avertisseur sonore actif. Le but de cet autocollant est de protéger l'avertisseur des résidus de soudure qui pourraient nuire à son bon fonctionnement lorsqu'il est soudé à son emplacement définitif.

Au point de vue des fonctionnalités, un avertisseur sonore actif est capable d'émettre un son dès qu'il [reçoit une tension électrique,digital](envoyer-et-recevoir-des-signaux-analogiques-et-digitaux.md). Le son émis sera toujours de même fréquence et intensité.

### Avertisseur sonore passif

Un avertisseur sonore passif, pour sa part, se reconnaît à son dessous qui n'est pas complètement fermé. On y voit un peu les composantes électroniques.

Ici, il y a normalement une indication + pour marquer la patte qui doit recevoir une tension et - pour marquer la patte qui doit être reliée à la mise à terre.

![Buzzer passif](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/BuzzerPassif-Dessous.png)

Côté fonctionnalités, si vous ne faites que brancher l'avertisseur sonore passif à une source de tension et à la mise à terre, il ne se passera rien. Il faut lui envoyer un signal carré pour qu'il puisse émettre un son.

Sous Arduino, ceci peut être réalisé à l'aide de la fonction [tone()](https://www.arduino.cc/reference/en/language/functions/advanced-io/tone/).

**Arduino (C++)**

```
Arduino (C++)void loop() {
  tone(8, 262, 500); // do
  delay(600);
  tone(8, 294, 500); // ré
  delay(600);
  tone(8, 330, 500); // mi
  delay(600);
  tone(8, 349, 500); // fa
  delay(600);
  tone(8, 392, 500); // sol
  delay(600);
  tone(8, 440, 500); // la
  delay(600);
  tone(8, 494, 500); // si
  delay(600);
  tone(8, 523, 500); // do
  delay(1200);
}
```

## Pour plus d'information

« Module Buzzer ». Framboise 314. [https://www.framboise314.fr/scratch-raspberry-pi-composants/module-buzzer/](https://www.framboise314.fr/scratch-raspberry-pi-composants/module-buzzer/)
