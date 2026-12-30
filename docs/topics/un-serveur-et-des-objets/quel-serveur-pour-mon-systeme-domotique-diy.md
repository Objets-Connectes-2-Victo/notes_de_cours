---
title: "Quel serveur pour mon système domotique DIY?"
---

# Quel serveur pour mon système domotique DIY?

Dans les projets typiques d'objets connectés pour amateurs, le serveur Web est monté à l'aide de la bibliothèque Python [http.server](../serveur-python-sur-votre-ordinateur/http-server.md).

Le problème avec ce type de serveur est qu'il n'est pas sécurisé. Il faudra donc le remplacer si on veut mettre notre système domotique en production.

Pour monter un serveur Web sécurisé, plusieurs choix s'offrent à nous, par exemple :

- Nginx
- Apache
- Caddy
- LiteSpeed
- HAProxy
- Traefik

Chaque serveur a ses avantages et ses inconvénients.

Nous avons choisi d'utiliser [Caddy](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/installation_et_configuration_de_base_de_caddy/) puisqu'il s'agit d'un serveur léger, facile à configurer et sécuritaire dès l'installation.

## Pour plus d'information

«  NGINX vs Caddy as de facto IoT standard ». Balena. [https://forums.balena.io/t/nginx-vs-caddy-as-de-facto-iot-standard/359373](https://forums.balena.io/t/nginx-vs-caddy-as-de-facto-iot-standard/359373)

« Comparing the best web servers: Caddy, Apache, and Nginx ». LogRocket. [https://blog.logrocket.com/comparing-best-web-servers-caddy-apache-nginx/](https://blog.logrocket.com/comparing-best-web-servers-caddy-apache-nginx/)
