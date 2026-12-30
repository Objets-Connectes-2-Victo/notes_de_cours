---
title: "Erreur « No connection adapters were found »"
---

# Erreur « No connection adapters were found »

## Problème :

Lorsque vous lancez un programme Python qui doit envoyer une requête à un serveur HTTP, vous recevez l'erreur « No connection adapters were found ».

**Résultat à l’écran**

```text
pi@raspberrypi:~ $ python3 requete_http.py
No connection adapters were found for '192.168.1.145:8080'
```

## Contexte :

- Python 3.8.5
- module requests

## Cause possible :

Le protocole pour accéder au serveur HTTP n'a pas été spécifié.

## Solution proposée :

Dans l'appel à `requests.post()`, ajoutez `http://` devant l'URL du serveur.

```python title="Python"
url = 'http://192.168.1.145:8080'
...
resultat = requests.post(url, json.dumps({...}))
```
