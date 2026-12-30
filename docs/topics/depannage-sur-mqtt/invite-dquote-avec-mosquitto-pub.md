---
title: "Invite dquote> avec mosquitto_pub"
---

# Invite dquote> avec mosquitto_pub

## Problème :

Lorsque vous tentez de publier un message avec la commande `mosquitto_pub`, le message n'est pas publié et vous obtenez comme invite dquote>.

**Résultat à l’écran**

```text
monnom@MacBook-Pro-de-MonNom ~ %mosquitto_pub -h 127.0.0.1 -t test/bonjour -m "Voici mon message!" 
dquote>
```

## Contexte :

- mosquitto 2.0.14

## Cause possible :

Le message n'est pas refermé. Ceci peut se produire si vous oubliez de refermer les apostrophes ou guillemets qui entourent le message.

Il est à noter que certains caractères, par exemple le point d'exclamation, doivent être échappés (précédés d'un ) sinon le reste de la ligne sera ignoré. Ceci ne se produit généralement que si le message est entouré de guillemets.

## Solution proposée :

Lorsque vous voyez l'invite dquote>, refermez les apostrophes ou guillemets.

```shell title="Terminal"
monnom@MacBook-Pro-de-MonNom ~ %mosquitto_pub -h 127.0.0.1 -t test/bonjour -m "Voici mon message!"
dquote> "
```

Pour que le message soit envoyé directement sans faire apparaître l'invite dquote>, vous pouvez soit remplacer les guillemets par des apostrophes, soit précéder le caractère fautif par un .

```shell title="Terminal"
monnom@MacBook-Pro-de-MonNom ~ %mosquitto_pub -h 127.0.0.1 -t test/bonjour -m 'Voici mon message!'
```

```shell title="Terminal"
monnom@MacBook-Pro-de-MonNom ~ %mosquitto_pub -h 127.0.0.1 -t test/bonjour -m "Voici mon message!"
```
