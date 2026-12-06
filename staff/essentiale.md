# Essentiale - Commandes staff

## Partie joueurs
- `/home [nom]` - Se teleporter vers un home (ou le home par defaut). Permission: `essentiale.command.home`.
- `/home list` - Lister ses homes. Permission: `essentiale.command.home`.
- `/home help` - Afficher l'aide des homes. Permission: `essentiale.command.home`.
- `/homes` - Alias pour lister ses homes. Permission: `essentiale.command.home`.
- `/sethome <nom>` - Enregistrer sa position comme home. Permission: `essentiale.command.sethome`.
- `/delhome <nom>` - Supprimer un home. Permission: `essentiale.command.delhome`.
- `/setdefaulthome <nom>` - Definir le home par defaut. Permission: `essentiale.command.setdefaulthome`.
- `/warp <nom>` - Se teleporter vers un warp. Permission: `essentiale.command.warp`.
- `/warp list` - Lister les warps disponibles. Permission: `essentiale.command.warp`.
- `/warp help` - Afficher l'aide des warps. Permission: `essentiale.command.warp`.
- `/warps` - Alias pour lister les warps disponibles. Permission: `essentiale.command.warp`.
- `/spawn` - Se teleporter au spawn. Permission: `essentiale.command.spawn`.
- `/rules` - Afficher les regles du serveur. Permission: `essentiale.command.rules`.
- `/tpa <joueur>` - Demander a se teleporter vers un joueur. Permission: `essentiale.command.tpa`.
- `/tpa accept` - Accepter la derniere demande de teleportation. Permission: `essentiale.command.tpa`.
- `/tpa deny` - Refuser la derniere demande de teleportation. Permission: `essentiale.command.tpa`.
- `/tpaccept` - Alias pour accepter une demande de teleportation. Permission: `essentiale.command.tpa`.
- `/tpdeny` - Alias pour refuser une demande de teleportation. Permission: `essentiale.command.tpa`.
- `/tpahere <joueur>` - Demander a un joueur de se teleporter vers vous. Permission: `essentiale.command.tpahere`.
- `/rtp` - Teleportation aleatoire dans le monde courant. Permission: `essentiale.command.rtp`.
- `/back` - Retourner a la position precedente. Permission: `essentiale.command.back`.
- `/msg <joueur> <message>` - Envoyer un message prive. Permission: `essentiale.command.msg`.
- `/reply <message>` - Repondre au dernier message (alias: `/r`). Permission: `essentiale.command.msg`.
- `/kit` - Ouvrir le menu des kits. Permission: `essentiale.command.kit`.
- `/list` - Lister les joueurs connectes (alias: `/online`, `/who`). Permission: `essentiale.command.list`.
- `/top` - Se teleporter au point le plus haut du chunk courant. Permission: `essentiale.command.top`.

## Partie admin (commandes + permissions)
- `/home [nom]` - Se teleporter vers un home (ou le home par defaut). Permission: `essentiale.command.home`.
- `/home list` - Lister ses homes. Permission: `essentiale.command.home`.
- `/home help` - Afficher l'aide des homes. Permission: `essentiale.command.home`.
- `/homes` - Alias pour lister ses homes. Permission: `essentiale.command.home`.
- `/sethome <nom>` - Enregistrer sa position comme home. Permission: `essentiale.command.sethome`.
- `/delhome <nom>` - Supprimer un home. Permission: `essentiale.command.delhome`.
- `/setdefaulthome <nom>` - Definir le home par defaut. Permission: `essentiale.command.setdefaulthome`.
- `/warp <nom>` - Se teleporter vers un warp. Permission: `essentiale.command.warp`.
- `/warp list` - Lister les warps disponibles. Permission: `essentiale.command.warp`.
- `/warp help` - Afficher l'aide des warps. Permission: `essentiale.command.warp`.
- `/warps` - Alias pour lister les warps disponibles. Permission: `essentiale.command.warp`.
- `/setwarp <nom> [all|op]` - Definir un warp (permission optionnelle). Permission: `essentiale.command.setwarp`.
- `/delwarp <nom>` - Supprimer un warp. Permission: `essentiale.command.delwarp`.
- `/warpadmin` - Lister les warps en mode admin. Permission: `essentiale.command.warpadmin`.
- `/warpadmin info <nom>` - Infos detaillees d'un warp. Permission: `essentiale.command.warpadmin`.
- `/warpadmin setperm <nom> <all|op>` - Definir la permission d'un warp. Permission: `essentiale.command.warpadmin`.
- `/spawn` - Se teleporter au spawn. Permission: `essentiale.command.spawn`.
- `/setspawn` - Definir le spawn. Permission: `essentiale.command.setspawn`.
- `/setfirstspawn` - Definir le first spawn. Permission: `essentiale.command.setfirstspawn`.
- `/delspawn` - Supprimer le spawn. Permission: `essentiale.command.delspawn`.
- `/rules` - Afficher les regles du serveur. Permission: `essentiale.command.rules`.
- `/tpa <joueur>` - Demander a se teleporter vers un joueur. Permission: `essentiale.command.tpa`.
- `/tpa accept` - Accepter la derniere demande de teleportation. Permission: `essentiale.command.tpa`.
- `/tpa deny` - Refuser la derniere demande de teleportation. Permission: `essentiale.command.tpa`.
- `/tpaccept` - Alias pour accepter une demande de teleportation. Permission: `essentiale.command.tpa`.
- `/tpdeny` - Alias pour refuser une demande de teleportation. Permission: `essentiale.command.tpa`.
- `/tpahere <joueur>` - Demander a un joueur de se teleporter vers vous. Permission: `essentiale.command.tpahere`.
- `/tp <joueur>` - Se teleporter directement vers un joueur. Permission: `essentiale.command.tp`.
- `/tphere <joueur>` - Teleporter un joueur vers vous. Permission: `essentiale.command.tphere`.
- `/rtp` - Teleportation aleatoire. Permission: `essentiale.command.rtp`.
- `/back` - Retourner a la position precedente. Permission: `essentiale.command.back`.
- `/msg <joueur> <message>` - Envoyer un message prive. Permission: `essentiale.command.msg`.
- `/reply <message>` - Repondre au dernier message (alias: `/r`). Permission: `essentiale.command.msg`.
- `/kit` - Ouvrir le menu des kits. Permission: `essentiale.command.kit`.
- `/kit create <nom> [cooldown]` - Creer un kit depuis l'inventaire. Permission: `essentiale.command.kit.create`.
- `/kit delete <nom>` - Supprimer un kit. Permission: `essentiale.command.kit.delete`.
- `/kit give <joueur> <kit>` - Donner un kit a un joueur. Permission: `essentiale.command.kit.give`.
- `/broadcast <message>` - Envoyer un message global (alias: `/bc`). Permission: `essentiale.command.broadcast`.
- `/list` - Lister les joueurs connectes (alias: `/online`, `/who`). Permission: `essentiale.command.list`.
- `/god` - Activer ou desactiver l'invulnerabilite. Permission: `essentiale.command.god`.
- `/heal` - Restaurer la sante. Permission: `essentiale.command.heal`.
- `/fly` - Activer ou desactiver le vol. Permission: `essentiale.command.fly`.
- `/flyspeed <10-100|reset>` - Definir la vitesse de vol. Permission: `essentiale.command.flyspeed`.
- `/top` - Se teleporter au point le plus haut du chunk courant. Permission: `essentiale.command.top`.
- `/clearinv` - Vider l'inventaire (alias: `/clearinventory`, `/ci`). Permission: `essentiale.command.clearinv`.
- `/sleeppercent [pourcentage]` - Definir ou afficher le pourcentage de sommeil. Permission: `essentiale.command.sleeppercent`.
- `/essentiale reload` - Recharger la config Essentiale (alias: `/ee`). Permission: `essentiale.admin.reload`.

## Permissions supplementaires
- `essentiale.admin.*` - Donne tous les droits Essentiale (et bypass warmup/cooldown).
- `essentiale.command.spawn.protection.bypass` - Bypass la protection de spawn.
- `essentiale.command.rtp.bypass.cooldown` - Bypass le cooldown RTP.
- `essentiale.command.rtp.bypass.warmup` - Bypass le warmup RTP.
- `essentiale.command.kit.bypass.cooldown` - Bypass le cooldown des kits.
- `essentiale.command.home.limit.<n>` - Limite de homes par joueur.
- `essentiale.command.home.limit.unlimited` - Homes illimites.
- `essentiale.command.warp.<warp>` - Acces a un warp specifique.
- `essentiale.command.kit.<kit>` - Acces a un kit specifique.
- `essentiale.command.rtp.<world>` - Acces RTP par monde.
- `essentiale.command.back.<world>` - Acces /back par monde.
- `essentiale.command.back.ondeath` - Autorise l'enregistrement de /back a la mort.


## Menus par objet — 0.2.17

Les permissions `essentiale.tool.virtual.teleport`, `.back`, `.kit`, `.top`, `.fly`, `.god` et `.heal` remplacent chacune la possession de l’objet de leur catégorie. Le suffixe suit à chaque fois le préfixe complet `essentiale.tool.virtual`. Aucun accès n’est accordé automatiquement : attribuer les permissions voulues via le fournisseur existant. Les restrictions et permissions d’un kit continuent de s’appliquer.

Le retrait d’une permission ou d’un objet est reflété dans le menu en environ 500 ms et contrôlé immédiatement au clic. L’objet peut être dans le stockage, la barre rapide, le sac ou les emplacements d’équipement du joueur ; un coffre externe ne compte pas.

### Capsules glitch — 0.2.20

Accès joueurs aux quatre cadres : `essentiale.glitch.access`. `essentiale.admin.*` et `hytale.command.op.*` les révèlent aussi, sans contourner les capsules. Les permissions `essentiale.tool.virtual.back` et `.kit` continuent à remplacer uniquement le médaillon/sac pour les trois menus ordinaires.

Distribution non craftable : `/egive capsule-<top|fly|god|heal>-<60|300|900> Pseudo 1` avec `essentiale.admin.tool.give`. Exemple : `/egive capsule-god-300 Pseudo 1`. Aucun menu de distribution n’est ajouté.

Les charges sont persistées dans `glitch-charges.json`, mises en pause hors ligne et au redémarrage. Une capsule partielle retirée conserve le temps dans `Essentiale.Glitch.RemainingMillis`. Le slot et les transferts sont validés côté serveur. Les commandes `/god` et `/fly` exigent maintenant une charge insérée ; leur permission ne donne plus d’effet illimité. Sommet se répète au clic durant l’activité ; clic droit pour mettre en pause. Le Soin rend 5 % de santé maximale par seconde. Validation Hytale de 0.2.20 restant à effectuer par le joueur.

### Correctif CustomUI 0.2.21

Les cinq grilles de capsules utilisaient une expression absente du Common.ui Hytale 0.7.7, provoquant « Failed to load CustomUI documents » dès la connexion. Le style des grilles est désormais explicite. Les exports Common.ui sont vérifiés par un test de régression. Nouveau chargement du client à confirmer.

### Économie de capsules — 0.2.22 (remplace le fonctionnement 0.2.20)

Durées uniquement pour Fly/God ; charges pour Top/Heal/Back/Kit/Home/Spawn/Warp. Exemples : `/egive capsule-home-5 Pseudo 1`, `/egive capsule-fly-300 Pseudo 1`, `/egive capsule-empty Pseudo 1`. Les capsules Home paient création, voyage, suppression et changement du défaut. Les règles propres aux kits et warps restent appliquées. La distribution administrative conserve ses permissions ; aucune permission n’ajoute d’énergie ou de charge gratuite aux usages.

Énergie de jeu : 100 maximum, 1/30 s en ligne vivant, 20 par recharge, 5 s de remplissage. Config `glitch-economy.json`, données `glitch-energy.json`. Récompense persistée dès le lancement, gardée en cas d’inventaire plein. Les anciennes capsules Top/Soin et leurs budgets partiels sont convertis en charges proportionnelles. Les métadonnées utilisent `Essentiale.Glitch.RemainingMillis` pour le temps et `.RemainingUses` pour les utilisations.

Onirotale 1.0.3 fournit la capsule vide sur 25 % des vrais échecs de capture avec dispositif consommé (`failed-capture-glitch-chance`). Aucun loot pour une cible invalide/protégée ou un dispositif réutilisable ; intégration ignorée si l’asset Essentiale manque. RTP est retiré du menu et réservé à `essentiale.admin.rtp`.

### Correctif et recharge directe — 0.2.23

Le slot unique du rechargeur est directement dans l’Atlas. Il démarre à l’insertion d’une capsule vide ; 600 secondes de jeu connecté et vivant la chargent, sans exiger d’action dans un menu dédié. La réserve d’énergie et le bouton de lancement de 0.2.22 sont retirés. La configuration devient `glitch-recharger.json` (`rechargeSeconds`), l’état `glitch-recharger-state.json`. Migration unique des capsules/résultats de l’ancien fichier ; celui-ci est conservé intact. Le retrait partiel restitue la capsule vide avec son temps restant et son résultat scellé dans `Essentiale.Glitch.Recharge`, sans rechargement gratuit. Aucun changement dans Onirotale 1.0.3. Le rendu utilise la propriété native `ProgressBar.Value` et non `Anchor.Width`.
