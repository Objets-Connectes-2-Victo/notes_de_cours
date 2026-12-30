---
title: "Objet connecté sonore pour le Festival de Musique Actuelle de Victoriaville - H2025"
---

# Objet connecté sonore pour le Festival de Musique Actuelle de Victoriaville - H2025

# Objet connecté sonore pour le Festival de Musique Actuelle de Victoriaville

Le projet final consiste à effectuer le développement d'un objet connecté sonore ("instrument") pour le Festival de Musique Actuelle de Victoriaville (FIMAV).

L'instrument doit être à l'écoute de messages MQTT comportant des événements MIDI ([https://en.wikipedia.org/wiki/MIDI](https://en.wikipedia.org/wiki/MIDI)) NOTE ON et NOTE OFF (détails plus bas) et réagir à ces événements de façon sonore et/ou musicale.  Des mouvements et des éléments visuels peuvent optionnellement être ajoutés.

## Contexte de réalisation

- Le projet est réalisé de façon individuelle ou en équipe
- Le développement du projet se déroulera sur 5 semaines à la fin de la session pendant du temps en classe et hors classe.
- Veuillez prendre note que le dernier cours sera dédié à la prestation de nos instruments sur le site du FIMAV, avec évaluation du fonctionnement fait sur place.
- La remise du document de conception et du code source doit être fait sur Teams avant le dimanche **18 mai 2025 à 23:59** .

## Critères d'évaluation

- L'objet doit être bâti autour de l'Arduino Nano IoT et codé en Sketch Arduino (C++)
- Le wifi doit être configuré pour obtenir une adresse IP et être facilement adaptable au Wifi utilisé au FIMAV
- Un client MQTT doit être utilisé
  - L'agent MQTT et le canal à utiliser va être préciser par l'enseignant.
- La librairie ArduinoJson doit être utilisée pour décoder les messages reçus sur MQTT
- Au moins un relais doit être utilisé par l'Arduino pour commander un servo-moteur/solénoide/moteur en courant continu (CC)
- Le programme doit activer les relais et autres périphériques en fonction des messages MIDI reçu
  - Les instruments se verront assigner un numéro de canal MIDI pour savoir si le message s'adresse à eux.
  - Les messages ne s'adressant pas à eux doivent être ignorés
- IMPORTANT tout relais connecté à un solénoïde doit être activé pendant 10 secondes en continu maximum.  La bobine du solénoïde peut fondre si elle est sous tension trop longtemps.
  - Assurez-vous que le solénoïde ne sois plus sous tension quand l'Arduino est déconnecté (connecté à la borne "normalement ouvert" - appelée *NO* - du relais )
- Votre montage doit être assez solide pour être transporté au local du FIMAV et être utilisé pendant une demi-journée
- Une source de tension de 12V sera disponible (solénoïdes, moteur à courant continu)

- Format JSON pour les messages MIDI
- Clés:
  - *event*
    - Valeurs (string):
      - *note_on * -> début de la note
      - *note_off -> * fin de la note
  - *channel*
    - Entier de 1 à 16 -> canal midi à lequel le message est destiné
  - *note*
    - Entier de 0 à 127 -> numéro de la note à jouer ou à arrêter - le Do au centre d'un piano est le numéro 60 (261.6Hz)
    - [Table de référence](https://manual.ardour.org/appendix/midi-notes-reference/)
  - *velocity*
    - Entier de 0 à 127 -> amplitude de la note à jouer - 127 étant l'amplitude maximale
    - La prise en charge d'amplitudes variées est optionnelle - SVP indiquer si votre instrument le supporte
- Exemple:
    ```
    {"event":"note_on",  "channel":9, "note":67, "velocity":"127"}
    ```
    ```
    {"event":"note_off", "channel":9, "note":67}
    ```

## À remettre sur Teams (limite dimanche 18 mai 2025 à 23:59)

- Le code Arduino (Sketch)
- Photos de votre instrument
- Un document de conception qui comprend les sections suivantes:
  - Nom des membres de l'équipe
  - Nom de l'instrument
  - Description
    - Son utilité/comportement
  - Conception
    - De quoi il est constitué
    - Comment il fonctionne
    - Qu'est-ce que vous avez essayez avant d'en venir à sa version finale
    - Avantages et inconvénients
  - Dessins/plans
    - Croquis/dessins/plan de votre instrument avec les différents éléments matériels
  - Schéma électrique
    - Schéma du circuit de base
    - Logiciels gratuits:
      - KiCad
      - [draw.io](https://app.diagrams.net/) (Nouveau diagramme -> Engineering template) - [info](https://drawio-app.com/blog/use-draw-io-for-your-electrical-diagrams/)
      - N'hésitez pas à demander de l'aide à votre enseignant
  - Expérience acquise
    - Qu'est-ce que vous avez appris?
    - Qu'est-ce que vous auriez fait différemment

## Grille d'évaluation

<table class="grillecorrection"><tbody><tr><th style="width: 106.863px">50 points</th><th style="width: 167.1px">Excellent</th><th style="width: 158.1px">Satisfaisant</th><th style="width: 171.1px">Minimal</th><th style="width: 154.1px">Faible</th><th style="width: 169.137px">Insuffisant</th></tr><tr><td style="width: 107.262px">Document de conception</td><td style="width: 173.9px"><p>Tous les éléments demandés dans le document de conception sont fournis et complets</p><p>20 points</p></td><td style="width: 164.9px"><p>Un ou deux éléments sont manquants ou incomplets</p><p>17 points</p></td><td style="width: 177.9px"><p>Trois ou quatre éléments sont manquants ou incomplets</p><p>12 points</p></td><td style="width: 160.9px"><p>Cinq ou six éléments sont manquants ou incomplets</p><p>8 points</p></td><td style="width: 169.538px"><p>Au moins sept éléments sont manquants</p><p>0</p></td></tr><tr><td style="width: 107.262px">Programmation de l'instrument</td><td style="width: 173.9px"><p>Tous les aspects spécifiés dans les critères d'évaluation sont respectés</p><p>20 points</p></td><td style="width: 164.9px"><p>Un ou deux aspects non respectés.</p><p>17 points</p></td><td style="width: 177.9px"><p>Trois ou quatre aspects non respectés</p><p>12 points</p></td><td style="width: 160.9px"><p>Cinq aspects non respectés</p><p>8 points</p></td><td style="width: 169.538px"><p>Au moins six aspects non respectés</p><p>0</p></td></tr><tr><td style="width: 107.262px">Mise en œuvre matérielle de l'instrument</td><td style="width: 173.9px"><p>L'instrument est construit suivant le document de conception et est complètement fonctionnel</p><p>10 points</p></td><td style="width: 164.9px"><p>L'instrument suit en majorité le document de conception et est fonctionnel</p><p>8 points</p></td><td style="width: 177.9px"><p>L'instrument suit en majorité le document de conception et offre une certaine fonctionnalité</p><p>6 points</p></td><td style="width: 160.9px"><p>L'instrument ne met pas en œuvre des éléments importants du document de conception</p><p>4 points</p></td><td style="width: 169.538px"><p>La mise en œuvre n'est pas en lien avec le document de conception ou avec l'énoncé du projet</p><p>0</p></td></tr></tbody></table>
