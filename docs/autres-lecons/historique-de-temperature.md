---
title: "Historique de température"
---

# Historique de température

Vous devez développer un objet connecté qui captera la température et en conservera un historique.

Optionnel : si votre capteur de température le permet, vous pouvez également choisir de gérer les données sur l'humidité.

Dans tous les cas, vous devrez ajuster le code du Arduino Nano, le code du Raspberry Pi et le code du serveur.

1. Effectuez le montage de votre objet connecté avec un Arduino Nano Classic et un capteur de température. Attention : certains modèles de capteur DHT11 ont une résistance intégrée et d'autres, non. Vérifiez le montage requis pour le modèle que vous possédez.
2. Dans votre code Arduino, vous devez tenir compte de la vitesse de transmission de votre capteur mais le Nano ne doit pas tenter d'envoyer plus d'une donnée à toutes les deux secondes.
3. À partir de maintenant, chaque broche utilisée sur votre objet connecté doit être identifiée à l'aide d'une directive `#define` . Les numéros de broches ne seront plus utilisés ailleurs dans le programme.
4. Branchez le Nano à un Raspberry Pi via le câble USB. Le Pi, qui fait partie de l'objet connecté, sera responsable de l'acheminement des données vers le serveur ainsi que de l'enregistrement des données sur l'objet connecté.
5. Chaque donnée reçue doit être enregistrée sur le Pi en tant que donnée brute. La date et l'heure doivent aussi être enregistrées. Les données brutes cesseront simplement d'être enregistrées si la capacité de stockage est atteinte sur l'objet connecté.
6. Si la donnée est différente de la donnée précédente, elle doit être enregistrée sur le serveur.
7. Si le serveur n'a pas réussi à enregistrer la donnée, cette donnée sera enregistrée dans une autre table sur le Pi. Afin de simuler une erreur d'enregistrement, configurez votre serveur pour qu'il fasse semblant de manquer son coup une fois à toutes les 10 itérations. Vous devrez pour cela utiliser une [variable de classe](https://www.pythontutorial.net/python-oop/python-class-variables/) .
8. Vous devez trouver un mécanisme pour que les données dont l'enregistrement a échoué soient finalement enregistrées sur le serveur avec leur date et heure originale.
