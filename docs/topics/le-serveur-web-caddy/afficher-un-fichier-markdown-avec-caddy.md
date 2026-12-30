---
title: "Afficher un fichier Markdown avec Caddy"
---

# Afficher un fichier Markdown avec Caddy

Si vous êtes un adepte du [Markdown](https://www.markdownguide.org/basic-syntax/), vous serez heureux d'apprendre que [Caddy](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/installation_et_configuration_de_base_de_caddy/) offre tout ce qu'il faut pour convertir le Markdown en HTML.

## Directive templates

Dans le fichier Caddyfile, vous devez ajouter la directive [templates](https://caddyserver.com/docs/caddyfile/directives/templates) pour indiquer à Caddy qu'il y a des parties à interpréter dans le fichier HTML.

**Fichier Caddyfile,caddyfile**

```
Fichier Caddyfile,caddyfile:80 {
    root * /var/www/monsite
    file_server
    templates
}
```

## Approche simple

L'approche la plus simple consiste à créer un fichier HTML qui contiendra un template (code entre doubles accolades) qui inclut le fichier Markdown.

**HTML**

```html
HTML<!DOCTYPE html>
<html>
<head>
<title>Mon site sous Caddy - page avec Markdown</title>
</head>
<body>
<h1>Ma page avec Markdown!</h1>
{{include "test.md" | markdown}}
</body>
</html>
```

Maintenant, créez le fichier `test.md` dans le même dossier que le fichier HTML et inscrivez-y le code Markdown désiré.

Lorsqu'un navigateur demandera à afficher la page HTML, Caddy convertira automatiquement le code Markdown en HTML.

## Approche plus intéressante

L'approche précédente est simple mais elle exige qu'on crée un fichier HTML pour chacun des fichiers Markdown.

Voici une approche qui permettra de servir n'importe quel fichier Markdown à l'aide du même fichier HTML.

Je me suis grandement inspirée de l'[approche utilisée pour la documentation officielle de Caddy](https://caddyserver.com/docs/caddyfile/directives/templates#examples).

Voici les grandes lignes de cette approche :

- Chaque fichier Markdown sera placé dans un sous-dossier. J'ai choisi de l'appeler `md` . Ce sous-dossier est directement sous la racine du site identifiée par la directive `root` .
- Pour afficher le fichier Markdown `monfichier.md` dans le navigateur, il faut utiliser un URL au format `mondomaine.loc/md/monfichier` . Notez qu'on ne doit pas mettre l'extension du fichier.
- Le fichier `Caddyfile` se chargera de rediriger toutes les requêtes qui contiennent le dossier `md` vers le fichier `markdown.html` . Cette instruction permet d'y parvenir :
  **Fichier Caddyfile**
  
  ```
  Fichier Caddyfilerewrite /md/* /markdown.html
  ```
- Le fichier `markdown.html` , situé à la racine du site, lira le nom du fichier markdown dans l'URL et il le chargera. Caddy pourra alors interpréter le code Markdown ainsi chargé.

Voici le code du fichier `markdown.html`. Remarquez que les expressions entre double-accolades sont écrites en langage Go.

**HTML**

```html
HTML{{/* Fichier markdown.html : permet de servir directement un fichier Markdown avec Caddy */}}
{{/* Ajouter cette directive dans Caddyfile : rewrite /md/* /markdown.html */}}
{{/* Pour servir le fichier monfichier.md, entrer l'URL mondomaine.loc/md/monfichier (notez : aucune extension)
{{/* Placer le fichier .md dans le sous-dossier md */}}{{/* Code emprunté (langage Go) : https://github.com/caddyserver/website/blob/master/src/docs/index.html */}}
{{$pathParts := splitList "/" .OriginalReq.URL.Path}}
{{$markdownFilename := default "index" (slice $pathParts 2 | join "/")}}
{{$markdownFilePath := printf "/md/%s.md" $markdownFilename}}
{{if not (fileExists $markdownFilePath)}}{{httpError 404}}{{end}}
{{$markdownFile := (include $markdownFilePath | splitFrontMatter)}}
{{$title := default $markdownFilename $markdownFile.Meta.title}}
{{/* Fin du code emprunté */}}<!DOCTYPE html>
<html>
<head>
<title>Mon site sous Caddy - {{$title}}</title>
</head>
<body>
<h1>Ma page avec Markdown!</h1>
{{markdown $markdownFile.Body}}
</body>
</html>
```
