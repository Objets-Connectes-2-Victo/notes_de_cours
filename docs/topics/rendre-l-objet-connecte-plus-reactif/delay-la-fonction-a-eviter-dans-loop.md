---
title: "delay() : la fonction à éviter dans loop()"
---

# delay() : la fonction à éviter dans loop()

Si vous effectuez un appel à la fonction [delay()](https://www.arduino.cc/reference/en/language/functions/time/delay/) dans le code de la fonction `loop()`, plus rien ne se passera tant que le délai ne sera pas écoulé.

Ceci peut être problématique, par exemple, si vous tentez de contrôler un récepteur à l'aide d'un capteur. Vous aurez l'impression que le récepteur ne répond pas puisque le code Arduino sera figé pendant ce délai.

Plutôt que d'appeler `delay()`, vous pouvez gérer vous-même le délai désiré à l'aide de la fonction [millis()](https://www.arduino.cc/reference/en/language/functions/time/millis/).

**Arduino (C++)**

```
Arduino (C++)unsigned long delaiMillis = 3000;   // pause de 3 secondes
unsigned long dernierMillis = 0;
...void loop() {
  unsigned long millisActu = millis(); 
  bool delaiDepasse = millisActu - dernierMillis > delaiMillis;  if (delaiDepasse) {
    ...   //effectuer la tâche qui devait attendre que le délai soit dépassé
    dernierMillis = millisActu; // on repart le décompte
  }
}
```

## Pour plus d'information

« Multi-tasking the Arduino - Part 1 ». Adafruit. [https://learn.adafruit.com/multi-tasking-the-arduino-part-1/overview](https://learn.adafruit.com/multi-tasking-the-arduino-part-1/overview)
