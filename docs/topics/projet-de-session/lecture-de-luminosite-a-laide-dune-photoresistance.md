---
title: "Lecture de luminosité à l'aide d'une photorésistance"
---

# Lecture de luminosité à l'aide d'une photorésistance

## Lecture de Luminosité via BLE NUS : Photo-résistance et Caractéristique de Notification

Dans ce module, on ajoute une **photo-résistance (LDR)** au montage Arduino et on transmet sa valeur en temps réel au Raspberry Pi (ou au PC) via une **caractéristique BLE de notification** intégrée dans le service NUS.

**⚠️ Prérequis :** Firmware **NINA 3.x** requis sur l'Arduino Nano 33 IoT.  
*Arduino IDE → Outils → Firmware Updater*

### 1. Rappel — Diviseur de tension avec la LDR

Une **LDR (Light Dependent Resistor)** varie sa résistance selon la lumière reçue : plus il fait clair, moins elle résiste. L'Arduino ne mesure pas une résistance directement — il mesure une **tension**. Pour convertir la variation de résistance en tension lisible, on utilise un **diviseur de tension** avec une résistance fixe de 10 kΩ.

3.3V ──[ LDR ]──┬── A1 ──[ 10 kΩ ]── GND

Le point de mesure est au **milieu** : plus la lumière est forte → la LDR résiste moins → la tension en A1 monte → `analogRead()` retourne une valeur proche de 1023.

#### 1.1 Branchement sur broche A1

<table style="width: 100%;border-collapse: collapse;margin: 20px 0"><thead><tr style="background-color: #2196f3;color: white"><th style="padding: 8px;border: 1px solid #ddd">Composant</th><th style="padding: 8px;border: 1px solid #ddd">Connexion Arduino Nano 33 IoT</th></tr></thead><tbody><tr><td style="padding: 8px;border: 1px solid #ddd">LDR — patte 1</td><td style="padding: 8px;border: 1px solid #ddd"><strong>3.3V</strong></td></tr><tr style="background: #f9f9f9"><td style="padding: 8px;border: 1px solid #ddd">LDR — patte 2</td><td style="padding: 8px;border: 1px solid #ddd"><strong>A1</strong> (point de mesure)</td></tr><tr><td style="padding: 8px;border: 1px solid #ddd">Résistance 10 kΩ — patte 1</td><td style="padding: 8px;border: 1px solid #ddd"><strong>A1</strong> (même point)</td></tr><tr style="background: #f9f9f9"><td style="padding: 8px;border: 1px solid #ddd">Résistance 10 kΩ — patte 2</td><td style="padding: 8px;border: 1px solid #ddd"><strong>GND</strong></td></tr></tbody></table>

### 2. Architecture BLE — Caractéristique de luminosité

On réutilise le **service NUS** (Nordic UART Service) déjà présent sur l'Arduino et on y ajoute une **caractéristique** dédiée à la luminosité. Ce n'est pas une caractéristique NUS standard — on utilise simplement le même service comme conteneur pour regrouper toutes les communications BLE du projet.

<table style="width: 100%;border-collapse: collapse;margin: 20px 0"><thead><tr style="background-color: #2196f3;color: white"><th style="padding: 8px;border: 1px solid #ddd">Caractéristique</th><th style="padding: 8px;border: 1px solid #ddd">UUID</th><th style="padding: 8px;border: 1px solid #ddd">Direction</th><th style="padding: 8px;border: 1px solid #ddd">Type</th></tr></thead><tbody><tr><td style="padding: 8px;border: 1px solid #ddd">RX (commandes)</td><td style="padding: 8px;border: 1px solid #ddd"><code>...0002</code></td><td style="padding: 8px;border: 1px solid #ddd">Central → Arduino</td><td style="padding: 8px;border: 1px solid #ddd">Write / WriteWithoutResponse</td></tr><tr style="background: #f9f9f9"><td style="padding: 8px;border: 1px solid #ddd">TX (statuts)</td><td style="padding: 8px;border: 1px solid #ddd"><code>...0003</code></td><td style="padding: 8px;border: 1px solid #ddd">Arduino → Central</td><td style="padding: 8px;border: 1px solid #ddd">Notify</td></tr><tr><td style="padding: 8px;border: 1px solid #ddd"><strong>LUM (luminosité)</strong></td><td style="padding: 8px;border: 1px solid #ddd"><code>...0004</code></td><td style="padding: 8px;border: 1px solid #ddd">Arduino → Central</td><td style="padding: 8px;border: 1px solid #ddd"><strong>Read + Notify</strong></td></tr></tbody></table>

L'UUID complet de la caractéristique luminosité : `6E400004-B5A3-F393-E0A9-E50E24DCCA9E`

Le type **Read + Notify** signifie que :

- Le Central peut **lire** la valeur immédiatement à la connexion ( `client.read_gatt_char()` )
- L'Arduino **notifie** automatiquement le Central chaque fois que la valeur change

### 3. Code Arduino

```
#include <ArduinoBLE.h>\n\n// --- UUIDs ---\n#define SERVICE_UUID           "6E400001-B5A3-F393-E0A9-E50E24DCCA9E"\n#define CHARACTERISTIC_RX_UUID "6E400002-B5A3-F393-E0A9-E50E24DCCA9E"\n#define CHARACTERISTIC_LUM_UUID "6E400004-B5A3-F393-E0A9-E50E24DCCA9E"\n\n// --- Service et caractéristiques ---\nBLEService customService(SERVICE_UUID);\nBLECharacteristic    rxCharacteristic(CHARACTERISTIC_RX_UUID,\n                                      BLEWrite | BLEWriteWithoutResponse, 20);\nBLEIntCharacteristic lumCharacteristic(CHARACTERISTIC_LUM_UUID,\n                                       BLERead | BLENotify);\n\n// --- État ---\nbool deviceConnected = false;\nbool needsAdvertise  = false;\n\n// --- Luminosité ---\nconst unsigned long UPDATE_INTERVAL    = 1000;  // 1 seconde entre chaque envoi\nconst int           CHANGE_THRESHOLD   = 2;     // envoyer seulement si variation >= 2%\nunsigned long       lastUpdate         = 0;\nint                 lastLumSent        = -1;\n\nvoid bleConnectHandler(BLEDevice central) {\n  deviceConnected = true;\n  needsAdvertise  = false;\n  Serial.println("BLE Connecté : " + String(central.address()));\n}\n\nvoid bleDisconnectHandler(BLEDevice central) {\n  deviceConnected = false;\n  Serial.println("BLE Déconnecté.");\n  needsAdvertise = true;\n}\n\nvoid setup() {\n  Serial.begin(115200);\n  pinMode(A1, INPUT);\n\n  if (!BLE.begin()) {\n    Serial.println("Erreur BLE !");\n    while (1);\n  }\n\n  customService.addCharacteristic(rxCharacteristic);\n  customService.addCharacteristic(lumCharacteristic);\n  BLE.addService(customService);\n\n  BLE.setLocalName("ArduinoProf");\n  BLE.setAdvertisedService(customService);\n  BLE.setEventHandler(BLEConnected,    bleConnectHandler);\n  BLE.setEventHandler(BLEDisconnected, bleDisconnectHandler);\n  BLE.advertise();\n\n  Serial.println("En attente de connexion BLE...");\n}\n\nvoid loop() {\n  BLE.poll();\n\n  if (needsAdvertise) {\n    needsAdvertise = false;\n    BLE.advertise();\n    Serial.println("En attente d'une nouvelle connexion...");\n  }\n\n  // Mise à jour de la luminosité toutes les UPDATE_INTERVAL ms\n  if (millis() - lastUpdate >= UPDATE_INTERVAL) {\n    lastUpdate = millis();\n\n    int valeurBrute  = analogRead(A1);\n    // À FAIRE: convertir en pourcentage\n\n    // Envoyer seulement si la valeur a changé d'au moins CHANGE_THRESHOLD % \n    if ( /* À FAIRE */) {\n      lumCharacteristic.writeValue(pourcentage);\n      lastLumSent = pourcentage;\n      Serial.println("Luminosité : " + String(pourcentage) + "%");\n    }\n  }\n}
```

### 4. Explication pas à pas du code Arduino

1. **`BLEIntCharacteristic lumCharacteristic(..., BLERead | BLENotify)`** Déclare une caractéristique de type entier ( `int` = 4 octets). `BLERead` permet au Central de lire la valeur à la demande ; `BLENotify` permet à l'Arduino d'envoyer automatiquement la nouvelle valeur dès qu'elle est mise à jour avec `writeValue()` .
2. **Seuil de changement (`CHANGE_THRESHOLD`)** On évite d'envoyer une notification BLE à chaque lecture si la valeur n'a pratiquement pas changé. Cela réduit le trafic BLE et économise la batterie. Un seuil de 2 % est un bon compromis entre réactivité et efficacité.
3. **`lumCharacteristic.writeValue(pourcentage)`** Met à jour la valeur de la caractéristique BLE. Si un Central est abonné aux notifications ( `start_notify` ), il reçoit automatiquement la nouvelle valeur.
4. **Réinitialisation de la publicité (`BLE.advertise()` dans `loop()`)** Après une déconnexion, l'Arduino doit relancer la publicité pour être à nouveau détectable. On utilise un drapeau `needsAdvertise` mis à `true` dans le callback de déconnexion, pour appeler `BLE.advertise()` depuis `loop()` (les appels BLE sont interdits dans les callbacks).

### 5. Code Python / Bleak — Réception des notifications

Côté Raspberry Pi (ou PC), on s'abonne aux notifications de la caractéristique LUM. Chaque fois que l'Arduino envoie une nouvelle valeur, le callback `on_lum` est appelé automatiquement.

```
import asyncio\nfrom bleak import BleakClient, BleakScanner\n\nDEVICE_NAME    = "RobotNNNN"\nLUM_CHAR_UUID  = "6e400004-b5a3-f393-e0a9-e50e24dcca9e"\n\n\ndef on_lum(characteristic, data: bytearray):\n    """Appelé automatiquement à chaque notification de luminosité."""\n    valeur = int.from_bytes(data, byteorder='little', signed=True)\n    print(f"Luminosité : {valeur}%")\n\n    if valeur >= 80:\n        print("  ⚠️  Luminosité élevée !")\n\n\nasync def main():\n    print(f"Scan en cours pour '{DEVICE_NAME}'...")\n    device = await BleakScanner.find_device_by_name(DEVICE_NAME, timeout=10.0)\n\n    if device is None:\n        print("Périphérique introuvable.")\n        return\n\n    print(f"Trouvé : {device.name} [{device.address}]")\n\n    async with BleakClient(device.address) as client:\n        print("Connecté !")\n\n        # Lecture initiale (valeur courante sans attendre une notification)\n        data = await client.read_gatt_char(LUM_CHAR_UUID)\n        valeur_init = int.from_bytes(data, byteorder='little', signed=True)\n        print(f"Luminosité initiale : {valeur_init}%")\n\n        # Abonnement aux notifications\n        await client.start_notify(LUM_CHAR_UUID, on_lum)\n        print("En écoute... (Ctrl+C pour arrêter)")\n\n        try:\n            while True:\n                await asyncio.sleep(1)\n        except KeyboardInterrupt:\n            pass\n\n        await client.stop_notify(LUM_CHAR_UUID)\n        print("Déconnecté.")\n\n\nif __name__ == "__main__":\n    asyncio.run(main())
```

### 6. Explication pas à pas du code Python

1. **`client.read_gatt_char(LUM_CHAR_UUID)`** Lecture immédiate de la valeur courante dès la connexion. Utile pour afficher la luminosité sans attendre la prochaine notification.
2. **`int.from_bytes(data, byteorder='little', signed=True)`** La caractéristique `BLEIntCharacteristic` d'Arduino envoie un entier 32 bits en *little-endian* (octet de poids faible en premier). Python doit décoder ces 4 octets avec `byteorder='little'` .
3. **`client.start_notify(LUM_CHAR_UUID, on_lum)`** Active les notifications GATT sur la caractéristique. À chaque appel de `lumCharacteristic.writeValue()` côté Arduino, `on_lum` est appelé automatiquement.
4. **`await asyncio.sleep(1)`** dans la boucle principale Laisse la boucle `asyncio` libre de traiter les événements BLE entrants (notifications) pendant que le script "attend".

### 7. Concepts clés pour les étudiants

- **Read vs Notify :** *Read* = le Central demande la valeur quand il le souhaite (polling). *Notify* = l'Arduino envoie la valeur automatiquement quand elle change (push). Pour un capteur en temps réel, *Notify* est toujours préférable.
- **BLEIntCharacteristic vs BLECharacteristic :** `BLEIntCharacteristic` est un type spécialisé d'Arduino qui gère automatiquement la sérialisation d'un entier 32 bits. Côté Python, il faut décoder manuellement les 4 octets reçus.
- **Seuil de déclenchement :** Tester la variation de luminosité avant d'envoyer évite de saturer le canal BLE avec des micro-variations. C'est une bonne pratique pour tout capteur analogique transmis par BLE. *.writeValue() * envoie toujours la valeur, même si elle n'a pas changée depuis le dernier appel.
- **Callbacks interdits dans les callbacks BLE :** Sur Arduino, ne jamais appeler `BLE.advertise()` , `delay()` , ou toute opération BLE directement depuis un handler `BLEConnected` / `BLEDisconnected` . Utiliser un drapeau et traiter dans `loop()` .

```

```
