---
title: "Installer PHP sur un serveur Caddy"
---

# Installer PHP sur un serveur Caddy

Caddy peut, à la base, servir [des pages Web statiques](../le-serveur-web-caddy/afficher-un-fichier-html-avec-caddy.md) et [des fichiers Markdown](../le-serveur-web-caddy/afficher-un-fichier-markdown-avec-caddy.md) sans nécessiter d'installation supplémentaire.

Il est également possible de servir des fichiers PHP. Il faudra cependant, comme avec d'autres serveurs HTTP, installer les modules PHP requis.

Voici la procédure pour permettre à Caddy de servir des fichiers PHP. L'installation est ici faite sur Raspberry Pi OS.

- Pour savoir si PHP est déjà installé, entrez cette commande : Si PHP est installé, vous verrez la version apparaître. Si la version est correcte, vous pouvez passer aux instructions dans la [section sur Caddy](#caddy). Sinon, poursuivez vers la [section sur l'installation d'une autre version de version de PHP](#version). Si PHP n'est pas installé, vous verrez le message « php: command not found ». Poursuivez les étapes pour procéder à l'installation.
  **Terminal**
  
  ```
  Terminalphp -v
  ```
  **Résultat à l'écran**
  
  ```
  Résultat à l'écranpi@raspberrypi:~ $ php -v
  PHP 8.4.16 (cli) (built: Nov 26 2022 14:27:02) (NTS)
  Copyright (c) The PHP Group
  Zend Engine v4.1.13, Copyright (c) Zend Technologies
  with Zend OPcache v8.4.16, Copyright (c), by Zend Technologies
  ```
  **Résultat à l'écran**
  
  ```
  Résultat à l'écranpi@raspberrypi:~ $ php -v
  -bash: php: command not found
  ```
- Comme pour toute installation, commencez par mettre à jour la liste des dépendances.
  **Terminal**
  
  ```
  Terminalsudo apt update
  ```
- Installez les modules PHP dont vous avez besoin : **Attention** : n'installez pas le module dont le nom est *php* tout court car ceci installera automatiquement Apache, ce qui entrera en conflit avec Caddy.
  **Terminal**
  
  ```
  Terminalsudo apt install php-fpm php-mysql php-mbstring
  ```
- Vérifiez le nom du service PHP installé.
  **Terminal**
  
  ```
  Terminalsystemctl list-units --type=service |grep php
  ```
  **Résultat à l'écran**
  
  ```
  Résultat à l'écranpi@raspberrypi:~ $ systemctl list-units --type=service |grep php
  php8.4-fpm.service     loaded active running The PHP 8.4 FastCGI Process Manager
  ```

## Installer une autre version de PHP [<sup>1</sup>](https://pimylifeup.com/raspberry-pi-latest-php/) {#version}

La version de PHP apparaît dans le nom du service obtenu avec de la commande précédente.

Si la version n'est pas celle que vous souhaitez, vous devrez effectuer quelques manipulations pour avoir accès à un dépôt de modules supplémentaires avant de procéder à l'installation.

- Installez le module lsb-release. Il vous permettra d'obtenir de l'information sur votre système.
  **Terminal**
  
  ```
  Terminalsudo apt install lsb-release
  ```
- Obtenez une clé GPG. Ceci est nécessaire quand vous désirez télécharger des modules à partir d'un dépôt tiers. La clé assure que les modules téléchargés proviennent du dépôt demandé.
  **Terminal**
  
  ```
  Terminalcurl https://packages.sury.org/php/apt.gpg | sudo tee /usr/share/keyrings/suryphp-archive-keyring.gpg >/dev/null
  ```
- Créez un fichier qui pointe vers le dépôt `https://packages.sury.org/php/` . Remarquez que cette commande se sert du module lsb-release ainsi que de la clé GPG installés plus tôt.
  **Terminal**
  
  ```
  Terminalecho "deb [signed-by=/usr/share/keyrings/suryphp-archive-keyring.gpg] https://packages.sury.org/php/ $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/sury-php.list
  ```
- Puisque vous avez modifié le dépôt, remettez à jour la liste des dépendance.
  **Terminal**
  
  ```
  Terminalsudo apt update
  ```
- Vous pouvez maintenant installer la version souhaitée. Ici, c'est la version 8.4 qui est installée.
  **Terminal**
  
  ```
  Terminalsudo apt install php8.4-{fpm,mysql,gd,cli,curl,mbstring,zip,xml}
  ```
- Assurez-vous maintenant que le service est bien disponible dans la version souhaitée.
  **Terminal**
  
  ```
  Terminalsystemctl list-units --type=service |grep php
  ```
  **Résultat à l'écran**
  
  ```
  Résultat à l'écranpi@raspberrypi:~ $ systemctl list-units --type=service |grep php
  php8.4-fpm.service     loaded active running The PHP 8.4 FastCGI Process Manager
  ```

- Entrez cette commande pour modifier la version de PHP.Notez que ceci modifie la version de PHP en ligne de commande ( *cli* : *Command Line Interface* ). Pour modifier la version de PHP utilisée par Caddy, c'est dans le fichier Caddyfile que la manipulation sera effectuée. Lorsque demandé, entrez le chiffre qui correspond à la version de PHP que vous souhaitez utiliser.
  **Terminal**
  
  ```
  Terminalsudo update-alternatives --config php
  ```
  **Résultat à l'écran**
  
  ```
  Résultat à l'écranpi@raspberrypi:~ $ sudo update-alternatives --config php
  There are 3 choices for the alternative php (providing /usr/bin/php).Selection    Path                  Priority    Status
  ------------------------------------------------------------
  * 0            /usr/bin/php.default  100         auto mode
  1            /usr/bin/php.default  100         manual mode
  2            /usr/bin/php7.4        74         manual mode
  3            /usr/bin/php8.1        81         manual modePress <enter> to keep the current choice[*], or type selection number: 3
  update-alternatives: using /usr/bin/php8.1 to provide /usr/bin/php (php) in manual mode
  ```
- Désormais, si vous entrez la commande `php -v` , vous verrez la version de PHP utilisée en ligne de commande.
  **Résultat à l'écran**
  
  ```
  Résultat à l'écranpi@raspberrypi:~ $ php -v
  PHP 8.4.16 (cli) (built: Nov 26 2022 14:27:02) (NTS)
  Copyright (c) The PHP Group
  Zend Engine v4.1.13, Copyright (c) Zend Technologies
  with Zend OPcache v8.4.16, Copyright (c), by Zend Technologies
  ```

## Ajuster Caddy pour utiliser PHP {#caddy}

- Assurez-vous que le service php-fpm avec la version désirée est bien démarré. Pour terminer l'affichage, appuyez sur `Ctrl`+`C`.
  **Terminal**
  
  ```
  Terminalsudo systemctl status php8.4-fpm
  ```
  **Résultat à l'écran**
  
  ```
  Résultat à l'écranpi@raspberrypi:~ $ sudo systemctl status php8.4-fpm
  ● php8.4-fpm.service - The PHP 8.4 FastCGI Process Manager
  Loaded: loaded (/lib/systemd/system/php8.4-fpm.service; enabled; vendor preset: enabled)
  Active: active (running) since Fri 2023-01-06 08:27:36 EST; 33min ago
  Docs: man:php-fpm8.4(8)
  Process: 22834 ExecStartPost=/usr/lib/php/php-fpm-socket-helper install /run/php/php-fpm.sock>
  Main PID: 22831 (php-fpm8.4)
  Status: "Processes active: 0, idle: 2, Requests: 0, slow: 0, Traffic: 0req/sec"
  Tasks: 3 (limit: 4164)
  CPU: 331ms
  CGroup: /system.slice/php8.4-fpm.service
  ├─22831 php-fpm: master process (/etc/php/8.4/fpm/php-fpm.conf)
  ├─22832 php-fpm: pool www
  └─22833 php-fpm: pool wwwJan 06 08:27:36 raspberrypi systemd[1]: Starting The PHP 8.4 FastCGI Process Manager...
  Jan 06 08:27:36 raspberrypi systemd[1]: Started The PHP 8.4 FastCGI Process Manager.
  lines 1-16/16 (END)
  ```
- Ajoutez une directive dans le fichier `Caddyfile` pour transférer les requêtes au serveur PHP FastCGI. Assurez-vous d'utiliser la version de PHP désirée.
  ```caddyfile title="Fichier Caddyfile,caddyfile"
  :80 {
      root * /var/www/monsite
      file_server
      php_fastcgi unix//run/php/php8.4-fpm.sock
  }
  ```
- Créez un fichier nommé `phpinfo.php` à la racine du site identifiée par la directive `root` . Dans ce fichier, entrez ce code :
  **Fichier phpinfo.php**
  
  ```php title="Fichier phpinfo.php"
  <?php phpinfo(); ?>
  ```
- Pour tester le tout, entrez cet URL dans un navigateur qui a accès à Caddy : http://pi<num> `/phpinfo.php` (utilisez l'adresse IP du Raspberry Pi) ou, si vous avez un nom de domaine local qui pointe vers cette adresse IP : `http://mondomaine.loc/phpinfo.php` .Si le module PHP fonctionne, vous devriez voir apparaître à l'écran la liste des configurations PHP actives.

## Activer la journalisation des erreurs PHP {#log}

Tout bon système doit tenir un registre des erreurs rencontrées. Ceci permet notamment de retrouver les causes d'erreurs de programmation.

Sous PHP, ceci sera réalisé en éditant le fichier `/etc/php/8.4/fpm/pool.d/www.conf`.

**Terminal**

```
Terminalsudo nano /etc/php/8.4/fpm/pool.d/www.conf
```

Repérez la ligne `;catch_workers_output = yes`. Pour la retrouver rapidement, appuyez sur les touches `Ctrl`+`W` et entrez le mot `catch_workers`.

Enlevez le point-virgule au début de la ligne pour la rendre active.

**Fichier /etc/php/8.4/fpm/pool.d/www.conf**

```
Fichier /etc/php/8.4/fpm/pool.d/www.conf; Redirect worker stdout and stderr into main error log. If not set, stdout and
; stderr will be redirected to /dev/null according to FastCGI specs.
; Note: on highloaded environment, this can cause some delay in the page
; process time (several ms).
; Default Value: no
catch_workers_output = yes
```

Enregistrez les modifications puis redémarrez le service PHP.

**Terminal**

```
Terminalsudo service php8.4-fpm restart
```

Désormais, vous pouvez voir les erreurs PHP dans le fichier `/var/log/php8.4-fpm.log`.

**Résultat à l'écran**

```
Résultat à l'écranpi@raspberrypi:~ $ sudo cat /var/log/php8.4-fpm.log
...
[06-Jan-2023 15:41:38] WARNING: [pool www] child 32469 said into stderr: "NOTICE: PHP message: PHP Parse error: syntax error, unexpected token "echo", expecting "," or ";" in /var/www/monsite/index.php on line 3"
```

- Pour mettre votre système à jour (Recommandation: ne pas faire sur Domotique-Pedago)
  **Terminal**
  
  ```
  Terminalsudo apt update; sudo apt upgrade
  ```

## Source

1. Procédure fortement inspirée de « Installing the Latest Versions of PHP on Raspberry Pi OS ». PiMyLifeUp. [https://pimylifeup.com/raspberry-pi-latest-php/](https://pimylifeup.com/raspberry-pi-latest-php/)
