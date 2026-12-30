# Notes de cours - Objets connectés 2

Site de référence des notes de cours et des ressources pédagogiques de la formation **Objets connectés 2**, généré avec MkDocs Material.

Le contenu publié du cours a été converti en pages Markdown en conservant les sections et les leçons Tutor LMS. Les exercices, évaluations et ressources disponibles sont inclus. Les données de comptes, commentaires, inscriptions et progression des étudiants ne sont pas exportées.

## Construire le site

Prérequis : Python 3.

```sh
python3 -m pip install -r requirements.txt
mkdocs serve
```

Pour vérifier le site avant publication :

```sh
mkdocs build --strict
```

Les pages se trouvent dans `docs/`, les ressources locales dans `docs/assets/` et la navigation est configurée dans `mkdocs.yml`.
