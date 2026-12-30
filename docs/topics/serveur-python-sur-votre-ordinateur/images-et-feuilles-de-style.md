---
title: "Images et feuilles de style"
---

# Images et feuilles de style

Selon la nature du HTML, les images sont des ressources à part entières.

Elles ne font pas partie intégrante du code HTML et elles doivent être chargées au même titre qu'un fichier .html, .js, .css ou autre.

Si vous désirez que votre serveur affiche une image en réponse à une requête HTTP, il faudra traiter cette image dans `do_GET()`.

```python title="Python"
...
elif self.path.endswith('/erreur.png'):
    self.send_response(200, "OK")
    self.send_header("Content-Type", "image/png")
    self.end_headers()
    # ouvre le fichier en lecture seule (r) et en mode binaire (b)
    self.wfile.write(open('erreur.png','rb').read())
```

Et pour que le code HTML puisse charger un fichier CSS :

```python title="Python"
...
elif self.path.endswith('/style.css'):
    self.send_response(200, "OK")
    self.send_header("Content-Type", "text/css")
    self.end_headers()
    self.wfile.write(open('style.css','rb').read())
```

Ces extraits de code pourront être perfectionnés pour permettre de travailler avec n'importe quelle image et n'importe quelle feuille de style.

De plus, le code sera plus robuste s'il commence par vérifier l'existence du fichier avant d'envoyer un code HTTP 200.
