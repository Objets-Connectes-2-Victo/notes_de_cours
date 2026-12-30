---
title: "Lecture Audio avec convertisseur audio Freenove et lecteur Carte MicroSD"
---

# Lecture Audio avec convertisseur audio Freenove et lecteur Carte MicroSD

## Lecture Audio Haute Qualité avec ArduinoSound

Ce module traite de l'utilisation du bus **I2S (Inter-IC Sound)** pour la lecture de fichiers audio stockés sur une carte SD. Contrairement au PWM, l'I2S offre une qualité sonore professionnelle en communiquant directement avec un convertisseur numérique-analogique (DAC) dédié.

### 1. Matériel requis

- **Microcontrôleur :** Arduino Nano 33 IoT (Processeur SAMD21)
- **DAC :** ES7148 (Convertisseur numérique-analogique)
- **Amplificateur :** PAM8403 (Classe D, 3W)
- **Stockage :** Module lecteur de carte MicroSD (Interface SPI)

### 2. Schéma de branchement (Pinout)

Sur l'Arduino Nano 33 IoT, les broches pour le bus I2S sont **matériellement fixes**. Il est crucial de respecter ce branchement pour que la bibliothèque puisse piloter le contrôleur DMA.

<table class="wp-block-table is-style-stripes"><thead><tr><th>Bus</th><th>Arduino Nano 33 IoT</th><th>Périphérique</th><th>Fonction</th></tr></thead><tbody><tr><td><strong>I2S</strong></td><td>A3</td><td>BCK / BCLK</td><td>Bit Clock (Horloge)</td></tr><tr><td><strong>I2S</strong></td><td>A2</td><td>LCK / LRCK / WS</td><td>Word Select (L/R)</td></tr><tr><td><strong>I2S</strong></td><td>D4</td><td>DIN / SDOUT</td><td>Data Out (Signal)</td></tr><tr><td><strong>SPI</strong></td><td>D10</td><td>CS</td><td>Chip Select (SD Card)</td></tr><tr><td><strong>SPI</strong></td><td>D13, D11, D12</td><td>SCK, MOSI, MISO</td><td>Bus de données SD</td></tr></tbody></table>

### 3. Préparation des fichiers audio

La bibliothèque `ArduinoSound` est exigeante sur le format des fichiers `.wav`. Un mauvais format entraînera un silence ou un grésillement important.

**Format recommandé :**
- **Type :** WAV (PCM linéaire, non compressé)
- **Résolution :** 16 bits (impératif pour éviter la distorsion)
- **Fréquence :** 44 100 Hz ou 48 000 Hz
- **Canaux :** Mono ou Stéréo

### 4. Code de référence

L'utilisation de la bibliothèque `ArduinoSound` permet de déléguer la gestion du tampon audio aux interruptions système, libérant ainsi du temps processeur pour d'autres tâches (ex: contrôle de moteurs).

```
\n#include <SD.h>\n#include <SPI.h>\n#include <ArduinoSound.h>\n\nconst int SD_CS_PIN = 10;\nSDWaveFile waveFile;\n\nvoid setup() {\n  Serial.begin(115200);\n  \n  // Initialisation du stockage\n  if (!SD.begin(SD_CS_PIN)) {\n    Serial.println("Erreur : Carte SD non detectee");\n    while (1);\n  }\n\n  // Chargement du fichier (doit etre a la racine)\n  waveFile = SDWaveFile("audio.wav");\n\n  if (!waveFile) {\n    Serial.println("Erreur : Format de fichier invalide");\n    while (1);\n  }\n\n  // Reglage du volume (0 a 100)\n  AudioOutI2S.volume(70);\n\n  // Lancement de la lecture en boucle\n  AudioOutI2S.loop(waveFile);\n}\n\nvoid loop() {\n  // La lecture est geree en arriere-plan par interruptions\n}\n
```

### 5. Dépannage (Troubleshooting)

- **Claquements (Clicks) :** Souvent causés par une alimentation instable. Ajoutez un condensateur de 100µF sur le 5V de l'amplificateur.
- **Grésillement :** Vérifiez que votre fichier n'est pas en 8 bits. Convertissez-le en 16 bits.
- **Silence total :** Vérifiez le branchement de la broche **D4 (DIN)** . C'est elle qui transporte les données audio vers le DAC.
