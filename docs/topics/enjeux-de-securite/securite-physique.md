---
title: "Sécurité physique"
---

# Sécurité physique

Vous n'imaginez probablement pas ce que l'accès physique à un objet connecté peut révéler à un utilisateur malveillant.

## Protection au niveau du boîtier

L'ouverture du boîtier d'un objet connecté peut fournir à un usager malveillant de nombreuses pistes pour ses attaques : modèle de la carte électronique (et failles répertoriées sur le Web), accès aux broches de débogage pour extirper le micrologiciel, etc.

Les objets connectés devraient être munis d'un mécanisme qui détecte l'ouverture du boîtier. En anglais, on parlera de *tamper detection* (détection d'altération). Un tel mécanisme pourrait par exemple transmettre une notification ou effacer une clé secrète.

Un mécanisme simple de détection d'ouverture est constitué d'un circuit électrique qui s'ouvre quand le boîtier est ouvert.

Un bouton peut également être utilisé. Tant qu'il est appuyé, on sait que le couvercle est fermé.

## Éviter de divulguer des informations

On a déjà vu des objets connectés sur lesquels le code QR ou le numéro d'identification pour enregistrer l'appareil étaient visibles sur le boîtier ou à l'intérieur du boîtier[<sup>1</sup>](https://dzone.com/articles/reverse-engineering-of-a-not-so-secure-iot-device#:~:text=Device%20ID%20sticker). Quelle bonne idée de faciliter la vie des utilisateurs malveillants à ce point!

Cette technique est évidemment à éviter à tout prix.

Si vous désirez pousser la sécurité un peu plus loin, il est conseillé de cacher les identifiants sur les composants de l'objet connecté : carte électronique et/ou microcontrôleur, capteurs, etc.

## Protection du micrologiciel

Si l'objet connecté est muni de broches qui permettent de faciliter son débogage, ces broches ne devraient pas être disponibles sur le produit fini ou du moins, elles ne devraient pas être facilement identifiables.

Un usager malveillant pourrait utiliser ces broches pour accéder au micrologiciel afin de l'analyser ou de l'utiliser sur des objets connectés contrefaits.

## Source

1. « Reverse Engineering of a Not-So-Secure IoT Device ». DZone. [https://dzone.com/articles/reverse-engineering-of-a-not-so-secure-iot-device](https://dzone.com/articles/reverse-engineering-of-a-not-so-secure-iot-device#:~:text=Device%20ID%20sticker)

## Pour plus d'information

« How To Implement Reliable Tamper Detection With A Standard Proximity Sensor Module ». Fierce Electronics. [https://www.fierceelectronics.com/components/how-to-implement-reliable-tamper-detection-a-standard-proximity-sensor-module](https://www.fierceelectronics.com/components/how-to-implement-reliable-tamper-detection-a-standard-proximity-sensor-module)
