---
title: "Bibliothèques pour exécution asynchrone (non-bloquante)"
---

# Bibliothèques pour exécution asynchrone (non-bloquante)

Pour des tâches spécifiques qui doivent être exécutées en parallèle, des bibliothèques sont disponibles pour éviter d'avoir recours à des systèmes multitâches (réels ou simulés)

Prenons le cas où un programme doit envoyer des informations à un serveur via une requête HTTP à toutes les 10 secondes. En même temps, il doit faire tourner un servomoteur en fonction de la position d'un potentiomètre.

Si la position du potentiomètre est modifiée pendant l'envoi de la requête HTTP, il ne sera pas possible de faire tourner le servomoteur tant que la requête HTTP n'est pas terminée.

Il serait possible de donner la priorité au servomoteur mais ceci ferait en sorte que la requête HTTP serait annulée lorsque le servo doit bouger avant qu'elle soit terminée.

Il existe des bibliothèques comme *AsyncHTTPRequest_Generic *qui vont permettre de lancer la requête et de recevoir les mises à jour du progrès de la requête à l'aide de fonctions de rappel (*callbacks*), ce qui nous permet de continuer à prendre des mesures du potentiomètre en continu.

Par contre, pour utiliser cette bibliothèques sur le Nano IoT, nous devons utiliser un micrologiciel (*firmware) *alternatif pour le module NINA, alors que pour les microcontrôleurs basés sur le ESP32, aucune modification n'est nécessaire.
