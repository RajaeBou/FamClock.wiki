#  EPIC 4 — Calendrier manuel (Automatisation horaire)

##  Objectif

Permettre aux parents de définir un planning automatique **qui se répète chaque semaine** pour chaque membre,
afin que le statut (slot) change automatiquement selon le jour et l’heure.

Ce mode est indépendant d’Outlook/Google et constitue une automatisation simple, fiable et maîtrisée.

---

##  Périmètre

- Création d’une règle horaire par membre
- Sélection de **un ou plusieurs jours** (ex : mercredi + vendredi)
- Association d’une plage horaire à un slot
- Répétition **hebdomadaire**
- Détection automatique de la règle active
- **Interdiction des chevauchements** de règles
- Possibilité de forcer temporairement le mode manuel

---

#  US-4.1 — Créer une règle horaire (hebdomadaire)

## Description

En tant que parent  
Je veux définir une règle horaire pour un membre  
Afin que son statut change automatiquement à l’heure prévue chaque semaine.

---

## Données d’entrée

- `memberId`
- `daysOfWeek` (liste de jours : Lundi → Dimanche)
- `startTime`
- `endTime`
- `slotId`

---

## Exemple (répété chaque semaine)

| Membre | Jours | Début | Fin | Slot |
|-------|-------|------|-----|------|
| Léa | Lun, Mar, Jeu | 08:00 | 16:00 | École |
| Léa | Mer, Ven | 16:30 | 18:00 | Sport |

---

## Critères d’acceptation

- Le parent peut cocher **plusieurs jours**
- Les heures doivent être valides (`startTime < endTime`)
- Une règle s’applique **chaque semaine** automatiquement
- Les données sont sauvegardées en base

---

#  US-4.2 — Interdire les chevauchements de règles

## Description

En tant que système  
Je veux empêcher qu’un membre ait deux règles qui se chevauchent  
Afin d’éviter des statuts incohérents.

---

## Critères d’acceptation

- Lors de la création/modification :
  - si une règle existe déjà sur le même jour
  - et que les heures se chevauchent
  - alors la règle est refusée avec un message clair
- Exemple de chevauchement interdit :
  - 08:00–12:00 et 11:00–13:00 (même jour)

---

#  US-4.3 — Détecter automatiquement la règle active

## Description

En tant que système  
Je veux détecter si l’heure actuelle correspond à une règle active  
Afin de mettre à jour automatiquement le slot du membre.

---

## Critères d’acceptation

- Le système vérifie périodiquement (ex : toutes les 1 à 5 minutes)
- Si `jour actuel ∈ daysOfWeek` **et** `heure actuelle ∈ [startTime, endTime]`
  → mise à jour `member.currentSlot = slotId`
- Mise à jour en base + synchronisation Raspberry

---

#  US-4.4 — Visualiser et gérer le planning

## Description

En tant que parent  
Je veux voir toutes les règles d’un membre et pouvoir les modifier/supprimer  
Afin de gérer facilement l’automatisation.

---

## Critères d’acceptation

- Liste claire des règles (jours + heures + slot)
- Boutons **Modifier** et **Supprimer**
- Modifications sauvegardées en base

---

#  US-4.5 — Forcer temporairement le mode manuel (override)

## Description

En tant que parent  
Je veux pouvoir forcer manuellement un statut  
Afin d’ignorer temporairement le planning automatique.

---

## Critères d’acceptation

- Toggle par membre : `manualOverride = true/false`
- Si `manualOverride = true` → le planning est ignoré
- Si `manualOverride = false` → le planning reprend automatiquement

---
##  US-4.6 — Gestion d’un slot manquant avant un créneau

### Description
En tant que système  
Je veux détecter qu’une règle planifiée pointe vers un slot supprimé ou inexistant  
Afin d’éviter un changement automatique incohérent.

### Règle
Si une règle doit démarrer dans moins de **6 heures**  
et que le `slotId` associé n’existe plus dans la configuration des slots, alors :

1. La règle est marquée **INACTIVE / INVALID**
2. Le membre est basculé vers un **slot de secours** (ex : `Maison` ou `Autre`)
3. Une **notification** est envoyée au parent
4. Un message est affiché dans l’application pour corriger la configuration

### Critères d’acceptation
- Vérification automatique régulière (ex : toutes les 30 minutes)
- Si `startTime - now <= 6h` et `slotId` inexistant :
  - ne pas exécuter la règle
  - appliquer le slot de secours
  - créer une notification :  
    "Créneau de Léa à 08:00 impossible : le lieu 'Stage' n’est plus sur l’horloge."
- Le parent peut corriger en :
  - remettant le lieu dans un slot, ou
  - modifiant la règle vers un slot existant

### Slot de secours (fallback)
- Par défaut : `Maison`
- Si `Maison` n’existe pas : utiliser le slot `Autre`
