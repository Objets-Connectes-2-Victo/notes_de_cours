---
title: "http.server"
---

# http.server

Dans une interaction entre un objet connecté et un serveur, le serveur peut être n'importe quel ordinateur muni d'une passerelle pour communiquer dans le protocole choisi.

Ce peut être un ordinateur dédié, votre ordinateur personnel ou même un Raspberry Pi (qui est lui aussi un ordinateur).

Dans le cadre de ce cours, nous allons d'abord installer un serveur sur votre ordinateur personnel.

Pour créer le serveur, nous allons utiliser le module Python nommé [http.server](https://docs.python.org/3/library/http.server.html) et plus spécifiquement la classe [BaseHTTPRequestHandler](https://docs.python.org/3/library/http.server.html#http.server.BaseHTTPRequestHandler). Attention : cette solution n'est valide que pour faire des tests car le serveur n'est pas bien sécurisé. Dans un environnement de production, il faudrait installer un serveur mieux sécurisé, par exemple Apache ou Ngnix.

Pour installer http.server, suivez ces étapes :

- Vérifiez si Python 3.X est installé sur votre système en entrant la commande :
  **Terminal**
  
  ```bash
  python3 --version
  ```
- S'il n'est pas installé, téléchargez-le à partir d'ici : [https://www.python.org/downloads/](https://www.python.org/downloads/) puis suivez les instructions d'installation.
- Copiez ce code dans un fichier texte dont l'extension est .py. Il s'agit du code de base que vous serez appelés à modifier puis à compléter au fil de vos apprentissages.
  **Python**
  
  ```python
  from http.server import BaseHTTPRequestHandler, HTTPServer
  from datetime import datetime

  """
  Serveur HTTP de test - pas sécure pour production.
  Inspiré de https://gist.github.com/bradmontgomery/2219997
  """
  class MonServeur(BaseHTTPRequestHandler):
  def _set_headers(self):
  self.send_response(200)
  self.send_header('Content-type', 'text/html')
  self.end_headers()

  def do_GET(self):
  self._set_headers()
  self.wfile.write(b"Ceci est une requete GET!")

  host = '127.0.0.1'
  port = 8080
  print(f'Lancement du serveur {host}:{port} - {datetime.now().strftime("%Y-%m-%d %H:%M:%S")}')
  print('Appuyez sur Ctrl+C pour arrêter le serveur convenablement.')
  mon_serveur = HTTPServer((host, port), MonServeur)
  mon_serveur.serve_forever()
  ```
- Pour démarrer le serveur, il suffit se placer dans le dossier qui contient le script Python puis de lancer le script.
  **Terminal**
  
  ```bash
  cd dossier/sousdossier
  python3 mon_serveur.py
  ```
- Pour effectuer une requête GET sur le serveur, ouvrez un navigateur puis rendez-vous à l'adresse IP du serveur suivie de son port. Par exemple, si le serveur est installé sur votre ordinateur et qu'il utilise le port 8080, rendez-vous à l'adresse `http://127.0.0.1:8080` La valeur affichée par la méthode do_GET() apparaîtra à l'écran. Si un problème survient, vous le verrez dans la fenêtre Terminal.
- Le serveur peut également être testé avec la commande [curl](https://curl.se/docs/manpage.html) ( *Client URL* ). Le résultat sera simplement affiché dans le terminal.
  **Terminal**
  
  ```bash
  curl 127.0.0.1:8080
  ```
  **Résultat à l’écran**
  
  ```text
  monnom@MacBook-Pro-de-MonNom ~ %curl 127.0.0.1:8080
  Ceci est une requete GET!%
  ```
- Pour arrêter le serveur de façon appropriée : appuyez sur `Ctrl` + `C` dans la fenêtre Terminal qui a servi à lancer le serveur.

**Attention :** Important : à chaque fois que vous apportez des modifications à votre code, vous devez arrêter le serveur puis le redémarrer afin que les modifications soient prises en compte.
