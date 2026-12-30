---
title: "Serveur Web Caddy"
---

# Serveur Web Caddy

Vous devez monter le serveur Web Caddy qui vous servira tout au long de la session.

1. Petite technicalité avant de vous lancer : si ce n'est pas déjà fait, modifiez votre mot de passe pour accéder à ce site Web et entrez votre nom de famille et votre prénom.
2. Effectuez [l'installation de base du serveur](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/installation_et_configuration_de_base_de_caddy/) sur un Raspberry Pi.
  1. L'utiilsation de Raspberry Pi OS Lite est suffisante.
  2. Vous prendrez soin de toujours préciser le port :80 (et non localhost) dans le fichier Caddyfile pour que les autres ordinateurs du réseau puissent accéder à votre serveur.
  3. À ce stade, vous devez être capable de faire afficher « Hello World! » dans un navigateur sur votre ordinateur.
3. Préparez une page HTML qui servira de page d'accueil de votre système domotique. Vous devez pouvoir [faire afficher cette page dans un navigateur sur votre ordinateur](../le-serveur-web-caddy/afficher-un-fichier-html-avec-caddy.md) .
  1. Je vous suggère fortement de baser cette page sur une maquette tirée d'un site spécialisé. Il existe de nombreuses maquettes intéressantes et gratuites.
  2. Pour l'instant, cette page n'affichera qu'un message de bienvenue avec une image de votre choix.
  3. Votre nom doit apparaître clairement à l'écran.
  4. Soignez l'apparence de votre page.
4. (Reporté à plus tard) Configurez Caddy pour qu'il [gère correctement les erreurs HTTP](../autres-configurations-caddy/gerer-les-codes-derreur-http-avec-caddy.md) .
  1. Écrivez un fichier `404.html` qui réagira correctement aux erreurs 404.
  2. Écrivez un fichier `500.html` qui réagira correctement aux erreurs 500.
  3. Assurez-vous que ces fichiers respectent les caractéristiques d'une bonne page d'erreur 404 ou 500.
  4. Tout autre code d'erreur affichera simplement « Erreur non gérée ».
5. (Reporté à plus tard) [Configurez Caddy pour qu'il puisse interpréter le PHP](../autres-configurations-caddy/installer-php-sur-un-serveur-caddy.md) .
  1. N'oubliez pas d'activer la journalisation des erreurs PHP.
  2. Écrivez un fichier `phpinfo.php` qui permettra d'afficher les configurations PHP actives sur le serveur.
6. (Reporté à plus tard) [Installez MySQL](../autres-configurations-caddy/installer-mysql-sur-un-serveur-caddy.md) sur le Pi puis créez un fichier PHP qui affichera les données d'une table de test.
7. (Reporté à plus tard) [Configurez Caddy pour que seulement deux de vos collègues y aient accès](../autres-configurations-caddy/restreindre-lacces-a-certaines-adresses-ip.md) . Une fois les tests complétés, laissez les configurations en place mais mettez-les en commentaire.
8. [Copiez sur votre ordinateur](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/copier_un_fichier_sur_une_machine_linux_a_partir_d_un_autre_ordinateur/) le fichier `Caddyfile` ainsi que le contenu du dossier `/var/www` .
9. OPTIONNEL : créez un fichier bash qui vous permettra de copier rapidement sur votre ordinateur le fichier `Caddyfile` ainsi que le contenu du dossier `/var/www` .
10. Pour le prochain cours, vous aurez besoin de votre kit d'électronique qui venait avec l'ESP32 dans le cours de Nano-Ordinateurs. Pensez à l'apporter!
