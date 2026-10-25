# Essentiale - Wiki

## Fonctionnalites
- Homes: creation, suppression, home par defaut, limites, cooldowns et warmup.
- Warps: creation, suppression, liste, permissions (all/op), outils admin (info, setperm).
- Spawn: set spawn, first spawn, suppression, teleportation, protection de spawn.
- Teleportation: tpa/tpahere + accept/deny, tp/tphere, rtp, back, top.
- Kits: menu GUI, create/delete/give, cooldowns, one-time, remplacement d'inventaire.
- Messages: msg/reply, broadcast, motd, regles, infos Discord.
- Utilitaires joueur: fly, flyspeed, god, heal, clearinv, list, sleeppercent.
- Auto-broadcasts configures.
- Systeme de cooldown/warmup avec permissions de bypass.
- Stockage homes/warps/spawn/motd/regles/discord/back.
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

Essentiale ne transforme que les conteneurs provenant d'une droplist Hytale. Les coffres posés ou remplis par les joueurs ne sont jamais interceptés. Chaque joueur reçoit un tirage personnel persistant et plusieurs joueurs peuvent consulter le même coffre simultanément.

- `protectGeneratedChests`: empêche de casser le coffre et de récupérer aussi le contenu vanilla caché.
- `resetAfterHours`: `0` conserve définitivement l'état personnel; une valeur positive régénère le butin après ce délai.
- `enabledWorlds`: liste vide pour tous les mondes, ou noms des mondes autorisés.
- `excludedDropLists`: droplists qui doivent conserver le comportement vanilla.

Les données sont enregistrées sous `mods/Heregade_Essentiale/personal_loot/`.
