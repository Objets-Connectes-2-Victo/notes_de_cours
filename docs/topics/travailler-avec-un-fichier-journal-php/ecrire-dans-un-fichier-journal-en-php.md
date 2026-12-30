---
title: "Écrire dans un fichier journal en PHP"
---

# Écrire dans un fichier journal en PHP

Le fichier journal (*log file*) est un outil intéressant pour déboguer un petit programme PHP.

Je vous propose une fonction, que j'ai nommée `log_debug()`, qui se charge d'inscrire une valeur dans un fichier journal configuré pour votre site Web.

Tel que spécifié dans les commentaires d'en-tête de la fonction, cette fonction utilisera le fichier journal de PHP sauf si vous déclarez une constante DEBUG_LOG_FILE.

```php title="PHP"
<?php
/**
* Enregistre la date suivie d'une information de débogage dans le fichier journal (log) lorsque DEVEL est à true.
* @author Christiane Lagacé <christiane.lagace@hotmail.com>
*
* Par défaut, sous Caddy, le fichier journal est celui spécifié dans www.conf (ex : /var/log/php8.1-fpm.log).
* Peut être modifié à l'aide de la constante DEBUG_LOG_FILE.
*     ex : $dossierRacineServeur = dirname(__FILE__, 2);
*          define('DEBUG_LOG_FILE', $dossierRacineServeur . DIRECTORY_SEPARATOR . 'log' . DIRECTORY_SEPARATOR . 'monsite.log');
* Le dossier log doit alors exister et l'usager www-data doit être propriétaire de ce dossier : sudo chown www-data /var/www/log
*
* Utilisation : log_debug(file_get_contents('php://input'));
*
* @param String $message Information à inscrire dans le journal.
*/
function log_debug($message) {
    if (defined('DEVEL') && DEVEL === true) {
        if (is_array($message) || is_object($message)) {
            $message = print_r($message, true);
        }

        if (defined('DEBUG_LOG_FILE')) {
            error_log(date("F j, Y, g:i a") . " - Message de débogage: $message" . PHP_EOL, 3, DEBUG_LOG_FILE);
        }
        else {
            error_log(date("F j, Y, g:i a") . " - Message de débogage: $message" . PHP_EOL);
        }
    }
}
```
