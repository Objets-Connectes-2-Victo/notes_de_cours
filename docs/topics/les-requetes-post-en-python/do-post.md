---
title: "do_POST()"
---

# do_POST()

À la base, la méthode `do_POST()` ressemble à la méthode `do_GET()`. Cependant, puisque les informations sont reçues dans le corps du message, il faut ajouter des instructions pour rendre ces informations disponibles.

Il faut commencer par retrouver la taille des informations en octets. Ceci se fait à l'aide de `headers['Content-Length']`.

Il est ensuite possible de lire ces informations à l'aide de la méthode [`rfile.read()`](https://docs.python.org/3/library/io.html#io.BufferedIOBase.read). On lui passera en paramètre le nombre d'octets à retrouver.

Puisque `rfile.read()` retourne une chaîne d'octets, la dernière étape consiste à décoder ces informations pour les convertir en chaîne de caractères : `payload = self.rfile.read(taille).decode()`.

Dans le cas où les données ont été transférées en JSON, on pourra les reconvertir en dictionnaire de données à l'aide de `json.loads()` puis accéder à chaque élément à l'aide de sa clé. Remarquez que puisque json.loads() peut recevoir en paramètre une chaîne de caractères ou même une chaîne d'octets, ceci vous enlève l'obligation de décoder les informations lues. L'étape d'avant peut donc être simplement `payload = self.rfile.read(taille)`.

Contrairement à doGET(), la méthode doPOST() n'a pas l'obligation de retourner du code HTML soigné. Elle fera dans certains contextes alors que dans d'autres, elle ne retournera qu'un simple message.

Elle retournera cependant toujours un en-tête HTTP valide avec un [code d'état HTTP](https://apical.xyz/fiches/la_gestion_des_erreurs_002/Les_codes_d_etat_HTTP) qui indique l'état de la réponse.

```python title="Python"
def do_POST(self):
    try :
        taille = int(self.headers['Content-Length'])
        payload = self.rfile.read(taille)
        donnees_json = json.loads(payload)
        nom = donnees_json['nom']
        # traitement des données ici
        # envoie en-tête HTTP avec code HTTP
        # envoie code HTML de la réponse ou simple information
    ...
```
