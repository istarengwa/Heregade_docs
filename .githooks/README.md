# Protection des commits de documentation

Les JAR serveur et plugins restent sur la machine, dans leurs dossiers habituels.
Ils sont ignorés par `.gitignore`. Ne pas les versionner, même avec `git add -f`.

Le hook `pre-commit` vérifie les fichiers réellement placés dans l'index :

- tous les fichiers `.jar`, quelle que soit la casse, sont refusés ;
- tout autre fichier de plus de 100 Mio est refusé ;
- les suppressions de fichiers restent autorisées.

Après un clone du dépôt, activer les hooks locaux :

```sh
git config core.hooksPath .githooks
```

Python 3 doit être disponible. Le hook est activé dans le dépôt de travail Heregade.
Pour retirer un fichier de l'index sans supprimer sa copie locale :

```sh
git restore --staged -- chemin/du/fichier
```
