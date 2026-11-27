# Hearthtale - Wiki

## Fonctionnalités

- Territoires hexagonaux créés autour d'un foyer dans les mondes normaux.
- Protection de la construction, de la destruction et des interactions contre les joueurs extérieurs.
- Menu radial sans commandes joueur.
- Propriétaire, intendants et habitants avec droits hérités sur les sites capturés.
- Appartenance exclusive à un seul foyer et délai de réaffiliation configurable.
- Cinq niveaux de foyer augmentant le rayon, le nombre de membres et le nombre de sites contrôlables.
- Améliorations payées en Po via Vaultial avec un prérequis d'Essor.
- Score d'Essor pondéré selon le type, la qualité et le niveau des constructions.
- PVP, monstres hostiles et téléportation publique configurables par permission.
- Limites activables dans le monde, avec une préférence indépendante par joueur et par zone, et contours permanents sur la carte sans marqueurs de contour dans la boussole.
- Téléportation depuis les marqueurs avec contrôle serveur des droits.
- Coffre de 27 emplacements dans les foyers et sites.
- Quais de pêche, mines et fermes capturables, améliorables et productifs.
- Protection temporaire, conquête contestée et renforcement par Braise ancestrale.
- Livraison automatique des productions vers un foyer de niveau maximal.

## Valeurs par défaut des foyers

| Niveau | Rayon | Prix | Essor | Membres | Sites contrôlés |
|---:|---:|---:|---:|---:|---:|
| 1 | 16 | Gratuit | 0 | 3 | 1 |
| 2 | 24 | 500 Po | 100 | 5 | 2 |
| 3 | 32 | 2 000 Po | 400 | 8 | 3 |
| 4 | 48 | 7 500 Po | 1 000 | 12 | 4 |
| 5 | 64 | 25 000 Po | 2 500 | 20 | 6 |

## Essor

Les blocs naturels ou très simples rapportent peu de points. Les blocs manufacturés, décorations, meubles et ateliers en rapportent davantage. La qualité et le niveau de l'objet augmentent encore leur valeur. Dans les sites de ressources, les constructions liées au thème du site reçoivent un bonus.

Les paliers par défaut sont Essor I à V à 0, 75, 250, 700 et 1 800 points. Dans les sites, ils accordent respectivement 0 %, 10 %, 25 %, 50 % et 100 % de production supplémentaire.

## Sites de ressources

| Site | Production de base |
|---|---|
| Quai de pêche | 2 poissons crus toutes les 15 minutes |
| Mine | 1 minerai de fer toutes les 15 minutes |
| Ferme | 3 blés toutes les 15 minutes |

Chaque site conserve un rayon de 16 blocs. Il peut atteindre cinq niveaux sans dépasser le niveau de son foyer contrôleur. Après une capture, il reste protégé pendant 24 heures ; une conquête ultérieure exige des matériaux et une présence sur plusieurs objectifs, dans le créneau autorisé. La Braise ancestrale ajoute 12 heures à un site ou 3 heures à chaque site du domaine, dans la limite de 48 heures restantes.

## Téléportation depuis la carte

Chaque foyer et chaque site de ressources possède son propre marqueur central sur la carte. Un membre du foyer peut faire un clic droit sur le marqueur précis qu'il souhaite rejoindre, puis choisir **Se téléporter** dans le menu contextuel.

- Le propriétaire, les intendants et les habitants peuvent toujours se téléporter vers leur foyer principal, même lorsque sa téléportation publique est désactivée.
- Tous les habitants partagent l'accès aux marqueurs des quais de pêche, mines et fermes contrôlés par leur foyer.
- La destination correspond exactement au foyer ou au site sélectionné, et non à un point générique du domaine.
- La téléportation vers un site est temporairement indisponible lorsque celui-ci est contesté.
- Un joueur extérieur ne peut rejoindre un foyer principal que si sa téléportation publique est activée.
- La permission `hearthtale.settings.teleport` sert uniquement à modifier le caractère public du foyer ; elle n'est pas nécessaire aux membres pour utiliser leurs propres marqueurs.

L'action visible sur la carte appelle une commande technique contenant l'identifiant unique du territoire. Le serveur revérifie les droits avant chaque téléportation : la commande n'a pas besoin d'être connue ou saisie par le joueur.

## Permissions

| Permission | Usage |
|---|---|
| `hearthtale.admin` | Administration globale, commandes et contournements |
| `hearthtale.settings.pvp` | Modification du PVP par un propriétaire ou un intendant |
| `hearthtale.settings.monsters` | Modification des monstres par un propriétaire ou un intendant |
| `hearthtale.settings.teleport` | Modification de la téléportation par un propriétaire ou un intendant |

Les réglages initiaux sont : PVP désactivé, monstres activés et téléportation publique.

## Données et intégrations

- Base H2 dédiée : `data/hearthtale`.
- Économie : Vaultial pour les améliorations en Po.
- Carte : marqueur central, contours des territoires et téléportation sécurisée.
- Tables principales : `hearthtale_territories`, `hearthtale_members`, `hearthtale_membership_cooldowns` et `hearthtale_development_blocks`.


## Habitants, demandes et talents — 1.4.26

Les sites capturés accueillent des habitants à partir de l’Essor II. Utilisez F sur un habitant ou le bouton Vie du totem pour ouvrir les demandes quotidiennes, vos talents, les projets et les choix de production. Seuls les membres du foyer contrôleur peuvent échanger.

Les demandes personnelles se renouvellent chaque jour à minuit, heure de Paris par défaut. Les approvisionnements collectifs inachevés restent ouverts. Une livraison collective achevée peut ajouter 5 h de protection, avec deux gains au maximum par site sur 24 h glissantes. L’XP des contributions est attribuée à l’achèvement ; les apports annulés sont récupérables dans Restitutions.

L’XP et les talents restent personnels, séparément pour la mine, la ferme et la pêche. Les projets et productions débloqués restent installés dans le site. Les conquêtes demandent des ressources puis une présence effective sur les objectifs ; les défenseurs doivent tenir le terrain pour repousser l’attaque.

Règles détaillées : [Sites vivants](../../hearthtale/docs/SITES_VIVANTS.md).
