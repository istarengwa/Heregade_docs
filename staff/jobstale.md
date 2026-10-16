# Métiers et maîtrises — administration

Les joueurs n’utilisent aucune commande. Les métiers, objets et ateliers s’activent directement par le jeu.

## Commande administrative

- `/jobs reload` — recharge la configuration. Permission : `jobstale.command.jobs.reload`.

La commande racine `/jobs` est réservée à cette permission et ne publie plus les anciennes sous-commandes joueur.

## Sécurité et stockage

- Les actions créatives sont ignorées lorsque `security.ignoreCreative` est actif.
- Les blocs posés puis cassés sont exclus de la progression.
- Chaque outil reçoit un UUID invisible ; son état détaillé reste dans le stockage Jobstale.
- Chaque atelier reçoit un identifiant unique à sa première activation. Cet identifiant et son renom suivent l’objet lorsqu’il est cassé puis reposé, sans pouvoir être copiés vers un autre atelier.
- Les stockages JSON et SQLite prennent en charge les maîtrises.
- Les multiplicateurs et plafonds se règlent dans la section `mastery` de `config.json`.

## Permissions

- `jobstale.command.jobs.reload` — recharge du plugin.
- `jobstale.admin.*` — droits administratifs globaux.
- Les permissions propres aux spécialisations restent définies dans leurs fichiers JSON.
