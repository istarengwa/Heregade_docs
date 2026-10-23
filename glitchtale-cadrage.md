# Cadrage produit et technique — Glitchtale

> Document de référence à valider avant toute implémentation.
>
> Projet : **Heregade : Glitch World**  
> Plugin cible : **Glitchtale**  
> Statut : cadrage fonctionnel initial  
> Date : 21 octobre 2026

## 1. Vision

Glitchtale est un plugin Hytale autonome qui transforme les fondations du développement informatique en aventures jouables.

Le joueur ne doit jamais avoir l'impression de suivre un cours. Il explore des failles violettes, comprend les règles anormales d'un donjon, apprend à les exploiter puis utilise ce qu'il a découvert pour résoudre le Glitch.

Chaque donjon est un programme devenu physique :

- les salles représentent des étapes d'exécution ;
- les couloirs représentent le flux de contrôle ;
- les objets représentent des données ;
- les machines représentent des fonctions ;
- les embranchements représentent des conditions ;
- les répétitions représentent des boucles ;
- les anomalies représentent des erreurs ;
- le cœur final représente le problème à diagnostiquer et résoudre.

Le joueur apprend ainsi à observer, formuler une hypothèse, expérimenter, lire un résultat, corriger puis généraliser. Il apprend à raisonner comme un développeur avant de rencontrer le vocabulaire ou la syntaxe du code.

## 2. Principes non négociables

1. **Plugin autonome** : Glitchtale ne modifie aucun autre plugin et ne dépend d'aucun autre plugin Heregade pour fonctionner.
2. **Apprentissage invisible** : le niveau pédagogique et les compétences estimées d'un joueur ne sont jamais affichés.
3. **Progression personnelle** : chaque joueur reçoit un donjon adapté à son historique et à ses acquis cachés.
4. **Donjons solo** : plusieurs joueurs peuvent entrer dans une même faille, mais chacun joue dans sa propre instance.
5. **Résolution collective par une victoire individuelle** : une seule complétion suffit à protéger le monde et arrêter l'infection.
6. **Conséquence réelle dans le monde** : tant que la faille n'est pas résolue, le virus se propage et rend les blocs contaminés inutilisables.
7. **Aucune destruction irréversible** : les constructions, conteneurs, contenus et propriétés des joueurs doivent être restaurés sans perte.
8. **Récompenses liées aux Glitchs** : les résolutions produisent des signatures personnelles qui font progresser un pass visible et débloquent des objets thématiques.
9. **Extensibilité pédagogique** : le moteur doit pouvoir accueillir plus tard les modules de formation d'une API externe.
10. **Validation réelle dans Hytale** : une compilation réussie ne suffira jamais à déclarer une mécanique terminée.

## 3. Ce que Glitchtale n'est pas

- Ce n'est pas un système demandant un client modifié ou un logiciel de triche réel.
- Ce n'est pas un quiz de programmation habillé en donjon.
- Ce n'est pas une dépendance commune imposée aux autres plugins Heregade.
- Ce n'est pas un moteur capable de générer sans contrôle n'importe quel exercice depuis du texte libre.
- Ce n'est pas une connexion directe du serveur Hytale à la base de données de l'entreprise.
- Ce n'est pas un système qui détruit définitivement les blocs contaminés.
- Ce n'est pas un classement public du niveau technique des joueurs.

## 4. Terminologie

### Faille

Événement violet apparaissant dans le monde principal. Elle possède une position, un état, un territoire contaminé et une capacité d'accueil configurable.

### Glitch

Anomalie logique à l'origine de la faille. Il définit le thème pédagogique, les mécaniques du donjon et sa famille de récompenses.

### Infection

Propagation du Glitch à travers les blocs du monde. Un bloc infecté reste présent, mais ne peut plus être cassé, placé, ouvert, activé ou utilisé.

### Instance

Donjon solo généré pour un joueur à partir de son profil pédagogique caché.

### Écho stabilisé

Instance encore active après qu'un autre joueur a déjà résolu la faille globale. Elle n'infecte plus le monde, mais le joueur peut la terminer pour sa progression personnelle.

### Signature résolue

Objet personnel, unique et consommable obtenu après la réussite d'un donjon. Il est inséré dans le Terminal pour alimenter le pass.

### Terminal

Objet personnel ouvrant l'interface de Glitchtale : pass, signatures, récompenses, charges temporaires et historique visible autorisé.

### Profil pédagogique

Modèle interne et invisible décrivant les concepts rencontrés, maîtrisés ou encore fragiles. Il ne doit jamais être présenté au joueur sous forme de niveau scolaire ou technique.

## 5. Boucle de jeu principale

```text
Une faille violette apparaît
          ↓
Le virus contamine progressivement le monde
          ↓
De 1 à N joueurs entrent, dans la limite configurée
          ↓
Un donjon solo différent est généré pour chacun
          ↓
Le joueur découvre et maîtrise la règle anormale
          ↓
Il réutilise cette connaissance pour résoudre le cœur
          ↓
La première complétion arrête l'infection globale
          ↓
Chaque joueur qui termine valide son propre donjon
          ↓
Il obtient une Signature résolue personnelle
          ↓
La Signature est insérée dans le Terminal
          ↓
Le pass progresse et déverrouille des récompenses
```

## 6. Cycle de vie d'une faille

### 6.1 Apparition

- La faille apparaît dans le monde principal avec une identité unique.
- Son apparence est toujours dominée par le violet afin de construire une identité visuelle immédiatement reconnaissable.
- Son thème pédagogique n'est pas explicitement révélé.
- Les zones explicitement interdites par configuration, comme le spawn technique ou une zone administrative, ne peuvent pas devenir son point d'origine.
- Une faille peut ensuite se propager jusque dans les claims des joueurs.

### 6.2 États

Une faille suit une machine d'états explicite :

```text
SPAWNING → ACTIVE → STABILIZED → CLOSED
              └────→ RECOVERY
```

- `SPAWNING` : création du noyau et vérification de la zone.
- `ACTIVE` : propagation, entrées autorisées et instances en cours.
- `STABILIZED` : une première complétion a eu lieu ; propagation arrêtée, monde restauré et aucune nouvelle entrée autorisée.
- `CLOSED` : toutes les instances sont terminées, abandonnées ou expirées ; les ressources temporaires sont nettoyées.
- `RECOVERY` : état de sécurité utilisé après une erreur ou un redémarrage incomplet afin de restaurer les blocs et les joueurs.

### 6.3 Capacité

- La capacité est configurable par faille.
- Valeur initiale recommandée : `10` joueurs simultanés.
- Elle n'est jamais codée en dur.
- Lorsqu'une instance se libère avant la résolution globale, une nouvelle entrée peut être acceptée.
- Après stabilisation, aucun nouveau joueur ne peut entrer, même si une place est disponible.

### 6.4 Première complétion

La première réussite doit effectuer une transition atomique de `ACTIVE` vers `STABILIZED` :

1. enregistrer le gagnant et le donjon validé ;
2. refuser toute nouvelle entrée ;
3. arrêter immédiatement la propagation ;
4. rendre immédiatement les blocs contaminés utilisables ;
5. restaurer leur apparence et leur état, éventuellement avec une animation visuelle progressive ;
6. transformer les autres instances actives en Échos stabilisés.

Deux réussites au même instant ne doivent jamais déclencher deux restaurations ou deux fermetures globales.

### 6.5 Échos stabilisés

Lorsqu'un autre joueur résout la faille :

- le joueur encore présent peut quitter immédiatement ;
- il peut également continuer jusqu'à la fin de son donjon ;
- son instance n'a plus aucune conséquence sur le monde principal ;
- une réussite valide son donjon et accorde sa Signature ;
- un abandon ne valide rien ;
- l'Écho expire après un délai configurable ;
- l'instance est nettoyée dès qu'elle ne contient plus de joueur.

## 7. Infection du monde

### 7.1 Comportement attendu

Tant que la faille reste `ACTIVE`, elle contamine de nouveaux blocs par vagues.

L'infection doit pouvoir :

- traverser les limites d'un claim ;
- colorer ou recouvrir visuellement les blocs en violet ;
- ajouter particules, sons et animations de corruption ;
- empêcher la destruction des blocs contaminés ;
- empêcher le placement dans une position contaminée ;
- empêcher l'ouverture des coffres et autres conteneurs ;
- empêcher l'utilisation des ateliers, forges, portes, leviers et machines ;
- appliquer des effets temporaires aux joueurs qui marchent sur certains blocs infectés ;
- accélérer ou intensifier sa propagation avec l'âge de la faille.

### 7.2 Effets possibles sur le joueur

Les effets doivent être courts, compréhensibles et configurables :

- impulsion anormale ;
- ralentissement ;
- micro-téléportation contrôlée ;
- gravité instable ;
- désorientation visuelle modérée ;
- bloc brièvement intangible ;
- apparition d'une créature corrompue.

Les effets visuels doivent respecter une option d'accessibilité réduisant les flashs, tremblements et distorsions.

### 7.3 Claims et constructions

Une infection peut rendre temporairement inutilisables les éléments situés dans un claim. Elle ne modifie cependant jamais :

- le propriétaire du claim ;
- les autorisations du claim ;
- le contenu d'un coffre ;
- les recettes ou données internes d'un atelier ;
- la propriété d'un bloc ;
- les données d'un autre plugin.

Glitchtale bloque les interactions liées aux coordonnées infectées sans demander au système de claim de modifier ses règles.

### 7.4 Restauration sans perte

Avant toute transformation visuelle susceptible de remplacer un bloc, Glitchtale conserve un instantané persistant comprenant au minimum :

- monde ;
- coordonnées ;
- identifiant du bloc original ;
- état du bloc ;
- identifiant de la faille responsable ;
- statut de restauration.

Pour les conteneurs et machines, la stratégie privilégiée est un verrouillage logique accompagné d'un effet visuel superposé. Leur bloc et leurs données internes ne doivent pas être remplacés si l'API ne garantit pas une restauration complète.

Après stabilisation :

- les interactions sont rétablies immédiatement ;
- les apparences originales sont restaurées ;
- le registre d'infection n'est supprimé qu'après confirmation de la restauration ;
- une opération interrompue doit pouvoir reprendre après redémarrage.

### 7.5 Limites de performance

La propagation est bornée par configuration :

- nombre maximal de failles actives ;
- rayon maximal par faille ;
- blocs contaminés par vague ;
- fréquence des vagues ;
- nombre maximal global de blocs infectés ;
- politique pour les chunks non chargés ;
- priorité de restauration.

Le virus peut rester persistant sans continuer à charger artificiellement tous les chunks autour de lui.

## 8. Instances solo personnalisées

### 8.1 Isolation

Chaque joueur dispose de sa propre instance :

- aucun autre joueur n'est visible ;
- aucun objet ne peut être transféré entre instances ;
- les objets temporaires du donjon ne peuvent pas sortir ;
- l'inventaire et l'état d'entrée sont restaurables ;
- la mort, la déconnexion et le redémarrage sont gérés explicitement.

La stratégie technique préférée à prototyper est un monde vide dédié contenant des cellules très éloignées et isolées, plutôt qu'un monde complet par joueur. Le choix final dépendra des performances observées dans Hytale.

### 8.2 Génération contrôlée

Un donjon est assemblé depuis des composants validés :

- salles préfabriquées ;
- connecteurs ;
- mécaniques pédagogiques ;
- règles de progression ;
- objectifs ;
- conditions de succès ;
- intensité visuelle du Glitch ;
- thème narratif ;
- graine de génération.

La génération doit rester déterministe et testable. Une IA externe ne doit jamais décider seule de la logique de victoire d'un donjon en production.

### 8.3 Intensification du Glitch

La présence du Glitch augmente à mesure que le joueur progresse :

1. **Observation** : environnement presque normal, anomalies discrètes.
2. **Découverte** : premières manifestations de la règle défectueuse.
3. **Expérimentation** : salles permettant de tester cette règle sans forte sanction.
4. **Combinaison** : plusieurs usages du concept sont nécessaires.
5. **Corruption** : le violet, les distorsions et les conséquences envahissent le donjon.
6. **Résolution** : le joueur réutilise ce qu'il a compris pour corriger le cœur.

Le cœur n'est pas obligatoirement un ennemi. Il peut être une machine, une séquence, un réseau, un système de mémoire, une archive ou un programme spatial défectueux.

## 9. Profil pédagogique invisible

### 9.1 Séparation des progressions

Glitchtale contient deux progressions indépendantes :

- **profil pédagogique caché** : sélectionne les donjons accessibles ;
- **pass visible** : motive le joueur et distribue les récompenses.

Le niveau du pass ne doit jamais être utilisé comme équivalent direct du niveau pédagogique.

### 9.2 Compétences suivies

Le profil n'est pas un simple nombre. Il peut suivre notamment :

- valeurs et variables ;
- types ;
- comparaisons et booléens ;
- conditions ;
- boucles ;
- fonctions et paramètres ;
- collections ;
- algorithmes ;
- gestion des erreurs ;
- objets, classes et interfaces ;
- mémoire et références ;
- concurrence ;
- données relationnelles et requêtes ;
- structure, présentation et interactions web ;
- protocoles et API.

Chaque compétence possède une estimation interne et un niveau de confiance, jamais affichés au joueur.

### 9.3 Observations possibles

Le moteur peut tenir compte de :

- donjons terminés ;
- objectifs intermédiaires atteints ;
- erreurs répétées ;
- essais nécessaires ;
- indices utilisés ;
- solutions choisies ;
- réutilisation d'un concept ancien ;
- abandon volontaire ;
- interruption due à la stabilisation d'une faille.

Une interruption externe ne doit jamais être comptée comme un échec pédagogique.

### 9.4 Sélection du prochain donjon

Le moteur :

1. construit la liste des contenus dont les prérequis semblent maîtrisés ;
2. exclut les générations déjà validées ;
3. évite les thèmes récemment répétés ;
4. préfère une difficulté légèrement supérieure ;
5. introduit au maximum une nouveauté majeure à la fois ;
6. mélange acquis connus et nouveau concept ;
7. produit une nouvelle graine et une nouvelle empreinte de contenu.

La difficulté d'un donjon déjà commencé ne change pas silencieusement en cours de partie. Les observations servent à sélectionner le suivant.

### 9.5 Non-répétition

Pour chaque joueur, Glitchtale conserve :

- identifiant du contenu ;
- version ;
- thème ;
- concepts ;
- graine ;
- empreinte de l'assemblage ;
- résultat ;
- date de résolution.

Une empreinte validée ne peut plus être proposée à ce joueur. Un même concept peut revenir avec une autre structure, un autre contexte et une difficulté supérieure.

Le système peut garantir l'absence de répétition exacte. La variété ressentie dépendra néanmoins de la richesse réelle du catalogue de salles et de mécaniques.

## 10. Traduction des concepts en jeu

| Concept | Traduction possible dans le donjon |
|---|---|
| Variable | Réceptacle dont le contenu ou la valeur peut changer |
| Type | Nature incompatible ou compatible d'une énergie |
| Booléen | Rune vraie/fausse, active/inactive |
| Condition | Passage choisi selon un état observé |
| Boucle | Mécanisme répété jusqu'à une condition d'arrêt |
| Fonction | Machine réutilisable avec entrées et sortie |
| Paramètre | Objet inséré avant l'exécution d'une machine |
| Tableau | Suite ordonnée de réceptacles accessibles par position |
| Objet | Entité possédant état et comportements |
| Classe | Plan servant à produire plusieurs entités similaires |
| Erreur | Résultat incohérent produit par une règle fautive |
| Test | Mécanisme vérifiant automatiquement un résultat |
| Débogage | Lecture des traces produites par l'exécution |
| Mémoire | Espaces limités, références et ressources à libérer |
| SQL | Archives, tables, clés, filtres, groupes et relations |
| API | Messager transportant une requête et une réponse |
| Web | Structure, apparence et comportement d'un même espace |

## 11. Langages et familles de Glitchs

Les concepts universels sont appris avant la syntaxe. Les langages deviennent ensuite différentes familles d'expression :

- **Web** : structure HTML, apparence CSS, interactions JavaScript ;
- **Python** : automatisation, fonctions, collections et transformations lisibles ;
- **C** : mémoire, références, limites et gestion explicite des ressources ;
- **Java** : objets, classes, interfaces, encapsulation et polymorphisme ;
- **SQL** : filtres, relations, agrégations et cohérence des données.

La progression peut évoluer en cinq couches :

1. manipulation physique ;
2. construction visuelle ;
3. logique symbolique ;
4. pseudo-code ;
5. code réel facultatif.

## 12. Terminal personnel

Le Terminal est un objet lié au joueur et non échangeable. Il ouvre une interface appartenant entièrement à Glitchtale.

Il permet de consulter :

- le niveau visible du pass ;
- sa progression vers le prochain niveau ;
- les Signatures résolues non insérées ;
- les récompenses disponibles ;
- les charges temporaires possédées ;
- leur état et leur durée restante ;
- un historique narratif des familles de Glitchs déjà rencontrées.

Le Terminal n'affiche jamais :

- le niveau pédagogique réel ;
- les probabilités internes de maîtrise ;
- une comparaison technique avec les autres joueurs ;
- le langage ou le concept ciblé si cela brise la découverte narrative.

## 13. Signatures résolues

Chaque joueur qui termine son instance, active ou devenue Écho, reçoit une Signature résolue.

Une Signature possède au minimum :

- identifiant unique ;
- propriétaire ;
- faille d'origine ;
- donjon et version ;
- famille de Glitch ;
- rareté ;
- valeur de pass ;
- date de création ;
- statut inséré ou non.

Elle est :

- personnelle ;
- non échangeable ;
- non duplicable ;
- consommée atomiquement lors de son insertion ;
- refusée si elle a déjà été utilisée.

## 14. Pass de Glitch

Nom de travail : **Pass de Stabilisation**, **Protocole Glitch** ou **Registre des Anomalies**.

### 14.1 Fonctionnement

1. Le joueur termine un donjon.
2. Il obtient une Signature résolue.
3. Il l'insère volontairement dans son Terminal.
4. La Signature est consommée.
5. Le pass reçoit la progression correspondante.
6. Les niveaux atteints déverrouillent leurs récompenses.

Le pass est initialement permanent. Une éventuelle structure saisonnière sera étudiée plus tard sans supprimer les acquis permanents.

### 14.2 Récompenses possibles

- charges de fly temporaires ;
- téléportations personnelles limitées ;
- vitesse ou gravité modifiée ;
- effets violets et traces visuelles ;
- apparences de Terminal ;
- blocs décoratifs glitchés ;
- compagnons ou manifestations cosmétiques ;
- titres ;
- animations ;
- accès à des failles rares ;
- fragments nécessaires à une récompense supérieure.

### 14.3 Pouvoirs temporaires

Exemple validé : une récompense liée à un Glitch de fly inversé peut accorder un objet personnel activable une fois et donnant quinze minutes de fly normal.

Règles communes :

- objet lié au joueur ;
- activation unique ;
- durée persistante ;
- état conservé après déconnexion ou redémarrage ;
- suppression automatique à épuisement ;
- mondes ou zones interdits configurables ;
- aucun contournement des protections ;
- aucune duplication de ressources de valeur ;
- journalisation des activations importantes.

## 15. Premier donjon de référence

### Thème

**Glitch d'antigravité inversée**.

### Intention cachée

Faire comprendre une transformation déterministe : une entrée produit systématiquement la sortie opposée.

### Déroulement

1. Le joueur reçoit une impulsion simple et observe son résultat.
2. Il découvre que le déplacement attendu est inversé.
3. Il expérimente dans une salle sans danger important.
4. Il applique l'inversion pour traverser une série de plateformes.
5. Le Glitch devient visuellement dominant et combine plusieurs directions.
6. Dans le cœur, le joueur doit corriger la transformation plutôt que simplement la subir.

### Validation

Le succès doit prouver que le joueur a utilisé la règle apprise. Atteindre accidentellement la sortie par une méthode non prévue ne doit pas valider le concept.

### Récompense thématique

La Signature d'antigravité contribue au pass. Une récompense associée peut accorder une charge personnelle de fly de quinze minutes, activable une seule fois depuis le Terminal.

## 16. Persistance

Les données suivantes doivent survivre à un redémarrage :

### Joueur

- profil pédagogique caché ;
- historique des donjons et empreintes ;
- runs actifs ou interrompus ;
- Terminal ;
- Signatures ;
- niveau et progression du pass ;
- récompenses réclamées ;
- charges temporaires et durée restante.

### Faille

- identité et état ;
- monde et position ;
- thème ;
- âge ;
- progression de la contamination ;
- blocs infectés et restauration ;
- instances actives ;
- première complétion éventuelle.

### Instance

- joueur ;
- faille ;
- cellule ou monde ;
- graine ;
- contenu généré ;
- étape atteinte ;
- état d'entrée du joueur ;
- délai de l'Écho ;
- statut de nettoyage.

Les écritures critiques — validation, consommation d'une Signature, attribution d'une récompense et stabilisation d'une faille — doivent être atomiques ou idempotentes.

## 17. Future API du centre de formation

### 17.1 Séparation

Le serveur Hytale ne se connecte jamais directement à la base de données de production du centre.

Le futur branchement passe par une API HTTPS dédiée, authentifiée et limitée aux données pédagogiques nécessaires.

### 17.2 Import de modules

Un module externe pourra décrire :

- identifiant stable ;
- version ;
- état publié ;
- objectifs pédagogiques ;
- prérequis ;
- concepts ;
- erreurs courantes ;
- opérations attendues ;
- critères de validation ;
- langage ou domaine ;
- niveau de difficulté relatif ;
- variantes autorisées.

Glitchtale convertira ce contrat pédagogique vers ses composants de donjon validés. Un module importé ne doit pas pouvoir injecter directement du code arbitraire dans le serveur.

### 17.3 Synchronisation future

Une phase ultérieure pourra renvoyer :

- module rencontré ;
- module validé ;
- version ;
- date ;
- preuve technique de réussite ;
- identifiant externe du joueur si un lien de compte existe.

Les envois devront être consentis, minimisés, idempotents et mis en file en cas d'indisponibilité de l'API.

### 17.4 Indépendance hors ligne

Une panne de l'API externe ne doit pas bloquer :

- le démarrage du serveur ;
- les failles déjà importées ;
- la progression locale ;
- la restauration d'une infection ;
- la sortie d'une instance.

## 18. Architecture cible du plugin

```text
glitchtale/
├── api/                    # API publique facultative, sans dépendance obligatoire
├── config/                 # limites, propagation, instances, pass, récompenses
├── rift/                   # cycle de vie des failles
├── infection/              # propagation, verrous, snapshots, restauration
├── instance/               # allocation, téléportation, reprise, nettoyage
├── dungeon/
│   ├── catalog/            # définitions et versions des contenus
│   ├── generation/         # assemblage déterministe
│   ├── mechanics/          # primitives pédagogiques jouables
│   ├── objectives/         # objectifs et validations
│   └── runtime/            # exécution d'un run
├── learning/               # profil caché, graphe de compétences, sélection
├── terminal/               # objet et CustomUI
├── pass/                   # Signatures, progression et récompenses
├── powers/                 # charges temporaires et restrictions
├── storage/                # persistance et migrations
├── integration/training/   # future API du centre, désactivée par défaut
├── admin/                  # diagnostic et récupération
└── assets/                 # faille violette, corruption, UI, sons, prefabs
```

## 19. Administration et récupération

Des outils réservés aux administrateurs devront permettre de :

- lister les failles et leur état ;
- inspecter leur rayon et leur nombre de blocs contaminés ;
- inspecter les instances actives ;
- suspendre l'apparition de nouvelles failles ;
- déclencher une restauration sûre d'une faille précise ;
- évacuer une instance précise ;
- relancer un nettoyage incomplet ;
- vérifier une Signature sans pouvoir la reproduire ;
- consulter les erreurs de génération ;
- exécuter un diagnostic de cohérence des données.

Une commande de récupération ne doit jamais cibler toutes les données du plugin par défaut. Toute opération destructive doit utiliser une identité de faille ou d'instance explicite.

## 20. Observabilité

Les journaux doivent distinguer :

- apparition et fermeture d'une faille ;
- progression et limites de l'infection ;
- entrée et sortie d'une instance ;
- génération et empreinte d'un donjon ;
- validation pédagogique ;
- première complétion globale ;
- création et consommation d'une Signature ;
- attribution et activation d'une récompense ;
- restauration incomplète ;
- récupération après redémarrage ;
- erreurs de l'API externe.

Les logs ne doivent jamais exposer de secrets, de jetons d'API ou de données pédagogiques privées inutiles.

## 21. Risques techniques à prototyper

L'archive serveur locale Hytale 0.7.2 contient des mécanismes de mondes, monde vide, téléportation, prefabs, stockage joueur et modification de blocs. Cela rend le concept crédible, mais ne constitue pas une validation en jeu.

Les inconnues prioritaires sont :

1. coût réel de plusieurs cellules ou mondes d'instance simultanés ;
2. création et nettoyage fiables de dix donjons solo concurrents ;
3. rendu violet d'un bloc sans perte de son état interne ;
4. interception exhaustive des utilisations de conteneurs et machines ;
5. restauration après crash au milieu d'une vague de propagation ;
6. comportement des joueurs déconnectés dans une instance ;
7. compatibilité des pouvoirs temporaires avec les protections du monde ;
8. validation fiable d'un objectif sans accepter un contournement accidentel.

## 22. Découpage de réalisation

### Phase 0 — Cadrage et contrats

- valider le présent document ;
- fixer le nom final du plugin et du pass ;
- définir le format versionné d'un donjon ;
- définir le graphe initial de compétences ;
- dessiner le premier donjon de référence.

### Phase 1 — Preuve technique de faille

- apparition d'une faille violette à un emplacement contrôlé ;
- petite propagation bornée ;
- verrouillage de blocs simples puis de conteneurs ;
- sauvegarde et restauration ;
- reprise après redémarrage ;
- aucune génération pédagogique à ce stade.

### Phase 2 — Preuve technique d'instance

- monde ou zone d'instance ;
- entrée et retour fiables ;
- isolation d'un joueur ;
- déconnexion, mort et redémarrage ;
- nettoyage vérifiable.

### Phase 3 — Premier Glitch complet

- donjon d'antigravité inversée ;
- intensification visuelle ;
- apprentissage implicite ;
- résolution du cœur ;
- stabilisation de la faille ;
- Signature personnelle.

### Phase 4 — Concurrence

- capacité configurable ;
- jusqu'à dix instances simultanées lors du test cible ;
- première complétion atomique ;
- conversion des autres runs en Échos ;
- mesures de mémoire et de performance.

### Phase 5 — Progression personnelle

- profil pédagogique caché ;
- historique permanent ;
- graphe de prérequis ;
- sélection légèrement progressive ;
- empreintes anti-répétition ;
- plusieurs variantes d'un même concept.

### Phase 6 — Terminal et pass

- objet personnel ;
- interface ;
- Signatures ;
- insertion atomique ;
- niveaux ;
- récompenses ;
- première charge temporaire de fly.

### Phase 7 — Catalogue pédagogique

- variables ;
- conditions ;
- boucles ;
- fonctions ;
- collections ;
- premières familles Web, Python, C, Java et SQL.

### Phase 8 — API de formation

- contrat externe versionné ;
- import en lecture seule ;
- cache local ;
- validation éditoriale ;
- synchronisation optionnelle des réussites ;
- fonctionnement hors ligne.

## 23. Critères d'acceptation du premier prototype

Le premier prototype ne sera considéré réussi que si, dans **New World 1** :

1. une faille violette apparaît de façon contrôlée ;
2. elle contamine progressivement une zone bornée ;
3. un bloc contaminé ne peut plus être cassé ou utilisé ;
4. un coffre contaminé conserve exactement son contenu ;
5. un joueur entre seul dans une instance ;
6. le donjon d'antigravité peut être terminé ;
7. sa résolution arrête l'infection ;
8. tous les blocs retrouvent leur état et leur fonctionnement ;
9. le joueur revient à son point d'entrée ;
10. aucune capacité temporaire du donjon ne fuit dans le monde principal ;
11. une Signature personnelle est enregistrée une seule fois ;
12. un redémarrage pendant l'infection ou l'instance ne cause aucune perte ;
13. aucun nouveau `SEVERE`, `Exception`, `Failed`, `CustomUI` ou `UnsupportedOperationException` pertinent n'apparaît dans les logs.

## 24. Hors périmètre du premier prototype

- connexion à l'API du centre de formation ;
- génération libre depuis tous les modules existants ;
- catalogue complet de langages ;
- pass saisonnier ;
- marketplace ;
- échange de Signatures ;
- récompenses destructrices ou capables de contourner les claims ;
- plusieurs failles massives simultanées ;
- classement public des compétences ;
- intégration obligatoire avec un autre plugin Heregade.

## 25. Décisions déjà validées

- Le serveur s'appelle **Heregade : Glitch World**.
- Le nom de travail du plugin est **Glitchtale**.
- Les failles sont toujours violettes.
- Le virus se propage à travers les blocs avec le temps.
- Il peut atteindre les claims et désactiver temporairement coffres et ateliers.
- Les blocs contaminés ne peuvent plus être cassés ou utilisés.
- Une seule complétion suffit à protéger le monde et stabiliser la faille.
- La capacité initiale envisagée est de dix joueurs, configurable.
- Chaque participant reçoit un donjon solo adapté à son profil caché.
- Les niveaux pédagogiques ne sont jamais révélés au joueur.
- Un contenu déjà validé n'est jamais reproposé à l'identique.
- Le Glitch devient plus présent à mesure que le joueur avance dans le donjon.
- La résolution finale utilise ce que le donjon a implicitement enseigné.
- Les Signatures résolues sont insérées dans un pass visible.
- Les niveaux du pass donnent des objets et pouvoirs liés aux Glitchs.
- Une récompense possible est une charge personnelle de fly de quinze minutes, activable une seule fois.
- Les autres plugins restent indépendants et ne sont pas modifiés.
- Le branchement avec le centre de formation viendra dans une phase ultérieure via API.

## 26. Décisions restant à prendre avant implémentation complète

Ces décisions ne bloquent pas la preuve technique des phases 1 et 2 :

- nom définitif du pass ;
- conditions exactes d'apparition naturelle des failles ;
- durée avant accélération de la propagation ;
- rayon maximal et nombre maximal de failles actives ;
- délai maximal d'un Écho stabilisé ;
- forme exacte du Terminal ;
- barème du pass et table des récompenses ;
- politique de consommation du temps des pouvoirs après déconnexion ;
- liste initiale des zones où certains pouvoirs sont interdits ;
- identité narrative du Glitch et origine de sa présence dans le monde.

