# La pull request

Une pull request (PR) demande de fusionner une branche dans `main`. Sur GitHub, on voit le diff, on peut commenter et relire avant de fusionner.

## Étapes

```bash
git push -u origin ali/sujet     # envoyer la branche sur GitHub
```

1. Sur GitHub, cliquer sur **Compare & pull request**.
2. Écrire un titre et une description : ce qui change, et comment on l'a testé.
3. **Create pull request**.
4. Vérifier « No conflicts with base branch ».
5. **Merge pull request**, puis **Confirm merge**.

Après la fusion, en local :

```bash
git checkout main
git pull
git branch -d ali/sujet
```

## À retenir

- Le commit « Merge pull request #N » est créé par GitHub au moment de la fusion.
- Le vrai travail est dans les commits de la branche.
