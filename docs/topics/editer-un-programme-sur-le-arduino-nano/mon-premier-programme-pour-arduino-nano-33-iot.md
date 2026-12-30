---
title: "Mon premier programme pour Arduino Nano 33 IoT"
---

# Mon premier programme pour Arduino Nano 33 IoT

Ce premier programme ne nécessite aucun branchement sur la planche de maquettage.

Il a pour but de vous familiariser avec le processus pour coder, téléverser puis lancer un programme sur Arduino Nano 33 Iot à l'aide de Arduino IDE 2.x.

Le programme se chargera de connecter le Arduino Nano à votre réseau Wi-Fi puis à inscrire dans le moniteur série les informations sur ce réseau.

Notez que même si le Arduino Nano 33 IoT peut communiquer sans fil, il vous faudra un [câble micro-USB pouvant transférer des données](cable-usb-pour-arduino.md) afin de téléverser le programme sur le Arduino.

Commençons dès maintenant notre premier programme.

- Installez l'éditeur à partir du site officiel : [https://docs.arduino.cc/software/ide-v2](https://docs.arduino.cc/software/ide-v2)
- Dès le départ, vous aurez le squelette d'un programme Arduino. Il s'agit de [code Arduino (C++)](https://www.arduino.cc/reference/en/) .
  ```cpp title="Arduino (C++)"
  void setup() {
    // put your setup code here, to run once:
  }
  void loop() {
    // put your main code here, to run repeatedly:
  }
  ```
- Avant de brancher le Arduino Nano à votre ordinateur, rendez-vous dans le menu Tools / Port . Remarquez les ports qui sont présents lorsque l'Arduino Nano n'est pas branché. ![Ports sans le Arduino Nano](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNanoNonReconnuParIDE.png)
- Branchez le Arduino Nano à l'ordinateur à l'aide du câble micro-USB.
- Retournez dans le menu Tools / Port . Si vous avez utilisé un câble qui permet de transférer des données, il y aura une entrée de plus dans la liste des ports disponibles. Sélectionnez ce port. ![Port du Arduino Nano](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNanoReconnuParIDE.png)
- Le Arduino Nano 33 IoT contient un micrologiciel pour communiquer par Wi-Fi. Vous devez vous assurer qu'il est à jour. Rendez-vous dans le menu Tools / WiFi101 / WiFiNINA Firmware Updater puis sélectionnez Arduino Nano 33 IoT dans la liste des cartes. ![WiFiNINA Firmware Updater](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoIDE-WifiNINAFirmwareUpdater.png)
- Procédez à la mise à jour.
- Dans le haut de l'écran, dans la zone Select Board , sélectionnez le Arduino Nano 33 IoT. ![Select Board](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoIDE-SelectBoard.png)
- Vous devez installer la bibliothèque WiFiNINA dans l'IDE pour que le programme puisse l'utiliser. Rendez-vous dans le menu Tools / Manage Libraries puis entrez `wifinina` dans la zone de recherche. Installez la bibliothèque WifiNINA by Arduino . ![Installation de la bibliothèque WifiNINA](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoIDE-InstallWifiNINALibrary.png)
- Copiez maintenant ce code dans l'éditeur. Ce programme provient de la documentation Arduino : [https://docs.arduino.cc/tutorials/nano-33-iot/wifi-connection](https://docs.arduino.cc/tutorials/nano-33-iot/wifi-connection) . Prenez soin d'y entrer les informations de connexion de votre réseau Wi-Fi. Notez que le réseau doit être en 2.4 GHz pour que Arduino puisse s'y brancher.
  ```cpp title="Arduino (C++)"
  /**
   * Programme test pour brancher le Arduino Nano 33 IoT au Wi-Fi à l'aide du module NINA-W102.
   * Source : https://docs.arduino.cc/tutorials/nano-33-iot/wifi-connection
  */
  #include <WiFiNINA.h>
  char ssid[] = "...";                   // your network SSID (name)
  char pass[] = "...";                   // your network password (use for WPA, or use as key for WEP)
  int status = WL_IDLE_STATUS;           // the Wi-Fi radio's status
  int ledState = LOW;                    // ledState used to set the LED
  unsigned long previousMillisInfo = 0;  // will store last time Wi-Fi information was updated
  unsigned long previousMillisLED = 0;   // will store the last time LED was updated
  const int intervalInfo = 5000;         // interval at which to update the board information

  void setup() {
    //Initialize serial and wait for port to open:
    Serial.begin(9600);
    while (!Serial);

    // set the LED as output
    pinMode(LED_BUILTIN, OUTPUT);

    // attempt to connect to Wi-Fi network:
    while (status != WL_CONNECTED) {
      Serial.print("Attempting to connect to network: ");
      Serial.println(ssid);
      // Connect to WPA/WPA2 network:
      status = WiFi.begin(ssid, pass);

      // wait 10 seconds for connection:
      delay(10000);
    }

    // you're connected now, so print out the data:
    Serial.println("You're connected to the network");
    Serial.println("---------------------------------------");
  }

  void loop() {
    unsigned long currentMillisInfo = millis();  // check if the time after the last update is bigger the interval
    if (currentMillisInfo - previousMillisInfo >= intervalInfo) {
      previousMillisInfo = currentMillisInfo;
      Serial.println("Board Information:");
      // print your board's IP address:
      IPAddress ip = WiFi.localIP();
      Serial.print("IP Address: ");
      Serial.println(ip);

      // print your network's SSID:
      Serial.println();
      Serial.println("Network Information:");
      Serial.print("SSID: ");
      Serial.println(WiFi.SSID());

      // print the received signal strength:
      long rssi = WiFi.RSSI();
      Serial.print("signal strength (RSSI):");
      Serial.println(rssi);
      Serial.println("---------------------------------------");

      unsigned long currentMillisLED = millis();

      // measure the signal strength and convert it into a time interval
      int intervalLED = WiFi.RSSI() * -10;

      // check if the time after the last blink is bigger the interval
      if (currentMillisLED - previousMillisLED >= intervalLED) {
        previousMillisLED = currentMillisLED;

        // if the LED is off turn it on and vice-versa:
        if (ledState == LOW) {
          ledState = HIGH;
        } else {
          ledState = LOW;
        }

        // set the LED with the ledState of the variable:
        digitalWrite(LED_BUILTIN, ledState);
      }
    }
  }
  ```
- Pour compiler le code, rendez-vous dans le menu Sketch / Verify/Compile ou cliquez sur l'icône Verify dans le haut de la fenêtre : ![Icône Verify](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoIDE-IconeVerify.png)
- Une fois le code compilé avec succès, téléversez-le sur le Arduino à l'aide du menu Stetch / Upload . ou cliquez sur l'icône Compile dans le haut de la fenêtre : ![Icône Upload](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoIDE-IconeUpload.png)
- Dès qu'il est téléversé, le programme démarre. Il roulera en boucle tant que le Arduino est sous tension.
- Pour voir le résultat, ouvrez le moniteur série à l'aide du menu Tools / Serial Monitor .
- Les informations sur le réseau devrait apparaître dans le moniteur série. De plus, la DEL orangée située à côté du câble micro USB devrait clignoter. ![Sortie dans le moniteur série](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoIDE-MoniteurSerieProgrammeBranchementWiFi.png) ![DEL du Arduino](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/ArduinoNano33IoT-DEL.png)
