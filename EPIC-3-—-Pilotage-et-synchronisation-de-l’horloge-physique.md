# EPIC 3 — Pilotage et synchronisation de l’horloge physique

## Objectif

Permettre à l’horloge physique de refléter automatiquement les informations configurées dans l’application en déplaçant les aiguilles vers les emplacements correspondants.

Cette EPIC constitue le lien entre :

- la configuration logicielle (membres, emplacements, planning)
- la logique métier de l’application
- le microcontrôleur / Raspberry
- les servomoteurs qui déplacent les aiguilles

L’horloge doit fonctionner **de manière autonome pour les enfants**, sans écran ni interaction directe.

---

## Principe de fonctionnement

Chaque membre de la famille est associé à :

- une **aiguille physique**
- un **servo moteur**
- un **emplacement (slot)** sur le cadran

Le système convertit automatiquement :
* slot → angle → position du servo


Exemple :

| Slot | Lieu | Angle |
|-----|------|------|
| 1 | Maison | 0° |
| 2 | École | 45° |
| 3 | Travail | 90° |
| 4 | Sport | 135° |
| 5 | Activité | 180° |
| 6 | Autre | 225° |
| 7 | Libre | 270° |
| 8 | Libre | 315° |

Les angles sont utilisés uniquement par le système et **ne sont pas visibles par les parents**.

---

# User Stories

---

## US-3.1 — Initialiser les aiguilles au démarrage

### Description

**En tant que système**  
Je veux initialiser les aiguilles au démarrage de l’horloge  
Afin que leur position corresponde immédiatement à la configuration actuelle.

### Critères d’acceptation

- le Raspberry récupère la configuration actuelle
- les membres et leurs slots sont chargés
- chaque servo est positionné correctement
- aucune collision ou conflit de servo ne se produit

---

## US-3.2 — Déplacer automatiquement une aiguille

### Description

**En tant que système**  
Je veux déplacer l’aiguille d’un membre vers le slot qui lui est associé  
Afin de représenter visuellement sa position.

### Critères d’acceptation

- chaque membre possède une aiguille dédiée
- le système convertit automatiquement slot → angle
- le servo se déplace vers la position correspondante
- le mouvement est fluide et fiable

---

## US-3.3 — Synchroniser la configuration avec l’horloge

### Description

**En tant que système**  
Je veux synchroniser les données de configuration entre l’application et l’horloge  
Afin que l’horloge utilise toujours les dernières informations.

### Critères d’acceptation

- l’horloge récupère les changements de configuration
- les modifications (membres, slots, planning) sont appliquées
- la synchronisation fonctionne après redémarrage
- les erreurs sont enregistrées dans les logs

---

## US-3.4 — Maintenir un fonctionnement autonome pour l’enfant

### Description

**En tant qu’enfant**  
Je veux pouvoir comprendre l’horloge sans utiliser d’écran  
Afin de savoir où se trouvent les membres de ma famille.

### Critères d’acceptation

- aucune interaction numérique n’est nécessaire
- les aiguilles indiquent clairement les positions
- le système fonctionne automatiquement
- l’horloge reste lisible et intuitive

---

## US-3.5 — Gérer les erreurs matérielles

### Description

**En tant que système**  
Je veux détecter les erreurs de pilotage des servos  
Afin d’éviter un comportement incohérent de l’horloge.

### Critères d’acceptation

- une erreur de servo est enregistrée dans les logs
- le système tente une nouvelle initialisation
- la configuration n’est pas corrompue
- le comportement reste prévisible

---

## US-3.6 — Maintenir la cohérence après redémarrage

### Description

**En tant que système**  
Je veux restaurer l’état des aiguilles après un redémarrage  
Afin que l’horloge reflète immédiatement l’état correct.

### Critères d’acceptation

- la configuration est récupérée en base
- la position de chaque membre est recalculée
- les servos sont repositionnés automatiquement
- aucune intervention utilisateur n’est nécessaire

