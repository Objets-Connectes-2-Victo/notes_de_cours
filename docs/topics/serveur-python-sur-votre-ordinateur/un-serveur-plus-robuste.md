---
title: "Un serveur plus robuste"
---

# Un serveur plus robuste

La robustesse d'un serveur ou d'une application informatique, c'est sa capacité de gérer les erreurs inattendues de façon à ne pas planter.

Notre serveur HTTP, dans sa forme de base, n'offre que très peu de robustesse. Nous allons remédier à la situation.

## Instruction try

Il y a de nombreux facteurs qui peuvent entraver le bon fonctionnement d'un serveur HTTP :

- mauvais URL
- problème réseau
- erreur dans le code
- etc.

Pour que le serveur soit robuste, il faut donc englober ses instructions dans des blocs try afin de lui permettre de réagir correctement en cas d'erreur.

Le code de la méthode `do_GET()` pourra donc être réécrit comme suit :

```python title="Python"
try:
    self._set_headers()
    self.wfile.write(b"Ceci est une requete GET!")
except IOError:
    self.send_error(404, f'Ressource inexistante en provenance de: {self.path}')
except Exception as e:
    self.send_error(500, 'Erreur imprevue')
    print(str(e))
```

Même le code qui lance le serveur sera plus robuste s'il est placé dans un bloc try.

```python title="Python"
try:
    host = '127.0.0.1'
    port = 8080
    print(f'Lancement du serveur {host}:{port} - {datetime.now().strftime("%Y-%m-%d %H:%M:%S")}')
    print('Appuyez sur Ctrl+C pour arrêter le serveur convenablement.')
    mon_serveur = HTTPServer((host, port), MonServeur)
    mon_serveur.serve_forever()
except KeyboardInterrupt:
    print('\\nFin du programme, vous avez appuyé sur Ctrl+C.')
    print(f'Arrêt du serveur {host}:{port} - {datetime.now().strftime("%Y-%m-%d %H:%M:%S")}')
except Exception as e:
    print(f'Une exception est survenue {str(e)}')
```
