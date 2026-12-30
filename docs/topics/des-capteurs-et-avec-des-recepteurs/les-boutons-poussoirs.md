---
title: "Les boutons poussoirs"
---

# Les boutons poussoirs

Un bouton poussoir est une pièce électronique, parfois très petite, qui permet de faire passer le courant dans un circuit ou de l'arrêter.

Le modèle que j'utilise ici comporte quatre broches : deux broches placées sur deux côtés opposés du bouton.

Pour savoir quelles broches sont reliées ensemble, il faut placer le bouton de façon à ce que les broches dépassent vers le haut et vers le bas du bouton quand on le regarde du dessus. Les deux broches de gauche sont reliées entre elles, même chose pour les deux broches de droite.

J'ai illustré ceci avec des lignes rouges sur cette image.

![Bouton 4 broches](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-Bouton4Broches.png)

Lorsqu'on appuie sur le bouton, les 4 broches deviennent reliées, ce qui permet de faire passer le courant.

## Branchements de base

L'espacement entre les broches est conçu pour que le bouton soit placé avec deux broches de chaque côté de la tranchée centrale de la planche de maquettage. Donc, les deux broches de gauche sont reliées ensemble de même que les deux broches de droite. L'espacement entre les broches fait en sorte que le bouton est obligatoirement placé dans ce sens.

Normalement, on travaillera avec la broche du bas d'un des côtés et la broche du haut de l'autre côté. Autrement dit, on utilisera deux broches opposées par la diagonale.

Le montage fonctionnerait aussi si on utilisait les deux broches du bas ou les deux broches du haut. Le branchement des broches diagonales est simplement une assurance de plus qu'on est bien de chaque côté de l'ouverture du circuit quand le bouton n'est pas enfoncé.

![Bouton](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-BoutonBranchementsDiagonale.png)

## État flottant sur les broches d'entrées

Le branchement de base d'un bouton avec l'Arduino est de relier une broche du bouton à la terre et une l'autre à une broche numérique de l'Arduino. De cette manière, quand on appuie sur le bouton, la lecture de la broche digitale nous donne LOW.

Par contre, avec la configuration par défaut des broches numériques, quand le bouton n'est pas enfoncé il est dans un état indéterminé. Si on affiche sa valeur dans le moniteur série, on verra qu'il est parfois considéré comme étant enfoncé, parfois comme relâché. Pas très utile!

Pour éviter cet état flottant, il faut forcer la valeur lue sur la broche quand le bouton ne complète pas le circuit. Ceci est réalisé à l'aide d'une résistance reliée à la source de courant. De cette manière, HIGH est lue sur la broche quand le bouton n'est pas appuyé.

On a le choix entre utiliser la résistance interne du Arduino ou encore une résistance externe.

### Résistance interne

Si vous souhaitez utiliser une résistance interne, les branchements seront assez simples à réaliser.

J'ai choisi ici d'utiliser la broche numérique #10.

![Bouton qui utilise la résistance interne](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-BoutonSansResistance.png)

C'est par programmation qu'on indiquera qu'il faut utiliser la résistance interne du Arduino.

Il faut ajuster l'instruction [pinMode()](https://www.arduino.cc/reference/en/language/functions/digital-io/pinmode/) qui sert à déterminer le sens du signal.

Plutôt que d'utiliser la constante INPUT, on utilisera INPUT_PULLUP.

**Arduino (C++)**

```
Arduino (C++)pinMode(broche_bouton, INPUT_PULLUP);
```

Avec cette instruction, le bouton retournera la valeur HIGH quand il est relâché et LOW quand il est enfoncé.

### Résistance externe

Quand on utilise une résistance externe, l'instruction pinMode() doit utiliser la valeur INPUT.

**Arduino (C++)**

```
Arduino (C++)pinMode(broche_bouton, INPUT);
```

On a le choix entre une résistance tirée vers le *haut* (source de tension) ou vers le* bas* (mise à la terre).

C'est l'endroit où la résistance est branchée qui déterminera si la valeur par défaut est HIGH ou LOW.

![](../../assets/2021/12/button_03-300x133.png)

La résistance utilisée est généralement de 10kΩ. Pour comprendre les détails techniques de ce choix, je vous réfère ici : [https://makeabilitylab.github.io/physcomp/arduino/buttons.html#what-value-should-i-use-for-my-pull-down-or-pull-up-resistors](https://makeabilitylab.github.io/physcomp/arduino/buttons.html#what-value-should-i-use-for-my-pull-down-or-pull-up-resistors).

#### Tirée vers le haut

Pour que la résistance soit tirée vers le haut (donc que le bouton retourne HIGH quand il est relâché), les branchements de base seront les mêmes que si on utilise la résistance interne du Arduino.

Il faudra utiliser une troisième broche du bouton, celle qui est du même côté (ici, à gauche) que la broche qui est reliée à une broche digitale du Arduino.

On y branchera une résistance puis on la reliera à la broche 3.3V du Arduino.

![Bouton avec résistance pull-up](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-BoutonResistancePullUp.png)

#### Tirée vers le bas

Pour que la résistance soit tirée vers le bas (donc que le bouton retourne LOW quand il relâché), il faut brancher la troisième broche, celle du côté opposé à la broche digitale, directement sur la broche 3.3V du Arduino.

Du même côté que la broche digitale, on insérera la résistance entre la broche du bouton et la mise à terre.

![Bouton avec résistance pull-down](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-BoutonResistancePullDown.png)

## Programmation

Voici un petit programme qui permet d'afficher « Pressé » ou « Relâché » selon l'état du bouton.

Ce code fonctionne pour un montage avec une résistance externe tirée vers le haut.

Si vous souhaitez utiliser la résistance interne du Arduino ou encore une résistance externe tirée vers le bas, à vous d'y apporter les ajustements requis.

**Arduino (C++)**

```
Arduino (C++)/**
* Test d'un bouton qui utilise la résistance tirée vers le haut
* Auteur : Christiane Lagacé
* Inspiré de https://roboticsbackend.com/arduino-push-button-tutorial/
* Date : 26 janvier 2023 
*/int broche_bouton = 10;void setup()
{
  Serial.begin(9600);
  while (!Serial);  // fait clignoter la DEL interne du Nano 3x pour montrer que le programme démarre 
  pinMode(LED_BUILTIN, OUTPUT);  for (int i = 0; i < 3; i ++) { 
    digitalWrite(LED_BUILTIN, HIGH);
    delay(500); 
    digitalWrite(LED_BUILTIN, LOW);
    delay(500);
  }  pinMode(broche_bouton, INPUT); // si on utilisait une résistance interne, remplacer INPUT par INPUT_PULLUP
}void loop()
{
  byte etatBouton = digitalRead(broche_bouton);  if (etatBouton == LOW) { // si on utilisait une résistance tirée vers le bas, remplacer LOW par HIGH
    Serial.println("Pressé"); 
  }
  else {
    Serial.println("Relâché");
  }  delay(100);
}
```

## Pour plus d'information

« Arduino Push Button – Complete Tutorial ». The Robotics Back-End. [https://roboticsbackend.com/arduino-push-button-tutorial/](https://roboticsbackend.com/arduino-push-button-tutorial/)
