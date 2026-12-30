---
title: "Ajouter des actions accessibles via l'URL"
---

# Ajouter des actions accessibles via l'URL

Comment faire pour que le serveur monté avec `http.serve` puisse réagir à différents scénarios?

Une solution consiste à ajouter des dossiers virtuels dans l'URL et à réagir à ces dossiers dans la méthode `do_GET()`.

La méthode `path.endswith()` permetttra de vérifier par quoi se termine l'URL.

```python title="Python"
if self.path.endswith("/bonjour"):
    self._set_headers()
    self.wfile.write("Vous êtes sur la page Bonjour!".encode())
```

Dans le cas où l'URL ne correspond à aucun scénario prévu, le serveur pourra lever une exception `IOError`.

```python title="Python"
if self.path.endswith("/bonjour"):
    ...
elif ...:
    ...
else:
    raise IOError
```

Le `except IOError` se chargera alors de réagir de façon appropriée.
