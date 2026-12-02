# Les branches

Une branche est une ligne de travail séparée : on peut modifier le code sans toucher à `main`, puis proposer ses changements avec une pull request.

## Commandes

```bash
git branch                  # liste des branches locales (* = branche actuelle)
git branch -a               # avec les branches de GitHub
git checkout main           # aller sur main
git pull                    # récupérer la dernière version de main
git checkout -b ali/sujet   # créer une branche et aller dessus
git branch -d ali/sujet     # supprimer une branche déjà fusionnée
git branch -D ali/sujet     # supprimer une branche même non fusionnée
```

## À retenir

- Toujours partir de `main` à jour (`git pull`) avant de créer une branche.
- Un nom de branche court qui dit ce qu'on fait : `ali/recherche-produits`.
