---
title: "Gérer les codes d'erreur HTTP avec Caddy"
---

# Gérer les codes d'erreur HTTP avec Caddy

Lorsqu'une erreur survient sur un site Web, que ce soit une erreur 404, 500 ou autre, elle peut être gérée par le site Web à l'aide du langage de programmation du site, par exemple PHP.

Mais si le site ne la gère pas, il est possible de demander au serveur de la gérer.

Voici comment le faire avec Caddy.

À l'intérieur des accolades d'un site, il faut définir une directive [handle_errors](https://caddyserver.com/docs/caddyfile/directives/handle_errors).

Dans cette directive, il faut définir quelles erreurs doivent être traitées et qu'est-ce qui doit être fait pour chacune.

Dans cet exemple, les erreurs 404 et 500 afficheront respectivement les pages `404.html` et `500.html`. Il ne faut pas oublier de répéter la directive [file_server](https://caddyserver.com/docs/caddyfile/directives/file_server) pour que la page puisse être affichée.

Toujours dans cet exemple, si un autre code d'erreur survient, le site affichera simplement un texte statique.

Le traitement des erreurs 404 nécessite une attention particulière lorsque [les modules PHP sont chargés](installer-php-sur-un-serveur-caddy.md) et qu'il y a un fichier `index.php` à la racine du site Web. Par défaut, les erreurs 404 seront redirigées vers ce fichier.

Pour qu'elles soient correctement redirigées vers une page d'erreur 404, il faut ajouter une directive [try_files](https://caddyserver.com/docs/caddyfile/directives/try_files) qui accompagne le chargement des modules PHP. On y précisera quels sont les fichiers par défaut (`index.html` et `index.php`) puis on lèvera une erreur 404 si la page demandée n'existe pas.

Cette erreur sera rattrapée dans la directive `handle_errors` plus bas.

**handle_response **doit être utilisé pour les erreurs 500 parce que le relai d'un requête vers un proxy (ici le php_fastcgi) est considéré un succès (et pas géré par handle_errors), même si le statut retourné par le proxy est un 5XX finalement.

**Fichier Caddyfile,caddyfile**

```
Fichier Caddyfile,caddyfile:80 {
    ...    php_fastcgi unix//run/php/phpVOTREVERSION-fpm.sock {
        try_files {path} {path}/index.html {path}/index.php =404        @error500 status 500
        handle_response @error500 {
            rewrite * /500.html
            file_server
        }
    }    handle_errors {
        @404 expression `{err.status_code} == 404`
        handle @404 {
            rewrite * /404.html
            file_server
        }        handle {
            respond "Erreur non gérée" 
        }
    }
}
```

## Erreur 404

Une erreur 404 survient lorsqu'une requête HTTP fait appel à une ressource inexistante.

Voici un exemple simpliste du contenu du fichier 404.html. À vous de l'adapter afin de respecter [les caractéristiques d'une bonne page d'erreur 404](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/Caracteristiques_d_une_page_d_erreur_404/), par exemple :

- Afficher un message clair indiquant que la ressoure demandée n'existe pas.
- Proposer un lien vers la page d'accueil.
- Afficher un plan du site pour permettre à l'internaute de voir l'ensemble des pages disponibles.

**Fichier 404.html**

```html
Fichier 404.html<!DOCTYPE html>
<html>
<head>
<title>Mon site sous Caddy - ressource introuvable</title>
</head>
<body>
Ressource introuvable!
</body>
</html>
```

## Erreur 500

Une erreur 500 survient lorsque le site plante.

Ici encore, il faut respecter [les caractéristiques d'une bonne page d'erreur 500](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/Caracteristiques_d_une_page_d_erreur_500/), par exemple :

- Afficher un message convivial.
- Proposer un lien vers la page d'accueil.
- Journaliser l'erreur dans un fichier sécurisé sur le serveur et possiblement en informer le webmestre par courriel.

## Pour plus d'information

« handle_errors ». Caddy. [https://caddyserver.com/docs/caddyfile/directives/handle_errors](https://caddyserver.com/docs/caddyfile/directives/handle_errors)

« Caddy server recipes - Showing an error page on errors ». D. Bohdan.. [https://dbohdan.com/caddy#showing-an-error-page-on-errors](https://dbohdan.com/caddy#showing-an-error-page-on-errors)
