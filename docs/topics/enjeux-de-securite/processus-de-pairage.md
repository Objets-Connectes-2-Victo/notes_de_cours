---
title: "Processus de pairage"
---

# Processus de pairage

Le processus de pairage entre un objet connecté et un autre appareil, que ce soit un serveur, un appareil mobile ou même un autre objet connecté, est désigné à l'aide de l'acronyme SDP : *Secure Device Pairing*. Ce processus est une étape critique pour la sécurité.

Puisque plusieurs objets ne disposent pas d'un clavier et d'un écran, il faut trouver une solution pour assurer que le pairage soit effectué entre le bon objet connecté et le bon appareil.

Généralement, l'objet connecté devra être situé à proximité de l'appareil pour que le pairage ait lieu. Cependant, ceci ne garantit pas qu'un objet connecté malicieux situé dans les environs ne tentera pas de se substituer à l'objet connecté légitime.

## Communications Wi-Fi

Si vous avez déjà initié une communication entre un objet connecté que vous avez développé et un serveur HTTP, vous avez probablement entré les informations de la connexion Wi-Fi directement sur l'objet connecté. Ceci ne sera pas possible pour un objet connecté qui n'est pas muni d'un clavier et d'un écran.

Pour permettre de connecter un objet au même réseau Wi-Fi que le serveur, il est possible d'installer un point d'accès (*hot spot* ou *Wi-Fi access point*) sur l'objet connecté. Le serveur devra se brancher à ce point d'accès à l'aide des informations fournies par le manufacturier. Il sera ensuite redirigé vers une page dans laquelle il entrera les informations de connexion de son propre réseau Wi-Fi. C'est ainsi que l'objet connecté aura accès à ces informations et pourra se brancher sur le même réseau que le serveur.

## Communications Bluetooth et Z-Wave

Une technique souvent utilisée pour pairer un objet via Bluetooth ou Z-Wave consiste à placer l'autre appareil en mode pairage. Ensuite, il faut effectuer une opération sur l'objet connecté pour que l'appareil accepte le pairage, par exemple appuyer sur un bouton.

## Communications BLE

Notez que pour les communications BLE, le pairage est optionnel.

En effet, un pairage obligatoire ne permettrait pas l'utilisation de balises de proximité (*beacons*).  Ces balises passives envoient un signal plusieurs fois par seconde afin de pouvoir être repérées par d'autres appareils. Elles ne peuvent pas recevoir de signal en retour. Elles ouvrent la porte à une multitude d'applications, par exemple les musées qui peuvent ainsi offrir aux visiteurs des informations détaillées sur un objet dès que le téléphone détecte une balise donnée.
