# Assetale - Wiki

Assetale transforme des ZIP ou dossiers d'assets Hytale en un pack unique chargé par le serveur. Il retrouve récursivement `Common/` et `Server/`, génère le manifeste, fusionne les contenus sans écrasement silencieux et transmet le résultat aux clients.

## Ajouter du contenu

1. Déposer le ZIP dans `mods/Heregade_Assetale/packs/`.
2. Redémarrer le monde ou utiliser `/assetale reload`.
3. Vérifier `mods/Heregade_Assetale/reports/latest.txt`.

Un ZIP peut contenir des blocs, objets, armes, outils, entités, recettes, ateliers, sons, particules ou assets de worldgen. Le JSON Hytale correspondant au type reste obligatoire.

## YAML généré et persistant

Pour `packs/MonPack.zip`, Assetale crée automatiquement :

- `configs/MonPack/pack.yml` pour le pack entier;
- `configs/MonPack/items/<Id>.yml` pour chaque objet, bloc, arme, outil, armure ou atelier donnable;
- `configs/global.yml` pour les valeurs communes à tous les packs.

Ces fichiers ne sont créés que s'ils n'existent pas. Une mise à jour du ZIP conserve donc toutes les modifications manuelles et ajoute seulement les YAML des nouveaux objets.

La syntaxe embarquée dans les ZIP reste également disponible :

- `assetale.yml` : configuration du dossier et de ses sous-dossiers.
- `<Id>.yml` : configuration du JSON voisin uniquement.
- Raccourcis disponibles : `name`, `description`, `quality`, `max-stack`, `icon`.
- `patch` : surcharge JSON générique et récursive.

Les JPEG sont convertis en PNG. Les noms écrits directement sont convertis en clés de traduction avec génération des langues `fr-FR` et `en-US`.

## Commandes et permission

- `/assetale status`
- `/assetale reload`
- `/assetale journal` : ouvre le journal visuel des créations, classé en blocs, ateliers, armes, outils, armures et objets;
- `/assetale catalogue` et `/assetale list` : alias du journal.
- Permission : `assetale.admin`

Aucune commande joueur. Un clic sur une ligne du journal donne un exemplaire à l'administrateur; la permission est revérifiée au moment du clic. Les entités et assets techniques sont importés mais n'apparaissent pas dans ce journal, car ils ne peuvent pas être donnés comme objets d'inventaire.

Si `/assetale` est inconnu, vérifier que `Heregade:Assetale` est activé dans le `config.json` du monde : un plugin désactivé n'enregistre ni ses commandes ni ses dossiers.

