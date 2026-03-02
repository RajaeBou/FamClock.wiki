#  EPIC 2 — Configuration des emplacements (Slots réorganisables)

##  Objectif

Permettre aux parents de personnaliser les 6 emplacements du cadran via une interface intuitive en glisser-déposer, tout en assurant un calcul automatique des angles pour le pilotage des servos.

L’horloge physique contient 6 emplacements fixes (positions 1 à 6).  
Chaque emplacement correspond à un angle prédéfini.

Les parents peuvent :

- Choisir quels lieux apparaissent
- Réorganiser leur position sur le cercle
- Adapter physiquement les pièces puzzle fournies avec l’horloge

---

##  Principe de fonctionnement

- L’horloge possède **6 slots fixes**
- Chaque slot correspond à un angle fixe
- Les parents modifient uniquement le contenu des slots
- Les angles sont calculés automatiquement

### Angles prédéfinis (configuration système)

| Slot | Angle |
|------|--------|
| 1 | 0° |
| 2 | 60° |
| 3 | 120° |
| 4 | 180° |
| 5 | 240° |
| 6 | 300° |

Ces angles ne sont pas visibles par les parents.

---

#  US-2.1 — Afficher les 6 emplacements configurables

## Description

En tant que parent  
Je veux voir les 6 positions du cadran sous forme circulaire  
Afin de comprendre l’organisation actuelle des lieux.

## Critères d’acceptation

- 6 positions visibles sur un cercle
- Chaque position affiche :
  - Nom du lieu
  - Icône
- Interface claire et intuitive

---

#  US-2.2 — Réorganiser les lieux via glisser-déposer

## Description

En tant que parent  
Je veux glisser-déposer les lieux sur les 6 positions  
Afin d’adapter l’horloge à nos besoins.

## Critères d’acceptation

- Les lieux sont déplaçables entre slots
- Un slot ne peut contenir qu’un seul lieu
- La modification est sauvegardée en base
- Les angles sont recalculés automatiquement
- Un aperçu visuel confirme la nouvelle organisation

---

#  US-2.3 — Ajouter ou remplacer un lieu

## Description

En tant que parent  
Je veux remplacer un lieu existant (ex: École → Stage)  
Afin d’adapter l’horloge à l’évolution des besoins.

## Critères d’acceptation

- Liste de lieux prédéfinis disponible
- Possibilité d’ajouter un nouveau nom personnalisé
- L’ancien lieu est remplacé
- Le slot conserve son angle

---

#  US-2.4 — Générer les instructions physiques

## Description

En tant que parent  
Je veux voir clairement la correspondance des positions  
Afin de placer correctement les pièces puzzle sur l’horloge.

## Critères d’acceptation

- Affichage :
  - Position 1 → Maison
  - Position 2 → Travail
  - etc.
- Indication visuelle claire
- Aucun affichage d’angle technique

---

#  US-2.5 — Conversion slot → angle (Système)

## Description

En tant que système  
Je veux convertir automatiquement un slot en angle  
Afin de piloter correctement le servo moteur.

## Critères d’acceptation

- Chaque slot possède un angle fixe
- Le Raspberry reçoit uniquement l’angle
- Le mouvement est précis (±2°)
- Aucun calcul d’angle manuel requis côté utilisateur

---

