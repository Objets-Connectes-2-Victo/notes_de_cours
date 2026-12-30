---
title: "Appeler un script Python avec PHP"
---

# Appeler un script Python avec PHP

Un programme PHP peut exécuter différentes commandes sur le serveur comme si elles avaient été entrées dans une fenêtre Terminal.

Ceci permet au programme PHP d'appeler un script Python pour effectuer diverses tâches système, par exemple pour envoyer des informations sur le port série.

**Attention :** Il faut toujours préciser le chemin complet du script Python.

## Sécurité

Il est important de protéger le système contre d'éventuelles attaques lorsque la commande à exécuter contient des variables.

Il s'agit de « nettoyer » les variables afin qu'un usager ne puisse pas trafiquer la commande. En anglais, on dira *sanitize inputs*.

Dans le cas où la commande peut accepter plusieurs paramètres, il faut la protéger à l'aide de la fonction PHP [escapeshellcmd()](https://www.php.net/manual/fr/function.escapeshellcmd.php).

```php title="PHP"
<?php
$commande = escapeshellcmd("ls $dossiers");
```

Dans le cas où il ne doit pas y avoir plus d'un paramètre, il faut le protéger à l'aide de la fonction PHP [escapeshellarg()](https://www.php.net/manual/fr/function.escapeshellarg.php).

```php title="PHP"
<?php
$commande = 'ls ' . escapeshellarg($dossier);
```

Dans tous les cas, il est impératif de n'accepter que le ou les paramètres valides.

```php title="PHP"
<?php
$dossiersPermis = ['jokes', 'logos', 'tempo'];
if (in_array($dossier, $dossiersPermis)) {
    $commande = escapeshellcmd("ls $dossier");
}
```

Une fois sécurisée, la commande pourra être exécutée à l'aide de la fonction PHP [shell_exec()](https://www.php.net/manual/fr/function.shell-exec.php).

## Exécuter en précisant python3 devant le nom du fichier Python

Un script Python peut être exécuté en ajoutant la commande `python3` devant son nom.

```php title="PHP"
<?php
$commande = escapeshellcmd("python3 /chemin/mon_script.py $parametres");
$output = shell_exec($commande);
echo $output;
```

## Lancer un fichier Python exécutable

Cette technique devrait être privilégiée.

- Le script Python doit avoir un [shebang](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/Shebang_ou_hash_bang/) approprié. Important : le shebang doit utiliser un chemin disponible pour l'[usager que le serveur HTTP utilise pour accéder aux ressources](usager-utilise-par-le-serveur-http-pour-acceder-aux-ressources.md). C'est pourquoi il faut laisser le système trouver ce chemin à partir de la variable d'environnement $PATH. Ceci est réalisé à l'aide de ce shebang : Remarquez qu'il n'y a pas de barre oblique avant le mot `python3`. Si le shebang utilise un chemin non disponible pour cet usager, vous obtiendrez une erreur semblable à ceci dans le fichier journal de PHP : « WARNING: [pool www] child 634 said into stderr: "sh: 1: /var/www/monsite/serie.py: Permission denied" ».
  ```python title="Python"
  #!/usr/bin/env python3
  ```
  ```python title="Python"
  #!/usr/bin python3
  ```
- Le script Python doit appartenir [au groupe de l'usager que le serveur HTTP utilise](usager-utilise-par-le-serveur-http-pour-acceder-aux-ressources.md) pour accéder aux ressources.
  ```shell title="Terminal"
  chown :www-data mon_script.py
  ```
- Ce groupe doit avoir les droits d'exécution sur ce fichier.
  ```shell title="Terminal"
  chmod g+x mon_script.py
  ```
- Le PHP peut désormais faire appel à ce script sans avoir à préciser `python3` devant son nom.
  ```php title="PHP"
  <?php
  $commande = escapeshellcmd("/chemin/mon_script.py $parametres");
  $output = shell_exec($commande);
  echo $output;
  ```
