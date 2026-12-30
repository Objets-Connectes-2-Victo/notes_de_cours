---
title: "Création d'un application web avec Flask"
---

# Création d'un application web avec Flask

Nous avons développé dans la première partie de ce cours un serveur avec le module Python http.server. Nous allons maintenant voir Flask et Flask RESTful, deux librairies Python axées sur le développement d'application web.

## Installation

La procédure qui suit installera les deux librairies globalement sur votre machine. Si vous voulez faire l'installation seulement dans votre projet, vous devrez créer un environnement virtuel pour votre application : [Création d'environnements virtuels](https://docs.python.org/fr/3/library/venv.html).

#### Version de Python

Flask est supporté à partir de la version 3.7 de python. Pour connaitre votre version de Python, entrez la commande suivante dans un terminal

```shell title="Terminal"
python -V
```

#### Installation de Flask et Flask RESTful

Encore une fois dans un terminal, entrez les commandes suivantes :

```shell title="Terminal"
pip install Flask
```

```shell title="Terminal"
pip install flask-restful
```

## Structure basique d'une api avec Flask

Voici un exemple simple d'une application web qui retourne un json contenant le message "Hello World" quand on envoie une requête GET à l'adresse `http://127.0.0.1:5000/helloworld`

```python title="Python"

```

from flask import Flask  
from flask_restful import Resource, Api

# C'est ici qu'on déclare notre application Flask  
# La variable app sera utilisé aussi par le serveur WSGI  
app = Flask(__name__)  
# Le point d'entré de l'application, il doit être initialisé   
# avec une application Flask  
api = Api(app)

class Home(Resource):  
# On déclare une fonction avec le verbe HTTP qu'on   
# veut utiliser (GET, POST, PUT, PATCH, DELETE)  
    def get(self):  
        return {'message': 'Hello World'}, 200

def post(self):  
        # ...

# Déclaration des routes  
# On passe en paramètre la classe qui va traité les   
# requêtes HTTP ainsi que l'url associé à la route  
api.add_resource(Home, '/helloworld')

if __name__ == '__main__':  
    app.run()

## Pour aller plus loin

[https://flask.palletsprojects.com/en/2.1.x/](https://flask.palletsprojects.com/en/2.1.x/)

[https://flask-restful.readthedocs.io/en/latest/index.html](https://flask-restful.readthedocs.io/en/latest/index.html)
