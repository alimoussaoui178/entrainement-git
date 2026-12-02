# Le commit

Un commit est une photo des fichiers à un instant donné, avec un message qui explique le changement.

## Commandes

```bash
git status                       # fichiers modifiés, ajoutés, non suivis
git diff                         # lignes modifiées, pas encore ajoutées
git add routers/products.py      # préparer un fichier pour le commit
git diff --staged                # lignes qui partiront dans le commit
git commit -m "Ajouter une recherche par nom sur la liste des produits"
git log --oneline                # l'historique, un commit par ligne
git show <hash>                  # le détail d'un commit
```

## À retenir

- Un commit = un changement cohérent.
- Le message est une phrase claire qui dit ce que fait le commit.
- `git add` choisit ce qui part dans le commit : on n'ajoute pas les fichiers inutiles (base de données, venv).
