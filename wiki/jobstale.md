# Métiers et maîtrises

## Fonctionnalités

- Découverte automatique des métiers à la première action valide.
- Affinité personnelle de 1 à 100 à la place du niveau de métier classique.
- Activation automatique des outils, armes et ateliers vanilla, sans nouvelle recette.
- UUID invisible sur chaque objet ; modèle, réparation, enchantements et améliorations vanilla conservés.
- Maîtrise individuelle des outils et armes.
- Renom propre à chaque atelier, conservé dans l’objet lorsqu’il est cassé puis restauré à sa nouvelle position lorsqu’il est reposé.
- Résonance entre l’affinité du joueur et la maîtrise de l’objet.
- Bonus de gains, d’XP et de points plafonnés et configurables.
- Qualité vanilla de l’objet prise en compte dans son potentiel.
- Spécialisations historiques conservées et exprimées comme savoir-faire personnel.
- Inspection sans commande : affichage à l’équipement et interaction accroupie.
- Interface dédiée donnant affinité, maîtrise, résonance, spécialisation et statistiques d’utilisation.
- Anti-abus : mode créatif, limitation de fréquence et blocs reposés.
- Stockage JSON ou SQLite.
- Intégration Vaultial pour les gains en Pc, avec conversion automatique de 100 Pc en 1 Pa puis de 100 Pa en 1 Po.

## Formule de résonance

La résonance commence à 25 % et atteint 100 % à l’affinité maximale :

```text
Résonance = 25 % + 75 % × progression d’affinité
```

Une maîtrise élevée reste utile à un débutant, mais seul un joueur très affinitaire exploite la totalité du bonus de l’objet.
