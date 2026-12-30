---
title: "Contrôle de moteurs DC avec le pilote L298N"
---

# Contrôle de moteurs DC avec le pilote L298N

## Contrôle de moteurs DC avec le pilote L298N

Le module L298N est un double pont en H (H-Bridge) permettant de contrôler la vitesse et la direction de deux moteurs à courant continu.

### Principes de base du pont en H

Un pont en H permet d'inverser la polarité aux bornes d'un moteur.

- **Polarité A** : Rotation dans un sens (ex: Avant).
- **Polarité B** : Rotation dans le sens inverse (ex: Arrière).
- **Circuit ouvert** : Arrêt en roue libre.
- **Court-circuit** : Freinage électronique.

### Brochage et Signaux

Chaque canal du L298N (A et B) nécessite trois signaux de contrôle depuis l'Arduino :

<table class="wp-block-table"><thead><tr><th>Signal</th><th>Type</th><th>Rôle</th></tr></thead><tbody><tr><td><strong>EN (Enable)</strong></td><td>PWM</td><td>Contrôle la puissance (vitesse) de 0 à 255.</td></tr><tr><td><strong>IN1 / IN3</strong></td><td>Digital</td><td>Premier pôle de direction.</td></tr><tr><td><strong>IN2 / IN4</strong></td><td>Digital</td><td>Second pôle de direction.</td></tr></tbody></table>

#### Logique de direction (Table de vérité)

Pour faire tourner un moteur, les broches IN doivent être dans des états opposés :

- **Avant** : IN1 = LOW, IN2 = HIGH
- **Arrière** : IN1 = HIGH, IN2 = LOW
- **Stop** : IN1 = LOW, IN2 = LOW (ou PWM = 0)

### Implémentation logicielle (Arduino)

#### Définition des broches

Dans notre projet, nous utilisons deux modules L298N pour contrôler 4 moteurs. Voici un exemple pour un moteur :

```
#define BROCHE_MOTEUR_PWM   6   // ENA (Vitesse)\n#define BROCHE_MOTEUR_DIR1  4   // IN1 (Direction)\n#define BROCHE_MOTEUR_DIR2  5   // IN2 (Direction)
```

#### Initialisation

Toutes les broches doivent être configurées en mode sortie dans le `setup()`.

```
void setup() {\n  pinMode(BROCHE_MOTEUR_PWM, OUTPUT);\n  pinMode(BROCHE_MOTEUR_DIR1, OUTPUT);\n  pinMode(BROCHE_MOTEUR_DIR2, OUTPUT);\n}
```

#### Fonction de pilotage

La fonction suivante permet de piloter un moteur en lui passant une valeur de vitesse signée (positive pour l'avant, négative pour l'arrière).

```
void piloterMoteur(int vitesse) {\n  if (vitesse >= 0) {\n    digitalWrite(BROCHE_MOTEUR_DIR1, LOW);\n    digitalWrite(BROCHE_MOTEUR_DIR2, HIGH);\n  } else {\n    digitalWrite(BROCHE_MOTEUR_DIR1, HIGH);\n    digitalWrite(BROCHE_MOTEUR_DIR2, LOW);\n  }\n  // On applique la valeur absolue de la vitesse sur la broche PWM\n  analogWrite(BROCHE_MOTEUR_PWM, abs(vitesse));\n}
```

### Points de vigilance

- **Alimentation** : Le L298N provoque une chute de tension d'environ 2V. Assurez-vous que votre batterie a une tension suffisante pour compenser.
- **Masses communes** : Reliez toujours le `GND` de l'Arduino au `GND` du module L298N et de la batterie.
- **PWM** : Sur l'Arduino Nano 33 IoT, assurez-vous d'utiliser des broches supportant le `analogWrite()` (D2, D3, D5, D6, D9, D10, D11, D12).
