 EPIC 6 — Notifications

#  EPIC 6 — Notifications

##  Objectif

Informer les parents de manière proactive des événements importants liés à l’horloge familiale :

- Rappels avant un changement automatique de lieu
- Détection d’un événement calendrier actif
- Problèmes de configuration (ex : slot supprimé)
- Alertes système simples

Les notifications doivent être simples, compréhensibles et non techniques.

---

##  Périmètre

- Notifications liées au calendrier manuel
- Notifications liées à Outlook / Google
- Notifications d’erreur de configuration
- Paramètres d’activation/désactivation

---

#  US-6.1 — Activer ou désactiver les notifications

## Description

En tant que parent  
Je veux pouvoir activer ou désactiver les notifications  
Afin de contrôler les alertes reçues.

## Critères d’acceptation

- Toggle global ON/OFF
- Possibilité d’activer par membre
- Sauvegarde en base
- Paramétrage du délai (5 / 15 / 30 minutes avant)

---

#  US-6.2 — Notification avant un créneau manuel

## Description

En tant que parent  
Je veux recevoir une notification avant un changement automatique  
Afin d’anticiper le déplacement d’un membre.

## Exemple

"Léa → Stage dans 30 minutes (08:00)"

## Critères d’acceptation

- Déclenchement X minutes avant `startTime`
- Affiche :
  - Nom du membre
  - Lieu (slot label)
  - Heure
- Une seule notification par créneau

---

#  US-6.3 — Notification événement calendrier externe

## Description

En tant que parent  
Je veux être informé lorsqu’un événement Outlook/Google démarre  
Afin de savoir que le statut a changé automatiquement.

## Exemple

"Papa est maintenant à Travail"

## Critères d’acceptation

- Notification au début de l’événement
- Ne pas afficher le contenu détaillé (confidentialité)
- Afficher uniquement le slot final

---

#  US-6.4 — Notification en cas de slot inexistant

## Description

En tant que parent  
Je veux être averti si un créneau automatique ne peut pas s’exécuter  
Afin de corriger la configuration.

## Exemple

"Impossible d’activer 'Stage' pour Léa : ce lieu n’est plus présent sur l’horloge."

## Critères d’acceptation

- Détection automatique avant l’heure du créneau
- Notification immédiate
- Aucune modification incohérente de l’aiguille

---

#  US-6.5 — Notification horloge hors ligne (optionnel)

## Description

En tant que parent  
Je veux être informé si l’horloge ne répond plus  
Afin de savoir que la synchronisation est interrompue.

## Critères d’acceptation

- Détection d’inactivité du Raspberry
- Notification simple :
  "Horloge hors ligne"
- Pas de spam (max 1 notification par incident)

---