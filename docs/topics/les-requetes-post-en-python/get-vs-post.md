---
title: "GET vs POST"
---

# GET vs POST

Une requête HTTP peut utiliser [différentes méthodes](https://developer.mozilla.org/fr/docs/Web/HTTP/Methods), aussi appelées verbes.

Parmi les plus utilisées, on retrouve `GET` et `POST`.

## Méthode GET

La méthode `GET` est utilisée pour demander une ressource sur le serveur sans modifier cette ressource. Elle est donc une requête de lecture et non d'écriture.

Si des données doivent être transférées au serveur via une méthode GET, elles seront placées dans l'URL. La quantité de données et leurs types sont donc limités.

Lorsqu'on entre un URL dans un navigateur afin de demander une page Web, la requête est nécessairement une requête GET.

Puisqu'elle ne modifie pas les ressources, la requête GET peut être répétée plusieurs fois sans problème. Donc, lorsqu'elle provient d'un URL entré dans un navigateur, il est possible de rafraîchir la page Web à répétition sans obtenir de message d'erreur.

Une requête GET peut être mise en cache.

Pour réaliser une requête GET, vous avez plusieurs techniques :

- Entrer un URL dans un navigateur.
- Dans du code HTML, utiliser une balise `<a href>` .
  
  ```html title="HTML"
  <a href="http://192.168.1.145:8080">Cliquez ici</a>
  ```
- Dans une fenêtre Terminal, utiliser la commande `curl` suivie de l'adresse IP ou de l'URL désiré.
  ```shell title="Terminal"
  curl 192.168.1.145:8080
  ```
- Dans un programme Python (autre que celui du serveur), utiliser la méthode `[requests.get()](https://realpython.com/python-requests/#the-get-request)` .
  ```python title="Python"
  reponse = requests.get('http://192.168.1.145:8080')
  ```
- Dans un appel AJAX, utiliser `fetch()` .
  **JavaScript**
  
  ```
  fetch('http://192.168.1.145:8080') ...
  ```
- etc.

## Méthode POST

La méthode `POST` est utilisée pour demander un ajout - ou, par abus, une modification - d'une ressource.

Le contexte le plus connu pour une requête de type POST consiste à retourner au serveur des informations en provenance d'un formulaire dans une page Web.

Les données fournies au serveur seront placées dans le corps du message HTTP.

Le rafraîchissement d'une page Web affichée à la suite d'une requête POST affichera un message de demande de confirmation puisque la requête modifiera la ressource si elle est répétée.

Une requête POST ne peut pas être mise en cache.

Pour effectuer une requête POST, vous pouvez :

- Cliquer sur le bouton de soumission d'un formulaire de type POST.
- Dans une fenêtre Terminal, utiliser la commande `curl` suivie de l'option `-X POST` et autres options pour fournir des données avec la requête.
  ```shell title="Terminal"
  curl -X POST -H "Content-Type: application/json" -d '{"nom": "Annie"}' http://192.168.1.145:8080/amis/ajout
  ```
- Dans un programme Python, utiliser la méthode `[requests.post()](https://realpython.com/python-requests/#the-get-request)` avec le paramètre `data` pour fournir des données.
  ```python title="Python"
  reponse = requests.post('http://192.168.1.145:8080/amis/ajout', data={'nom': 'Annie'})
  ```
- Dans un appel AJAX, utiliser `fetch()` avec la méthode post et autres informations requises.
  **JavaScript**
  
  ```
  fetch('http://192.168.1.145:8080/amis/ajout', {
      method: 'post',
      headers: {
          'Content-Type': 'application/json'
      },
      body: JSON.stringify({'nom': 'Annie'})
  }) ...
  ```
- etc.

## Les méthodes PUT, PATCH et DELETE

Selon la norme HTML, deux seules méthodes HTTP peuvent être utilisées dans un formulaire Web : GET et POST. C'est pourquoi la requête POST doit être utilisée lors de la mise à jour ou de la suppression d'une ressource.

Dans d'autres contextes, les méthodes disponibles sont plus variées. On retrouve par exemple les méthodes PUT, PATCH et DELETE.

Si le rôle de DELETE est évident, les verbes PUT et PATCH nécessitent des précisions.

La méthode PUT sert à remplacer un enregistrement complet. Il faut donc fournir toutes les informations de la ressource.

La méthode PATCH, quant à elle, permet de remplacer un enregistrement de façon partielle. Seules les informations à modifier sont requises.

```python title="Python"
reponse = requests.patch('http://192.168.1.145:8080/amis/modification', data ={'id': 3, 'nom': 'Toto'})
```
