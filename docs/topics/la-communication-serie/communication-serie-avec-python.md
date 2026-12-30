---
title: "Communication série avec Python"
---

# Communication série avec Python

À l'aide du langage Python, le Raspberry Pi peut utiliser le port série pour envoyer un signal au Arduino et recevoir sa réponse.

Commencez par [activer la communication série sous Raspberry Pi](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/activer_la_communication_serie_sous_raspberry_pi/).

Le Pi aura besoin de la bibliothèque Python [pyserial](https://pyserial.readthedocs.io/en/latest/pyserial_api.html).

Pour l'installer :

```shell title="Terminal"
sudo apt install python3-pippython3 -m venv serial-env
. serial-env/bin/activate
pip install pyserial
```

Pour se brancher au port série, le programme Python procédera comme suit. Ajustez [le nom du port série,nom](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/activer_la_communication_serie_sous_raspberry_pi/) selon votre réalité.

```python title="Python"
import serial
serie = serial.Serial("/dev/ttyACM0", 9600)
print(f'Port série : {serie.name}')
```

## Envoyer des données

Il est maintenant possible d'envoyer des données via le port série à l'aide de la méthode [write()](https://pyserial.readthedocs.io/en/latest/pyserial_api.html#serial.Serial.write).

Ce qu'il y a de particulier avec cette méthode, c'est qu'elle attend en paramètre une [chaîne d'octets](les-chaines-doctets.md) et non une chaîne de caractères.

```python title="Python"
#!/usr/bin/env python3
"""
Envoie des données au Arduino via son port série.
Paramètres : donnée à envoyer sur le port série. Défaut : '1'
Auteur : Christiane Lagacé
Date : 10 janvier 2022
"""
import serial
import sys

try:
    donnee = sys.argv[1]
except IndexError:
    donnee = '1'

serie = serial.Serial("/dev/ttyACM0", 9600)
print(f'Port série : {serie.name}')
try:
    serie.write(donnee.encode())
except Exception as e:
    print(str(e))
finally:
    print('Fermeture du port série.')
    serie.close()
```

Dans le cas où les données sont envoyées à un Arduino, assurez-vous que le Arduino ait le temps de compléter son initialisation avant que des données lui soient envoyées.

Au besoin, ajoutez une pause (`time.sleep(2)`) dans le script Python avant d'envoyer des données.

## Recevoir des données

Les données seront reçues à l'aide de la méthode [readline()](https://pyserial.readthedocs.io/en/latest/pyserial_api.html#serial.Serial.readline).

Voici un exemple de programme Python qui reçoit des données du port série et les affiche dans la console.

```python title="Python"
#!/usr/bin/env python3
"""
Reçoit les données du port série en provenance du Arduino Nano et les affiche à la console.
Paramètres : aucun
Auteur : Christiane Lagacé
Date : 10 janvier 2022
"""
import serial

serie = serial.Serial("/dev/ttyACM0", 9600)
print(f'Port série : {serie.name}')
try:
    while True:
        info_recue = serie.readline()
        print(info_recue)
except Exception as e:
    print(str(e))
except KeyboardInterrupt:
    print('nFin du programme, vous avez appuyé sur Ctrl+C.')
finally:
    print('Fermeture du port série.')
    serie.close()
```

Lancez le fichier à l'aide de la commande python3.

```shell title="Terminal"
python3 mon_programme.py
```

Vous verrez à l'écran les informations envoyées par Arduino Nano. Il s'agit de chaînes d'octets (présence d'un b avant les apostrophes) et présentées à raison d'une information par ligne (se terminent par \\r\\n).

```shell title="Résultat à l'écran"
pi@raspberrypi:~ $ python3 mon_programme.py 
b'1023\\r\\n'
b'1023\\r\\n'
b'271\\r\\n'
b'0\\r\\n'
b'863\\r\\n'
b'1023\\r\\n'
b'790\\r\\n'
^C
Fin du programme, vous avez appuyé sur Ctrl+C.
Fermeture du port série.
```
