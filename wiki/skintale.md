# Skintale - Wiki

Skintale permet de changer l'apparence d'une arme, d'un outil ou d'une armure
sans modifier son niveau, ses statistiques, sa durabilité, ses enchantements,
ses runes ni ses autres métadonnées.

## Deux types de skins

### Parchemin cosmétique

Le parchemin est un objet non craftable distribué par le serveur. Un clic droit
ouvre le menu de fusion : objet compatible à gauche, aperçu au centre et
parchemin à droite. Le parchemin est consommé après une fusion réussie.

L'apparence obtenue est liée à l'objet. Elle reste donc présente lorsque l'objet
est vendu, donné, déposé ou échangé.

### Permission permanente

Une apparence achetée définitivement en boutique est représentée par une
permission `skintale.skin.<id>`. Le joueur ouvre `/skins`, choisit son apparence
et l'applique à un objet compatible.

Cette apparence est liée au personnage. Si l'objet passe dans l'inventaire d'un
autre joueur, ou si le propriétaire perd sa permission, Skintale retire le skin
et restaure automatiquement l'apparence d'origine.

## Compatibilité

Une apparence ne peut être posée que sur la même famille d'équipement : une épée
sur une épée, une pioche sur une pioche, un casque sur un casque, etc. Le modèle,
la texture, l'icône et l'échelle changent ; le comportement et les données de
l'objet d'origine restent la référence.

Skintale accepte les objets Hytale natifs et les références stables
`assetale:<id>`. Une référence absente est refusée proprement.

Les plugins qui lient une progression externe à l'identifiant d'un équipement
doivent utiliser `Skintale.OriginalItemId`, présent dans les métadonnées BSON,
comme identité fonctionnelle. L'identifiant `Skintale_Variant_*` représente
uniquement l'apparence cosmétique.

## Commandes principales

- `/skins` : apparences permanentes possédées par permission ;
- `/skin` et `/apparences` : alias ;
- `/skintale remove` : retire l'apparence de l'objet tenu, sans remboursement du
  parchemin.

Le vestiaire intégré à l'inventaire est prévu pour une évolution ultérieure et
n'est pas inclus dans la version 0.1.11.

Si les commandes sont introuvables après l'installation, le propriétaire du
serveur doit activer `Heregade:Skintale` dans le `config.json` du monde puis
redémarrer celui-ci.
