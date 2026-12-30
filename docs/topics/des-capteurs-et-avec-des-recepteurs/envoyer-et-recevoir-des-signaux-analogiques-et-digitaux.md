---
title: "Envoyer et recevoir des signaux analogiques et digitaux"
---

# Envoyer et recevoir des signaux analogiques et digitaux

Un montage électronique comprendra au moins un capteur ou récepteur. Certains peuvent faire partie de la carte électronique. D'autres seront ajoutés sur la planche de maquettage ou seront soudés au Arduino.

## Capteur vs récepteur

Les capteurs (en anglais *sensors*), sont responsables de fournir de l'information au Arduino, par exemple la température, la distance qui le sépare d'un obstaclce, son état (bouton pressé ou non ou encore position d'un potentiomètre).

Les récepteurs, dont certains font partie d'un sous-ensemble appelé *actuateurs* (en anglais *receivers* ou *actuators*), réagiront selon le signal envoyé par le Arduino, par exemple une DEL qui est allumée avec plus ou moins d'intensité, un avertisseur sonore qui émet un son, un servomoteur qui est placé dans une position donnée, un écran branché au montage qui affiche une donnée.

## Broches du Arduino

Plusieurs des broches du Arduino permettent de communiquer avec des capteurs et des récepteurs :

- Les broches analogiques, identifiées par la lettre A suivi d'un nombre
- Les broches digitales, identifiées par la lettre D suivie d'un nombre

Le choix des broches à utiliser dépend du périphérique.

### Broches analogiques {#analogique}

Le signal qu'une broche analogique reçoit est une tension dont la valeur est entre 0 et 3.3V ou entre 0 et 5V selon le modèle de Arduino.

On utilisera une broche analogique, par exemple, pour communiquer avec un potentiomètre.

Le programme Arduino pourra lire la valeur du potentiomètre à l'aide d'une instruction [analogRead()](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/).

**Arduino (C++)**

```
Arduino (C++)int valeur = analogRead(A0);   // lecture de la valeur reçue sur la broche A0
```

Notez que le Arduino ne peut pas envoyer un signal sur les broches analogiques, il peut seulement recevoir un signal de ces broches.

Si un actuateur a besoin de recevoir un signal analogique, l'instruction [analogWrite()](https://www.arduino.cc/reference/en/language/functions/analog-io/analogwrite/) pourra simuler un tel signal vers une broche digitale (celles dont le numéro est précédé d'un tilde : ~).

Il s'agit en fait d'un signal PWM (*Pulse Width Modulation*). Le principe est le suivant : Arduino enverra un signal HIGH puis, après un très court délai, un signal LOW. La répétition de ce cycle donnera l'impression d'une valeur analogique.

### Broches digitales {#digital}

Les broches digitales peuvent être utilisées pour recevoir un signal ou pour en envoyer un.

Il faut d'ailleurs commencer par préciser dans la fonction `setup()` le sens du signal à l'aide de la fonction [pinMode()](https://www.arduino.cc/reference/en/language/functions/digital-io/pinmode/) :

- OUTPUT si le Arduino envoie un signal à la broche
- INPUT si le Arduino reçoit un signal de la broche.

**Arduino (C++)**

```
Arduino (C++)void setup() {  pinMode(BROCHE_BUZZER, OUTPUT);
  ...
}
```

Les broches digitales envoient ou reçoivent un signal qui peut prendre seulement deux valeurs : LOW, soit une tension de 0V ou HIGH, soit une tension de 3.3V ou de 5V selon le modèle de Arduino.

On utilisera une broche digitale, par exemple, pour vérifier si un bouton est pressé ou non. Le programme Arduino utilisera alors une instruction [digitalRead()](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalread/).

**Arduino (C++)**

```
Arduino (C++)int etat = digitalRead(BROCHE_BOUTON);
```

La broche digitale permet également au Arduino d'envoyer un signal à un récepteur, par exemple pour allumer ou pour éteindre une DEL.

Ceci sera réalisé à l'aide de [digitalWrite()](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/).

**Arduino (C++)**

```
Arduino (C++)digitalWrite(BROCHE_DEL, HIGH);
```

Dans le cas où le signal doit n'être envoyé que d'une durée limitée, il faudra ajouter une pause puis envoyer un signal LOW.

**Arduino (C++)**

```
Arduino (C++)digitalWrite(BROCHE_DEL, HIGH);
delay(500); 
digitalWrite(BROCHE_DEL, LOW);
```
