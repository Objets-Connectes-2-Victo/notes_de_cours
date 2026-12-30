---
title: "Lire les données reçues via le port série sous Arduino"
---

# Lire les données reçues via le port série sous Arduino

Pour recevoir un signal du port série en C++ sous Arduino :

```cpp title="Arduino (C++)"
if (Serial.available()) { // si au moins un caractère a été reçu du port série
    String commande = Serial.readStringUntil('\n');
    if (commande.trim() == "COMMANDE") {
        ...
    }
}
```
