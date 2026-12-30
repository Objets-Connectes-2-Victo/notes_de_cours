---
title: "Pilotage du Robot : Raspberry Pi comme Contrôleur Central"
---

# Pilotage du Robot : Raspberry Pi comme Contrôleur Central

## Pilotage du Robot : Raspberry Pi comme Contrôleur Central (Python / Bleak)

Dans cette configuration, le **Raspberry Pi** (ou votre PC) agit comme le *Central* (le maître BLE) et l'**Arduino** comme le *Peripheral* (l'esclave). On utilise la bibliothèque Python **Bleak** — multiplateforme et basée sur `asyncio` — pour initier la connexion et envoyer des commandes sur la caractéristique RX du service NUS.

**⚠️ Prérequis matériel :** Pour un fonctionnement stable du BLE avec l'Arduino Nano 33 IoT, assurez-vous que le firmware **NINA 3.x** (ou plus récent) est installé.

*Arduino IDE → Tools → Firmware Updater*

### 1. Prérequis sur le Raspberry Pi / PC

Nous utilisons la bibliothèque **Bleak**, qui fonctionne sous Linux, macOS et Windows. On l'installe dans un **environnement virtuel** pour isoler les dépendances du projet.

```
# Créer un environnement virtuel dans le dossier du projet\npython -m venv venv\n\n# Activer l'environnement (Linux / Raspberry Pi OS)\nsource venv/bin/activate\n\n# Installer Bleak\npip install bleak\n\n# Pour quitter l'environnement virtuel\ndeactivate
```

**💡 Pourquoi utiliser un `venv` ?**  
Un environnement virtuel isole les dépendances du projet du reste du système. Cela évite les conflits entre versions de bibliothèques et permet de reproduire l'environnement facilement sur une autre machine avec `pip freeze > requirements.txt`.

### 2. Configuration BlueZ sur Raspberry Pi

Sur Raspberry Pi OS, BlueZ est la pile Bluetooth système utilisée par Bleak. Quelques ajustements sont parfois nécessaires.

#### 2.1 Activer le Bluetooth au démarrage

Modifiez `/etc/bluetooth/main.conf` pour que l'adaptateur s'active automatiquement :

```
sudo nano /etc/bluetooth/main.conf
```

Dans la section `[Policy]`, ajoutez ou modifiez :

```
[Policy]\nAutoEnable=true
```

#### 2.2 Corriger les problèmes de connexion BLE (timeout de supervision)

Sur Raspberry Pi avec BlueZ, la connexion BLE peut échouer ou tomber immédiatement après avoir été établie. La cause fréquente est un **timeout de supervision BLE trop court** : la valeur par défaut (420 ms) est insuffisante pour les appareils Arduino qui ont un temps de réponse un peu plus lent.

La solution : augmenter le `ConnectionSupervisionTimeout` dans la section `[LE]` de `/etc/bluetooth/main.conf`. La valeur est en dixièmes de milliseconde — `500` correspond à **5000 ms** :

```
[LE]\nConnectionSupervisionTimeout=500
```

**⚠️ Valeur par défaut vs valeur corrigée :**
- Valeur par défaut BlueZ : `42` → 420 ms — trop court pour certains appareils
- Valeur recommandée : `500` → 5000 ms — stable avec l'Arduino Nano 33 IoT

Ce paramètre contrôle combien de temps le Raspberry Pi attend une réponse de l'appareil BLE avant de considérer la connexion comme perdue.

Redémarrez le service pour appliquer toutes les modifications :

```
sudo systemctl restart bluetooth
```

#### 2.3 Accès sans sudo

Ajoutez votre utilisateur au groupe `bluetooth` pour éviter d'utiliser `sudo` à chaque exécution :

```
sudo usermod -aG bluetooth $USER\n# Déconnectez-vous puis reconnectez-vous pour que le changement prenne effet
```

### 3. Ignorer les événements de déconnexion prématurés

Avec BlueZ sur Raspberry Pi, le callback `disconnected_callback` de Bleak peut être déclenché **avant même que la connexion soit établie**. Si on n'en tient pas compte, le programme croit que le robot s'est déconnecté alors qu'il n'a jamais été connecté.

**Solution :** un drapeau `connected` mis à `True` seulement *après* un `await client.connect()` réussi :

```
connected = [False]   # liste mutable accessible depuis la fermeture (closure)\n\ndef on_disconnect(_):\n    if connected[0]:   # ignorer si connect() n'a pas encore réussi\n        print("Connexion perdue.")\n        disconnect_event.set()\n\nclient = BleakClient(device.address, disconnected_callback=on_disconnect)\nawait client.connect()\nconnected[0] = True   # seulement ici on considère le robot comme connecté
```

**💡 Pourquoi une liste `[False]` et non une variable `False` ?**  
En Python, une fermeture (closure) ne peut pas modifier une variable locale du scope englobant si elle est de type immuable (`bool`, `int`, `str`). En utilisant une liste, on modifie le *contenu* de l'objet sans le réassigner — accessible en lecture/écriture depuis le callback.

### 4. Protocole BLE NUS (Rappel)

Le robot Arduino expose un service BLE standard appelé **Nordic UART Service (NUS)** :

- **Service UUID :** `6e400001-b5a3-f393-e0a9-e50e24dcca9e`
- **Caractéristique RX :** `6e400002-...` — le Central **écrit** des commandes vers l'Arduino
- **Caractéristique TX :** `6e400003-...` — l'Arduino **envoie** des messages de statut au Central

### 5. Code Python — Script de contrôle

Ce script scanne les périphériques BLE, se connecte au robot par son nom, s'abonne aux messages TX de l'Arduino, puis entre dans une boucle interactive de saisie de commandes.

```
import asyncio\nfrom bleak import BleakClient, BleakScanner\n\n# --- Configuration ---\nDEVICE_NAME  = "RobotProf"   # Nom BLE de l'Arduino (sensible à la casse)\n\nNUS_SERVICE_UUID = "6e400001-b5a3-f393-e0a9-e50e24dcca9e"\nRX_CHAR_UUID     = "6e400002-b5a3-f393-e0a9-e50e24dcca9e"  # Central écrit ici\nTX_CHAR_UUID     = "6e400003-b5a3-f393-e0a9-e50e24dcca9e"  # Arduino envoie ici\n\n\nasync def main():\n    print(f"Scan en cours pour '{DEVICE_NAME}'...")\n    device = await BleakScanner.find_device_by_name(DEVICE_NAME, timeout=10.0)\n\n    if device is None:\n        print(f"Périphérique '{DEVICE_NAME}' introuvable. "\n              "Vérifiez qu'il est allumé et diffuse.")\n        return\n\n    print(f"Trouvé : {device.name} [{device.address}]")\n\n    disconnect_event = asyncio.Event()\n    connected = [False]   # drapeau : connexion confirmée\n\n    def on_disconnect(_):\n        if connected[0]:   # ignorer les faux événements avant connexion\n            print("\\nConnexion BLE perdue.")\n            disconnect_event.set()\n\n    def on_tx(_, data):\n        msg = data.decode('utf-8', errors='replace').strip()\n        print(f"Arduino : {msg}")\n\n    try:\n        client = BleakClient(device.address, disconnected_callback=on_disconnect)\n        await client.connect()\n        connected[0] = True\n        print("Connecté !")\n    except Exception as e:\n        print(f"Erreur de connexion : {e}")\n        return\n\n    try:\n        # Vérifier la présence du service NUS\n        service_uuids = [s.uuid for s in client.services]\n        if NUS_SERVICE_UUID not in service_uuids:\n            print("ERREUR : Service NUS introuvable sur ce périphérique.")\n            return\n\n        # S'abonner aux messages de l'Arduino (TX)\n        await client.start_notify(TX_CHAR_UUID, on_tx)\n\n        print("""\n--- Contrôle Robot Prêt ---\n  F = Avant      B = Arrière\n  L = Gauche     R = Droite\n  V = Rot. gauche  X = Rot. droite\n  S = Stop\n  + = Vitesse +10   - = Vitesse -10\n  Q = Quitter\n---------------------------""")\n\n        loop = asyncio.get_event_loop()\n\n        while not disconnect_event.is_set():\n            # Lecture clavier sans bloquer la boucle asyncio\n            commande = await loop.run_in_executor(None, input, "Commande : ")\n            commande = commande.strip()\n\n            if disconnect_event.is_set():\n                break\n\n            if commande.upper() == 'Q':\n                print("Déconnexion.")\n                break\n\n            if commande:\n                await client.write_gatt_char(\n                    RX_CHAR_UUID,\n                    commande.encode('utf-8'),\n                    response=False\n                )\n\n    finally:\n        try:\n            await client.stop_notify(TX_CHAR_UUID)\n        except Exception:\n            pass\n        try:\n            await client.disconnect()\n        except Exception:\n            pass\n        print("Déconnecté.")\n\n\nif __name__ == "__main__":\n    asyncio.run(main())
```

### 6. Explication pas à pas

1. **`BleakScanner.find_device_by_name()`** — Effectue un scan BLE et retourne le premier périphérique dont le nom correspond. Le paramètre `timeout` fixe la durée maximale du scan en secondes.
2. **`connected[0] = True`** — Marqueur posé uniquement après un `await client.connect()` réussi. Permet au callback `on_disconnect` d'ignorer les faux événements déclenchés par BlueZ avant la connexion.
3. **`client.start_notify(TX_CHAR_UUID, on_tx)`** — Active les notifications sur la caractéristique TX : chaque message envoyé par l'Arduino déclenche `on_tx` .
4. **`loop.run_in_executor(None, input, ...)`** — Exécute la lecture clavier (bloquante) dans un thread séparé pour ne pas bloquer la boucle `asyncio` — et ainsi continuer à recevoir les notifications BLE pendant l'attente.
5. **`write_gatt_char(..., response=False)`** — Écriture sans confirmation (Write Without Response) : plus rapide, adapté aux commandes de mouvement fréquentes.
6. **Bloc `finally`** — Garantit la déconnexion propre même si une exception se produit ou si l'utilisateur appuie sur Ctrl+C.

### 7. Commandes robot disponibles

<table style="width: 100%;border-collapse: collapse;margin: 20px 0"><thead><tr style="background-color: #2196f3;color: white"><th style="padding: 8px;border: 1px solid #ddd">Commande</th><th style="padding: 8px;border: 1px solid #ddd">Action</th></tr></thead><tbody><tr><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>F</code></td><td style="padding: 8px;border: 1px solid #ddd">Avancer</td></tr><tr style="background: #f9f9f9"><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>B</code></td><td style="padding: 8px;border: 1px solid #ddd">Reculer</td></tr><tr><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>L</code></td><td style="padding: 8px;border: 1px solid #ddd">Déplacement latéral gauche</td></tr><tr style="background: #f9f9f9"><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>R</code></td><td style="padding: 8px;border: 1px solid #ddd">Déplacement latéral droit</td></tr><tr><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>V</code></td><td style="padding: 8px;border: 1px solid #ddd">Rotation gauche (sur place)</td></tr><tr style="background: #f9f9f9"><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>X</code></td><td style="padding: 8px;border: 1px solid #ddd">Rotation droite (sur place)</td></tr><tr><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>S</code></td><td style="padding: 8px;border: 1px solid #ddd">Stop</td></tr><tr style="background: #f9f9f9"><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>+</code></td><td style="padding: 8px;border: 1px solid #ddd">Augmenter la vitesse (+10, max 180)</td></tr><tr><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>-</code></td><td style="padding: 8px;border: 1px solid #ddd">Diminuer la vitesse (-10, min 80)</td></tr><tr style="background: #f9f9f9"><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>P</code></td><td style="padding: 8px;border: 1px solid #ddd">Lire le fichier audio (<code>audio.wav</code>)</td></tr><tr><td style="padding: 8px;border: 1px solid #ddd;text-align: center"><code>P:nom.wav</code></td><td style="padding: 8px;border: 1px solid #ddd">Lire un fichier audio spécifique</td></tr></tbody></table>

### 8. Dépannage

**💡 Dépannage Bluetooth sur Raspberry Pi :**
1. Vérifiez le statut du service : `sudo systemctl status bluetooth`
2. Débloquez si nécessaire : `sudo rfkill unblock bluetooth`
3. Vérifiez l'état de l'adaptateur : `hciconfig` (il devrait afficher `UP RUNNING` )
4. Si le problème persiste, redémarrez le service : `sudo systemctl restart bluetooth`

**🐍 Dépannage spécifique à Bleak :**
- **Périphérique introuvable :** Vérifiez que l'Arduino diffuse bien ( `BLE.advertise()` dans le `setup()` ) et que le nom correspond exactement (sensible à la casse).
- **Callback `on_disconnect` déclenché immédiatement :** Problème typique BlueZ — utilisez le drapeau `connected[0]` (voir section 3) pour ignorer ces faux événements.
- **Scan vide sous Linux :** Ajoutez l'utilisateur au groupe `bluetooth` : `sudo usermod -aG bluetooth $USER` , puis déconnectez-vous et reconnectez-vous.
- **`BleakError: Not connected` :** Vérifiez que vos `await` sont bien à l'intérieur du bloc de connexion.
- **Caractéristique RX non trouvée :** L'UUID dans le code Python doit correspondre exactement à celui du sketch Arduino (format minuscule avec tirets).

### 9. Exercice suggéré

Modifiez le script Python pour qu'il lise les touches du clavier **sans appuyer sur Entrée** (utilisez le module `pynput`) et envoie les commandes au robot en temps réel tant que la touche est enfoncée, puis `S` (stop) à son relâchement.

```
# Installation de pynput dans le venv\npip install pynput
```
