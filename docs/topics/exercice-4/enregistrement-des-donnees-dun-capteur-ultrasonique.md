---
title: "Enregistrement des données d'un capteur ultrasonique"
---

# Enregistrement des données d'un capteur ultrasonique

![](../../assets/2021/12/Exercice4-1024x418.png)

1. Effectuez un montage de votre Arduino Nano avec un [capteur ultrasonique](../des-capteurs-et-avec-des-recepteurs/le-capteur-ultrasonique.md) .
2. Écrivez le programme qui affichera sur le moniteur série la distance entre le capteur ultrasonique et un objet que vous déplacerez.
3. Ajoutez un récepteur à votre choix à votre montage. Ce pourrait être, par exemple, une DEL, un servomoteur, un avertisseur sonore ou tout autre récepteur à votre choix. Ce moteur doit réagir selon la distance mesurée par le capteur ultrasonique, par exemple la DEL pourrait être plus ou moins lumineuse, le servomoteur pourrait se placer à différentes positions, l'avertisseur sonore pourrait émettre un son plus ou moins aigü ou il pourrait « bipper » plus ou moins rapidement.
4. Vous devez enregistrer dans votre BD la valeur retournée par le capteur ultrasonique. Afin de ne pas surcharger le système, vous ne devez effectuer une requête HTTP qu'à toutes les 30 secondes. La valeur enregistrée doit être la moyenne des valeurs lues pendant ces 30 secondes.
5. Ajoutez un [bouton poussoir](../des-capteurs-et-avec-des-recepteurs/les-boutons-poussoirs.md) à votre montage. Quand le bouton est pressé, les requêtes HTTP seront réalisées à toutes les 10 secondes et la valeur enregistrée dans la BD sera la dernière valeur lue avant la requête HTTP.
6. Ajouter à votre montage une DEL qui devra s'allumer à chaque fois que le bouton est pressé.
7. Créez une page Web qui affiche les données du capteur. Cette page pourra être affichée à partir de votre page d'accueil. Assurez-vous que votre programme soit [fonctionnel, sécuritaire, robuste, convivial, performant et clair](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/les_qualites_d_un_bon_programme_php/) .
8. Remettez un zip de votre projet sur Teams. Ce zip doit comprendre :
  1. Votre code Arduino
  2. Votre fichier Caddyfile
  3. Tous les fichiers de votre site Web
  4. Un script SQL de votre base de données
