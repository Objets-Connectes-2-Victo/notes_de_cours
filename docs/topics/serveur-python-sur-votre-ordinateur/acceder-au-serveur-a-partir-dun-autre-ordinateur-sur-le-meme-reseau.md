---
title: "Accéder au serveur à partir d'un autre ordinateur sur le même réseau"
---

# Accéder au serveur à partir d'un autre ordinateur sur le même réseau

Le rôle d'un serveur HTTP, c'est d'écouter sur un port pour savoir s'il y a des requêtes puis, après traitement, retourner une réponse, souvent sous forme de page Web.

Avec un petit serveur local monté avec le module Python [http.server](https://docs.python.org/3/library/http.server.html), les autres ordinateurs devraient normalement pouvoir envoyer une requête au serveur via l'adresse IP de l'ordinateur sur lequel le serveur est branché. N'oubliez pas d'inclure le port si le serveur écoute sur un port autre que 80, par exemple `http://192.168.1.145:8080`.

**Attention :** Attention : on parle ici d'accéder au serveur via un autre ordinateur situé sur le même réseau. Si vous désirez utiliser un ordinateur situé ailleurs, il faudra ouvrir des ports sur le routeur, ce qui est en dehors des buts de cet article.

L'adresse du serveur peut être entrée dans un navigateur sur l'ordinateur distant.

Il est également possible d'utiliser la commande `curl` à partir d'une fenêtre Terminal, toujours sur l'ordinateur distant :

```shell title="Terminal"
curl 192.168.1.145:8080
```

## Vérifier si le serveur est à l'écoute

Pour vérifier si vous pouvez vous connecter au serveur à partir d'un autre ordinateur situé sur le même réseau, vous pouvez utiliser l'utilitaire `nc` (*NetCat*). Il est installé par défaut sur la plupart des systèmes Linux et Mac. Sous Windows, vous devez le télécharger : [https://nmap.org/ncat/](https://nmap.org/ncat/).

Ouvrez une fenêtre Terminal sur cet ordinateur puis entrez la commande :

```shell title="Terminal"
nc -v 192.168.1.145 8080
```

Si la connexion est possible, vous obtiendrez ce message :

**Résultat à l’écran**

```text
pi@raspberrypi:~ $ nc -v 192.168.1.145 8080
Connection to 192.168.1.145 8080 port [tcp/http-alt] succeeded!
```

Dans le cas contraire, vous aurez plutôt ceci :

**Résultat à l’écran**

```text
pi@raspberrypi:~ $ nc -v 192.168.1.145 8080
nc: connect to 192.168.1.145 port 8080 (tcp) failed: Connection refused
```

L'utilitaire `nmap` offre une autre option pour effectuer cette vérification. Vous devez d'abord l'installer.

Sous Linux ou Mac :

```shell title="Terminal"
sudo apt-get install nmap
```

Sous Windows, il faut le télécharger : [https://nmap.org/download.html](https://nmap.org/download.html)

Entrez maintenant cette commande :

```shell title="Terminal"
nmap -p 8080 192.168.1.145
```

Si le serveur écoute sur le port, vous obtiendrez ce message.

**Résultat à l’écran**

```text
pi@raspberrypi:~ $ nmap -p 8080 192.168.1.145
Starting Nmap 7.70 ( https://nmap.org ) at 2022-01-11 09:41 EST
Nmap scan report for 192.168.1.145
Host is up (0.017s latency).
```

PORT STATE SERVICE  
8080/tcp open http-proxy

Nmap done: 1 IP address (1 host up) scanned in 0.30 seconds

Dans le cas où le serveur n'écoute pas sur ce port, vous obtiendrez plutôt :

**Résultat à l’écran**

```text
pi@raspberrypi:~ $ nmap -p 8080 192.168.1.145
Starting Nmap 7.70 ( https://nmap.org ) at 2022-01-11 09:21 EST
Nmap scan report for 192.168.1.145
Host is up (0.054s latency).
```

PORT STATE SERVICE  
8080/tcp closed http-proxy

Nmap done: 1 IP address (1 host up) scanned in 0.41 seconds

## Si le serveur n'écoute pas

Le problème c'est que parfois, le serveur n'écoute que sur 127.0.0.1 (ou localhost). C'est le cas notamment si le serveur a été lancé avec la valeur `127.0.0.1`. Pour permettre aux ordinateurs distants de s'y connecter, il faut plutôt utiliser la valeur `0.0.0.0` ou encore une valeur à blanc.

Dans cet extrait de code, `MonServeur` est une classe dérivée de `BaseHTTPRequestHandler`.

```python title="Python"
try:
    host = '0.0.0.0'    # ou host = ''
    port = 8080
    mon_serveur = HTTPServer((host, port), MonServeur)
    mon_serveur.serve_forever()
...
```
