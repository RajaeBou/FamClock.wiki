# EPIC 4 — Planning manuel et automatisation horaire

## Objectif

Permettre aux parents de définir un planning hebdomadaire pour chaque membre de la famille afin que l’horloge mette automatiquement à jour la position des aiguilles selon le jour et l’heure.

Grâce à ce planning, l’horloge peut refléter les activités habituelles de la famille sans intervention manuelle.

Exemples :

- Léa → École de 08:00 à 16:00
- Papa → Travail de 09:00 à 17:00
- Léa → Sport le mercredi de 16:30 à 18:00

Le système applique automatiquement ces règles et déplace les aiguilles vers le bon emplacement.

---

## Principe de fonctionnement

Chaque règle de planning contient :

| Champ | Description |
|------|-------------|
| memberId | membre concerné |
| daysOfWeek | jours de la semaine |
| startTime | heure de début |
| endTime | heure de fin |
| slotId | emplacement associé |

Exemple de règle :

| Membre | Jours | Début | Fin | Lieu |
|------|------|------|------|------|
| Léa | Lundi, Mardi, Jeudi | 08:00 | 16:00 | École |

Le système vérifie régulièrement si une règle est active et met à jour la position correspondante sur l’horloge.

---

# User Stories

---

## US-4.1 — Créer une règle horaire

### Description

**En tant que parent**  
Je veux définir une règle horaire pour un membre  
Afin que son emplacement sur l’horloge change automatiquement.

### Données d’entrée

- `memberId`
- `daysOfWeek`
- `startTime`
- `endTime`
- `slotId`

### Critères d’acceptation

- un ou plusieurs jours peuvent être sélectionnés
- l’heure de début doit être inférieure à l’heure de fin
- la règle est sauvegardée en base de données
- la règle se répète automatiquement chaque semaine

---

## US-4.2 — Empêcher les chevauchements de règles

### Description

**En tant que système**  
Je veux empêcher qu’un membre ait deux règles qui se chevauchent  
Afin d’éviter des positions incohérentes.

### Exemple interdit

* 08:00 → 12:00
* 11:00 → 13:00


### Critères d’acceptation

- le système vérifie les règles existantes
- si un chevauchement est détecté → refus de la règle
- un message d’erreur clair est affiché
- aucune règle invalide n’est enregistrée

---

## US-4.3 — Détecter automatiquement la règle active

### Description

**En tant que système**  
Je veux détecter si une règle correspond à l’heure actuelle  
Afin de mettre à jour automatiquement la position du membre.

### Logique
si jourActuel ∈ daysOfWeek
et heureActuelle ∈ [startTime, endTime]
→ règle active


### Critères d’acceptation

- le système vérifie périodiquement les règles
- si une règle correspond → activation automatique
- le slot du membre est mis à jour
- la mise à jour est synchronisée avec l’horloge

---

## US-4.4 — Visualiser et gérer le planning

### Description

**En tant que parent**  
Je veux voir les règles de planning d’un membre  
Afin de gérer facilement son emploi du temps.

### Critères d’acceptation

- les règles sont affichées sous forme de liste claire
- chaque règle affiche :
  - jours
  - heures
  - lieu
- les règles peuvent être modifiées ou supprimées
- les modifications sont sauvegardées

---

## US-4.5 — Forcer temporairement une position (override)

### Description

**En tant que parent**  
Je veux pouvoir forcer manuellement la position d’un membre  
Afin d’ignorer temporairement le planning automatique.

### Exemple

Papa devait être à **Travail**,  
mais je force **Maison**.

### Critères d’acceptation

- un mode `manualOverride` peut être activé
- lorsque ce mode est actif :
  - le planning est ignoré
- lorsque ce mode est désactivé :
  - le planning reprend automatiquement

---

## US-4.6 — Gérer un emplacement invalide

### Description

**En tant que système**  
Je veux détecter si une règle utilise un emplacement supprimé  
Afin d’éviter un comportement incohérent.

### Exemple

Une règle indique :
* Léa → Stage à 08:00


mais le slot **Stage** n’existe plus sur l’horloge.

### Critères d’acceptation

- la règle est marquée comme invalide
- un emplacement de secours est appliqué (ex : Maison)
- une alerte est enregistrée pour correction
- aucune action incohérente n’est exécutée





