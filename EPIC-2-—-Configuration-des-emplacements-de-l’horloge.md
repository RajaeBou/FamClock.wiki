# EPIC 2 — Configuration des emplacements de l’horloge

## Objectif

Permettre à l’utilisateur de **configurer simplement et ludiquement son horloge** en définissant lui-même la signification des emplacements du cadran.

L’horloge repose sur des **emplacements abstraits** (positions fixes sur le cadran).  
Chaque emplacement peut être associé librement à un lieu choisi par l’utilisateur.

Exemples de lieux possibles :

- Maison
- École
- Travail
- Sport
- Activité
- Grand-parents
- Autre

L’utilisateur peut ainsi adapter l’horloge aux habitudes de sa famille.

---

## Principe de fonctionnement

L’horloge possède un **nombre fixe d’emplacements** répartis sur le cadran.

Exemple (prototype) :

| Position | Lieu |
|--------|------|
| 1 | Maison |
| 2 | École |
| 3 | Travail |
| 4 | Sport |
| 5 | Activité |
| 6 | Autre |
| 7 | Libre |
| 8 | Libre |

Chaque position correspond à une **zone physique du cadran**.

L’utilisateur peut :

- choisir les lieux affichés
- modifier leur nom
- réorganiser leur position
- adapter les étiquettes physiques sur l’horloge

Les **angles physiques utilisés par les servos sont gérés par le système** et ne sont pas visibles pour l’utilisateur.

---

# User Stories

---

## US-2.1 — Afficher les emplacements configurables

### Description

**En tant que parent**  
Je veux voir les emplacements disponibles sur l’horloge  
Afin de comprendre l’organisation du cadran.

### Critères d’acceptation

- les emplacements sont affichés sous forme circulaire
- chaque emplacement possède un identifiant clair (Position 1, Position 2, etc.)
- chaque position affiche le lieu associé
- l’interface reste simple et intuitive

---

## US-2.2 — Associer un lieu à un emplacement

### Description

**En tant que parent**  
Je veux associer un lieu à un emplacement abstrait  
Afin de personnaliser l’horloge selon les besoins de ma famille.

### Exemple
* Position 1 → Maison
* Position 2 → École
* Position 3 → Travail
* Position 4 → Sport


### Critères d’acceptation

- chaque emplacement peut recevoir un nom personnalisé
- un emplacement ne peut contenir qu’un seul lieu
- la configuration est sauvegardée en base de données
- la correspondance reste persistante après redémarrage

---

## US-2.3 — Modifier un lieu configuré

### Description

**En tant que parent**  
Je veux pouvoir modifier le nom associé à un emplacement  
Afin d’adapter l’horloge aux changements de la vie quotidienne.

### Critères d’acceptation

- un lieu peut être renommé
- la modification est visible immédiatement
- la modification est sauvegardée en base
- la position physique reste identique

---

## US-2.4 — Réorganiser les emplacements

### Description

**En tant que parent**  
Je veux pouvoir réorganiser les lieux sur le cadran  
Afin de rendre l’horloge plus intuitive pour ma famille.

### Critères d’acceptation

- les lieux peuvent être déplacés entre les positions
- chaque position reste fixe physiquement sur l’horloge
- l’interface met à jour la configuration automatiquement
- la nouvelle organisation est sauvegardée

---

## US-2.5 — Générer une correspondance claire pour le cadran physique

### Description

**En tant que parent**  
Je veux voir clairement à quelle position correspond chaque lieu  
Afin de placer correctement les étiquettes ou pièces physiques sur l’horloge.

### Exemple d’affichage
* Position 1 → Maison
* Position 2 → Travail
* Position 3 → École
* Position 4 → Sport
* Position 5 → Activité
* Position 6 → Autre


### Critères d’acceptation

- la correspondance est affichée de manière claire
- l’utilisateur comprend facilement où placer les éléments physiques
- aucun terme technique (angle, servo, etc.) n’est affiché

---

## US-2.6 — Garantir une configuration simple et ludique

### Description

**En tant que parent**  
Je veux une interface simple et agréable  
Afin de configurer l’horloge facilement.

### Critères d’acceptation

- l’interface est claire et intuitive
- peu d’étapes sont nécessaires
- aucun vocabulaire technique n’est utilisé
- la configuration reste compréhensible pour un utilisateur non technique
