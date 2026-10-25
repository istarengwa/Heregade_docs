# Skintale - Administration

## Installation et données

- JAR : `mods/skintale-0.1.10.jar`
- Configuration : `mods/Heregade_Skintale/skins.json`
- Secret des parchemins : `mods/Heregade_Skintale/scroll-secret.key`
- Parchemins consommés : `mods/Heregade_Skintale/redeemed-scrolls.json`
- Variants : `mods/Heregade_Skintale/variants.json`
- Pack généré : `mods/Heregade_Skintale/runtime-pack/`

Après la première détection du JAR, le plugin doit être activé dans le
`config.json` du monde :

```json
"Heregade:Skintale": {
  "Enabled": true
}
```

Redémarrer ensuite le monde. Si cette valeur reste à `false`, le JAR apparaît
dans les logs mais aucune commande Skintale n'est enregistrée.

Sauvegarder le secret avec les données du monde. Le supprimer invalide tous les
parchemins distribués auparavant.

## Commandes

- `/skintale catalog` : ouvre le catalogue complet et donne le parchemin de
  l'apparence sélectionnée à l'administrateur ; des onglets filtrent les
  armures, armes, pioches, autres outils et autres apparences ;
- `/skintale give-scroll <skin> [joueur]` : crée et donne un parchemin signé ;
- `/skintale reload` : recharge `skins.json` ; redémarrer le monde pour préparer
  les variants d'un skin nouveau ou modifié ;
- `/skintale remove` : retire le skin de l'objet tenu sans rendre le parchemin ;
- `/skins` : ouvre le menu des skins par permission.

## Permissions

- `skintale.admin` : distribution et rechargement ;
- `skintale.use` : menu joueur et retrait ;
- `skintale.skin.<id>` : propriété permanente d'un skin ;
- `hytale.command.op.*` : contournement opérateur reconnu par les contrôles
  internes.

`adminPermission` et `usePermission` peuvent être changées dans `skins.json`.
Le champ `permission` de chaque skin peut également utiliser un droit provenant
du système de rangs ou de la boutique.

Toutes les armes, tous les outils et toutes les armures chargés sont catalogués
automatiquement. Leur permission par défaut suit la forme
`skintale.skin.asset_<identifiant_normalise>`.

## Configuration

```json
{
  "adminPermission": "skintale.admin",
  "usePermission": "skintale.use",
  "skins": [
    {
      "id": "lame_runique",
      "displayName": "Lame runique",
      "appearance": "Weapon_Sword_Runic",
      "family": "weapon:sword",
      "permission": "skintale.skin.lame_runique"
    }
  ]
}
```

`appearance` accepte un identifiant natif ou `assetale:<id>`. `family` peut être
`auto`, mais une famille explicite est recommandée. Les identifiants sont
normalisés en minuscules pour les commandes et les permissions.

Après modification, utiliser `/skintale reload`, puis redémarrer le monde si un
skin a été ajouté ou si son apparence a changé. Les variants sont préparés au
démarrage afin qu'aucun rechargement d'assets ne bloque le thread du monde au
moment de la fusion. Les variants déjà appliqués continuent de conserver leur
objet d'origine ; une apparence supprimée de la configuration ne peut simplement
plus être appliquée à nouveau.

## Boutique

Pour une acquisition permanente, accorder au personnage :

```text
skintale.use
skintale.skin.<id>
```

Pour une acquisition transférable, déclencher côté serveur la distribution
administrative du parchemin. Ne jamais donner directement l'item
`Skintale_Cosmetic_Scroll`, car il manquerait sa signature HMAC et son UUID
d'émission.

## Ajouter un skin Assetale

1. Importer l'arme, l'outil ou l'armure dans Assetale.
2. Vérifier son apparition dans `/assetale journal` et son rapport.
3. Ajouter `assetale:<id>` dans `appearance`.
4. Choisir la famille exacte.
5. Exécuter `/skintale reload`.
6. Distribuer un parchemin de test.
7. Vérifier l'aperçu et la fusion sur un objet possédant durabilité, qualité,
   enchantement ou rune.

Une référence Assetale non résolue ne doit jamais être remplacée par un objet
vide. Skintale refuse la fusion et affiche l'apparence comme indisponible.

## Familles

Familles d'armes reconnues : `weapon:sword`, `weapon:longsword`,
`weapon:dagger`, `weapon:battleaxe`, `weapon:axe`, `weapon:mace`,
`weapon:hammer`, `weapon:spear`, `weapon:bow`, `weapon:crossbow`,
`weapon:staff`, `weapon:wand` et `weapon:shield`.

Familles d'outils reconnues : `tool:pickaxe`, `tool:hatchet`, `tool:shovel`,
`tool:sickle` et `tool:hoe`. Pour une armure, la famille est déterminée par son
emplacement Hytale. `auto` reprend la famille détectée sur l'apparence.

## Persistance et sécurité

- HMAC-SHA-256 signe chaque parchemin avec le secret local.
- Chaque émission reçoit un UUID unique.
- Les UUID consommés sont persistés dans `redeemed-scrolls.json`.
- Une réservation empêche deux validations simultanées.
- La cible et le parchemin sont relus dans leurs emplacements exacts.
- Le parchemin est retiré après le remplacement réussi de l'objet ; en cas
  d'échec de consommation, le remplacement est annulé.
- Les données d'origine sont conservées et Skintale n'écrit que sous sa propre
  clé BSON.

Le pack `runtime-pack/` contient des variants qui héritent des objets d'origine
et remplacent uniquement leurs propriétés visuelles. `variants.json` permet de
les reconstruire après un redémarrage.

## Validation en jeu

Après chaque mise à jour :

1. ouvrir précisément `New World 1` ;
2. confirmer le chargement de la bonne version dans le log ;
3. donner un parchemin avec `/skintale give-scroll lame_runique` ;
4. faire un clic droit et ouvrir toutes les actions du menu ;
5. sélectionner un objet, contrôler l'aperçu et valider ;
6. vérifier le modèle tenu ou équipé et l'icône d'inventaire ;
7. vérifier que niveau, statistiques, durabilité, enchantements, runes et
   maîtrise n'ont pas changé ;
8. transférer l'objet lié au parchemin et confirmer que le skin reste ;
9. appliquer un skin par permission, transférer l'objet et confirmer que le
   skin est retiré ;
10. contrôler les logs client et serveur.

Rechercher au minimum : `SEVERE`, `Exception`, `Failed`, `CustomUI`,
`UnsupportedOperationException` et `Skintale`.

## Diagnostic

- Commande introuvable : `Heregade:Skintale` est probablement désactivé dans le
  `config.json` du monde ; l'activer puis redémarrer.
- `Ce parchemin est invalide` : item non signé, signature altérée, UUID déjà
  consommé ou skin retiré de la configuration.
- Liste compatible vide : famille incorrecte ou apparence introuvable.
- Menu permission vide : droit spécifique absent.
- Apparence personnelle immédiatement retirée : propriétaire ou permission ne
  correspond pas.
- Échec de chargement du runtime pack : vérifier l'objet parent et l'apparence,
  puis les erreurs d'assets du serveur.
- Erreur CustomUI visible uniquement côté client : consulter les logs du client,
  pas seulement `server.log`.
