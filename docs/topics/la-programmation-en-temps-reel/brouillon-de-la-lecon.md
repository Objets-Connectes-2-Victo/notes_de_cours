---
title: "Brouillon de la leçon"
---

# Brouillon de la leçon

Si vous désirez [servir des pages Web PHP avec Caddy](../autres-configurations-caddy/installer-php-sur-un-serveur-caddy.md), il est fort probable que vous aurez également besoin d'une base de données.

MySQL est un excellent serveur de bases de données pour travailler avec PHP.

**Fichier test-bd.php**

```php title="Fichier test-bd.php"
<?php
// branchement à la BD (PHP 8.x)
try {
    @$mysqli = new mysqli("127.0.0.1", "monusager", "motdepasseenclair", "mabd");
} catch (Exception $e) {
    die('&Eacute;chec lors de la connexion &agrave; la base de donn&eacute;es.');
}// requête$requete = "SELECT date, url, ip, commentaire FROM jaime ORDER BY date DESC";
$resultat = $mysqli->query($requete); // exécute la requêteif ($resultat) { // si la requête a fonctionné
    if ($mysqli->affected_rows > 0) { // si la requête a retourné au moins un enregistrement
        echo "<table><tr><th>date</th><th>URL</th><th>IP</th><th>Commentaire</th></tr>";        while ($enreg = $resultat->fetch_row()) { // extrait chaque ligne une à une
            echo "<tr><td>$enreg[0]</td><td>$enreg[1]</td><td>$enreg[2]</td><td>$enreg[3]</td></tr>"; 
        }        echo "</table>";
    }
    else {
        echo "<p class='message-avertissement'>Il n'y a aucune mention J'aime pour l'instant.</p>";
    }    $resultat->free(); // libère immédiatement la mémoire qui était allouée}
else {
    echo "<p class='message-erreur'>Nous sommes désolés, les clients ne peuvent pas être affichés.</p>";
}
```

Pour tester le tout, entrez cet URL dans un navigateur qui a accès à Caddy : `192.168.1.145/test-bd.php` (utilisez l'adresse IP du Raspberry Pi) ou, si vous avez un nom de domaine local qui pointe vers cette adresse IP : `mondomaine.loc/test-bd.php`.

Vous devriez voir les données de la table affichées à l'écran.

Si vous n'obtenez pas le résultat escompté, n'oubliez pas de vérifier [dans le fichier journal de PHP,log](../autres-configurations-caddy/installer-php-sur-un-serveur-caddy.md) les détails des erreurs rencontrées.
