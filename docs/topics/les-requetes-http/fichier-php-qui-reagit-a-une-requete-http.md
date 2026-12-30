---
title: "Fichier PHP qui réagit à une requête HTTP"
---

# Fichier PHP qui réagit à une requête HTTP

Lorsqu'un programme Arduino [effectue une requête HTTP vers une page PHP](effectuer-une-requete-http-avec-arduino.md), la page PHP doit :

- récupérer les valeurs envoyées dans la requête
- effectuer le traitement approprié
- retourner une réponse.

## Récupération des données

Lorsque le programme Arduino effectue la requête HTTP avec un Content-type `application/json`, les données seront récupérées à l'aide de [file_get_contents('php://input')](post-vs-file-get-contentsphp-input.md) puis décodées comme suit :

```php title="PHP"
$jsonBrut = file_get_contents('php://input');
$donnees = json_decode($jsonBrut);
$code = $donnees->valeur;
```

## Traitement

Une fois les données récupérées, le fichier PHP peut effectuer le traitement requis, par exemple enregistrer les données dans la base de données, effectuer un calcul, envoyer un courriel.

## Envoi de la réponse

Tout bon programme PHP doit fournir une réponse au client qui l'a appelé.

Cette réponse est fournie par un simple `echo`. Il est intéressant de l'encoder au format JSON.

```php title="PHP"
// traitement
...
score = ...;// réponse
echo json_encode(["score"=>$score]);
```

Dans le cas où un problème survient, il est possible d'envoyer le code d'état HTTP dans la réponse.

```php title="PHP"
http_response_code(500);
```
