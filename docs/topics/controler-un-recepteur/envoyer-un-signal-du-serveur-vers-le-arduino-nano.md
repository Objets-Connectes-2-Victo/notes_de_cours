---
title: "Envoyer un signal du serveur vers le Arduino Nano"
---

# Envoyer un signal du serveur vers le Arduino Nano

Lorsque le serveur (ex Raspberry Pi) rencontre une condition donnée, il peut envoyer un signal à l'objet connecté pour interagir avec un récepteur (parfois appelé *actuateur*).

Les conditions pour lancer le signal peuvent être diverses, par exemple :

- À une heure fixe
- Lorsqu'un usager fait une demande à partir d'une application mobile ou d'une page Web
- Lorsque le serveur reçoit une information donnée à partir d'un autre objet connecté

## Arduino en tant que serveur HTTP - Service Web

Il est possible d'exécuter un serveur HTTP directement sur le Arduino.  La librairie *ArduinoHttpServer* permet de mettre en place un serveur rapidement.  Installer la librairie via le *Library Manager *de l'IDE.

Deux exemples sont fournis avec la librairie via le [repo github de la librairie](https://github.com/SebastienTrottierCEGEP/ArduinoHttpServer): *HelloHttp.cpp* qui démontre l'accès  au headers, aux différentes méthodes HTTP (GET, PUT) et fait clignoter une DEL, et *HelloNoFlashNoAuthHttp.cpp* qui est plus simple.  J'ai mis en ligne une version de ce dernier qui fonctionne directement pour nous - il suffit d'ajouter le mot de passe de Domotique-Pedago:

[https://github.com/SebastienTrottierCEGEP/ArduinoHttpServer/](https://github.com/SebastienTrottierCEGEP/ArduinoHttpServer/blob/master/examples/HelloHttpNoFlashNoAuth/HelloNoFlashNoAuthHttp.cpp)

Vous pouvez utiliser Postman pour tester (sur Domotique-Pedago !): l'URL utilisé pour la requête sera affiché dans le *Serial Monitor*

### Exemple de serveur HTTP par Arduino

La documentation officielle d'Arduino donne un exemple de gestion de requête HTTP sur cette page : [https://docs.arduino.cc/tutorials/communication/wifi-nina-examples#wifinina-simple-web-server-wifi](https://docs.arduino.cc/tutorials/communication/wifi-nina-examples#wifinina-simple-web-server-wifi).

Pour afficher la page Web, il suffit d'entrer dans un navigateur l'adresse IP du Arduino, qui est d'ailleurs affichée dans le moniteur série lorsque le programme roule.

Une page Web sera affichée et offrira deux liens qui permettent d'allumer la DEL ou de l'éteindre.

Je vous recommande grandement d'utiliser *ArduinoHttpServer* pour mettre en œuvre le server web sur l'Arduino - vous n'aurez pas à préoccuper des détails d'implémentation du protocole HTTP.

## Arduino qui reçoit un signal sur son port série

Pour une plus grande sécurité, et pour ne pas à dépendre de l'accès à un réseau Wi-Fi, l'Arduino peut être contrôlé directement par un autre appareil via son port série (USB).  C'est ce qu'on a l'habitude de faire à travers notre ordinateur avec l'IDE Arduino,  mais tout appareil qui va automatiser des tâches peut être connecté à l'Arduino via son port série.  Dans le cadre de ce cours nous allons utiliser un port USB Raspberry Pi pour contacter l'Arduino Nano.

Les ordres pourront être envoyés via le port série à l'aide d'un langage comme [Python](../la-communication-serie/communication-serie-avec-python.md) ou [PHP](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/envoyer_une_commande_sur_le_port_serie_avec_php_et_fopen/).

Il est aussi possible d'utiliser une approche hybride : [appeler un script Python à partir de PHP](appeler-un-script-python-avec-php.md).  Un serveur HTTP sur le Pi, par exemple Caddy, va permettre de réagir à des requêtes HTTP via des gestionnaires PHP qui pourront appeler des script Python pour la communication série.

## Arduino qui reçoit un signal Bluetooth

Le Arduino Nano Iot 33 supporte le BLE (Bluetooth Low Energy) qui lui permet de s'inscrire comme un périphérique (par exemple auprès d'un Raspberry Pi) et de recevoir des messages de contrôle de l'hôte.  C'est moins énergivore que le Wi-Fi, ne dépend pas de l'existence d'un réseau IP, et permet plus de latitude qu'un lien série câblé.

La librairie *ArduinoBLE* permet d'utiliser la connectivité BLE du Nano IoT.  Du côté du Raspberry Pi, on peut utiliser le module *python3-bleak *pour servir d'hôte BLE.
