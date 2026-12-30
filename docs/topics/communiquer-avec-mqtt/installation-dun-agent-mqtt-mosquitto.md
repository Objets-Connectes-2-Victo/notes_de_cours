---
title: "Installation d'un agent MQTT Mosquitto"
---

# Installation d'un agent MQTT Mosquitto

Pour gérer les communications, il faut avoir un agent MQTT (en anglais, *MQTT broker*), parfois appelé *courtier MQTT* ou encore *serveur MQTT*.

[Mosquitto](https://mosquitto.org/) est un agent MQTT libre et très répandu.

Il peut être installé sur Window, Linux ou MacOS.

Une fois installé, il pourra être utilisé par d'autres systèmes et périphériques peu importe sur quel système il a été installé.

Attention : je vous explique ici comment effectuer une installation de base non sécurisée. Il est important de sécuriser le tout avant de mettre le tout en production, notamment en utilisant une encryption TLS.

## Installation sous Windows

- Téléchargez Mosquitto pour Windows ici : [https://mosquitto.org/download/](https://mosquitto.org/download/) (au moment d'écrire ces lignes, le fichier à télécharger s'appelait mosquitto-2.0.14-install-windows-x64.exe ).
- Lancez l'installation en acceptant les valeurs par défaut.
- Mosquitto roule en tant que service. Pour le lancer, ouvrez les services et lancez le service nommé Mosquitto Broker .
- Vous pouvez maintenant tester votre configuration (voir plus bas).

## Installation sous Linux

- Comme pour toute installation, commencez par mettre à jour le système d'exploitation.
  ```shell title="Terminal"
  sudo apt update && sudo apt upgrade
  ```
- Vous pouvez maintenant installer Mosquitto.
  ```shell title="Terminal"
  sudo apt install -y mosquitto mosquitto-clients
  ```
- Configurez le système pour que Mosquitto soit lancé à chaque démarrage de l'ordinateur.
  ```shell title="Terminal"
  sudo systemctl enable mosquitto.service
  ```
- Vous pouvez maintenant tester votre configuration (voir plus bas).

## Installation sous Mac

- Assurez-vous que Homebrew est installé sur votre ordinateur en suivant les étapes : [https://apical.xyz/fiches/installer_un_logiciel_sur_un_mac/installation_de_homebrew](https://apical.xyz/fiches/installer_un_logiciel_sur_un_mac/installation_de_homebrew)
- Vous pouvez maintenant installer Mosquitto.
  ```shell title="Terminal"
  brew install mosquitto
  ```
- Pour lancer Mosquitto :
  ```shell title="Terminal"
  brew services restart mosquitto
  ```
- Vous pouvez maintenant tester votre configuration (voir plus bas).

## Vérifier la version installée

Pour savoir quelle version de Mosquitto est installée sur un ordinateur donné :

```shell title="Terminal"
mosquitto
```

ou, sous Mac :

```shell title="Terminal"
/usr/local/sbin/mosquitto
```

**Résultat à l’écran**

```text
monnom@MacBook-Pro-de-MonNom ~ %/usr/local/sbin/mosquitto
1641556813: mosquitto version 2.0.14 starting
1641556813: Using default config.
1641556813: Starting in local only mode. Connections will only be possible from clients running on this machine.
1641556813: Create a configuration file which defines a listener to allow remote access.
1641556813: For more details see https://mosquitto.org/documentation/authentication-methods/
1641556813: Opening ipv4 listen socket on port 1883.
1641556813: Error: Address already in use
1641556813: Opening ipv6 listen socket on port 1883.
1641556813: Error: Address already in use
```

## Tester l'installation de base

La façon typique de tester Mosquitto consiste à ouvrir deux fenêtres Terminal :

- une dans laquelle vous entrerez la commande [mosquitto_sub](https://mosquitto.org/man/mosquitto_sub-1.html) pour vous abonner à un canal ( *topic* )
- une autre dans la quelle vous utiliserez la commande [mosquitto_pub](https://mosquitto.org/man/mosquitto_pub-1.html) pour publier une information sur ce même canal

L'information publiée devrait apparaître dans la fenêtre où l'instruction d'abonnement a été faite.

Pour vous abonner au canal `test/bonjour`, entrez cette commande :

```shell title="Terminal"
mosquitto_sub -h 127.0.0.1 -t test/bonjour
```

Pour publier de l'information sur le canal test/bonjour, entrez cette commande :

```shell title="Terminal"
mosquitto_pub -h 127.0.0.1 -t test/bonjour -m "Voici mon message"
```

![Mosquitto-Test pub/sub](../../assets/2021/12/Mosquitto-TestPubSub.png)
