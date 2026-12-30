---
title: "Télécommande Bluetooth via BLE NUS"
---

# Télécommande Bluetooth via BLE NUS

## Télécommande Bluetooth via BLE NUS

Le service **NUS (Nordic UART Service)** est un protocole standardisé par Nordic Semiconductor pour émuler un lien série (UART) sur une connexion Bluetooth Low Energy (BLE).

**⚠️ Prérequis matériel :** Pour un fonctionnement stable du BLE avec l'Arduino Nano 33 IoT, assurez-vous que le firmware **NINA 3.x** (ou plus récent) est installé.  
  
*Arduino IDE -> Tools -> Firmware Updater*

### UUIDs Standards du Service NUS

Pour être reconnu par les applications mobiles (comme nRF Connect ou BLE Controller), le service doit utiliser les UUIDs suivants :

- **Service** : `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`
- **RX** (Réception coté robot) : `6E400002-B5A3-F393-E0A9-E50E24DCCA9E`
- **TX** (Transmission coté robot) : `6E400003-B5A3-F393-E0A9-E50E24DCCA9E`

### Implémentation avec ArduinoBLE

#### Déclaration des services et caractéristiques

```
BLEService nusService("6E400001-B5A3-F393-E0A9-E50E24DCCA9E");\nBLECharacteristic rxChar("6E400002-B5A3-F393-E0A9-E50E24DCCA9E", BLEWrite | BLEWriteWithoutResponse, 20);\nBLECharacteristic txChar("6E400003-B5A3-F393-E0A9-E50E24DCCA9E", BLENotify, 20);
```

#### Initialisation (Publicité)

Pour que le service soit visible dans la publicité Bluetooth sans connexion préalable, il faut utiliser `setAdvertisedService`.

```
void setupBLE() {\n  BLE.begin();\n  BLE.setLocalName("RobotMecanum");\n  \n  nusService.addCharacteristic(rxChar);\n  nusService.addCharacteristic(txChar);\n  BLE.addService(nusService);\n  \n  BLE.setAdvertisedService(nusService); // CRUCIAL pour la visibilité\n  BLE.advertise();\n}
```

### Réception et Traitement des Commandes

Dans la boucle principale, nous vérifions si des données ont été écrites dans la caractéristique RX.

```
void loop() {\n  BLE.poll(); // Traite les événements BLE internes\n\n  if (rxChar.written()) {\n    int len = rxChar.valueLength();\n    const uint8_t* val = rxChar.value();\n    \n    for (int i = 0; i < len; i++) {\n      char c = (char)val[i];\n      traiterCommande(c); // ex: 'F' pour Forward, 'S' pour Stop\n    }\n  }\n}
```

### Lettres de commande usuelles

La plupart des applications de contrôle RC utilisent un jeu de caractères standard pour piloter les mouvements :

- **F** (Forward) : Avancer
- **B** (Backward) : Reculer
- **L** (Left) : Translation Gauche
- **R** (Right) : Translation Droite
- **S** (Stop) : Arrêt complet
- **V** / **X** : Rotations
- **0 à 9** / **q** : Gestion de la vitesse (PWM)
- **+** / **-** : Augmenter ou diminuer la vitesse (utilisé pour mapper des boutons dans *BLE Controller* )

### Applications Mobiles recommandées

#### Pour le test et le débogage : **nRF Connect**

Cette application permet de voir les services bruts et d'envoyer manuellement des caractères dans la caractéristique RX. C'est l'outil indispensable pour vérifier que la communication fonctionne avant de configurer une interface graphique.

#### Pour le pilotage final : **BLE Controller for Arduino ESP32**

Cette application (disponible sur Android et iOS) permet de créer une interface avec des boutons personnalisés. Chaque bouton peut être configuré pour envoyer une lettre spécifique (ex: envoyer 'F' lors d'un appui et 'S' lors du relâchement). Elle fonctionne parfaitement avec le service NUS implémenté.

### Dépannage Android et "Bonding"

Android garde souvent en cache les informations de service et les clés de sécurité.

- **Erreur 133 (GATT 0x85)** : Souvent causée par un cache corrompu. Désactiver/réactiver le Bluetooth ou vider le cache de l'app système "Bluetooth" règle le problème.
- **Missing Encryption Keys** : Si l'appareil a été appairé (paired) auparavant, il faut le supprimer ("Oublier") dans les paramètres système du téléphone et dans l'appli nRF Connect avant de se reconnecter.
- **Delete Bond Information** : L'option la plus radicale dans nRF Connect pour forcer une nouvelle découverte propre des services.
