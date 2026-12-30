---
title: "Installer MySQL sur un serveur Caddy"
---

# Installer MySQL sur un serveur Caddy

Si vous désirez [servir des pages Web PHP avec Caddy](installer-php-sur-un-serveur-caddy.md), il est fort probable que vous aurez également besoin d'une base de données.

MySQL est un excellent serveur de bases de données pour travailler avec PHP.

## Installation du serveur MySQL

Pour installer un serveur MySQL sous Raspberry Pi OS :

```shell title="Terminal"
sudo apt install default-mysql-server
```

Cette commande installera en fait un serveur MariaDB. Son fonctionnement est très similaire à MySQL.

Pour vérifier si le serveur est bien installé, entrez cette commande :

```shell title="Terminal"
sudo mysql -u root
```

N'oubliez pas le `sudo` au début de la commande. Aucun mot de passe n'est requis.

```shell title="Résultat à l'écran"
pi@raspberrypi:~ $ sudo mysql -u root
Welcome to the MariaDB monitor. Commands end with ; or \\g.
Your MariaDB connection id is 37
Server version: 10.5.18-MariaDB-0+deb11u1 Debian 11Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.Type 'help;' or '\\h' for help. Type '\\c' to clear the current input statement.MariaDB [(none)]>
```

## Une première base de données

Vous pouvez maintenant créer une base de données de test pour voir si une page PHP servie avec Caddy pourra y avoir accès.

```sql title="MySQL"
CREATE DATABASE mabd;
USE mabd;
```

Dans cette base de données, créez une table et insérez-y des données.

```sql title="MySQL"
CREATE TABLE jaime (
    id int(11) NOT NULL,
    url varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
    date datetime NOT NULL,
    ip varchar(15) COLLATE utf8mb4_unicode_ci NOT NULL,
    commentaire text COLLATE utf8mb4_unicode_ci DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

INSERT INTO jaime (id, url, date, ip, commentaire) VALUES
(1, 'index.php', '2023-01-09 08:45:38', '999.999.999.999', 'Merveilleux!'),
(2, 'index.php', '2023-01-10 09:31:01', '999.999.999.999', NULL),
(3, 'index.php', '2023-01-13 18:01:51', '999.999.999.999', NULL);
```

## Usager MySQL

Pour pouvoir accéder à la base de données à partir d'un site Web, vous devez créer un usager MySQL qui détiendra des droits sur cette base de données.

```sql title="MySQL"
CREATE USER 'monusager'@'localhost' IDENTIFIED BY 'motdepasseenclair';
GRANT SELECT, INSERT, UPDATE, DELETE, EXECUTE, CREATE, ALTER, DROP ON mabd.* TO 'monusager'@'localhost';
```

## Accéder à la base de données par programmation

Créez un fichier nommé `test-bd.php` dans le dossier racine du site, spécifié à la directive `root` dans le fichier [Caddyfile,caddyfile](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/installation_et_configuration_de_base_de_caddy/).

Entrez-y ce code.

```php title="Fichier test-bd.php"
<?php
// branchement à la BD (PHP 8.x)
try {
    @$mysqli = new mysqli("127.0.0.1", "monusager", "motdepasseenclair", "mabd");
} catch (Exception $e) {
    die('&Eacute;chec lors de la connexion &agrave; la base de donn&eacute;es.');
}

// requête
$requete = "SELECT date, url, ip, commentaire FROM jaime ORDER BY date DESC";
$resultat = $mysqli->query($requete); // exécute la requête
if ($resultat) { // si la requête a fonctionné
    if ($mysqli->affected_rows > 0) { // si la requête a retourné au moins un enregistrement
        echo "<table><tr><th>date</th><th>URL</th><th>IP</th><th>Commentaire</th></tr>";
        while ($enreg = $resultat->fetch_row()) { // extrait chaque ligne une à une
            echo "<tr><td>$enreg[0]</td><td>$enreg[1]</td><td>$enreg[2]</td><td>$enreg[3]</td></tr>";
        }
        echo "</table>";
    } else {
        echo "<p class='message-avertissement'>Il n'y a aucune mention J'aime pour l'instant.</p>";
    }

    $resultat->free(); // libère immédiatement la mémoire qui était allouée
} else {
    echo "<p class='message-erreur'>Nous sommes désolés, les clients ne peuvent pas être affichés.</p>";
}
```

Pour tester le tout, entrez cet URL dans un navigateur qui a accès à Caddy : `http://pi<num>/test-bd.php` (utilisez l'adresse IP du Raspberry Pi) ou, si vous avez un nom de domaine local qui pointe vers cette adresse IP : `http://mondomaine.loc/test-bd.php`.

Vous devriez voir les données de la table affichées à l'écran.

Si vous n'obtenez pas le résultat escompté, n'oubliez pas de vérifier [dans le fichier journal de PHP,log](installer-php-sur-un-serveur-caddy.md) les détails des erreurs rencontrées.
