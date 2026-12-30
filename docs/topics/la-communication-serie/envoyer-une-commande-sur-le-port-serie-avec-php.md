---
title: "Envoyer une commande sur le port série avec PHP"
---

# Envoyer une commande sur le port série avec PHP

Lorsque le port série du Arduino est branché sur un Raspberry Pi qui héberge un serveur HTTP, il est possible d'utiliser un programme PHP pour envoyer un signal série au Arduino Nano.

## Permission pour utiliser le port série

Tout d'abord, faites le nécessaire pour [activer la communication série sous Raspberry Pi](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/activer_la_communication_serie_sous_raspberry_pi/).

Il faut maintenant ajuster les permissions sur ce port. L'usager doit faire partie du groupe `dialout`.

L'[usager que le serveur HTTP utilise](../controler-un-recepteur/usager-utilise-par-le-serveur-http-pour-acceder-aux-ressources.md) pour accéder au port (*www-data*) ne fait pas partie de ce groupe par default.

Pour ajouter l'usager à ce groupe, entrez cette commande (changer `www-data` pour le nom de l'usager s'il est différent sur votre serveur).

```shell title="Terminal"
sudo usermod -a -G dialout www-data
```

Il faut ensuite redémarrer le Raspberry Pi afin que l'ajout soit effectif.

Pour vérifier si l'usager a bien été ajouté au groupe :

```shell title="Terminal"
groups www-data
```

## Envoyer un signal en PHP sur le port série

Pour se brancher au port série, le programme PHP devra utiliser la commande [fopen()](https://www.php.net/manual/fr/function.fopen.php).

```php title="PHP"
$portSerie = '/dev/ttyACM0';
$fp = fopen($portSerie, 'w');
if (!$fp) {
    echo "Un problème empêche la communication série."; // Plus de détails dans le fichier journal php/fpm
} else {
    fwrite($fp, 'performe_action_1');
    fclose($fp);
}
```

## Librairie PHPSerial

Afin de simplifier l'utilisation du port série sur le Pi - j'ai mis à jour la librairie PHPSerial, voici mon repo:

[https://github.com/SebastienTrottierCEGEP/PHP-Serial](https://github.com/SebastienTrottierCEGEP/PHP-Serial)

Une fois le port ouvert et configuré à l'aide de la librairie, il suffit d'utiliser

*$serial->sendMessage("Mon message");*

pour envoyer une chaine sur le port série à l'Arduino. Voir l'exemple sur la page principale du repo.

**Pas couvert: Recevoir un signal sur le port série en PHP**

Troubleshooting:

« NOTICE: PHP message: PHP Warning: fopen(ttyACM0): Failed to open stream: Permission denied in /var/www/monsite/test-serie-fopen.php on line 37 ».
