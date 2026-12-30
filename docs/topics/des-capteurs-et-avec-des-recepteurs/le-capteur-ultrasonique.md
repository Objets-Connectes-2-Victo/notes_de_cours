---
title: "Le capteur ultrasonique"
---

# Le capteur ultrasonique

Le capteur ultrasonique permet de mesurer la distance qui le sépare d'un objet.

Il envoie pour cela des ultrasons. En mesurant la vitesse de l'onde et le temps requis pour que l'onde rebondisse sur l'objet et revienne vers lui, il peut calculer la distance qui le sépare de cet objet.

![Capteur ultrasonique](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/CapteurUltrasonique.png)

## Branchements

Le capteur comporte 4 broches :

- VCC : doit recevoir une tension de 5V
- Trig : pour que le Arduino envoie un signal qui demande d'envoyer l'ultrason. On la branche sur une broche digitale du Arduino. Cette broche devra être configurée en mode OUTPUT.
- Echo : pour recevoir la valeur retournée par le capteur. On la branche sur une broche digitale du Arduino. Elle devra être configurée en mode INPUT.
- Gnd : doit être branchée à la mise à terre

Puisque le capteur fonctionne avec 5V et que le Arduino Nano IoT que j'utilise ne fournit que 3.3V, il faut utiliser une alimentation externe, par exemple un [module d'alimentation pour planche de maquettage,modulealimentation](../les-servomoteurs/controler-un-servomoteur-avec-arduino.md).

Puisque le montage utilise une source de tension externe, il ne faut pas oublier de relier la mise à terre du Arduino au rail d'alimentation négatif afin que la source d'alimentation et le Arduino partagent une masse commune.

![Capteur ultrasonique](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-BranchementsCapteurUltrasonique.png)

## Programmation

Voici un petit programme de base qui ne fait qu'afficher sur le moniteur série la distance calculée avec un objet qu'on déplace devant le capteur à ultrasons.

Les commentaires dans le code devraient être suffisants pour vous guider.

```cpp title="Arduino (C++)"
/**
 * Test du capteur ultrasonique
 * Auteur : Christiane Lagacé
 * Inspiré de https://howtomechatronics.com/tutorials/arduino/ultrasonic-sensor-hc-sr04/
 * Date : 25 janvier 2023
 */

int broche_trig = 7;
int broche_echo = 6;
long duree;
int distance;

void setup() {
  // pour pouvoir écrire sur le moniteur série
  Serial.begin(9600);
  while (!Serial);

  pinMode(LED_BUILTIN, OUTPUT);

  // fait clignoter la DEL interne du Nano 3x pour montrer que le programme démarre
  for (int i = 0; i < 3; i++) {
    digitalWrite(LED_BUILTIN, HIGH);
    delay(500);
    digitalWrite(LED_BUILTIN, LOW);
    delay(500);
  }

  // sens des broches
  pinMode(broche_trig, OUTPUT);
  pinMode(broche_echo, INPUT);
}

void loop() {
  // Pour assurer qu'il n'y a pas de signal au départ
  digitalWrite(broche_trig, LOW);
  delayMicroseconds(2);

  // Envoie un signal
  digitalWrite(broche_trig, HIGH);
  delayMicroseconds(10);
  digitalWrite(broche_trig, LOW);

  // lit la réponse du capteur
  duree = pulseIn(broche_echo, HIGH);
  // durée en microsecondes. pulseIn() attend que le signal passe de LOW à HIGH puis mesure le temps requis pour qu'il revienne à LOW
  if (!duree) {
    Serial.println("Problème de branchement / alimentation");
  } else {
    // calcule la distance en cm
    distance = duree * 0.034 / 2;   // distance en cm = duree en μs * vitesse du son en cm/μs / 2 -> il faut diviser par 2 car la durée comporte l'aller et le retour de l'onde
    Serial.print(distance);
    Serial.println(" cm");
  }

  // On doit prévoir un délai minimal avant de tenter une autre mesure
  delay(1000);
}
```
