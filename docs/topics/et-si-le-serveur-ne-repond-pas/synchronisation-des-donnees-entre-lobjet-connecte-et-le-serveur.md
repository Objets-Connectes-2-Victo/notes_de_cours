---
title: "Synchronisation des données entre l'objet connecté et le serveur"
---

# Synchronisation des données entre l'objet connecté et le serveur

Il existe de nombreux mécanismes pour synchroniser les données entre deux systèmes.

Dans le cas de la synchronisation à partir d'un objet connecté, vous devez d'abord choisir comment les données seront stockées sur l'objet. En effet, il est possible que les ressources disponibles sur l'objet connecté (mémoire, utilisation de la pile, etc.) ne permettent pas de conserver toutes les données sur l'objet.

Voici quelques approches de synchronisation possibles :

- Si toutes les données peuvent être conservées sur l'objet connecté en plus d'être envoyées au serveur, il est possible de synchroniser les deux bases de données à l'aide d'outils tel que [litesync](http://litesync.io/en/install-python.html) , [ampli-sync](https://ampliapps.com/sqlite-sync/) , [aergolite](https://github.com/aergoio/aergolite) , etc.
- Il est également possible de développer un algorithme qui fera le travail sans recourir à une bibliothèque externe. Pour faciliter la synchronisation à l'aide de votre algo, chaque table de la base de données locale et de la base de données distante doit avoir un identifiant qui n'est pas auto-incrémenté, par exemple un `uuid` . Il sera possible de savoir si une donnée de l'objet connecté a été enregistrée sur le serveur par simple recherche de son `uuid` . Un champ supplémentaire pourrait aussi permettre de savoir si la synchronisation a été faite ou non pour chacun des enregistrements. Attention : si les données peuvent également être modifiées sur le serveur, il faudra alors implanter une synchronisation bi-directionnelle. Un champ `date-modification` permettra alors de savoir si la donnée la plus récente est sur l'objet ou sur le serveur.
- Si les ressources de l'objet ne permettent pas de tout enregistrer localement, il est possible de ne conserver que les données qui n'auront pas pu être enregistrées par le serveur HTTP. Le processus de synchronisation consistera à copier sur le serveur les données stockées sur l'objet connecté puis de les supprimer de ce dernier.
- Une autre solution serait de ne conserver que les X dernières données et de supprimer les plus anciennes. Avant que la limite de stockage sur l'objet connecté ne soit atteinte, les données de l'objet seront automatiquement copiées sur le serveur puis supprimées de l'objet.
