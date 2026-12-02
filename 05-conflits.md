# Résoudre un conflit

Un conflit arrive quand deux personnes ont modifié les mêmes lignes. Git ne choisit pas à notre place.

## Étapes

```bash
git checkout main
git pull                     # récupérer le travail des autres
git checkout ali/sujet
git merge main               # intégrer main dans sa branche
```

Si git annonce un conflit, le fichier contient :

```
<<<<<<< HEAD
ma version
=======
la version de main
>>>>>>> main
```

1. Garder la bonne version (ou un mélange des deux).
2. Supprimer les lignes `<<<<<<<`, `=======` et `>>>>>>>`.
3. Tester que le code marche toujours.

```bash
git add fichier.py
git commit                   # termine la fusion
git push
```

## À retenir

- `git status` liste les fichiers en conflit.
- Pour limiter les conflits : petites branches, et `git pull` souvent.
