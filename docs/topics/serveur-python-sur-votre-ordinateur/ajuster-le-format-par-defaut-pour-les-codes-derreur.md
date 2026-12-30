---
title: "Ajuster le format par défaut pour les codes d'erreur"
---

# Ajuster le format par défaut pour les codes d'erreur

Par défaut, lorsqu'on utilise la méthode `send_error()`, le serveur enverra une page avec des balises prédéfinies et du texte anglais.

Le code HTML par défaut va comme suit :

```python title="Python"
<head>
<title>Error response</title>
</head>
<body>
<h1>Error response</h1>
<p>Error code %(code)d.
<p>Message: %(message)s.
<p>Error code explanation: %(code)s = %(explain)s.
</body>
```

Vous pouvez modifier le code HTML qui sera affiché en définissant la propriété `error_message_format`.

```python title="Python"
class MonServeur(BaseHTTPRequestHandler):
    error_message_format = '''
    <head>
        <title>Erreur</title>
    </head>
    <body>
        <h1>Une erreur est survenue</h1>
        <p>Code d'erreur: %(code)d.
        <p>Message: %(message)s.
        <p>Détails: %(code)s = %(explain)s.
    </body>
    '''
```

Ici, je n'ai fait qu'une traduction libre des termes anglais mais il est possible de styliser la page comme bon vous semble.
