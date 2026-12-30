---
title: "Sécurité de l'objet connecté"
---

# Sécurité de l'objet connecté

(voir aussi version B avec MQTT plus bas)

## VERSION A

1. Placez votre objet connecté dans un boîtier de votre choix et installez-y un mécanisme de système d'alarme qui se déclenchera lors de l'ouverture.

  - Lorsque le boîtier est ouvert, une DEL rouge devra s'allumer, enclenchant aussi le décompte du système d'alarme (déterminez dans votre code la durée du décompte avant que l'alarme se déclenche).
  - Ajoutez un bouton poussoir pour le désactiver. (Optionnel) : Au lieu du bouton poussoir, utilisez un pavé numérique. L'utilisateur devra entrer une combinaison codée en dur dans votre programme pour désactiver l'alarme.
  - Si le bouton (ou le code numérique) est pressé avant la fin du décompte, la DEL va s'éteindre et rien d'autre ne se passera.
  - Si le décompte arrive à son terme, faites clignoter la DEL pendant 2 secondes et envoyez une requête d'alerte au serveur (vous pouvez bloquer le traitement pendant ces 2 secondes). Le serveur en recevant cette requête va s'occuper d'envoyer un courriel indiquant que votre objet connecté a été ouvert sans autorisation avec au minimum la date et l'heure de l'incident. Ça serait cool aussi de faire jouer un signal d'alarme mais vous le ferez chez vous SVP.
  - Quand le couvercle est remis sur votre boitier, il y a deux comportements possible. Si l'alarme a bien été désactivé, elle sera réinitialisée pour que si on ouvre le boitier à nouveau elle puisse se redéclencher. Si l'alarme n'a pas été désactivée, le compte à rebours continue, on déclenche le comportement de l'alarme et ensuite elle sera réinitialisé.

2. (Optionnel) Activez HTTPS sur votre serveur Web Caddy et assurez-vous que toutes les communications entre le serveur et l'objet connecté soient cryptées.

## VERSION B - Utilisation de MQTT

Même montage que plus haut mais en communiquant les alarmes à travers MQTT

MQTT client sur Arduino: librairie *MQTT* par *Joël Gähwiler*

Exemple de code fonctionnel tel quel (une fois le ssid et pwd précisés):

[https://github.com/256dpi/arduino-mqtt/blob/master/examples/ArduinoWiFiShield/ArduinoWiFiShield.ino](https://github.com/256dpi/arduino-mqtt/blob/master/examples/ArduinoWiFiShield/ArduinoWiFiShield.ino) 

Canal MQTT (topic) *alertesOC2/<votre_nom>*

Charge utile:  *{alarm: "on"}* ou *{alarm: "off"}*

Interface publique du broker MQTT utilisé dans l'exemple: [https://public.cloud.shiftr.io/](https://public.cloud.shiftr.io/)
