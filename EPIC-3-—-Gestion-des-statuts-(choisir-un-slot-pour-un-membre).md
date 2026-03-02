EPIC 3 — Gestion des statuts (choisir un slot pour un membre)

##  Objectif
Permettre aux parents (ou aux membres) de changer le statut d’un membre en sélectionnant un **slot** (1..6),
afin que l’aiguille correspondante se déplace automatiquement sur l’horloge.

##  Périmètre
- Choix d’un slot pour un membre
- Mise à jour en base
- Synchronisation Raspberry → servo
- Mode manuel vs automatique 

##  US-3.1 — Changer le statut d’un membre (manuel)
**En tant que parent**  
Je veux sélectionner un slot (ex: “Stage”) pour un membre  
Afin de déplacer son aiguille sur le cadran.

**Critères d’acceptation**
- Affichage des 6 slots (nom + icône)
- Sélection simple (1 clic)
- Sauvegarde : `member.currentSlot`
- Mise à jour horloge < 3 secondes

---

## US-3.2 — Appliquer la conversion slot → angle (système)
**En tant que système**  
Je veux convertir le slot choisi en angle  
Afin de piloter le servo correctement.

**Critères**
- slotId → angle (0/60/120/180/240/300)
- tolérance ±2°

---

##  US-3.3 — Verrouillage automatique si mode auto
**En tant que système**  
Je veux éviter un conflit entre manuel et automatique  
Afin de garder un comportement clair.

**Critères**
- Si `manualOverride=true` → le choix manuel est prioritaire
- Si `manualOverride=false` → EPIC 4/5 peuvent changer le slot automatiquement
