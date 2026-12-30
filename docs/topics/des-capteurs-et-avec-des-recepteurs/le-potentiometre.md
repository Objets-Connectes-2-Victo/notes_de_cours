---
title: "Le potentiomètre"
---

# Le potentiomètre

Le potentiomètre est un composant électronique qui permet d'offrir une résistance variable.

La valeur de cette résistance peut être lue par programmation.

Le potentiomètre peut être utilisé par exemple pour modifier le volume, la luminosité d'une DEL ou même l'angle de rotation d'un servomoteur.

![Potentiomètre](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Potentiometre.png)

## Broches

Les trois broches des potentiomètres que l'on retrouve dans les trousses d'électronique pour amateurs sont compatibles avec les planches de maquettages.

Pour connaître le rôle de chacune, il faut placer le potentiomètre avec les broches vers le sol. Si les trois broches sont décalées, il faut placer la broche centrale le plus près de nous. Sur certains modèles, un côté du potentiomètre est strillé. C'est ce côté qu'il faut placer face à nous.

![Broches du potentiomètre](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Potentiometre-Broches.png)

Les broches de gauche et de droite sont interchangeables. L'une doit être branchée à la source de tension (VCC = Voltage at the Common Collector), l'autre à la mise à terre (GND).

La source de tension peut être de 3.3V ou de 5V.

Si vous interchangez les branchements des broches de gauche et de droite, la valeur transmise sera inversée c'est-à-dire que la position du potentiomètre qui offre la plus basse résistance offrira la plus grande et vice-versa.

La broche centrale doit être branchée à une broche analogique du Arduino. C'est sur cette broche que la valeur du potentiomètre pourra être lue.

## Programmation sur Arduino

Pour interagir avec le potentiomètre à l'aide d'un programme Arduino, il faut d'abord déclarer une variable globale pour définir le code de la broche qui recevra le signal du potentiomètre.

J'ai choisi d'utiliser la broche A2.

**Arduino (C++)**

```
Arduino (C++)int broche_potentiometre = A2;
```

Dans la fonction `loop()`, la valeur du potentiomètre peut être lue à l'aide de la fonction [analogRead()](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/).

**Arduino (C++)**

```
Arduino (C++)int valeur = analogRead(broche_potentiometre);
```

Cette fonction peut retourner une valeur située entre 0 et 1023, soit la plus grande valeur possible pour nombre non signé sur 10 bits.

Pour vérifier ce fait, faites afficher la valeur du potentiomètre dans le moniteur série. Faites tourner le potentiomètre complètement dans un sens puis complètement dans l'autre. Vous verrez dans le moniteur série les valeurs minimale et maximale possibles.

Une bonne pratique consiste à déclarer des variables globales pour contenir ces valeurs.

**Arduino (C++)**

```
Arduino (C++)int pot_min = 0;
int pot_max = 1023;
```

Une opération typique consiste à ramener la valeur analogique lue sur le potentiomètre dans la plage de valeurs à utiliser.

Par exemple, si le potentiomètre devait contrôler une composante qui doit prendre une valeur entre 0 et 100, la fonction [map()](https://www.arduino.cc/reference/en/language/functions/math/map/) convertira la valeur lue vers la plage désirée. Ainsi, une valeur de 511 dans une plage de 0 à 1023 sera convertie en 50 dans une plage de 0 à 100.

**Arduino (C++)**

```
Arduino (C++)valeur = map(valeur, pot_min, pot_max, 0, 100);
```
