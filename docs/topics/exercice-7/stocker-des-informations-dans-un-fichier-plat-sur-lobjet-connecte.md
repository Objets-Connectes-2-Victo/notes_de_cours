---
title: "Stocker des informations dans un fichier plat sur l'objet connecté"
---

# Stocker des informations dans un fichier plat sur l'objet connecté

1. Faites le montage d'un lecteur de carte microSD en vous aidant des notes de cours sur le sujet et testez ensuite votre montage en écrivant du texte dans un fichier de votre choix.
2. Ajoutez à votre montage un capteur de température qui à toutes les minutes prendra une lecture du capteur en enregistrera l'information dans un fichier sur la carte microSD.
  1. Commencez par vous assurez qu'il y a bien une carte microSD dans le lecteur.
  2. Sauvegardez ensuite la température prise en celcius ainsi que la date et l'heure
    1. La librairie NTPClient par Fabrice Weinberg peut être utilisée pour obtenir la date et l'heure via un serveur NTP sur Internet
3. Une fois par jour, envoyez les données captées vers le serveur par une requête HTTP et enregistrez-les dans une base de données.
4. Vous pourrez ensuite vider le contenu de votre fichier si la requête s'est effectuée avec succès. Sinon, les données continueront d'être cumulées sur la carte et un nouvel essai sera fait le jour suivant.
5. Créez un serveur HTTP directement sur votre Arduino, vous trouverez un exemple [ici](https://docs.arduino.cc/tutorials/communication/wifi-nina-examples#wifinina-simple-web-server-wifi) .
  1. Ajoutez une route au serveur HTTP Arduino pour permettre de lancer la procédure de récupération des données de la carte que vous avez codé plus haut.
