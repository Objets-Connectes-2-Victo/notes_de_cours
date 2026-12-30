---
title: "Enregistrer quoi, quand, comment?"
---

# Enregistrer quoi, quand, comment?

Dans un système avec objet connecté, il est intéressant d'enregistrer dans une base de données les informations reçues.

Ceci permettra d'analyser les données afin de noter les tendances et les exceptions. Dans le cas où les données sont assez volumineuses et exactes, il sera même possible d'ajouter de l'intelligence artificielle au système.

Vous le constatez lorsque vous voyez les données reçues s'afficher sur le moniteur série de Arduino IDE : un capteur peut fournir beaucoup, beaucoup d'information à un serveur. Il faut donc trouver une façon de déterminer qu'est-ce qui doit être enregistré ou non. La meilleure approche pourra être différente selon les technologies utilisées, le type et la fréquence d'entrée des données, les besoins du système, etc.

Voici quelques pistes :

- Enregistrer les données à une fréquence fixe, par exemple une donnée à toutes les 5 minutes
- Enregistrer à une fréquence fixe la moyenne des données entrées dans cette période
- Enregistrer une donnée seulement si elle est différente de la précédente
- N'enregistrer que les données qui sortent d'un barème considéré normal
- Enregistrer les données à une fréquence plutôt élevée, par exemple à toutes les 30 secondes, mais après 24h, transférer les données dans une table d'historique qui n'enregistrera que la moyenne des données de chaque heure

Afin d'éviter de surcharger le système, il faut faire un appel au serveur HTTP seulement si une donnée doit être enregistrée.

La logique qui détermine quand l'enregistrement doit avoir lieu doit donc être dans le code de l'objet connecté et non dans le code du serveur.
