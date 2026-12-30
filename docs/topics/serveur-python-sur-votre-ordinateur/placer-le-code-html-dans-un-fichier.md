---
title: "Placer le code HTML dans un fichier"
---

# Placer le code HTML dans un fichier

À mesure que la méthode do_GET() se perfectionne, elle grossit de plus en plus et il devient difficile de s'y retrouver.

C'est pourquoi il est intéressant de placer dans un fichier le code HTML qu'elle doit retourner en réponse.

Soit le code HTML suivant :

```html title="HTML"
<!DOCTYPE html>
<html lang="fr-CA">
<head>
    <title>Mon serveur</title>
    <meta charset="UTF-8">
    <link rel='stylesheet' href='style.css' />
</head>
<body>
    <h1>{titre}</h1>
    {message}
</body>
</html>
```

Pour retourner le contenu de ce fichier dans do_GET() :

```python title="Python"
fichier = open('test.html','r').read()
fichier = fichier.format(titre='Bonjour!', message='Je proviens d\\'un fichier.') 
self.wfile.write(fichier.encode())
```
