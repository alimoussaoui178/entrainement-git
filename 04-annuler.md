# Annuler une modification

Il y a une commande différente selon l'endroit où se trouve la modification.

| Situation | Commande |
|---|---|
| Fichier modifié, pas encore ajouté | `git restore fichier.py` |
| Fichier ajouté avec `git add`, pas encore commité | `git restore --staged fichier.py` |
| Commit déjà fait et poussé | `git revert <hash>` |

## git revert

```bash
git log --oneline          # trouver le hash du commit à annuler
git revert 44d9cf3         # crée un nouveau commit qui fait l'inverse
git push
```

`git revert` ne supprime rien de l'historique : il ajoute un commit inverse. C'est la bonne méthode sur un dépôt partagé.

## À éviter sur main

- `git reset --hard` : efface des commits.
- `git push --force` : réécrit l'historique des autres.
