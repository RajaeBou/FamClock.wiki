#  EPIC 4 — Intégration Outlook & Google Calendar

##  Objectif

Permettre aux parents de connecter leur calendrier externe (Outlook ou Google)
afin d’automatiser le changement de statut (slot) selon les événements en cours.

Chaque membre peut avoir une source différente :

- Papa → Outlook
- Maman → Google
- Enfant → Calendrier manuel

---

##  Périmètre

- Choisir une source calendrier par membre
- Connexion via OAuth (Microsoft / Google)
- Lecture des événements en cours
- Conversion événement → slot
- Priorité au mode manuel si activé

---

#  US-5.1 — Choisir une source calendrier par membre

## Description

En tant que parent  
Je veux choisir la source calendrier d’un membre  
Afin d’autatiser son statut.

---

## Options possibles

- Manuel
- Outlook
- Google

---

## Critères d’acceptation

- Une seule source active par membre
- Le changement de source est sauvegardé
- Les autres membres ne sont pas affectés

---

#  US-5.2 — Connecter Outlook

## Description

En tant que parent  
Je veux connecter un compte Outlook  
Afin que le système puisse lire les événements en cours.

---

## Critères d’acceptation

- Authentification Microsoft OAuth
- Autorisation lecture calendrier uniquement
- Token stocké de manière sécurisée
- Possibilité de déconnexion

---

#  US-5.3 — Connecter Google Calendar

## Description

En tant que parent  
Je veux connecter un compte Google  
Afin que le système puisse lire les événements en cours.

---

## Critères d’acceptation

- Authentification Google OAuth
- Autorisation lecture calendrier
- Token sécurisé
- Possibilité de déconnexion

---

#  US-5.4 — Détecter l’événement en cours

## Description

En tant que système  
Je veux détecter si un événement est actuellement actif  
Afin de mettre à jour automatiquement le slot du membre.

---

## Logique interne

Si :

- `heure actuelle ∈ [event.start, event.end]`

Alors :

- événement actif

---

#  US-5.5 — Convertir un événement en slot

## Description

En tant que système  
Je veux convertir un événement calendrier en slot  
Afin de déplacer l’aiguille vers la bonne position.

---

## Méthode simple recommandée

Conversion basée sur mots-clés :

| Contient | Slot |
|----------|------|
| Office / Bureau / Meeting | Travail |
| School | École |
| Gym | Sport |
| Sinon | Maison (ou aucun changement) |

---

## Critères d’acceptation

- Les règles sont configurables
- Aucun détail privé n’est affiché sur l’horloge
- Seul le slot final est envoyé au Raspberry

---

#  US-5.6 — Priorité au mode manuel

## Description

En tant que système  
Je veux ignorer Outlook/Google si le mode manuel est activé  
Afin de respecter le choix temporaire du parent.

---

## Critères d’acceptation

- Si `manualOverride = true`
  → aucune lecture calendrier effectuée
- Si `manualOverride = false`
  → reprise automatique

---
