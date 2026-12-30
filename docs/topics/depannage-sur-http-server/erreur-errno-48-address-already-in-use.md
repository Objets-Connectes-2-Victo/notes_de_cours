---
title: "Erreur « [Errno 48] Address already in use »"
---

# Erreur « [Errno 48] Address already in use »

## Problème :

Lorsque vous tentez de lancer votre serveur monté avec le module Python `http.serve`, vous obtenez le message « [Errno 48] Address already in use ».

**Résultat à l’écran**

```text

```

Traceback (most recent call last):

File "mon_serveur.py", line 38, in <module>

HTTPServer((host, port), MonServeur).serve_forever()

File ".../socketserver.py", line 452, in __init__

self.server_bind()

File ".../server.py", line 138, in server_bind

socketserver.TCPServer.server_bind(self)

File ".../socketserver.py", line 466, in server_bind

self.socket.bind(self.server_address)

OSError: [Errno 48] Address already in use

## Contexte :

- Python 3.8.5
- module http.server

## Cause possible :

Le processus a déjà été lancé donc le port est déjà utilisé.

C'est souvent le cas lorsqu'on tente de relancer le programme après qu'il ait été arrêté de façon inappropriée, par exemple s'il a planté.

## Solution proposée :

Retrouvez le numéro du processus en cause puis arrêtez ce processus.

Par exemple, si le programme qui lance le serveur s'appelle `mon_serveur.py` :

```shell title="Terminal"
ps -ef | egrep "mon_serveur|PID"
```

**Résultat à l’écran**

```text
UID   PID  PPID   C STIME   TTY           TIME CMD
```

501 24811 52145   0  9:40   ttys001    0:00.08 .../Python mon_serveur.py

501 24928 52145   0  9:42   ttys001    0:00.00 egrep mon_serveur|PID

Dans cet exemple, la première ligne correspond au processus qui a lancé le programme.

La deuxième colonne contient le numéro du processus (PID). Pour arrêter ce processus, lancez cette commande en remplaçant le dernier chiffre par le PID à tuer.

```shell title="Terminal"
kill -9 24811
```

## Autre cause possible :

Le port est utilisé par un autre processus.

Pour le savoir, faites afficher la liste des processus qui utilisent ce port. Dans cet exemple, http.serve utilise le port 80.

```shell title="Terminal"
sudo lsof -i:80
```

**Résultat à l’écran**

```text
COMMAND  PID   USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
```

httpd   1665   root    9u  IPv6 0xaeb3201bc5b66075      0t0  TCP *:http (LISTEN)

httpd   1669 daemon    9u  IPv6 0xaeb3201bc5b66075      0t0  TCP *:http (LISTEN)

httpd   1670 daemon    9u  IPv6 0xaeb3201bc5b66075      0t0  TCP *:http (LISTEN)

httpd   1671 daemon    9u  IPv6 0xaeb3201bc5b66075      0t0  TCP *:http (LISTEN)

httpd   1672 daemon    9u  IPv6 0xaeb3201bc5b66075      0t0  TCP *:http (LISTEN)

httpd   1673 daemon    9u  IPv6 0xaeb3201bc5b66075      0t0  TCP *:http (LISTEN)

On voit ici que le port est utilisé par un autre serveur Web.

## Solution proposée :

Changez le port utilisé par votre serveur de test.

**Fichier mon_serveur.py**

```python

```

host = ''

port = 8080

HTTPServer((host, port), MonServeur).serve_forever()
