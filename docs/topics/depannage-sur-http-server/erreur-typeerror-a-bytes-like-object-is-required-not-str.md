---
title: "Erreur « TypeError: a bytes-like object is required, not 'str' »"
---

# Erreur « TypeError: a bytes-like object is required, not 'str' »

## Problème :

Lorsque vous tentez d'effectuer une requête GET sur votre serveur monté avec le module Python `http.serve`, rien n'apparaît à l'écran. Dans la fenêtre Terminal qui a lancé le serveur, vous voyez le message « TypeError: a bytes-like object is required, not 'str' ».

**Résultat à l’écran**

```text

```

Exception happened during processing of request from ('127.0.0.1', 58162)

Traceback (most recent call last):

File ".../socketserver.py", line 316, in _handle_request_noblock

self.process_request(request, client_address)

File ".../socketserver.py", line 347, in process_request

self.finish_request(request, client_address)

File ".../socketserver.py", line 360, in finish_request

self.RequestHandlerClass(request, client_address, self)

File .../socketserver.py", line 720, in __init__

self.handle()

File ".../server.py", line 427, in handle

self.handle_one_request()

File ".../server.py", line 415, in handle_one_request

method()

File "mon_serveur.py", line 24, in do_GET

self.wfile.write("received get request")

File ".../socketserver.py", line 799, in write

self._sock.sendall(b)

TypeError: a bytes-like object is required, not 'str'

## Contexte :

- Python 3.8.5
- module http.server

## Cause possible :

La méthode `do_GET()` retourne une chaîne de caractères alors qu'elle devrait retourner une chaîne d'octets.

## Solution proposée :

Ajustez la méthode `do_GET()` pour qu'elle convertisse la chaîne en chaîne d'octets. La méthode `encode()` est toute indiquée pour cela.

**Fichier mon_serveur.py**

```python
self.wfile.write("Ceci est une chaîne d'octets.".encode())
```

Pour que les modifications soient prises en compte, il faut arrêter le serveur en appuyant sur `Ctrl`+`C` dans la fenêtre Terminal qui a lancé le serveur.

Le serveur peut ensuite être lancé de nouveau.
