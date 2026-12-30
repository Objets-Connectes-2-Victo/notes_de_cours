---
title: "Contrôler l'accès au serveur"
---

# Contrôler l'accès au serveur

Afin d'augmenter la sécurité sur un serveur HTTP monté avec [http.server](https://docs.python.org/3/library/http.server.html), il est possible de restreindre l'accès à certaines adresses IP ciblées.

Dans le cas où une requête provient d'une adresse IP non autorisée, le serveur retournera un [code d'erreur HTTP 403](https://developer.mozilla.org/fr/docs/Web/HTTP/Status/403) - accès interdit (*forbidden*).

Pour lister les adresses autorisées, stockez-les dans un tuple. Remarquez que lorsqu'un tuple ne contient qu'un seul élément, il faut lui ajouter une virgule à la fin.

```python title="Python"
host = '0.0.0.0'
port = 8080
allowed_hosts = ('192.168.1.23',)
...
```

Dans la méthode `do_GET()`, il est désormais possible d'empêcher l'accès lorsque la requête provient d'une adresse IP non autorisée.

```python title="Python"
if self.client_address[0] not in allowed_hosts:
    self.send_error(403, "Accès interdit")
    print(f'Accès interdit à partir de {self.client_address}')
```
