---
title: "Effectuer une requête HTTP avec Arduino"
---

# Effectuer une requête HTTP avec Arduino

Le code Arduino est capable d'effectuer une requête HTTP afin d'envoyer des informations à un serveur Web. De toute évidence, vous aurez besoin de travailler avec un Arduino qui peut communiquer en Wi-Fi.

Il faudra d'abord installer la bibliothèque [ArduinoHttpClient](https://www.arduino.cc/reference/en/libraries/arduinohttpclient/).

Dans Arduino IDE, rendez-vous dans le menu Tools / Manage Libraries puis entrez `ArduinoHttpClient` dans la zone de recherche. Installez la bibliothèque ArduinoHttpClient by Arduino.

Le programme commencera par se connecter au Wi-Fi.

```cpp title="Arduino (C++)"
#include <WiFiNINA.h>
...
char ssid[] = "...";
char pass[] = "...";
int status = WL_IDLE_STATUS;
...

void setup() {
  // branchement au Wi-Fi
  while (status != WL_CONNECTED)
  {
    Serial.print("Tentative de connexion au réseau : ");
    Serial.println(ssid);
    status = WiFi.begin(ssid, pass);
  }
  Serial.print("Connexion réussie. Force du signal : ");
  Serial.println(WiFi.RSSI());
}
```

Il aura besoin de déclarer des bibliothèques supplémentaires pour effectuer la requête HTTP.

Il est d'usage de déclarer des variables globales pour retenir l'adresse IP (ou le nom de domaine) du serveur ainsi que son port.

```cpp title="Arduino (C++)"
...
#include <WiFiClient.h>
#include <ArduinoHttpClient.h>
...
char ip[] = "192.168.1.112";
int port = 80;
WiFiClient wifi;
HttpClient client = HttpClient(wifi, ip, port);

void setup() {
  ...
}

void loop() {
  int valeur = ...;
  if (...) {
    envoyer_data(valeur);
  }
}

// Fonction inspirée de https://github.com/arduino-libraries/ArduinoHttpClient/blob/master/examples/SimplePost/SimplePost.ino
void envoyer_data(int valeur) {
  Serial.print("Envoi de la valeur ");
  Serial.print(valeur);
  Serial.println(" au serveur.");

  String content_type = "application/json";
  String donnees = "{\\"valeur\\":" + String(valeur) + "}";
  client.post("/test-arduino.php", content_type, donnees);
  int etat_http = client.responseStatusCode();
  Serial.print( "Code d'état HTTP : " );
  Serial.println(etat_http);

  String reponse = client.responseBody();
  Serial.print("Réponse : ");
  Serial.println(reponse);
  delay( 30000 );   // pause de 30 secondes pour ne pas qu'il y ait trop de requêtes HTTP inutilement (oups, le montage n'est plus réactif pendant cette pause!)
}
```

Il reste maintenant à écrire [le code PHP qui réagira à cette requête](fichier-php-qui-reagit-a-une-requete-http.md).

Note : si vous recevez une réponse négative, par exemple -2, ceci indique qu'il y a eu un problème lors de la connexion au serveur.

Vous trouverez la liste de ces codes négatifs ici : h[ttps://github.com/espressif/arduino-esp32/blob/master/libraries/HTTPClient/src/HTTPClient.h#L46](https://github.com/espressif/arduino-esp32/blob/master/libraries/HTTPClient/src/HTTPClient.h#L46)
