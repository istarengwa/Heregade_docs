# Hearthtale - Guide joueur

Hearthtale gère les foyers, les territoires et les sites de ressources directement dans les mondes normaux. Les joueurs n'ont aucune commande de claim à apprendre : toutes les actions passent par les objets, les foyers, leurs menus et la carte.

## Fonder un foyer

1. Fabriquer un **Foyer de territoire** avec 4 bâtons et 2 gravats.
2. Le poser dans une zone libre : un territoire de niveau 1 et de rayon 16 blocs est créé.
3. Faire un clic droit sur le foyer pour ouvrir son menu.
4. Construire dans la zone pour augmenter son score d'**Essor**.
5. Réunir l'Essor et les Po nécessaires pour améliorer le foyer.

Un joueur ne peut appartenir qu'à un seul foyer à la fois, comme propriétaire ou habitant. Après le retrait d'un foyer, un délai d'affiliation de 24 heures s'applique par défaut.

## Rôles

| Rôle | Droits principaux |
|---|---|
| Propriétaire | Construire, gérer les habitants et les règles, améliorer ou démanteler le foyer, gérer les sites capturés |
| Intendant | Construire, gérer les habitants et les règles, capturer et administrer les sites du domaine |
| Habitant | Construire, utiliser les blocs et le stockage autorisé, se téléporter au foyer et aux sites contrôlés |

Les permissions serveur peuvent verrouiller certains réglages même pour un propriétaire ou un intendant.

## Réglages par défaut

- Monstres hostiles : activés.
- PVP : désactivé.
- Téléportation vers le foyer : publique.
- Limites du territoire : masquées par défaut et activables depuis le menu, uniquement pour vous et uniquement sur la zone choisie. Le contour reste visible sur la carte, mais ses points ne sont pas affichés dans la boussole.

## Progression du foyer

| Niveau | Rayon | Prix | Essor requis | Membres maximum | Sites maximum |
|---:|---:|---:|---:|---:|---:|
| 1 | 16 | Gratuit | 0 | 3 | 1 |
| 2 | 24 | 500 Po | 100 | 5 | 2 |
| 3 | 32 | 2 000 Po | 400 | 8 | 3 |
| 4 | 48 | 7 500 Po | 1 000 | 12 | 4 |
| 5 | 64 | 25 000 Po | 2 500 | 20 | 6 |

Le coffre du foyer et la livraison automatique des sites sont déverrouillés au niveau maximal.

## Sites de ressources

Les quais de pêche, mines et fermes sont placés par le staff puis capturés depuis leur totem. Ils possèdent un rayon fixe de 16 blocs et partagent les droits du foyer principal : ses habitants peuvent y construire, utiliser le coffre et s'y téléporter.

- Une zone neutre est capturée immédiatement.
- Une zone capturée est protégée pendant 24 heures par défaut.
- Une fois vulnérable, sa conquête exige une préparation matérielle et des objectifs tenus sur place, pendant le créneau autorisé.
- La production et la téléportation sont suspendues pendant une contestation.
- Une Braise ancestrale peut prolonger la protection d'un site ou de tout le domaine.

## Carte et téléportation

La carte affiche les territoires auxquels le joueur a accès, les foyers publics et les sites de ressources disponibles.

Pour rejoindre une zone précise :

1. Ouvrir la carte.
2. Faire un clic droit sur le marqueur central du foyer, du quai de pêche, de la mine ou de la ferme souhaitée.
3. Choisir **Se téléporter**.

Le propriétaire, les intendants et les habitants peuvent utiliser le marqueur de leur foyer et ceux de tous ses sites contrôlés. La destination correspond au marqueur sélectionné. Un site contesté ne peut pas être rejoint avant la fin de la contestation.

Le réglage de téléportation publique concerne uniquement les joueurs extérieurs : les membres du foyer conservent leur accès. Les droits sont revérifiés par le serveur au moment de la téléportation.

## Commandes

Il n'existe aucune commande de gestion destinée aux joueurs. `hearthtale-map` est une action technique utilisée par la carte : elle ne doit pas être saisie manuellement.


## Habitants, demandes et talents — 1.4.26

Les sites capturés accueillent des habitants à partir de l’Essor II. Utilisez F sur un habitant ou le bouton Vie du totem pour ouvrir les demandes quotidiennes, vos talents, les projets et les choix de production. Seuls les membres du foyer contrôleur peuvent échanger.

Les demandes personnelles se renouvellent chaque jour à minuit, heure de Paris par défaut. Les approvisionnements collectifs inachevés restent ouverts. Une livraison collective achevée peut ajouter 5 h de protection, avec deux gains au maximum par site sur 24 h glissantes. L’XP des contributions est attribuée à l’achèvement ; les apports annulés sont récupérables dans Restitutions.

L’XP et les talents restent personnels, séparément pour la mine, la ferme et la pêche. Les projets et productions débloqués restent installés dans le site. Les conquêtes demandent des ressources puis une présence effective sur les objectifs ; les défenseurs doivent tenir le terrain pour repousser l’attaque.

Règles détaillées : [Sites vivants](../../hearthtale/docs/SITES_VIVANTS.md).
