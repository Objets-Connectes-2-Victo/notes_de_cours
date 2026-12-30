---
title: "Usager utilisé par le serveur HTTP pour accéder aux ressources"
---

# Usager utilisé par le serveur HTTP pour accéder aux ressources

Lorsqu'un serveur HTTP tente d'accéder à une ressource sur le serveur, par exemple un fichier ou un port, il travaille sous le nom d'un usager qui existe sur le système d'exploitation.

Parfois, il faut ajuster les autorisations de cet usager pour que l'opération puisse avoir lieu.

Pour connaître l'identité de cet usager, créez un petit fichier PHP sur votre serveur puis inscrivez-y le code suivant :

**PHP**

```php
PHP<?php
    echo exec("whoami");
?>
```

Faites afficher cette page Web dans un navigateur. Le nom affiché est celui avec lequel vous devez travailler.

Par exemple :

- sous Devilbox, c'est `devilbox` .
- Sous AMPPS, on obtient `www-data` .
- Sous XAMPP, ce sera `daemon` .
- Sous Caddy, on obtient `www-data` .
