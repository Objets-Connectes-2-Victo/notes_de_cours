---
title: "Chiffrer les communications sans fil"
---

# Chiffrer les communications sans fil

Parmi les enjeux des objets connectés, il y a le risque que les informations captées par les objets soient interceptées par une tierce partie lors de la transmission entre l'objet connecté et le serveur, que ce soit dans un réseau local ou sur Internet.

Pour sécuriser ces communications, il est indispensable de chiffrer les données transmises. La technique à utiliser dépendra de la configuration de l'objet connecté.

## Communication Wi-Fi

Arduino Nano 33 IoT peut communiquer directement en Wi-Fi grâce à son module [NINA-W102](https://docs.arduino.cc/tutorials/nano-33-iot/WiFi_connection). Une communication Wi-Fi sera également possible pour un Nano Classic qui utilise un module Wi-Fi ou qui est branché en série à un Raspberry Pi via son câble USB.

Le chiffrement HTTPS est très utilisé pour sécuriser les communications Wi-Fi.

Ce chiffrement peut être obtenu de différentes façons :

- Utiliser notre propre autorité de certification ( *Certification Authority* ou *CA* ) pour générer un certificat TLS ( *Transport Layer Security* ) auto-signé. Notez que TLS est le successeur de SSL ( *Secure Socket Layer* ). Un certificat auto-signé n'est sécuritaire que si les informations ne transigent qu'à l'intérieur du réseau de l'entreprise. Si quelqu'un tente d'accéder au serveur à partir d'Internet, il verra un message d'avertissement sur les risques encourus. ![Votre connexion n'est pas privée](../../assets/2021/12/SSL-VotreConnexionNEstPasPrivee-300x178.png)
- Utiliser les services d'une autorité de certification reconnue pour signer le certificat TLS. Plusieurs sont payantes mais il existe une solution gratuite : [Let's Encrypt](https://letsencrypt.org/) .

## Communication Bluetooth et Bluetooth Low Energy

Depuis Bluetooth 2.1, les communications sont chiffrées dès que le pairage initial a été effectué.

Les communications Bluetooth Low Energy (BLE) sont également chiffrées.

Donc, si vous travaillez avec une version du Arduino Nano qui peut communiquer en Bluetooth ou en BLE, par exemple Arduino Nano 33 BLE et Arduino Nano 33 IoT, le chiffrement n'a pas à être réalisé manuellement.

Notez cependant que malgré le chiffrement, les communications Wi-Fi et les communications Bluetooth peuvent être piratées.

## Pour plus d'information

« Activer HTTPS sur votre serveur Web ». ArcGIS. [https://enterprise.arcgis.com/fr/web-adaptor/latest/install/iis/enable-https-on-your-web-server-server-.htm](https://enterprise.arcgis.com/fr/web-adaptor/latest/install/iis/enable-https-on-your-web-server-server-.htm)

« WiFi Vulnerabilities on ESP32/ESP8266 IoT Devices ». Micro.ai. [https://www.micro.ai/blog/wifi-vulnerabilities-on-esp32-esp8266-iot-devices](https://www.micro.ai/blog/wifi-vulnerabilities-on-esp32-esp8266-iot-devices)
