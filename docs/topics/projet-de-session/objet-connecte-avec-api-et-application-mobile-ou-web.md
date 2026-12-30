---
title: "Objet connecté avec API et application mobile ou web"
---

# Objet connecté avec API et application mobile ou web

Le projet final consiste à effectuer le développement d'un objet connecté avec API et application mobile ou web.

## Contexte de réalisation

- Le projet est réalisé de façon individuelle.
- Le développement du projet se déroulera sur 5 semaines à la fin de la session pendant du temps en classe et hors classe.
- Veuillez prendre note que le dernier cours sera dédié aux démonstrations. Il serait préférable que votre projet soit terminé au début du dernier cours.
- La remise du projet se fera lors du dernier cours, soit mercredi le 8 mai 2024.

## Critères d'évaluation

Votre projet sera divisé en grandes sections, chacune comportant son lot de critères.

##### L'objet connecté

- Vous devez implémenter au moins une fonctionnalité dans votre objet qui interagira avec un capteur de votre choix.
- L'objet doit comprendre au moins un récepteur autre qu'une DEL. Il peut y avoir des interactions avec des DEL en surplus si désiré.
- Vous devez produire un boitier pour contenir votre objet connecté. Il doit être pratique et bien adapté à la taille de votre objet.
- Quand le boitier est ouvert, une action de votre choix doit être déclenchée **en plus** d'enregistrer la date d'intrusion dans la BD. C'est un élément de sécurité, donc l'action qui est lancée devrait refléter cet aspect.
- Votre objet connecté doit être autonome au niveau de l'alimentation. Il doit également pouvoir fonctionner sans être branché à l'ordinateur.
- Les données captées par l'objet connecté doivent être enregistrées localement en plus d'être enregistrées par l'API. À vous de déterminer quand et comment les informations sont transférées à l'API.

##### Le serveur SUR LE RASBERRY PI (API - SERVICE WEB)

Le langage de programmation est à votre choix.

- Vous devez pouvoir y restreindre l'accès selon une liste d'adresses IP. (Utilisez les adresses de votre choix, je veux juste que la "mécanique" soit présente)
- Votre API doit être exécuté sur un serveur Web (Caddy).
- L'API doit permettre d'interagir avec une base de données de votre choix (MySQL, MongoDB).
- L'API doit enregistrer des informations en provenance du capteur de l'objet connecté. La date et l'heure doivent être consignées.
- L'API (service web) doit être capable de retourner la liste des données enregistrées.
- Un mécanisme d'historisation de la BD doit être lancé sur une base régulière afin que la table des données ne devienne pas trop grosse. À vous de déterminer la fréquence et le type d'historisation à mettre en place. Vous devez remettre avec votre projet tout ce qui est utilisé pour lancer l'historisation (ex : fichier cron).
- L'API doit être capable d'envoyer un ordre à l'objet connecté afin de modifier l'état de son récepteur.
- Vous devez retourner à l'usager de l'information pertinente et correcte du résultat de ses actions.
- Vous devez joindre à votre projet un script de sauvegarde qui se charge de copier sur votre ordinateur le fichier de configuration du serveur (ex : Caddyfile) de même que le dossier du site Web de votre projet.

##### L'application mobile ou web

L'application peut être développée pour Android ou pour iOS à votre choix. Vous pouvez aussi créer une application web, encore une fois le langage est à votre choix.

- Vous devez développer une application mobile ou web qui pourra envoyer des ordres à l'objet connecté  à l'aide son son API afin d'interagir avec son récepteur.
- Elle doit aussi pouvoir afficher la liste des données qui proviennent du capteur, incluant une page qui liste les intrusions du boîtier.

##### La démonstration

- Vous devez effectuer une démonstration de votre application à votre professeur en classe. Vous êtes responsables de vous assurer que tout fonctionne au Cégep au moment où la démonstration aura lieu. Dans la démonstration, vous devrez minimalement :
  - Envoyer un ordre à l'objet connecté à l'aide de l'application mobile ou web.
  - Afficher sur l'application mobile ou web la liste des données récupérées de l'objet connecté.
  - Montrer ces données dans la BD locale et dans la BD distante.
  - Démontrer comment l'application réagit si on coupe l'internet alors qu'elle essaie d'appeler l'API.
  - Ouvrir le boîtier de l'objet connecté pour montrer comment le tout réagit.
  - Montrer les données enregistrées pour l'intrusion.
  - Appeler l'API correctement à l'aide de Postman.
  - Appeler l'API à l'aide de Postman en fournissant des informations non valides.
  - Pointer le code qui détermine si une adresse IP a le droit d'accéder à l'API.
- Afin de faciliter la correction, vous devez également réaliser une vidéo qui démontre ce que votre projet fait. La vidéo devra montrer :
  - L'apparence de l'application mobile. Vous devez montrer chaque écran.
  - La procédure pour envoyer un ordre à l'objet connecté et démonstration de ce que l'objet fait.
  - L'affichage sur l'application mobile de la liste des données.
  - La réaction du système quand on ouvre le boîtier de l'objet connecté.

## À remettre

Vous devez respecter ces consignes de remise. Un dossier mal nommé pourra entraîner la non-correction de ce qu'il contient.

Votre projet doit être remis dans un fichier .zip qui contient :

- Dans un sous-dossier `api ` : le code de l'API.
- Dans un sous-dossier `objet ` : le code du Arduino ou de tout autre composant que vous avez programmé.
- Dans un sous-dossier `mobile ` : le code de l'application mobile.
- Dans un sous-dossier **web** ` ` : le code de l'application web.
- Dans un sous-dossier `dev` :
  - un script SQL de la base de données en ligne
  - une copie des informations enregistrées localement
  - votre script de sauvegarde
  - un fichier texte qui détaille les URLs pour appeler l'API, le rôle de chacun et le format des données attendues
  - la vidéo
  - tout autre fichier que vous jugez utile pour la correction.

## Grille d'évaluation

<table class="grillecorrection"><tbody><tr><th style="width: 112.102px">50 points</th><th style="width: 206.148px">Excellent</th><th style="width: 187.734px">Satisfaisant</th><th style="width: 199.984px">Minimal</th><th style="width: 190.016px">Faible</th><th style="width: 207.031px">Insuffisant</th></tr><tr><td style="width: 112.102px">Le serveur (API)</td><td style="width: 206.148px"><p>Tous les aspects sont respectés.</p><p>25 points</p></td><td style="width: 187.734px"><p>Un ou deux aspects non respectés.</p><p>22 points</p></td><td style="width: 199.984px"><p>Trois ou quatre aspects non respectés</p><p>18 points</p></td><td style="width: 190.016px">Cinq ou six aspects non respectés<br />OU<br /><span style="font-family: inherit;font-size: inherit">Pas d'écriture ou de lecture dans la BD.</span>10 points</td><td style="width: 207.031px"><p>Au moins sept aspects non respectés</p><p>0</p></td></tr><tr><td style="width: 112.102px">L'objet connecté</td><td style="width: 206.148px"><p>Tous les aspects sont respectés..</p><p>15 points</p></td><td style="width: 187.734px"><p>Un ou deux aspects non respectés.</p><p>13 points</p></td><td style="width: 199.984px">Trois ou quatre aspects non respectés<br />OU<br />Action du boîtier non fonctionnelle.10 points</td><td style="width: 190.016px">Cinq aspects non respectés<br />OU<br />Il manque un capteur<br />OU<br />Il manque un récepteur.5 points</td><td style="width: 207.031px"><p>Au moins six aspects non respectés</p><p>0</p></td></tr><tr><td style="width: 112.102px">L'application mobile ou web</td><td style="width: 206.148px">Peut envoyer des ordres à l'objet connecté.<br />Conviviale, robuste et sécuritaire.<br />Affiche un message clair selon la réponse de l'API.10 points</td><td style="width: 187.734px"> </td><td style="width: 199.984px"><p>Un aspect non respecté.</p><p>5 points</p></td><td style="width: 190.016px"> </td><td style="width: 207.031px"><p>Aucun des aspects n'est respectés.</p><p>0</p></td></tr></tbody></table>
