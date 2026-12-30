---
title: "La bibliothèque ArduinoJson.h"
---

# La bibliothèque ArduinoJson.h

Le format  [JSON](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/JSON_un_format_leger_pour_echanger_des_informati/), est tout indiqué pour transférer des données entre l'objet connecté et le serveur.

Nous effectuer l'encodage et le décodage dans l'objet connecté à l'aide de la bibliothèque [ArduinoJson](https://arduinojson.org/).

## Installation ArduinoJson

Pour installer cette bibliothèque dans Arduino IDE :

- Rendez-vous dans le menu Tools / Manage Libraries .
- Entrez `ArduinoJson` dans la zone de recherche.
- Installez la bibliothèque ArduinoJson by Benoit Blanchon. ![Bibliothèque ArduinoJson](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-BibliothequeArduinoJson.png)

## Utilisation

Vous devez tout d'abord inclure la bibliothèque.

**Arduino (C++)**

```
Arduino (C++)#include <ArduinoJson.h>
```

### JsonDocument

Le type [JsonDocument](https://arduinojson.org/v6/api/staticjsondocument/) représente les données que vous voulez sérialiser en JSON ou le résultat de la désérialisation d'une chaîne JSON.

### Encodage

La fonction [serializeJson()](https://arduinojson.org/v6/api/json/serializejson/) permet d'encoder des données au format JSON.

**Arduino (C++)**

```
Arduino (C++)int valeur = analogRead(broche_potentiometre);
valeur = map(valeur, pot_min, pot_max, 0, 180);String donnees_format_json;
JsonDocument doc;
doc["cle"] = valeur;
serializeJson(doc, donnees_format_json);
```

### Décodage

Lorsque le programme Arduino a en main du JSON et qu'il doit en extraire les valeurs, il lui faudra utiliser [deserializeJson()](https://arduinojson.org/v6/api/json/deserializejson/).

**Arduino (C++)**

```
Arduino (C++)JsonDocument doc_reponse;
DeserializationError erreur = deserializeJson(doc_reponse, reponse);if (erreur) {
  Serial.print("Erreur de désérialisation : ");
  Serial.println(erreur.f_str());
  return;
}int score = doc_reponse["score"];
```
