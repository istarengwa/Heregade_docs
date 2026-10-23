# Hearthtale - Administration et permissions

Hearthtale ne fournit aucune commande de claim aux joueurs. La gestion normale passe par les foyers et leurs interfaces ; les commandes ci-dessous sont réservées à la maintenance.

## Permissions actives

| Permission | Effet |
|---|---|
| `hearthtale.admin` | Accès à `/hearthtale`, visibilité de tous les territoires, gestion de tous les foyers et sites, contournement des protections de construction et d'interaction, contournement du blocage PVP et des trois permissions de réglage |
| `hearthtale.settings.pvp` | Autorise un propriétaire ou un intendant à modifier le PVP de son foyer |
| `hearthtale.settings.monsters` | Autorise un propriétaire ou un intendant à modifier l'apparition des monstres hostiles |
| `hearthtale.settings.teleport` | Autorise un propriétaire ou un intendant à rendre la téléportation publique ou réservée aux habitants |

Les permissions de réglage ne suffisent pas seules : le joueur doit aussi pouvoir administrer le foyer, donc en être le propriétaire ou un intendant. À l'inverse, un propriétaire ou un intendant sans la permission correspondante voit la fonction verrouillée.

Les noms sont configurables avec `AdminPermission`, `PvpSettingPermission`, `MonstersSettingPermission` et `TeleportSettingPermission`. Le tableau ci-dessus décrit leurs valeurs par défaut.

## Commandes administratives

Toutes les sous-commandes suivantes exigent `hearthtale.admin` via la commande racine :

| Commande | Effet |
|---|---|
| `/hearthtale info` | Affiche le nombre de territoires et de sites capturés |
| `/hearthtale give fishing` | Donne un totem administratif de quai de pêche |
| `/hearthtale give mine` | Donne un totem administratif de mine |
| `/hearthtale give farm` | Donne un totem administratif de ferme |
| `/hearthtale give ember` | Donne une Braise ancestrale non craftable |
| `/hearthtale releasehere` | Rend neutre le site de ressources situé sous l'administrateur |
| `/hearthtale deletehere` | Supprime le territoire situé sous l'administrateur ; le bloc du foyer reste récupérable |
| `/hearthtale reload` | Recharge et normalise la configuration |

Les alias français `peche`, `pêche`, `quai`, `ferme`, `braise` et `sceau` sont acceptés par `/hearthtale give`.

## Action technique de la carte

`/hearthtale-map <identifiant>` est explicitement ouverte sans permission de commande Hytale, car elle sert uniquement au menu contextuel de la carte. Elle n'accorde aucun contournement : le serveur vérifie que l'appelant est un joueur, que le territoire existe et que ce joueur possède réellement le droit de s'y téléporter.

## Actions destructives

- Le bouton **Supprimer le site** n'est ajouté à l'interface que pour un joueur possédant `hearthtale.admin`, puis l'autorisation est de nouveau vérifiée côté serveur.
- Le propriétaire peut démanteler son propre foyer depuis une page de confirmation ; un habitant ou un intendant ne le peut pas.
- `/hearthtale deletehere` est une suppression administrative directe et doit rester réservée au staff.

## Attribution conseillée

- Joueurs ordinaires : aucune permission Hearthtale obligatoire pour construire dans leur foyer et utiliser ses fonctions de base.
- Responsables autorisés à changer les règles : attribuer seulement les nœuds `hearthtale.settings.*` souhaités. Le rôle propriétaire/intendant reste contrôlé par Hearthtale.
- Administrateurs : `hearthtale.admin` uniquement suffit pour toutes les opérations administratives et tous les contournements Hearthtale.

Les anciennes permissions `plotale.*` ne sont pas utilisées par Hearthtale et ne doivent pas être attribuées pour ce système.
