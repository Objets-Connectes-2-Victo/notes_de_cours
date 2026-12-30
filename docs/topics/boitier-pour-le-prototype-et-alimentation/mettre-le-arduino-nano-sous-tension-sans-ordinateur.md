---
title: "Mettre le Arduino Nano sous tension sans ordinateur"
---

# Mettre le Arduino Nano sous tension sans ordinateur

Tant que le Arduino Nano est branché à l'ordinateur via le câble USB, il est alimenté par ce dernier. Mais lorsque Arduino sert de base pour un objet connecté, il faut qu'il puisse fonctionner avec une autre source de tension.

Selon les spécifications du Arduino Nano 33 IoT[<sup>1</sup>](https://store-usa.arduino.cc/products/arduino-nano-33-iot#:~:text=input%20voltage), la carte électronique peut être alimentée par une tension allant jusqu'à 21V via sa broche VIN. Cette valeur pourrait être différente pour d'autres modèles de Arduino. Par exemple, le Arduino Nano Classic peut recevoir une tension jusqu'à 20V sur sa broche VIN. Il est important de vérifier les spécifications techniques de votre modèle.

Voici quelques techniques pour alimenter un Arduino Nano :

- Utiliser un support pour piles AA (1.5V chacune) ou pour une pile de 9V. Le support sera connecté sur la mise à terre et sur la broche VIN du Arduino. L'avantage de cette technique est qu'elle permet de travailler avec ou sans planche de maquettage. Les fils peuvent être branchés à l'aide de [câbles DuPont](https://en.wikipedia.org/wiki/Jump_wire) (*jumper wire*) ou encore être soudés au Arduino Nano. ![Adaptateur pour pile 9V](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-AdaptateurPile9V.png) ![Branchements pour pile 9V](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-AlimentationParPile9V.png)
- Utiliser un module de piles rechargeables connecté au VIN.  Certains modules supporte le mode "UPS", c'est-à-dire que le circuit sera alimenté en continu même quand les piles sont branchées pour être rechargées ou déconnectées une fois la charge complétée. ![](../../assets/2021/12/lx-2bups-300x125.jpg)
- Utiliser un module d'alimentation pour planche de maquettage. Le cavalier (*jumper*) doit être placé pour que le module fournisse une tension de 5V. Il faut brancher la broche de mise à terre du Arduino vers le rail négatif puis la broche VIN vers le rail positif. Le module en tant que tel pourra être alimenté par un bloc d'alimentation standard que l'on branche sur une prise de courant ou encore par un support pour piles AAA ou 9V compatible. ![Module d'alimentation pour planche de maquettage](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-AlimentationPlacheMaquettage.png) ![Branchements du module d'alimentation pour planche de maquettage](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/Arduino-BranchementsIotModuleAlimentation.png)
- Brancher Arduino Nano sur un Raspberry Pi via son câble USB. Le Pi fera alors partie de l'objet connecté. Si le Nano n'a pas de fonctionnalité Wi-Fi, le Pi pourra se charger de cette tâche.

## Source

1. « Arduino Nano 33 IoT ». Arduino. [https://store-usa.arduino.cc/products/arduino-nano-33-iot#:~:text=input%20voltage](https://store-usa.arduino.cc/products/arduino-nano-33-iot#:~:text=input%20voltage)
