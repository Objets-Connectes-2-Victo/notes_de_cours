---
title: "Accéder à Caddy à partir d'un autre ordinateur sur le même réseau"
---

# Accéder à Caddy à partir d'un autre ordinateur sur le même réseau

La possibilité d'accéder à un serveur Web local à partir d'un autre ordinateur sur le même réseau dépend d'abord des configurations du réseau.

Par exemple, dans certains établissements scolaires, les communications de pair-à-pair (*peer-to-peer*) ne sont pas autorisées. Il n'est donc pas possible pour l'ordinateur A d'accéder à une page Web hébergée sur l'ordinateur B.

Le réseau domotique-pedago permet les communications pair-à-pair, mais pas le réseau wi-fi public du CÉGEP.  C'est pourquoi vous devez utiliser domotique pédago sur votre portable pour vous connecter sur votre Pi via wifi

**Attention :** Attention : on parle ici d'accéder au serveur via un autre ordinateur situé sur le même réseau. Si vous désirez utiliser un ordinateur situé ailleurs, il faudra ouvrir des ports sur le routeur, ce qui est en dehors des buts de cet article.

Si votre réseau permet les communications pair-à-pair, vous pouvez poursuivre.

Vous devez maintenant vous assurer que votre serveur Caddy est correctement configuré.

## Adresse à utiliser

De façon évidente, l'adresse `localhost` utilisée jusqu'ici ne permet pas à un ordinateur d'accéder au serveur Caddy installé sur un autre ordinateur.

Plusieurs choix s'offrent à vous pour lancer une requête HTTP vers un autre ordinateur du même réseau :

- travailler avec l'adresse IP de l'ordinateur sur lequel Caddy est installé
- travailler avec un nom de domaine local qui pointe sur cette adresse

Il faudra également configurer Caddy correctement.

En effet, si vous définissez votre site dans le fichier `Caddyfile` comme ceci :

**Fichier Caddyfile,caddyfile**

```
Fichier Caddyfile,caddyfilelocalhost
respond "Hello, world!"
```

Vous obtiendrez l'erreur « Ce site ne peut pas fournir de connexion sécurisée. 192.168.1.145 a envoyé une réponse incorrecte. ERR_SSL_PROTOCOL_ERROR ».

![ERR_SSL_PROTOCOL_ERROR](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Caddy-ERR_SSL_PROTOCOL_ERROR.png)

## Port 80

Pour que la requête fonctionne, il faut configurer Caddy pour qu'il travaille avec le port 80.

La façon la plus simple d'y parvenir est d'utiliser :80 comme nom de site.

**Fichier Caddyfile,caddyfile**

```
Fichier Caddyfile,caddyfile:80
respond "Hello, world!"
```

Attention : si votre navigateur a déjà fait une requête HTTP vers le serveur et que Caddy a tenté de convertir le nom de domaine avec HTTPS, le navigateur continuera de tenter d'accéder à HTTPS et vous obtiendrez l'erreur « Ce site est inacessible. 192.168.1.145 n'autorise pas la connexion. ».

![N'autorise pas la connexion](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Caddy-NAutorisePasLaConnexion.png)

D'ailleurs, si vous cliquez sur l'URL, vous verrez que le `https://` y figure encore.

![Enlever https dans URL](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Caddy-EnleverHTTPSDansURL.png)

Pour accéder au site sans le `https://`, il vous devez effectuer ces opérations sous Chrome :

- Clic droit sur la page / Inspecter
- Clic droit sur l'icône de rafraîchissement de la page / Vider le cache et effectuer une actualisation forcée ![Vider le cache](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Caddy-ViderLeCache.png)
- Changer manuellement `https://` en `http://` dans la barre d'adresse.

Désormais, le navigateur ne tentera plus de réafficher la page avec `https://`.

## Permettre à Caddy de servir plusieurs sites

Dans le cas où Caddy doit servir plusieurs sites, il faudra identifier chacun par un nom de domaine local.

Un nom de domaine local peut être défini en éditant le fichier `hosts` sur l'ordinateur du client (celui qui tente d'accéder à une page Web).

Vous trouverez le fichier `hosts` dans le dossier `C:\\Windows\\System32\\drivers\\etc` sous Windows ou dans le dossier `/etc` sous Mac.

Il suffit d'entrer l'adresse IP de l'ordinateur sur lequel Caddy roule suivi du nom de domaine local désiré.

**Fichier hosts**

```
Fichier hosts192.168.1.145  mondomaine.loc
192.168.1.145  autredomaine.loc
```

Dans le fichier `Caddyfile`, il faudra faire suivre le nom de domaine local par :80.

**Fichier Caddyfile**

```
Fichier Caddyfilemondomaine.loc:80 {
    respond "Bienvenue sur mondomaine.loc!"
}autredomaine.loc:80 {
    respond "Bienvenue sur autredomaine.loc!"}
```
