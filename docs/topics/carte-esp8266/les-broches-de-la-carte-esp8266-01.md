---
title: "Les broches de la carte ESP8266-01"
---

# Les broches de la carte ESP8266-01

Pour utiliser une carte ESP8266-01 ou ESP8266-01S, vous devez connaître la configuration de ses broches.  
![Broches ESP-01S](../../assets/2021/12/ESP8266-01S-pinout.png)

Rangée du haut :

- GND (GrouND) : doit être reliée à la mise à terre.
- GPIO 2 : broche programmable.
- GPIO 0 : broche programmable. Quand cette broche est reliée à la mise à terre ( *pull down* ), l'ESP8266 est en mode chargement du programme ( *flashing* ).
- RX (Receive) : pour communication série. Notez que cette broche peut servir comme GPIO numéro 3 quand elle n'est pas utilisée pour la communication série.

Rangée du bas :

- TX (Transmit) : pour communication série. Notez que cette broche peut servir comme GPIO numéro 1 quand elle n'est pas utilisée pour la communication série.
- CH_PD / EN (CH_PD signifie CHip Power Down. EN signifie ENable) : Cette broche permet d'éteindre la puce (si aucune tension) et de l'allumer (si on lui pousse du 3.3V).
- RST (ReSeT) : quand cette broche est branchée à la mise à terre, ceci a le même effet que d'enlever puis remettre la tension sur la carte.
- VCC / 3V3 : Alimentation 3.3V. [Tolérance 3.0-3.6V](https://cdn.sparkfun.com/datasheets/Wireless/WiFi/ESP8266ModuleV1.pdf) .

Attention : le rôle de chaque broche est parfois imprimé au verso de la carte. Les informations seront alors affichées en miroir puisqu'on regarde généralement la carte côté recto, soit du côté opposé aux broches.

![ESP8266-01S de dos](../../assets/2021/12/ES8266-01S-dos-188x300.png)

## Pour plus d'information

« ESP8266 - WiFi Module ». Components 101. [https://components101.com/wireless/esp8266-pinout-configuration-features-datasheet](https://components101.com/wireless/esp8266-pinout-configuration-features-datasheet)

« ESP8266 Pinout Reference: Which GPIO pins should you use? ». Random nerd turorials. [https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/](https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/)
