---
title: "Installation PiOS et configuration de base de Caddy"
---

# Installation PiOS et configuration de base de Caddy

[Caddy](https://caddyserver.com/docs/) est un serveur Web à code source ouvert écrit en [Go](https://go.dev/).

Il est réputé pour sa facilité d'utilisation et pour sa capacité à travailler par défaut avec HTTPS à l'aide de Let's Encrypt.

Projet débuté en 2014 par Matthew Holt, Caddy a été lancé en 2015 donc il est relativement nouveau sur le marché.

Caddy a été complètement réécrit en 2020. Voilà pourquoi Caddy est souvent décrit comme Caddy V2. Méfiez-vous des articles sur le Web qui datent d'avant 2020! Les différences sont importantes entre la version 1 et la version 2.

Notez que si vous recherchez un serveur Web pour gérer beaucoup de requêtes HTTP concurrentes, par exemple pour héberger un site Web de moyenne envergure, vous serez mieux servi par Apache ou par Nginx.

Par contre, si vous avez besoin d'un serveur Web performant pour un site de plus petite envergure, par exemple pour votre système domotique, Caddy sera votre meilleur ami!

Autre avantage de Caddy : contrairement au serveur Python [http.server](../serveur-python-sur-votre-ordinateur/http-server.md) souvent utilisé pour faire des tests ou pour monter de petits systèmes locaux, Caddy peut être utilisé en production de façon sécuritaire. Vos efforts de développement locaux ne seront donc pas perdus et Caddy demeure tout aussi simple à configurer.

## Installation

Caddy peut être installé sous Linux, macOS ou Windows.

### Installation de Raspberry Pi OS Lite 64-bit

- Préparer votre carte SD
  - Insérez votre carte SD dans votre portable (lecteurs disponibles)
  - Utiliser [l'utilitaire BootICE](https://www.majorgeeks.com/files/details/bootice_64_bit.html) pour reformater votre carte
  - **Attention de bien choisir votre carte dans *Destination Disk* avant de reformatter!**
  - Dans BootICE:  bouton *Parts Manager *
  - Bouton * Re-partitioning *
  - USB-HDD mode (Single Partition)
  - *File system: FAT32*
  - Vérifiez à nouveau le disque que vous formattez puis *Ok*
- Installez Raspberry Pi OS sur la carte micro SD du Raspberry Pi ( [lien](https://www.raspberrypi.com/software/) )  Utiliser la dernière version du Raspberry Pi Imager.
  - Votre Pi est un modèle 4B.
  - Sélectionnez la version Lite de PiOS (elle est suffisante pour faire rouler Caddy) -> Raspberry Pi OS (others) - **Lite 64-bit**
  - Utilisez pi<num_pi> comme nom d'hôte (ex. pi28)
  - Fournissez un nom d'utilisateur et un mot de passe
  - Pour la sélection du fuseau horaire, utilisez Ottawa comme ville
  - Configurer d'avance le réseau wifi: Domotique-Pedago
  - Sélectionner l'option pour activer SSH, utilisation d'un mot de passe
  - Ne pas activez Raspberry Pi Connect
  - Lancez l'écriture de l'image
- Insérez la carte dans le Raspberry Pi puis mettez le Pi sous tension.
- Connectez-vous au réseau wifi domotique-pedago sur votre portable
- Connectez-vous au Pi [via SSH](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/se_brancher_au_raspberry_pi_via_ssh/) .
  - ssh -l<nom usager> pi<num_pi>
    - ex.: ssh -lstrottier pi28
  - Vous pouvez aussi essayer avec pi<num_pi>.local (utilisation de mDNS pour résoudre le nom)
  - Si vous n'arrivez pas à vous connecter, branchez un écran et un clavier sur votre Pi pour vérifier votre connectivité IP avec la commande *nmtui*
  - Pour un maximum de connectivité, utilisez l'adresse IP statique qui vous a été attribuée + le default gateway pour *Domotique-Pedago*

### Arrêt du Raspberry Pi

Pour arrêter proprement votre Pi qui exécute PiOS Lite:

```shell title="Terminal"
sudo shutdown now
```

### Installation de Caddy en tant que service

- Lancez ces commandes sur le Pi [<sup>1</sup>](https://caddyserver.com/docs/install#debian-ubuntu-raspbian) :
  ```shell title="Terminal"
  sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
  curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
  curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
  sudo apt update
  sudo apt install caddy
  ```

## Lancement du serveur

Vous pouvez désormais lancer Caddy.

### Linux / PiOS

Sur un système Linux, Caddy est lancé en tant que service. Le service devrait normalement être lancé automatiquement au démarrage.

Commande pour vérifier si le service est lancé:

```shell title="Terminal"
sudo service caddy status
```

Pour le lancer manuellement:

```shell title="Terminal"
sudo service caddy start
```

Pour arrêter le service:

```shell title="Terminal"
sudo service caddy stop
```

Pour le redémarrer (arrêt + démarrage), par ex. suite à un changement de configuration:

```shell title="Terminal"
sudo service caddy restart
```

## 

**Toujours lancer caddy en tant que service sur Linux!**

## Vérifier la version installée

Après une installation, il est d'usage de vérifier la version installée.

```shell title="Terminal"
caddy version
```

```shell title="Résultat à l'écran"
~ %caddy version
v2.10.2
```

## Tester l'installation

Avec une installation sous Linux, il est possible de tester Caddy dès maintenant puisqu'un fichier de configuration a été créé de même qu'une page Web de test.

Ouvrez un navigateur sur un ordinateur connecté au même réseau que Caddy puis entrez-y le nom de l'hôte que vous avez  assigné à votre Pi - vous devrez probablement ajouter le préfixe *http:// *pour indiquer au navigateur que vous entrez directement le nom du serveur, et non un terme de recherche,  ex:

***http://pi28***

Vous verrez apparaître la page Web de base.

![Page d'accueil de Caddy](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Caddy-PageAccueilDefaut.png)

Si vous avez installé Caddy sous macOS ou sous Windows, vous devrez créer un fichier de configuration avant de tester Caddy

## Configuration de base

La configuration de Caddy peut être réalisée à l'aide de différentes techniques :

- à l'aide de l' [API REST](https://caddyserver.com/docs/api)
- à l'aide d'un [fichier JSON](https://caddyserver.com/docs/json/)
- à l'aide du [fichier nommé Caddyfile](https://caddyserver.com/docs/caddyfile)

J'ai choisi d'utiliser le fichier `Caddyfile`. Il offre l'avantage d'une syntaxe simplifiée.

### Emplacement du fichier Caddyfile {#caddyfile}

Lorsque Caddy est lancé en tant que service, le fichier Caddyfile est placé dans le dossier `/etc/caddy`.

Important : après avoir modifié le fichier Caddyfile, il faudra relancer Caddy pour que les nouvelles configurations soient prises en compte.

```

```

### Fichier Caddyfile par défaut sous Linux

Si vous avez installé Caddy sous Linux, vous avez déjà le fichier `/etc/caddy/Caddyfile`.

Voici son contenu de base.

```caddyfile title="Fichier Caddyfile"
# The Caddyfile is an easy way to configure your Caddy web server.
#
# Unless the file starts with a global options block, the first
# uncommented line is always the address of your site.
#
# To use your own domain name (with automatic HTTPS), first make
# sure your domain's A/AAAA DNS records are properly pointed to
# this machine's public IP, then replace ":80" below with your
# domain name.
:80 {
    # Set this path to your site's directory.
    root * /usr/share/caddy
    # Enable the static file server.
    file_server
    # Another common task is to set up a reverse proxy:
    # reverse_proxy localhost:8080
    # Or serve a PHP site through php-fpm:
    # php_fastcgi localhost:9000
}
# Refer to the Caddy docs for more information:
# https://caddyserver.com/docs/caddyfile
```

Notez que dans le cas où Caddy doit servir plusieurs sites Web, chaque site sera dans sa propre section entourée d'accolades.

```caddyfile title="Fichier Caddyfile"
localhost {
    respond "Hello, world!"
}

monsite.com {
    ...
}
```

NOTE: L'utilisation d'un nom de domaine qualifié (FQDN), ici *monsite.com*, active automatiquement l'utilisation de HTTPS dans caddy

On peut vérifier quels ports TCP sont utilisés par caddy à l'aide de la commande* netstat -plnt*

### Tests initiaux

Le serveur peut être testé avec la commande [curl](https://curl.se/docs/manpage.html) (*Client URL*). Le résultat sera simplement affiché dans le terminal.

```shell title="Terminal"
curl localhost
```

Si vous n'obtenez aucune réponse, ajoutez l'option `-L`. Ceci assure que curl pourra suivre une redirection. Ceci est nécessaire si Caddy effectue une redirection permanente vers https, ce qui pourrait être le cas selon vos configurations dans Caddyfile.

Notez que si vous utilisez curl pour tester Caddy alors qu'il roule en tant que service, il faudra ajouter l'option `-k` pour permettre une utilisation non sécurisée. Sans cette option, vous obtiendrez le message « curl failed to verify the legitimacy of the server and therefore could not establish a secure connection to it. ».

```shell title="Terminal"
curl -kL localhost
```

```shell title="Résultat à l'écran"
pi@raspberrypi:~ $ curl -kL localhost
<html de la page d'accueil>
```

Cet exemple est plutôt simpliste mais vous apprendrez sous peu à servir des pages Web statiques à partir de fichiers HTML et CSS et dynamiques à partir de lignes de code.

### Régler l'erreur « address already in use »

Vous pourriez obtenir ce message lorsque vous tenterez de relancer Caddy: « Error: loading initial config: loading new config: http app module: start: starting HTTP/3 QUIC listener: listen udp :443: bind: address already in use ».

Si vous rencontrez ce problème, vous devez tuer le processus qui est resté ouvert.

Pour retrouver le processus qui utilise le port 443 :

```shell title="Terminal"
sudo lsof -i:443
```

```shell title="Résultat à l'écran"
~ %sudo lsof -i:443
Password:
COMMAND   PID     USER    FD   TYPE              DEVICE   SIZE/OFF   NODE   NAME
...
caddy     95023   monnom  11u  IPv6   0x12ea1e330ec18cb1       0t0   TCP    *:https (LISTEN)
caddy     95023   monnom  12u  IPv6   0x12ea1e330eeb7d81       0t0   UDP    *:https
caddy     95023   monnom  15u  IPv6   0x12ea1e330ec22db1       0t0   TCP    localhost:https->localhost:56984 (ESTABLISHED)
```

On voit ici que le processus 95023 lancé à l'aide de la commande caddy utilise le port 443.

Pour tuer ce processus :

```shell title="Terminal"
kill -9 95023
```

## Source

1. « Install - Debian, Ubuntu, Raspbian ». Caddy. [https://caddyserver.com/docs/install#debian-ubuntu-raspbian](https://caddyserver.com/docs/install#debian-ubuntu-raspbian)

## Pour plus d'information

« Getting Started ». Caddy. [https://caddyserver.com/docs/getting-started](https://caddyserver.com/docs/getting-started)

« Command Line ». Caddy. [https://caddyserver.com/docs/command-line](https://caddyserver.com/docs/command-line)
