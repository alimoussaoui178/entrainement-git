# Les sous-modules

Un sous-module est un dépôt git rangé dans un autre. Dans Pol-eat-heck, le back contient le front dans le dossier `front/`.

## Commandes

```bash
git clone --recurse-submodules <url>      # cloner avec les sous-modules
git submodule update --init               # remplir front/ après un clone normal
git submodule status                      # voir le commit utilisé
git submodule update --remote front       # passer à la dernière version du front
git add front
git commit -m "Mettre à jour le front"
```

## À retenir

- Le dépôt principal ne stocke qu'un numéro de commit du sous-module, pas ses fichiers.
- Le diff d'une mise à jour fait donc une seule ligne.
- La mise à jour est volontaire : on choisit quand prendre la nouvelle version, après l'avoir testée.
