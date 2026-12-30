---
title: "Restreindre l'accès à certaines adresses IP"
---

# Restreindre l'accès à certaines adresses IP

Il est possible de configurer votre serveur [Caddy](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/installation_et_configuration_de_base_de_caddy/) pour  restreindre l'accès à certaines adresses IP.

Tout ordinateur qui ne fait pas partie de la liste des adresses permises recevra une réponse 403 - Accès refusé (*forbidden*).

Dans cet exemple, les seules adresse IP permises sont `192.168.1.108` et `192.168.1.132`.

**Fichier Caddyfile,caddyfile**

```
Fichier Caddyfile,caddyfile :80 {
    ...    @adresses_interdites {
        not remote_ip 192.168.1.108 192.168.1.132
    }    handle @adresses_interdites {
        respond "Accès interdit!" 403
    }
}
```
