# Cadrage — Refonte `essentiale` en outils physiques (atelier/établi)

> À valider avant toute implémentation. Conforme au workflow `AGENTS.md` (bin/docx) et aux préférences utilisateur (cadrage Markdown avant code).

## Objectif

Transformer les commandes joueur d'`essentiale` en **outils physiques** (items Hytale) activés par **clic droit en main**, accessibles via l'**établi** natif pour les outils craftables, ou via commande admin pour les outils rares. Niveau 1 uniquement pour le moment.

## Principes communs

- **Activation** : clic droit en main (hors UI ouvrable → menu CustomUI dédié).
- **Niveau 1 uniquement** pour cette itération.
- **Cooldown 12h** par fonction pour les outils craftables niveau 1 (cooldowns **indépendants** par fonction, mais liés au niveau de l'objet).
- **Cooldown 24h** pour `god` et `heal` (outils non craftables).
- **Pas de cooldown** pour `spawn` dans le menu de la pierre de téléportation.
- **Cooldowns persistants** par joueur/fonction/niveau (stockage dataDirectory).
- **Craft** : recipes enregistrés dans l'**établi Hytale natif** pour les outils craftables.
- **Configurable** dans `config.yml` : cooldowns, craftabilité, niveau, item ID, recipe.
- **Commande admin unique** : `/egive <outil> <joueur> [quantité]` (ex: `/egive fly Steve 1`). Préfixe `e` pour éviter la collision avec `/give` natif Hytale.
- **On garde** les commandes admin classiques (`/sethome` etc.) en plus du menu.
- **Préfixe item IDs** : `Essentiale_*` (validé).

## Outils — périmètre

### Outils craftables (établi, niveau 1, cooldown 12h par fonction)

| Outil | Item ID | Active | Menu CustomUI ? |
|---|---|---|---|
| **Pierre de téléportation** | `Essentiale_Teleport_Stone` | Menu multifonction | Oui |
| **Pierre de retour** | `Essentiale_Return_Stone` | `back` | Non (action directe) |
| **Pierre de kits** | `Essentiale_Kit_Stone` | `kit` (menu kits) | Oui (menu kits existant) |

**Pierre de téléportation — menu CustomUI dédié (page unique Homes) :**

Boutons **déverrouillés niveau 1** :
- **Home** → téléportation au home par défaut (cooldown 12h)
- **Homes** (page unique) → `sethome`, `delhome`, `setdefaulthome`, `list`, `tp home` (tout dans le menu, cooldown 12h sur la tp)
- **RTP** → téléportation aléatoire (cooldown 12h, indépendant de Home)
- **Spawn** → téléportation au spawn (**sans cooldown**, indépendant)

Boutons **verrouillés niveau 1** (feature non disponible, pas d'indication "niveau X" dans le menu, juste verrou visuel) :
- **Warp** → verrouillé (futur niveau supérieur)
- **TP joueur** → verrouillé (futur niveau supérieur, futur autre plugin)

**Pattern de verrouillage** (reproduction hearthtale `HearthMenuPage.kt`) :
- `#<Name>Lock.Visible = !unlocked` (élément graphique de cadenas dans l'UI)
- Texte du bouton : `<NOM>\nVERROUILLÉ` (ou `VERROUILLÉE`)
- Aucun message "débloque au niveau X" — juste le verrou, pas d'indication de niveau

### Outils non craftables (rares, admin give, future marketplace)

| Outil | Item ID | Active | Cooldown | Récupération |
|---|---|---|---|---|
| **Pierre de sommet** | `Essentiale_Top_Stone` | `top` | 12h | `/egive top` |
| **Pierre de vol** | `Essentiale_Fly_Stone` | `fly` (toggle) | 12h | `/egive fly` |
| **Pierre divine** | `Essentiale_God_Stone` | `god` (toggle) | 24h | `/egive god` |
| **Pierre de soin** | `Essentiale_Heal_Stone` | `heal` | 24h | `/egive heal` |

### Hors périmètre outils (conservés en commandes classiques)

- **TP** (`/tp`, `/tphere`, `/tpa`, `/tpaccept`, `/tpdeny`, `/tpahere`) — futur autre plugin, **ne pas y toucher**. (Le TP joueur est verrouillé dans le menu de la pierre de téléportation mais aucune logique n'est implémentée côté essentiale.)
- **Warp** (`/warp`, `/setwarp`, `/delwarp`, `/warps`, `/warpadmin`) — commandes conservées ; verrouillé dans le menu pierre de téléportation, pas d'outil dédié pour le moment.
- **Commandes info/chat** : `/msg`, `/reply`, `/broadcast`, `/motd`, `/rules`, `/discord`, `/list`, `/flyspeed`, `/clearinv`, `/sleeppercent` — restent en commandes classiques.
- **Commandes admin existantes** (`/sethome`, `/setspawn`, `/setfirstspawn`, `/delspawn`, `/setwarp`, `/delwarp`, `/warpadmin`, `/essentialeadmin`) — **conservées**.

## Architecture technique (alignée sur rankuptale)

### Package & build
- Migration `com.essentiale` → `com.heregade.essentiale`
- `build.gradle.kts` : Kotlin 2.0.21 + `com.gradleup.shadow` 9.3.1, JVM 22, `processResources` expand manifest
- `manifest.json` : `Group=Heregade`, `Main=com.heregade.essentiale.EssentialePlugin`, `IncludesAssetPack=true`, `ServerVersion="=0.7.4"`
- Dépendance serveur : `docs/HytaleServer/HytaleServer.jar` synchronisé dans `essentiale/libs/`

### Structure cible
```
src/main/kotlin/com/heregade/essentiale/
├── EssentialePlugin.kt
├── api/
│   └── EssentialeApi.kt              # API publique (homes, warps, spawn, cooldowns, toolManager) — register/unregister
├── config/
│   └── ConfigStore.kt                # config.yml + tool overrides (cooldowns, craftabilité, item IDs, recipes)
├── tools/
│   ├── ToolManager.kt                # registry des outils, item IDs, activation par clic droit
│   ├── ToolIds.kt                    # constantes item IDs (Essentiale_*)
│   ├── ToolCooldownService.kt        # cooldowns persistants par joueur/fonction/niveau
│   ├── TeleportStoneTool.kt          # ouvre le menu CustomUI (home/rtp/spawn + warp/tp verrouillés)
│   ├── ReturnStoneTool.kt            # back
│   ├── KitStoneTool.kt               # ouvre menu kits
│   ├── TopStoneTool.kt               # top
│   ├── FlyStoneTool.kt               # fly toggle
│   ├── GodStoneTool.kt               # god toggle
│   └── HealStoneTool.kt              # heal
├── gui/
│   ├── TeleportMenuPage.kt           # menu pierre de téléportation (Home/Homes/RTP/Spawn + Warp/TP verrouillés)
│   ├── HomesMenuPage.kt              # page unique : sethome/delhome/setdefaulthome/list/tp
│   ├── KitMenuPage.kt                # menu kits existant (refonte)
│   └── KitEntryPage.kt               # entrée kit
├── recipes/
│   └── ToolRecipes.kt                # enregistrement recipes établi (pierre téléportation, retour, kits)
├── storage/                          # réutilise fichiers existants (homes.yml, warps.yml, spawn.yml, etc.)
│   ├── HomeStorage.kt
│   ├── WarpStorage.kt                # conservé (commandes warp restent)
│   ├── SpawnStorage.kt
│   ├── BackStorage.kt
│   ├── MotdStorage.kt
│   ├── RulesStorage.kt
│   ├── DiscordStorage.kt
│   ├── AutoBroadcastStorage.kt
│   └── ToolCooldownStorage.kt        # NOUVEAU — cooldowns outils par joueur/fonction/niveau
├── services/                         # logique métier conservée
│   ├── HomeService.kt
│   ├── WarpService.kt                # conservé
│   ├── SpawnService.kt
│   ├── BackService.kt
│   ├── RtpService.kt
│   ├── KitService.kt
│   ├── TpaService.kt                 # conservé (commandes tp restent)
│   ├── CooldownService.kt            # cooldowns commandes classiques
│   ├── WarmupService.kt
│   ├── MessageService.kt
│   ├── MotdService.kt
│   ├── AutoBroadcastService.kt
│   ├── SleepService.kt
│   ├── SpawnProtectionService.kt
│   └── GodService.kt
├── systems/
│   ├── PlayerDeathSystem.kt
│   └── SpawnProtectionSystem.kt
├── listener/
│   ├── FirstSpawnListener.kt
│   ├── ChatListener.kt
│   ├── MotdListener.kt
│   ├── RespawnListener.kt
│   └── ToolUseListener.kt             # NOUVEAU — intercepte clic droit sur item outil → ToolManager.activate()
├── commands/
│   ├── CommandBootstrap.kt
│   ├── GiveToolCommand.kt             # NOUVEAU — /egive <outil> <joueur> [quantité]
│   └── (commandes classiques conservées : home, warp, spawn, tpa, kit, misc, etc.)
└── util/
    ├── MessageFormatter.kt
    ├── PlayerFinder.kt
    ├── PlayerResolver.kt
    ├── TeleportUtil.kt
    └── KitUtil.kt
```

### Compatibilité data
- **Réutilisation** des fichiers existants (`homes.yml`, `warps.yml`, `spawn.yml`, `motd.yml`, `rules.yml`, `discord.yml`, `back.yml`) au même format et emplacement (`dataDirectory`).
- **Nouveau fichier** `tool_cooldowns.yml` (ou JSON) pour les cooldowns outils par joueur/fonction/niveau.
- **Aucune perte** de données homes/warps/spawn existantes.

### API publique
- `EssentialeApi` (modèle `RankuptaleApi`) : expose `HomeService`, `WarpService`, `SpawnService`, `CooldownService`, `ToolManager` pour les autres plugins.
- `register/unregister` dans `setup()/shutdown()`.
- `PlaceholderManager` conforme à Placeholdertale (placeholders outils : cooldown restant, niveau, etc.).

### Assets / placeholders
- Je génère des **placeholders visuels** (textures/icones) au besoin pour les outils, intégrés dans l'asset pack du plugin. Tu pourras remplacer par tes assets plus tard.

## Config (`config.yml`)

```yaml
tools:
  teleport_stone:
    enabled: true
    craftable: true
    item_id: "Essentiale_Teleport_Stone"
    level: 1
    cooldowns:
      home: 12h
      rtp: 12h
      spawn: 0       # pas de cooldown
      # warp: verrouillé niveau 1 (pas de cooldown défini)
      # tp_player: verrouillé niveau 1 (pas de cooldown défini)
  return_stone:
    enabled: true
    craftable: true
    item_id: "Essentiale_Return_Stone"
    level: 1
    cooldowns:
      back: 12h
  kit_stone:
    enabled: true
    craftable: true
    item_id: "Essentiale_Kit_Stone"
    level: 1
    cooldowns:
      kit: 12h
  top_stone:
    enabled: true
    craftable: false
    item_id: "Essentiale_Top_Stone"
    level: 1
    cooldowns:
      top: 12h
  fly_stone:
    enabled: true
    craftable: false
    item_id: "Essentiale_Fly_Stone"
    level: 1
    cooldowns:
      fly: 12h
  god_stone:
    enabled: true
    craftable: false
    item_id: "Essentiale_God_Stone"
    level: 1
    cooldowns:
      god: 24h
  heal_stone:
    enabled: true
    craftable: false
    item_id: "Essentiale_Heal_Stone"
    level: 1
    cooldowns:
      heal: 24h
recipes:
  teleport_stone: [ ... ]   # recipe établi Hytale
  return_stone: [ ... ]
  kit_stone: [ ... ]
```

## Étapes d'implémentation (après validation)

1. **Squelette** : package, build.gradle.kts, manifest, ConfigStore, EssentialeApi, EssentialePlugin
2. **Tools core** : ToolManager, ToolIds, ToolCooldownService, ToolCooldownStorage, ToolUseListener, GiveToolCommand (`/egive`)
3. **Outils craftables** : TeleportStoneTool + menus (TeleportMenuPage avec Warp/TP verrouillés style hearthtale, HomesMenuPage page unique), ReturnStoneTool, KitStoneTool + KitMenuPage
4. **Outils non craftables** : TopStoneTool, FlyStoneTool, GodStoneTool, HealStoneTool
5. **Recipes** : ToolRecipes (établi) pour outils craftables
6. **Migration services/storage** : depuis `com.essentiale` vers `com.heregade.essentiale` (logique conservée)
7. **Commandes classiques conservées** : re-câblage package
8. **Placeholders** : PlaceholderManager (cooldowns outils, niveaux)
9. **Assets placeholders** : génération textures/icones outils au besoin
10. **Doc** : `docs/wiki/essentiale.md`, `docs/staff/essentiale.md`, `docs/player/essentiale.md`, `docs/placeholder/essentiale.md`
11. **Build + test** selon `AGENTS.md` : `./gradlew clean test build`, vérif manifest JAR, test dans New World 1

## Décisions validées

- ✅ Préfixe item IDs : `Essentiale_*`
- ✅ `/egive` (préfixe `e` pour éviter collision `/give` natif)
- ✅ Menu Homes : page unique (sethome/delhome/setdefaulthome/list/tp)
- ✅ Warp et TP joueur ajoutés à la pierre de téléportation en mode **verrouillé** (style claims hearthtale `HearthMenuPage.kt` : `#<Name>Lock.Visible = !unlocked`, texte `VERROUILLÉ`/`VERROUILLÉE`), feature non disponible niveau 1, **pas d'indication de niveau** dans le menu
- ✅ Assets : je génère des placeholders au besoin

## Hors scope (rappel)

- Pas d'outil dédié pour warp (verrouillé dans pierre de téléportation, commandes classiques conservées)
- Pas d'outil pour tp/tpa (futur autre plugin, ne pas y toucher ; verrouillé dans pierre de téléportation)
- Niveau 1 uniquement (pas de niveaux 2+ pour le moment)
- Pas de marketplace (future)
- Pas de variante "kit spécifique" pour la pierre de kits (future, configurable plus tard)
