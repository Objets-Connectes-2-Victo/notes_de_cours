---
title: "Hébergement d'un projet Flask sur un serveur WSGI"
---

# Hébergement d'un projet Flask sur un serveur WSGI

Quand vient le temps d'héberger un projet Flask plusieurs choix s'offrent à nous, que ce soit sur des services d'hébergement ou bien sur notre propre serveur. Pour les services en lignes, l'important est de vérifier qu'il supporte la norme WSGI. Pour la configuration, chacun à son mode de fonctionnement, mais c'est dans l'ensemble assez simple. Si vous décidez d'y aller avec votre propre serveur, vous devrez installer les librairies nécessaires selon le type de serveur.

Je vous invite à consulte la section déploiement de la [documentation](https://flask.palletsprojects.com/en/2.1.x/deploying/) de Flask où l'on trouve beaucoup d'information sur le sujet. Je vais vous donner ici la marche à suivre pour configurer un hébergement sur [PythonAnywhere](https://www.pythonanywhere.com/), un service d'hébergement gratuit qui vous permettra de tester sans frais votre application.

## Mise en ligne sur PythonAnywhere

#### Création du projet

Créez un fichier nommé `mon_serveur.py` avec le code suivant :

**mon_serveur.py**

```python

```

from flask import Flask  
from flask_restful import Resource, Api, reqparse

app = Flask(__name__)  
api = Api(app)

class HelloWorld(Resource):  
    def get(self):  
        salutations = {  
            "en":"Hello World",  
            "fr":"Bonjour le monde",  
            "es":"Hola Mundo",  
            "de":"Hallo Welt"  
        }

parser = reqparse.RequestParser()  
    parser.add_argument('langue', default='en', location='args')  
    args = parser.parse_args()

salutation = salutations.get(args['langue'].lower(), 'Code de langue inconnu. Les codes disponibles sont en, fr, es, de.')

return {'message': salutation}, 200

api.add_resource(HelloWorld, '/helloworld')

if __name__ == '__main__':  
    app.run()

Maintenant créez-vous un compte gratuit sur [PythonAnywhere](https://www.pythonanywhere.com/). Une fois votre compte activé, depuis le tableau de bord cliquez sur l'onglet **Files**. Créez un répertoire nommé `helloworld` et téléversez-y votre fichier `mon_serveur.py`

![Téléversement des fichiers](../../assets/2021/12/host_flask_01.png)

Rendez-vous ensuite sous l'onglet **Web** et cliquez sur le bouton "Add a new web app". Dans la section Select a "Python Web framework", sélectionnez **Flask** et ensuite la version de Python que vous avez utilisé. À l'écran suivant on vous demande de créer un fichier qui va contenir votre application Flask. Laissez la valeur par défaut.

Maintenant dans la section Code, modifiez la valeur de "Source code" pour le répertoire helloworld que vous venez de créer.

![Modification du répertoire source](../../assets/2021/12/host_flask_02.png)

Modifiez le fichier de configuration WSGI en cliquant sur le lien sous WSGI configuration file.

**Fichier de configuration WSGI**

```

```

# This file contains the WSGI configuration required to serve up your  
# web application at http://<your-username>.pythonanywhere.com/  
# It works by setting the variable 'application' to a WSGI handler of some  
# description.  
#  
# The below has been auto-generated for your Flask project

import sys

# add your project directory to the sys.path  
# Modifiez '/home/mathProf/mysite' pour '/home/[votre usager]/helloworld'  
project_home = '/home/mathProf/mysite' #  
if project_home not in sys.path:  
    sys.path = [project_home] + sys.path

# import flask app but need to call it "application" for WSGI to work  
# <-- Modifiez flask_app pour mon_serveur  
from flask_app import app as application

Revenez à l'onglet **Web** et cliquez sur "Reload" pour appliquer les changements. Pour tester votre application, entrez le nom de domaine associé à votre projet web ainsi que la route et en paramètre la langue.

Format de l'url

http://[Votre usager].pythonanywhere.com/helloworld?langue=fr

Le paramètre langue peut prendre comme valeur **en**, **fr**, **es** et **de**. S'il est omit, la valeur par défaut est **en**.

## Pour aller plus loin

- [https://flask.palletsprojects.com/en/2.1.x/deploying/](https://flask.palletsprojects.com/en/2.1.x/deploying/)
- [https://help.pythonanywhere.com/pages/Flask/](https://help.pythonanywhere.com/pages/Flask/)
