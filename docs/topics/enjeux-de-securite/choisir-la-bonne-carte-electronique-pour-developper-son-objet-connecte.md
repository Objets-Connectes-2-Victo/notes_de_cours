---
title: "Choisir la bonne carte électronique pour développer son objet connecté"
---

# Choisir la bonne carte électronique pour développer son objet connecté

Le côté matériel d'un objet connecté peut être la source même d'une faille de sécurité. Notamment, la carte électronique (*circuit board*) qu'il utilise pourrait compromettre la sécurité des données.

Si vous n'êtes pas ingénieur en électronique, vous avez peu de contrôle sur la sécurité des cartes électroniques. Cependant, vous avez le pouvoir de choisir une carte qui offre les mécanismes de sécurité dont vous avez besoin. Elle sera probablement plus dispendieuse mais elle donnera une valeur supérieure à votre objet connecté.

## Protection des données stockées sur la carte

Parmi les mécanismes de sécurité intéressants, il y a la protection des informations stockées sur la carte. Je m'explique. Lors de communications sécurisées, il y a un processus d'échange de clés. Si une clé est stockée sur un objet connecté, il faut s'assurer qu'il ne soit pas possible pour une tierce personne d'accéder à cette information.

Le Arduino Nano IoT est muni d'une puce [ATECC608A](https://ww1.microchip.com/downloads/en/DeviceDoc/ATECC608A-CryptoAuthentication-Device-Summary-Data-Sheet-DS40001977B.pdf) qui permet de protéger les clés qui y sont stockées. Les versions Classic et 33 BLE n'offrent pas cette protection.

## Pour plus d'information

« Top 25 IoT Development Boards In 2022 And How To Choose The Right One ». Intuz. [https://www.intuz.com/guide-on-top-iot-development-boards](https://www.intuz.com/guide-on-top-iot-development-boards)

« Security With Arduino : Atecc608a ». Instructables Circuits. [https://www.instructables.com/Secure-Communication-Arduino/](https://www.instructables.com/Secure-Communication-Arduino/)

« Securing Unprotected Devices is Essential in the IoT Age ». Electronic Design. [https://www.electronicdesign.com/technologies/iot/article/21808930/securing-unprotected-devices-is-essential-in-the-iot-age](https://www.electronicdesign.com/technologies/iot/article/21808930/securing-unprotected-devices-is-essential-in-the-iot-age)

« Data Encryption with ATECC608A and CircuitPython ». Hackster. [https://www.hackster.io/sabas1080/data-encryption-with-atecc608a-and-circuitpython-bf2e79](https://www.hackster.io/sabas1080/data-encryption-with-atecc608a-and-circuitpython-bf2e79)
