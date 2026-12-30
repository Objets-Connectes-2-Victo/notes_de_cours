---
title: "Fournir le Wi-Fi au Arduino à l'aide de l'ESP8266"
---

# Fournir le Wi-Fi au Arduino à l'aide de l'ESP8266

Vous avez un projet qui nécessite plus de ressources que ce que l'ESP8266-01S peut fournir? Ce dernier pourra tout de même être utile si la carte à circuit intégré que vous avez en main n'offre pas de Wi-Fi.

Nous allons voir ici comment utiliser l'ESP8266-01S pour fournir le Wi-Fi à un Arduino Nano Classic.

## Précautions lors du montage

Lorsque vous branchez l'ESP8266-01S au Arduino Nano, vous devez convertir la tension de 5V fournie par la broche TX du Arduino en une tension de 3.3V requise par l'ESP.

Une technique simple consiste à créer un diviseur de voltage à l'aide de résistances.

La formule qui détermine la valeur des résistances à utiliser est la suivante[<sup>1</sup>](https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros#:~:text=Diviseur%20de%20tension):

Vin x R2 / (R1 + R2) = 5 x 20000 / (20000 + 10000) = 3.3v

Les valeurs de résistances sont de 1KOhm et 2KOhm.

Et voici le schéma :

![Diviseur de voltage](../../assets/2021/12/voltage-divider-circuit-300x111.png) Source : https://randomnerdtutorials.com/how-to-level-shift-5v-to-3-3v/

Notez que pour plus de stabilité, il faudrait plutôt utiliser un régulateur de tension (*level shifter*). Mais dans un contexte de test, le diviseur de voltage fera très bien l'affaire.

## Programmation de l'ESP8266

Lorsque la carte ESP8266 ne sert qu'à fournir le Wi-Fi au Arduino, il n'y a pas de programme à téléverser dessus. Le micrologiciel des commandes AT, qui est généralement installé par défaut, fait parfaitement l'affaire.

Si un autre programme y a été installé, il est possible de remettre le programme original à l'aide des instructions données ici : [https://www.electronicshub.org/update-flash-esp8266-firmware](https://www.electronicshub.org/update-flash-esp8266-firmware).

## Tests avec moniteur série

Contrairement au Arduino Nano 33 IoT, le Arduino Nano Classic n'a qu'un port série physique. Si un câble USB est branché vers l'ordinateur pour utiliser le moniteur série d'Arduino IDE, les broches RX et TX sont désactivées.

Pour permettre l'utilisation du moniteur série en même temps qu'une communication série avec un composant externe, par exemple l'ESP8266, il faudra faire appel à la bibliothèque [SoftwareSerial](https://www.arduino.cc/en/Reference/softwareSerial) qui peut configurer d'autres broches pour effectuer une communication série.

C'est donc grâce à SoftwareSerial que la broche D10 du Arduino peut jouer le rôle RX et la broche D11, le rôle TX.

Dans ce premier montage, nous allons utiliser deux sources de tension. En effet, puisque le Arduino Nano doit utiliser le câble USB pour communiquer en série avec l'ordinateur, c'est par lui qu'il sera alimenté.

L'ESP8266 sera alimenté par une source externe, ici une pile 9V.

![Branchements Nano-ESP8266 et moniteur série](../../assets/2021/12/ArduinoNanoAvecWifiESP8266EtMoniteurSerie-1024x800.png)

### Programmation du Arduino

Une fois que vous avez effectué le montage selon le schéma présenté plus haut, vous pouvez tester la communication série avec l'ESP8266 en téléversant ce programme sur le Arduino.

Pour l'utiliser, vous devez effectuer deux configurations sur le moniteur série de l'IDE Arduino :

- Le débit doit être ajusté à 115 200 baud au bas de l'écran.
- Les caractères de fin de ligne doivent être configurés à NL & CR.

![Configurations du moniteur série](../../assets/2021/12/Arduino-ConfigurationsMoniteurSerie-1024x342.png)

Voici donc le programme à téléverser sur le Arduino Nano Classic :

**C++**

```
/*
TestESP
Pour tester la communication série entre Arduino et ESP8266-01S
Paramètres : aucun
Inspiré de https://docs.arduino.cc/tutorials/nano-33-iot/ et de https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros
*/
#include <SoftwareSerial.h>

// Configuration des broches pour communication série software avec l'ESP8266
SoftwareSerial espSerial(10, 11); // RX, TX

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);
    digitalWrite(LED_BUILTIN, LOW);

    // Fait clignoter la DEL 3X pour indiquer que le programme commence
    delay(500);
    digitalWrite(LED_BUILTIN, HIGH); 
    delay(500);
    digitalWrite(LED_BUILTIN, LOW); 
    delay(500);
    digitalWrite(LED_BUILTIN, HIGH); 
    delay(500);
    digitalWrite(LED_BUILTIN, LOW); 
    delay(500);
    digitalWrite(LED_BUILTIN, HIGH); 
    delay(500);
    digitalWrite(LED_BUILTIN, LOW); 

    // Débit pour le moniteur série. Mettre la même valeur au bas de la fenêtre du moniteur série.
    Serial.begin(115200); 

    // Ajustement du débit pour communication série avec la carte ESP8266 à l'aide d'une commande AT. Source : https://arduino.stackexchange.com/questions/21316/esp8266-shows-garbage-in-serial-monitor
    espSerial.begin(115200);
    espSerial.println("AT+IPR=9600");
    delay(1000);
    espSerial.end();
    espSerial.begin(9600);
    espSerial.println("AT+GMR"); // envoie la commande au ASP8266, la sortie sera affichée dans le moniteur série grâce au code dans le loop()

    Serial.println("Pret...");

}

void loop() { 
    // Afficher sur le moniteur série le message envoyé par l'ESP8266
    if (Serial1.available()) {
        char data = Serial1.read(); // lit un octet
        Serial.write(data);
    }

    // si quelque chose a été saisi dans le moniteur série, on l'envoie à l'ESP8266
    if (Serial.available()) {
        char data = Serial.read();
        Serial1.write(data);
    }
}
```

Si vos branchements sont bien effectués et que vos composants électroniques sont fonctionnels (la carte ESP8266 est si facile à griller...), vous obtiendrez ceci dans le moniteur série.

![Sortie du programme pour tester l'ESP](../../assets/2021/12/Arduino-SortieProgrammePourTesterVersionESP8266.png)

Une fois le programme téléversé, il est possible de lancer des commandes AT manuellement dans le moniteur série de l'IDE Arduino. Vous trouverez une liste des commandes [ici](https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros#:~:text=principales%20commandes%20AT).

Par exemple, pour connaître la liste des réseaux Wi-Fi à proximité :

**Commande AT**

```
AT+CWLAP
```

À chaque commande envoyée, une toute petite DEL bleue clignotera sur l'ESP8266. La réponse de la carte sera affichée dans le moniteur série grâce aux instructions données dans la fonction loop() du programme sur le Arduino.

## Utiliser l'ESP8266 avec Arduino sans moniteur série

Une fois les tests initiaux complétés, il est possible de débrancher le câble USB. L'Arduino devra alors être alimenté par une autre source de tension. Il peut s'agir de la même qui sert à alimenter l'ESP8266.

Il aurait été possible, cette fois, d'utiliser directement les broches RX et TX du Arduino. Nous avons choisi ici de continuer de travailler avec SoftwareSerial et ainsi utiliser les broches D10 et D11.

![Branchements Nano-ESP8266 pour Wi-Fi shield](../../assets/2021/12/ArduinoNanoAvecWifiESP8266-1024x747.png)

Voici un exemple de programme à téléverser sur le Arduino Nano Classic[<sup>2</sup>](https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros#:~:text=Exemple%20complet). Il permet de tester la communication Wi-Fi en faisant appel à un API.

Pour l'utiliser, vous devez :

- entrer le SSID et le mot de passe du réseau Wi-Fi à utiliser
- entrer le nom de domaine ou l'adresse IP du serveur qu'on désire rejoindre
- ajuster la chaîne de la requête à envoyer pour rejoindre l'API

**C++**

```
/*
TestESPWifi
Pour tester la communication Wi-Fi du Arduino en passant par l'ESP8266-01S
Paramètres : aucun
Source : https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros#:~:text=Exemple%20complet
*/
#include <SoftwareSerial.h>

// On crée une communication série software pour l'ESP8266
SoftwareSerial softSerial(10, 11); // RX, TX
String SSID = "..."; // SSID du réseau Wi-Fi
String PASS = "..."; // Mot de passe Wi-Fi

void setup() {
    softSerial.begin(115200); // baudrate par défaut de l'ESP8266
    delay(100);
    // on demande à utiliser un baudrate inférieur (notre esp8266 s'est montré plus stable ainsi)
    softSerial.println("AT+CIOBAUD=9600"); 
    delay(200);
    softSerial.begin(9600);
}

void loop() {
    String temperatureSalon = String(20.12); // dans la vraie vie on utiliserait la valeur retournée par un capteur
    sendValue("MQmGBUiuXg3JNgCk", "temperature-salon", temperatureSalon);
}

void sendValue(String token, String metric, String value) {
    String host = "mondomaine.com";
    delay(100);
    // on va se connecter à un réseau existant, donc on passe en mode station
    softSerial.println("AT+CWMODE=1");
    delay(1000);
    // on se connecte au réseau
    softSerial.println("AT+CWJAP=\\""+SSID+"\\",\\""+PASS+"\\"");
    delay(10000);
    // mode "connexions multiples"
    softSerial.println("AT+CIPMUX=1");

    delay(3000);
    // on se connecte à notre serveur en TCP sur le port 80
    softSerial.println("AT+CIPSTART=4,\\"TCP\\",\\""+host+"\\",80");
    delay(1000);
    String request = "GET /iot-dashboard/write/"+token+"/"+metric+"/"+value+ " HTTP/1.0\\r\\n";
    request += "Host:"+host+"\\r\\n";
    // on donne la taille de la requête qu'on va envoyer, en ajoutant 2 car
    // println ajouter 2 caractères à la fin "\\r" et "\\n"
    softSerial.println("AT+CIPSEND=4,"+String(request.length()+2));
    delay(500);
    // on envoie la requete
    softSerial.println(request);
    delay(3000);
    // on ferme la connexion
    softSerial.println("AT+CIPCLOSE=4");
}
```

## Sources

1. « L'ESP8266, un Arduino avec Wifi pour 2€ ? - Diviseur de tension ». Fais-le toi-même. [https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros](https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros#:~:text=Diviseur%20de%20tension)

2. « L'ESP8266, un Arduino avec Wifi pour 2€ ? - Exemple complet ». Fais-le toi-même. [https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros](https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros#:~:text=Exemple%20complet)

## Pour plus d'information

« A better way to use ESP-01 as WiFi shield ». E-Thinkers. [https://www.e-tinkers.com/2020/04/a-better-way-to-use-esp-01-as-wifi-shield/](https://www.e-tinkers.com/2020/04/a-better-way-to-use-esp-01-as-wifi-shield/)

« ESP8266: HTTP POST Requests ». techtutorialsx. [https://techtutorialsx.com/2016/07/21/esp8266-post-requests/](https://techtutorialsx.com/2016/07/21/esp8266-post-requests/)

« ESP8266 HTTP(S) Response Time ». Arduino Forum. [https://forum.arduino.cc/t/esp8266-http-s-response-time/508540](https://forum.arduino.cc/t/esp8266-http-s-response-time/508540)
