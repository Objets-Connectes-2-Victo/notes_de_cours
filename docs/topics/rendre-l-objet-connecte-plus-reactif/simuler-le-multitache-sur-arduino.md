---
title: "Simuler le multitâche sur Arduino"
---

# Simuler le multitâche sur Arduino

Si vous avez besoin d'un circuit électronique qui répond « au quart de tour », il faut éviter toutes les situations dans lesquelles une partie de code Arduino monopolise le processeur.

C'est dans la fonction `loop()` qu'il faut minimiser le code qui ralentit le fonctionnement. Par exemple il faut [éviter d'effectuer une pause à l'aide de la fonction delay()](delay-la-fonction-a-eviter-dans-loop.md).

Parfois, le ralentissement du système est hors de notre ressort. Par exemple, si le code Arduino doit effectuer [une requête HTTP](../les-requetes-http/effectuer-une-requete-http-avec-arduino.md), il y aura un petit moment pendant lequel le système ne répondra pas puisqu'il attendra la réponse HTTP.

## Multitâche réel vs simulé

Pour qu'un programme puisse réaliser simultanément deux tâches, il faut qu'il roule sur un système dont le processeur possède plus d'un coeur. Chaque tâche sera exécutée par un coeur sans affecter l'autre tâche.

Lorsqu'un processeur ne dispose que d'un seul coeur, il est possible de donner l'illusion du multitâche.

Le principe est le suivant : le programme définit chaque tâche et donne une priorité à chacune. Il s'occupe ensuite de lancer chaque tâche dans dans un fil d'exécution (*thread*) à un intervalle régulier, par exemple à toutes les 5 ou 10 millisecondes. Si la tâche précédente n'est pas terminée et que la tâche actuelle a une plus grande priorité, la tâche précédente sera arrêtée pour faire place à la tâche actuelle.

## Pistes de solutions logicielles

Voici quelques solutions logicielles qui permettent de simuler du multitâche.

Avec les modèles de Arduino [basés sur un coeur Mbed](https://dumblebots.com/2020/04/02/using-mbed-with-arduino-arm-boards/), par exemple Arduino Nano 33 BLE, une solution intéresante est présentée ici : [https://www.digikey.ca/en/maker/blogs/2022/how-to-write-multi-threaded-arduino-programs](https://www.digikey.ca/en/maker/blogs/2022/how-to-write-multi-threaded-arduino-programs).

Pour les autres modèles de Arduino, un exemple est donné ici : [https://projecthub.arduino.cc/adamb314/6ee25381-0944-40ad-8059-5d9293ffb0f7](https://projecthub.arduino.cc/adamb314/6ee25381-0944-40ad-8059-5d9293ffb0f7).

## Pour plus d'information

«  Native real-time and multithreaded programming on the Arduino Nano 33 BLE (Mbed OS)  ». Nerd Hut. [https://nerdhut.de/2019/09/13/mbed-programming-arduino-nano-33-ble/](https://nerdhut.de/2019/09/13/mbed-programming-arduino-nano-33-ble/)
