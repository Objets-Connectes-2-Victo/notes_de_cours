---
title: "$_POST vs file_get_contents('php://input')"
---

# $_POST vs file_get_contents('php://input')

La variable $_POST est généralement utilisée pour retrouver les informations soumises via une requête POST.

Ce sera généralement le cas lorqu'on reçoit des données en provenance d'un formulaire Web.

**PHP**

```php
PHPif (isset($_POST['code']) {
    $code = $_POST['code'];
    ...
}
```

Mais parfois, le contenu envoyé dans le corps de la requête n'est pas disponible dans la variable $_POST.

C'est que $_POST ne peut retrouver les informations seulement lorsque le Content-type de la requête HTTP est `application/x-www-form-urlencoded` or `multipart/form-data`.

Ce sera le cas notamment lorsqu'on reçoit des données en provenance d'une requête [AJAX](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/qu_est-ce_que_ajax/), qui utiise souvent le Content-type `Application/json`.

Lorsque la requête utilise un autre Content-type, par exemple application/json, il faut plutôt utiliser `file_get_contents('php://input')`.

**PHP**

```php
PHP$jsonBrut = file_get_contents('php://input');
$json = json_decode($jsonBrut);
$code = $json->code;
...
```
