---
title: "Contrôler un servomoteur avec Arduino"
---

# Contrôler un servomoteur avec Arduino

Vous souhaitez contrôler un [servomoteur](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/qu_est-ce_qu_un_servomoteur/) avec une carte Arduino?

Voici comment faire!

## Alimentation

Avant de vous lancer dans le contrôle d'un servomoteur, vous devez connaître la tension requise pour le faire tourner.

Cette information est généralement disponible dans les spécifications techniques du servomoteur sous les termes *Operating Voltage Range*.

![Spécifications techniques](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Servomoteur-OperatingVoltageRange.png)

Même si certaines cartes Arduino peuvent fournir la tension de 5V requise pour ce type de servomoteur, il est conseillé d'utiliser une source de tension externe.

C'est vrai que la tension fournie par Arduino via sa broche 5V (sur les modèles où elle est disponible) pourra faire tourner un servomoteur lorsque rien n'est attaché à son bras ou sa roue de fixation. Par contre, cela risque de ne plus fonctionner lorsque le servo tentera de faire bouger une pièce ou encore si le montage comporte plus d'un servo.

### Bloc d'alimentation à piles

Pour alimenter le servomoteur, vous pourriez utiliser, par exemple, un bloc d'alimentation qui fonctionne avec 4 piles AA.

Attention lorsque vous manipulez ce type d'équipement. J'ai fait brûler mes fils quand les deux connecteurs se sont touchés pendant un moment d'inadvertance. Court-circuit, ouch!

Heureusement que j'étais tout près pour les séparer rapidement. J'ai sauvé ma table d'une vilaine brûlure mais ces fils sont désormais inutilisables.

![Bloc d'alimentation brûlé](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/BlocAlimentationBrule.png)

### Module d'alimentation pour planche de maquettage

Une autre option intéressante est le module d'alimentation pour planche de maquettage.

Les broches de ce module sont compatibles avec la planche de maquettage.

Un gros avantage de ce module est qu'il comporte généralement un bouton pour couper l'alimentation au besoin. Pas besoin de tout débrancher.

![Module d'alimentation](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ModuleAlimentationBreadboard.png)

On le branche dans une prise de courant via un bloc d'alimentation, ce qui lui permet de fournir la tension désirée aux rails d'alimentation de la planche de maquettage.

![Bloc d'alimentation](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/BlocAlimentation.png)

Attention : le bloc d'alimentation utilisé pour brancher le module dans une prise de courant pourrait avoir une tension ajustable. Selon mes tests, la tension de ce bloc doit être réglée minimalement à 6V pour que le module fournisse une tension suffisante pour faire tourner le servo.

![Bloc d'alimentation à tension ajustable](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/BlocAlimentationTensionAjustable.png)

La tension effectivement fournie par le module d'alimentation est déterminée par la position des cavaliers (*jumper*) qui apparaissent en jaune à gauche et à droite de l'image ci-bas. Pour chaque rail d'alimentation, il est possible de choisir entre une tension de 3.3V ou de 5V.

![Bloc d'alimentation pour planche de maquettage](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/BlocAlimentationBreadboard.png)

## Les fils du servomoteur

![Trois fils](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Servomoteur-TroisFils.png)Un servomoteur comprend généralement trois fils :

- Le fil jaune (ou orange, parfois même bleu ou blanc) permet de recevoir le signal pour faire tourner le moteur.
- Le fil rouge est l'alimentation (l'alimentation est toujours le fil du centre).
- Le fil noir (ou brun) est la mise à terre.

## Les branchements

Assurez-vous que rien ne soit sous tension pendant que vous effectuez les branchements afin d'éviter les courts-circuits.

Pour brancher le servomoteur au Arduino et à la source d'alimentation, suivez ces instructions :

- Le fil du signal (jaune) doit être relié à une broche qui envoie un signal digital. J'ai choisi la broche D9.
- Le fil rouge doit être relié à la borne positive de la source.
- Le fil noir doit être relié à la mise à terre (GND) de l'Arduino ET de la source d'alimentation.

## Schéma électronique

![Schema_Servo.](../../assets/2021/12/OC2_Schema_Servo.png)

## Exemples de montages

![Branchements](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNanoIoT-BranchementsServomoteurAvecPiles.png)

Si vous travaillez avec un module d'alimentation pour planche de maquettage, les branchements ressembleront à ceci :

![Branchements](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNanoIoT-BranchementsServomoteurAvecBlocAlimentationBreadboard.png)

## Programmation

Ne mettrez rien sous tension pour l'instant.

Le contrôle du servomoteur est réalisé à l'aide de la bibliothèque [Servo.h](https://www.arduino.cc/reference/en/libraries/servo/).  Vérifiez qu'elle est installée dans l'IDE Arduino:  *Servo by Michael Margolis*

**Arduino (C++)**

```
Arduino (C++)#include <Servo.h>
```

Il faut déclarer une instance globale de cette classe (en dehors de `setup()` et de `loop()`).

**Arduino (C++)**

```
Arduino (C++)Servo mon_servo;
```

Une autre variable globale intéressante permet d'indiquer sur quelle broche le servomoteur sera branché.

**Arduino (C++)**

```
Arduino (C++)const int BROCHE_SERVO = 9;   // le servo recevra le signal de la broche D9
```

Dans la fonction `setup()`, il faut indiquer quelle broche servira à envoyer un signal au servomoteur.

**Arduino (C++)**

```
Arduino (C++)mon_servo.attach(BROCHE_SERVO);
```

Dans la fonction `loop()`, la position du moteur peut être donnée à l'aide de la méthode `write()`.

Mine de rien, cette méthode se charge d'envoyer un signal HIGH puis, après un délai précis, d'envoyer un signal LOW de façon à atteindre la position demandée (PWM - Pulse Width Modulation).

Une valeur de 90 placera l'arbre de rotation à l'angle 90 degrés, c'est-à-dire à 9h si on compare le servo à une horloge. La position 0 sera à 12h.

N'oubliez pas d'ajouter une petite pause après chaque appel à `write()` pour donner le temps au moteur de se rendre à la position demandée avant de lui donner un autre ordre. La pause pourra être plus ou moins longue selon ce que vous désirez réaliser.

**Arduino (C++)**

```
Arduino (C++)mon_servo.write(90);
delay(15);   // donne le temps au servo de se rendre à la position demandée
```

Voici un exemple simple qui déplace l'arbre du moteur à différentes positions.

**Arduino (C++)**

```
Arduino (C++)/** * Objets Connectés 2
 * Déplace l'arbre d'un servomoteur aux trois coins cardinaux disponibles, dans le sens anti-horaire puis horaire.
 * Auteurs : Christiane Lagacé et Sébastien Trottier
 * Date : Hiver 2026
 */#include <Servo.h>Servo mon_servo;const int BROCHE_SERVO = 9; // le servo recevra le signal de la broche 9void setup() {  mon_servo.attach(BROCHE_SERVO);  Serial.begin(9600);  // Attendre que le lien série soit prêt  // ATTENTION - l'onglet Serial Monitor dans Arduino IDE doit être lancé  while (!Serial);  Serial.println("Lancement du programme");}void loop() {  int positions[] = {90, 180, 90, 0};  int longueur = sizeof(positions) / sizeof(int); // nombre d'éléments dans le tableau  for (int i = 0; i < longueur; i ++) {    mon_servo.write(positions[i]);  // fait tourner le servo    Serial.println(positions[i]); // affiche la position    delay(1000); // attend une seconde  }  Serial.println("Boucle terminée.");  delay(1000); // pause avant de poursuivre pour qu'on voit bien que la boucle est terminée}
```

Branchez le Arduino à l'ordinateur à l'aide du câble USB puis téléversez-y le programme.

Ouvrez le moniteur série afin de bien voir ce qui se passe.

Mettez le servomoteur sous tension et vous verrez son arbre bouger.
