---
title: "Afficher un fichier HTML avec Caddy"
---

# Afficher un fichier HTML avec Caddy

Utiliser la directive [respond](https://caddyserver.com/docs/caddyfile/directives/respond) dans le fichier Caddyfile est bien pratique pour tester le serveur mais elle n'est pas très utile autrement.

Voyons maintenant comment configurer [Caddy](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/installation_et_configuration_de_base_de_caddy/) pour afficher un fichier HTML.

D'abord, il faut utiliser la directive [root](https://caddyserver.com/docs/caddyfile/directives/root) pour indiquer à Caddy à quel endroit les fichiers HTML seront placés.

Ensuite, il faut utiliser la directive [file_server](https://caddyserver.com/docs/caddyfile/directives/file_server) pour permettre à Caddy de servir des pages statiques.

Ici, j'ai configuré la racine pour toutes les requêtes HTTP effectuées sur le port 80.

**Fichier Caddyfile,caddyfile**

```
Fichier Caddyfile,caddyfile:80 {
    root * /var/www/monsite
    file_server
}
```

Il est désormais possible de créer dans le fichier `/var/www/monsite` le fichier HTML qui sera affiché lorsqu'on accèdera à Caddy.

Puisque cette hiérarchie de dossiers n'existe pas à prime abord, il faut la créer.

**Terminal**

```
Terminalsudo mkdir /var/www
sudo mkdir /var/www/monsite
```

Et pour créer la page HTML :

**Terminal**

```
Terminalsudo nano /var/www/monsite/index.html
```

Copiez ce texte dans le fichier :

**Fichier /var/www/monsite/index.html**

```html
Fichier /var/www/monsite/index.html<!DOCTYPE html>
<html>
<head>
<title>Mon site sous Caddy</title>
</head>
<body>
Bienvenue dans Caddy!
</body>
</html>
```

Pour tester cette page Web, entrez l'adresse `localhost` dans un navigateur sur l'ordinateur sur lequel Caddy roule ou encore entrez l'adresse IP de l'ordinateur sur lequel Caddy roule dans un navigateur sur un autre ordinateur. Vous verrez la page Web apparaître.

Vous pouvez également tester la page avec curl. Ici, pas besoin de l'option `-L` ni de l'option `-k` puisque Caddyfile a été configuré pour répondre sur le port 80 donc aucune redirection vers https.

**Terminal**

```
Terminalcurl localhost
```

Puisque le Terminal n'est pas un navigateur, vous verrez simplement apparaître à l'écran le code HTML contenu dans le fichier.

**Résultat à l'écran**

```
Résultat à l'écranpi@raspberrypi:~ $ curl localhost
<!DOCTYPE html>
<html>
<head>
<title>Mon site sous Caddy</title>
</head>
<body>
Bienvenue dans Caddy!
</body>
</html>
```

## Servir plusieurs page HTML

À partir d'ici, vous pouvez créer autant de pages HTML que désiré et les placer dans le dossier racine du site, spécifié à la directive `root` dans le fichier `Caddyfile`.

Pour afficher une page donnée, entrez son nom après localhost.

**Terminal**

```
Terminalcurl localhost/test.html
```

**Résultat à l'écran**

```
Résultat à l'écranpi@raspberrypi:~ $ curl localhost/test.html
<!DOCTYPE html>
<html>
<head>
<title>Mon site sous Caddy - test</title>
</head>
<body>
Page test
</body>
</html>
```
