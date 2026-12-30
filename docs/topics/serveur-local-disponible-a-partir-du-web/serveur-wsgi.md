---
title: "Serveur WSGI"
---

# Serveur WSGI

WSGI (Web Server Gateway Interface) est une spécification qui décrit comment un serveur web communique avec une application web développée en Python.

Pour comprendre comment WSGI fonctionne, prenons en exemple le serveur local qu'on a développé plus tôt qui représente notre application web. Nous voulons maintenant héberger notre application en ligne pour en faire profiter le monde entier. Mais une question se pose : comment faire pour qu'un serveur web (Apache, Nginx) puisse interagir avec mon application?

![Schema WSGI 01](../../assets/2021/12/wsgi_01.png)C'est ici que WSGI entre en jeux. Il va servir de "pont" entre le serveur web et notre application Python. Il y a plusieurs "moutures" disponibles selon nos besoins et le type de serveur web qu'on utilise. La plupart du temps c'est aussi transparent chez l'hébergeur, on n'a pas à s'en soucier.

![Schema WSGI 02](../../assets/2021/12/wsgi_02.png)

La norme WSGI se divise en deux parties :

- Le serveur web : Il doit être capable de transmettre une requête HTTP à l'application, de recevoir sa réponse et de la transformer en requête HTTP.
- L'application Python : Elle doit être en mesure de recevoir une requête HTTP transformée en objet Python et de retourner la réponse aussi sous la forme d'un objet Python.

On doit indiquer au serveur WSGI le point d'entrée de notre application. On le définit dans un module Python par une variable qui doit se nommer `application` et qui contient l'application.

Exemple d'une application Python et d'un fichier de configuration WSGI

```python title="Python"

```

# Le fichier de configuration WSGI  
import sys

project_home = '/home/mysite'

if project_home not in sys.path:  
    sys.path = [project_home] + sys.path

# On va chercher ici la variable app du module mon_serveur.py   
# et on la renomme application pour que le serveur WSGI la reconnaisse  
from mon_serveur import app as application

```python title="Python"

```

# L'application Python  
# mon_serveur.py  
from flask import Flask  
from flask_restful import Resource, Api, reqparse

# C'est ici que la variable app est déclarée et initialisée  
# avec l'application  
app = Flask(__name__)  
api = Api(app)

class Home(Resource):  
    def get(self):  
        return {'message': 'Hello World'}, 200

api.add_resource(Home, '/')

if __name__ == '__main__':  
    app.run()

## Pour plus d'information

« WSGI Servers ». Full Stack Python. [https://www.fullstackpython.com/wsgi-servers.html](https://www.fullstackpython.com/wsgi-servers.html)

« What is WSGI (Web Server Gateway Interface)? ». Medium. [https://medium.com/analytics-vidhya/what-is-wsgi-web-server-gateway-interface-ed2d290449e](https://medium.com/analytics-vidhya/what-is-wsgi-web-server-gateway-interface-ed2d290449e)

« What is WSGI? ». WSGI.org. [https://wsgi.readthedocs.io/en/latest/what.html](https://wsgi.readthedocs.io/en/latest/what.html)
