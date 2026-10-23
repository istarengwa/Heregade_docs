# Assetale - Administration

## Emplacements

- ZIP et dossiers sources : `mods/Heregade_Assetale/packs/`
- Configurations générées : `mods/Heregade_Assetale/configs/<nom-du-pack>/`
- Packs runtime générés : `mods/Heregade_Assetale/generated/pack.runtime-*/` (nettoyés au démarrage suivant)
- Rapport : `mods/Heregade_Assetale/reports/latest.txt`
- Configuration : `mods/Heregade_Assetale/config.yml`

## Commandes

- `/assetale status` : état du dernier import.
- `/assetale reload` : reconstruction et rechargement à chaud.
- `/assetale journal` : catalogue visuel classé des blocs, ateliers, armes, outils, armures et objets importés; cliquer donne `x1`;
- `/assetale catalogue` et `/assetale list` : alias du journal.

Toutes nécessitent `assetale.admin`. Le clic de don revérifie également cette permission et refuse un identifiant qui ne figure plus dans le dernier import.

Par défaut, un conflit rejette la deuxième source au lieu d'écraser la première. Un ZIP invalide est isolé et les autres continuent à fonctionner; activer `strict-imports` pour annuler tout le lot à la moindre erreur.

Assetale ne réécrit jamais un YAML existant sous `configs/`. Quand un ZIP est enrichi, seuls les fichiers de configuration correspondant aux nouveaux objets sont ajoutés. Les anciens ZIP placés dans `imports/` sont migrés vers `packs/` au démarrage.

