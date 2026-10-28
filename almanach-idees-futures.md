# Almanach d'Heregade — idées à explorer

> Statut : document de réflexion. Ces pistes ne constituent ni une roadmap
> engagée ni des fonctionnalités déjà validées. Elles devront être cadrées,
> priorisées et testées avant toute implémentation.

## Vision

Faire évoluer Assetale d'un importateur de contenu vers un moteur de
découverte du monde. L'Almanach ne doit pas devenir un wiki donnant toutes les
réponses : il doit valoriser l'observation, l'expérimentation, la collection et
la mémoire personnelle du joueur.

Le niveau global de l'Almanach est volontairement exclu de ce document. Son
évolution sera étudiée séparément.

## 1. Fiches visuellement évolutives

Chaque étape de connaissance pourrait transformer réellement la fiche :

- `Inconnu` : page vide, silhouette ou illustration voilée ;
- `Pressenti` : vrai nom et esquisse approximative ;
- `Découvert` : icône, apparence et description générale ;
- `Étudié` : recettes, habitats, usages et relations ;
- `Maîtrisé` : modèle animé, variantes, secrets et statistiques personnelles.

L'objectif est que la progression soit perceptible autrement que par une
couleur ou un libellé.

## 2. Chronologie personnelle

Une section « Mon voyage » pourrait consigner automatiquement :

- les premières rencontres et découvertes importantes ;
- la date et le lieu approximatif de chaque événement ;
- le premier atelier, la première ressource rare et la première maîtrise ;
- les événements saisonniers vécus par le joueur ;
- les étapes marquantes de ses collections.

Cette chronologie resterait automatique : aucune commande ni saisie de texte
ne serait demandée au joueur.

## 3. Collections thématiques

Une entrée pourrait appartenir à plusieurs ensembles :

- faune des profondeurs ;
- flore médicinale ;
- technologies gobelines ;
- reliques temporelles ;
- créatures nocturnes ;
- ateliers d'Heregade ;
- contenu propre à une saison ou à un événement.

Compléter une collection pourrait accorder un sceau, un titre, une couverture
de livre ou un objet décoratif, sans avantage de puissance obligatoire.

## 4. Pistes de recherche

Le joueur pourrait épingler une entrée inconnue ou incomplète. L'Almanach
fournirait alors un indice progressif plutôt qu'une réponse exacte :

- type de région probable ;
- période de la journée ;
- famille de créature associée ;
- atelier susceptible d'étudier l'objet ;
- phénomène ou événement nécessaire.

Les indices devront rester suffisamment vagues pour préserver l'exploration.

## 5. Graphe des connaissances

Une vue dédiée pourrait représenter les relations découvertes entre les
contenus :

```text
Baies sauvages
├── utilisées dans → Potion de soin
├── trouvées dans → Forêt d'émeraude
├── consommées par → Lapin
└── étudiées avec → Atelier d'alchimie
```

Les branches inconnues resteraient voilées. Cette vue permettrait de comprendre
le monde sans afficher prématurément toutes les recettes.

## 6. Musée ou Cabinet d'Heregade

L'Almanach pourrait être prolongé dans le monde par des éléments physiques :

- vitrines pour les objets maîtrisés ;
- trophées de créatures ;
- herbiers et planches d'étude ;
- cartes murales ;
- reproductions décoratives d'objets rares ;
- plaques traduites automatiquement depuis les fiches.

Le musée donnerait une utilité sociale et architecturale aux collections.

## 7. Observations contextuelles rares

Une fiche pourrait recevoir des observations supplémentaires lorsque le joueur :

- rencontre une créature sous une météo particulière ;
- observe une plante à une heure précise ;
- utilise un atelier pendant un événement ;
- rencontre une variante rare ;
- assiste à une interaction entre plusieurs créatures.

Ces observations enrichiraient une entrée existante sans multiplier
artificiellement le nombre de fiches.

## 8. Mystères et pages fragmentées

Certaines connaissances pourraient nécessiter plusieurs fragments :

- une inscription trouvée dans une ruine ;
- un objet associé ;
- une créature liée ;
- une interaction particulière ;
- un événement mondial.

Réunir tous les fragments révélerait une page secrète, un récit ou une nouvelle
piste. Ce format conviendrait particulièrement à Aethertale et aux saisons.

## 9. Recherche communautaire

Le serveur entier pourrait contribuer à des objectifs communs :

- observer une famille de créatures un certain nombre de fois ;
- étudier toutes les ressources d'une région ;
- documenter un phénomène mondial ;
- restaurer collectivement une page ancienne.

La progression communautaire ne remplacerait pas l'Almanach individuel. Elle
débloquerait plutôt une illustration, un récit, un élément décoratif ou un
événement partagé.

## 10. Provenance des objets importants

Pour certains objets, l'Almanach pourrait mémoriser :

- la première date d'obtention ;
- la région ou l'activité d'origine ;
- le mode d'acquisition ;
- le premier joueur à l'avoir découvert sur le serveur ;
- le plus ancien exemplaire encore connu ;
- les quantités fabriquées, consommées ou utilisées.

Cette piste devra être limitée aux objets pertinents afin de ne pas alourdir les
sauvegardes.

## 11. Outils créateur Assetale

Assetale pourrait assister automatiquement les créateurs de contenu :

- générer la fiche depuis la configuration d'un asset ;
- récupérer ses traductions, son icône et sa silhouette ;
- détecter ses recettes, ateliers et relations ;
- déclarer ses règles de découverte ;
- vérifier que chaque étape de progression est atteignable ;
- signaler une entrée découvrable mais impossible à étudier ou maîtriser ;
- produire un rapport avant l'installation d'un pack.

Cette validation deviendrait importante à mesure que le catalogue grandit.

## Priorités proposées

### Priorité 1 — impact visuel immédiat

Fiches visuellement évolutives. Elles donnent une identité forte à l'Almanach
sans modifier le reste du gameplay.

### Priorité 2 — exploration guidée

Pistes de recherche et graphe des connaissances. Ensemble, ils rendent le
codex utile sans le transformer en JEI omniscient.

### Priorité 3 — présence dans le monde

Musée ou Cabinet d'Heregade. Cette étape relie la collection, la construction
et la dimension sociale du serveur.

## Contraintes à préserver

- aucune commande écrite nécessaire pour les joueurs ;
- progression individuelle conservée entre les patchs et les saisons ;
- aucune révélation prématurée des contenus secrets ;
- traductions natives Hytale réutilisées lorsque disponibles ;
- contenu custom configurable par Assetale ;
- profils clairsemés et traitements événementiels pour protéger les ressources
  serveur ;
- récompenses principalement narratives, cosmétiques ou utilitaires ;
- chaque entrée doit posséder un chemin vérifiable vers les états
  `Pressenti`, `Découvert`, `Étudié` et `Maîtrisé`.

## Questions pour un futur cadrage

- Le musée doit-il être personnel, partagé ou compatible avec les deux modes ?
- Les pistes doivent-elles être gratuites, gagnées ou limitées dans le temps ?
- Une observation rare doit-elle compter pour la maîtrise ou former une
  collection secondaire ?
- Comment préserver les mystères lors du partage communautaire des découvertes ?
- Quelles données de provenance méritent réellement une persistance serveur ?
- Quelles fonctionnalités doivent rester dans Assetale et lesquelles devront
  être exposées comme API à d'autres plugins Heregade ?

