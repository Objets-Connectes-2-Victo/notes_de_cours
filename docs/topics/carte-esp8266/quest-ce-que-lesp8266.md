---
title: "Qu'est-ce que l'ESP8266?"
---

# Qu'est-ce que l'ESP8266?

L'ESP8266 est une puce qui permet de communiquer en Wi-Fi. Par abus de langage, on appelle ESP8266 les cartes à circuit intégré basées sur cette puce.

Si votre projet ne nécessite que peu de ressources, l'ESP8266 pourrait être la seule carte électronique nécessaire au projet. Et tant mieux parce que cette carte est peu dispendieuse.

Dans le cas où vous avez besoin d'un nombre plus élevé de broches GPIO, de plus de mémoire ou de meilleures performances que ce qui est offert par l'ESP8266, vous devrez vous tourner vers une carte qui offre plus de ressources, par exemple un Arduino Nano Classic. Puisque cette carte n'a pas de connectivité Wi-Fi intégrée, l'ESP8266 peut être utilisée pour lui offrir cette fonctionnalité.

Notez que l'ESP8266 devient inutile si vous optez pour une carte qui intègre la fonctionnalité Wi-Fi, par exemple un Arduino Nano 33 IoT.

L'ESP8266 se décline en plusieurs versions. Toutes ont ceci en commun : on reconnaît facilement l'antenne imprimée sur la carte.

![Antenne ESP8266](../../assets/2021/12/ESP8266-Antenne.png)

Voici quelques exemples de modèles d'ESP8266 :

- ESP-01S (aussi appelée ESP8266-01S) : cette carte présente deux séries de 4 broches, toutes deux placées sur le côté opposé à l'antenne. Au moment d'écrire ces lignes, il était possible de se procurer cette carte pour environ 5 CAD. Avant la pandémie, on pouvait se la procurer pour environ 2 CAD. ![ESP8266-01](../../assets/2021/12/ESP8266-01-300x287.png)
- ESP-01 (aussi appelée ESP8266-01) : il s'agit du modèle qui a précédé la ESP-01S. Parmi les différences, notez : ![ESP8166-01 vs ESP8266-01S](../../assets/2021/12/ESP8266-01vs01S-300x188.png) Source : https://sancla.com/domoticz/esp8266-with-esp-easy/
  - l'ESP-01 vient généralement avec 512K de mémoire flash alors que la ESP-01S vient avec 1Mo de mémoire flash.
  - La présence d'une seule DEL bleue près de l'antenne indique que vous avez une carte ESP-01S. L'ESP-01 a plutôt deux plus petites DEL, une rouge et une bleue.
  - La DEL bleue de l'ESP-01S est associée à la broche GPIO2. Sur l'ESP-01, la bleue est associée à la broche TX.
  - Sur l'ESP-01S, vous pourriez voir l'inscription « S Series » ou carrément « ESP-01S ».
- ESP-12E NodeMCU : elle présente deux séries de 15 broches compatibles avec les planches de maquettage. Il est possible de se procurer cette carte pour environ 6 CAD. ![ESP8266-NodeMCU](../../assets/2021/12/ESP8266NodeMCU-300x169.png)

## Pour plus d'information

« Getting Started with ESP8266 and Arduino: ESP8266 Arduino Interface ». Electronics Hub. [https://www.electronicshub.org/esp8266-arduino-interface/](https://www.electronicshub.org/esp8266-arduino-interface/)

« A Beginner's Guide to the ESP8266 ». Pieter's Pages. [https://tttapa.github.io/ESP8266/Chap01%20-%20ESP8266.html](https://tttapa.github.io/ESP8266/Chap01%20-%20ESP8266.html)

« Seven Pro Tips for ESP8266 ». Instructables Circuits. [https://www.instructables.com/ESP8266-Pro-Tips/](https://www.instructables.com/ESP8266-Pro-Tips/)
