---
title: "Ventilateur activé selon la température locale"
---

# Ventilateur activé selon la température locale

À partir d'une application web développée avec Flask, vous devez faire réagir votre boîte domotique selon la météo actuelle localisée.

1. Vous pouvez reprendre l'application de l'exercice précédent ou bien en faire une nouvelle pour vous pratiquer.
2. Choisissez un api de prévision météo qui peut vous fournir la température actuelle selon une position en latitude et longitude. Vous pouvez vous référez à la liste présentée [ici](../topics/interagir-avec-la-meteo/liste-dapi-gratuite-de-service-meteo.md) . Idéalement on aurait utilisé un capteur gps installé sur le arduino comme le [NEO-6M](../topics/interagir-avec-la-meteo/capteur-gps-neo-6m.md) mais pour l'exercice ont va le simuler et envoyer les coordonnées en "dure". Les coordonnées du cégep sont :
  1. Latitudes : 46.063750
  2. Longitude : -71.941930
3. Branchez sur votre arduino un moteur qui va simuler un petit ventilateur.
4. Votre boîtier devra vérifier à intervalle régulier la température actuelle. Si elle est supérieure ou égale à une valeur que vous aurez programmé, faites démarrer votre "ventilateur" pour vous rafraichir un peu. Si la température descend sous votre valeur, le ventilateur s'arrêtera. Vérifier dans la documentation de l'api que vous allez choisir la limite de requêtes par heure/jour de la version gratuite pour essayer d'avoir l'intervalle le plus court possible.
5. Optionnel : Implémentez sur votre boîtier une façon de stopper le ventilateur par un autre capteur. Non débrancher le moteur n'est pas une solution ;)
