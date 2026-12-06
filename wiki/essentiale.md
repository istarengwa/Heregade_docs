# Essentiale - Wiki

## Fonctionnalites
- Homes: creation, suppression, home par defaut, limites, cooldowns et warmup.
- Warps: creation, suppression, liste, permissions (all/op), outils admin (info, setperm).
- Spawn: set spawn, first spawn, suppression, teleportation, protection de spawn.
- Teleportation: tpa/tpahere + accept/deny, tp/tphere, rtp, back, top.
- Kits: menu GUI, create/delete/give, cooldowns, one-time, remplacement d'inventaire.
- Messages: msg/reply, broadcast, regles.
- Utilitaires joueur: fly, flyspeed, god, heal, clearinv, list, sleeppercent.
- Auto-broadcasts configures.
- Systeme de cooldown/warmup avec permissions de bypass.
- Stockage homes/warps/spawn/regles/back.
- Placeholders via Placeholdertale.
- Designs Assetale pour les pierres physiques Essentiale.
- Coffres de butin personnels : plusieurs joueurs peuvent ouvrir le même coffre généré et chacun conserve son propre inventaire.

## Designs Assetale pour les pierres

Chaque pierre accepte un `designItemId` facultatif dans `mods/Heregade_Essentiale/config.json` :

```json
"teleportStone": {
  "itemId": "Essentiale_Teleport_Stone",
  "designItemId": "assetale:pierre_de_teleportation",
  "craftable": true,
  "level": 1,
  "cooldowns": {
    "home": 43200,
    "rtp": 43200,
    "spawn": 0
  }
}
```

- `itemId` reste l'objet fonctionnel Essentiale et assure la compatibilité avec les anciennes pierres.
- `designItemId` devient l'objet donné par `/egive` et reçoit le comportement Essentiale au clic droit.
- Une référence `assetale:<id>` invalide est ignorée proprement et Essentiale revient sur `itemId`.
- `/essentiale reload` recharge ces associations sans redémarrer le serveur.

## Coffres de butin personnels

La section `personalLoot` est ajoutée automatiquement à la configuration :

```json
"personalLoot": {
  "enabled": true,
  "protectGeneratedChests": true,
  "resetAfterHours": 0,
  "enabledWorlds": [],
  "excludedDropLists": []
}
```

Essentiale ne transforme que les conteneurs provenant d'une droplist Hytale. Les coffres posés ou remplis par les joueurs ne sont jamais interceptés. L’ouverture utilise la touche d’interaction native (F par défaut). Chaque joueur reçoit un tirage personnel persistant et plusieurs joueurs peuvent consulter le même coffre simultanément.

- `protectGeneratedChests`: empêche de casser le coffre et de récupérer aussi le contenu vanilla caché.
- `resetAfterHours`: `0` conserve définitivement l'état personnel; une valeur positive régénère le butin après ce délai.
- `enabledWorlds`: liste vide pour tous les mondes, ou noms des mondes autorisés.
- `excludedDropLists`: droplists qui doivent conserver le comportement vanilla.

Les retraits sont sauvegardés dès que le contenu change, puis à la fermeture et à l’arrêt du plugin. Une erreur de génération est signalée et permet de réessayer sans conserver un coffre vide définitif.

Les données sont enregistrées sous `mods/Heregade_Essentiale/personal_loot/`. Les anciens coffres dont la droplist avait déjà été effacée avant leur enregistrement ne sont pas convertis automatiquement.


## Atlas des outils — 0.2.17

Le clic droit sur une pierre ouvre le menu commun Heregade : Voyages, Homes, Intendance, Rappel et Pouvoirs. Chaque catégorie et ses actions exigent l’objet correspondant dans l’inventaire ou la permission `essentiale.tool.virtual.<rôle>` (`teleport`, `back`, `kit`, `top`, `fly`, `god`, `heal`). Sans accès, le bouton est grisé et inutilisable. L’état est réactualisé pendant l’ouverture et contrôlé à nouveau au clic.

Ces permissions remplacent uniquement la possession de l’objet : les recharges, permissions propres aux kits, claims uniques, limites de homes et restrictions de mondes RTP restent appliqués. Le menu utilise les vrais homes, kits et positions du joueur, sans données de démonstration. Les fonctions Warps et Joueurs restent verrouillées dans cette version.


### Correctif 0.2.18

Les trois icônes d’objets utilisent désormais la racine `Icons/Items/Essentiale/`, exigée par le validateur Hytale. Cela corrige le refus de chargement d’Essentiale 0.2.17 lors de la validation des assets. Les visuels du menu et les règles d’accès par objet ou permission sont conservés.

### Ajustement 0.2.19

Trois onglets (Voyages, Rappel, Intendance) sous le panneau ; deux pouvoirs de chaque côté (Sommet, Vol / Protection, Soin). Les états sont indiqués par le grisé, les verrous et la sélection cuivrée. Les libellés de disponibilité et d’accès sont retirés. Les trois icônes d’inventaire sont désormais des PNG natifs de 64 × 64 sous `Icons/ItemsGenerated/`, distincts des grandes textures du menu. Rendu client à confirmer dans New World 1.

### Modules glitch 0.2.20

Les onglets Voyages, Rappel et Intendance deviennent carrés, icônes au-dessus des noms et sélection par éclaircissement du cadre. Rappel et Intendance exigent toujours leur propre objet ou permission virtuelle. Les quatre pouvoirs s’activent directement dans leurs cadres glitch, avec des slots de capsules non craftables de 1, 5 ou 15 minutes. Leur visibilité nécessite `essentiale.glitch.access` (ou les accès administrateurs) ; cela n’accorde aucune charge gratuite. Le temps ne s’écoule qu’en activité. Pause et retrait conservent le restant ; expiration, mort, déconnexion et révocation arrêtent les effets. Les commandes historiques utilisent aussi les capsules. Le détail des objets, commandes admin et gestes est dans `essentiale/docs/atlas-menu.md`.

### Correctif CustomUI 0.2.21

Les cinq grilles de capsules utilisaient une expression absente du Common.ui Hytale 0.7.7, provoquant « Failed to load CustomUI documents » dès la connexion. Le style des grilles est désormais explicite. Les exports Common.ui sont vérifiés par un test de régression. Nouveau chargement du client à confirmer.

### Capsules et rechargeur — 0.2.22

Les capsules temporelles sont réservées au Vol et au Mode indestructible. Téléportation en hauteur, Soin, Rappel, Intendance, Foyer, Apparition et Warps utilisent des capsules à 1/5/15 charges. Enregistrer un home et s’y téléporter consomment chacun une charge. Le Soin remplace la régénération de 0.2.20 par une restauration ponctuelle.

Warps remplace Exploration ; le rechargeur occupe l’ancienne carte Warps. L’énergie monte en jeu : 1 point/30 s, maximum 100, coût 20 (10 minutes) par capsule vide rechargée. Le remplissage prend 5 s et donne une variante aléatoire persistée parmi 27. Le libellé permanent « Capsules glitch » est retiré. `/rtp` exige désormais `essentiale.admin.rtp`. Voir `essentiale/docs/atlas-menu.md` pour les accès, les gestes et la compatibilité des anciens objets.

### Slot central automatique — 0.2.23 (fonctionnement actuel)

Le rechargeur n’a plus de page séparée. Une capsule vide se place dans son unique slot directement sur l’Atlas ; jouer pendant 10 minutes la recharge automatiquement, même menu fermé. La progression est propre à la capsule : aucun temps/énergie n’est accumulé avant son insertion. Le bouton × permet le retrait partiel sans perdre l’avancement ni relancer le résultat. La capsule prête se récupère dans le même slot. Le crash du sélecteur `#EnergyFill.Anchor.Width` est corrigé par une ProgressBar native mise à jour via `.Value`.
