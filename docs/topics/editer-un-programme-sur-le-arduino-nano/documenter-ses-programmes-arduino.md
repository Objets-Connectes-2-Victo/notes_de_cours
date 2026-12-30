---
title: "Documenter ses programmes Arduino"
---

# Documenter ses programmes Arduino

Chaque entreprise met en place des normes de programmation. Parmi celles-ci, on retrouve généralement des normes de documentation.

Pendant votre apprentissage, vous devez considérer que votre établissement d'enseignement est une entreprise et vous devez respecter ses normes.

Voici les normes à respecter pour vos programmes. Elles sont illustrées ici pour un programme Arduino mais elles doivent également être appliquées à tous vos autres scripts et programmes : PHP, Python, bash, etc.

## Documentation des broches

Si vous écrivez un programme Arduino ou un script qui travaille avec le GPIO d'un Raspberry Pi, vous devez utiliser des variables ou des constantes pour identifier les broches utilisées.

Ceci fait en sorte que les broches seront faciles à ajuster au besoin.

De plus, l'utilisation de variables ou de constantes auto-documentera les lignes concernées.

**Arduino (C++)**

```
Arduino (C++)const int BROCHE_SERVO = 9;
const int BROCHE_BUZZER = 3; void setup() {  digitalWrite(BROCHE_BUZZER, HIGH);}
```

## En-tête du fichier

Un commentaire doit indiquer :

- Ce que fait le programme
- L'auteur
- S'il y a lieu : la source du code ou la source d'inspiration
- Optionnellement : la date de création

Il est vrai que si on travaille systématiquement avec Git, ces informations sont disponibles dans l'historique Git. Cependant, le fait de les ajouter en haut du programme est tout simple et cela permet d'avoir ces informations sous la main plus rapidement quand on doit retrouver un programme parmi une liste de projets.

**Arduino (C++)**

```
Arduino (C++)/**
 * Déplace l'arbre d'un servomoteur selon les informations reçues d'un potentiomètre en envoie la position à un serveur HTTP dès que la valeur change mais pas plus d'un envoi aux 10 secondes.
 * Auteur : Christiane Lagacé
 * Inspiré de https://docs.arduino.cc/learn/electronics/servo-motors
 * Date : 11 février 2023 
 */
```

## En-tête des fonctions

Pour chaque fonction, vous devez indiquer :

- Ce qu'elle fait
- S'il y a lieu : la source du code ou la source d'inspiration
- S'il y a lieu : quels sont ses paramètres
- S'il y a lieu : quelle est sa valeur de retour
- Optionnel : l'auteur (requis si plusieurs personnes ont travaillé dans un même fichier)
- Optionnel : la date de création

Notez que dans un programme Arduino, vous n'avez pas à ajouter un en-tête aux fonctions `setup()` et `loop()`.

**Arduino (C++)**

```
Arduino (C++)// Envoie une valeur numérique dans une requête POST
// Inspiré de https://github.com/arduino-libraries/ArduinoHttpClient/blob/master/examples/SimplePost/SimplePost.ino
// Paramètres : int valeur : valeur à envoyer
void envoyer_data(int valeur) {
   ...
}
```
