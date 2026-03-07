# EPIC 7 — Géolocalisation d’un membre (Optionnel)

## Objectif

Permettre, autant que possible, d’associer automatiquement un membre de la famille à un emplacement de l’horloge à partir de sa position géographique.

Cette fonctionnalité est **optionnelle** et constitue une amélioration possible du système.

L’objectif est de détecter la position d’un membre via un appareil autorisé (ex : smartphone) et de traduire cette position en **lieu simplifié** sur l’horloge.

Exemple :

- Si Papa est détecté au bureau → aiguille pointe vers **Travail**
- Si Léa est détectée à l’école → aiguille pointe vers **École**

---

## Principe de fonctionnement

Le système récupère une position géographique et la compare avec des **lieux prédéfinis**.

Si la position correspond à une zone connue, l’emplacement correspondant est appliqué.

Exemple :

| Zone géographique | Slot |
|------------------|------|
| Maison | Maison |
| École | École |
| Bureau | Travail |
| Salle de sport | Sport |

L’horloge n’affiche **jamais la position GPS**, uniquement le **lieu simplifié**.

---

# User Stories

---

## US-7.1 — Associer un membre à une source de géolocalisation

### Description

**En tant que parent**  
Je veux associer un membre de la famille à une source de géolocalisation  
Afin d’automatiser sa position sur l’horloge.

### Critères d’acceptation

- un membre peut être lié à une source de localisation
- cette association peut être activée ou désactivée
- la configuration est sauvegardée

---

## US-7.2 — Récupérer la position d’un membre

### Description

**En tant que système**  
Je veux récupérer la position d’un membre autorisé  
Afin de déterminer où il se trouve.

### Critères d’acceptation

- la position est récupérée via un appareil autorisé
- la récupération respecte les règles de sécurité
- les erreurs de récupération sont gérées

---

## US-7.3 — Convertir une position en emplacement

### Description

**En tant que système**  
Je veux convertir une position géographique en lieu connu  
Afin de mettre à jour l’horloge.

### Exemple de logique
si position ∈ zone école
→ slot = École


### Critères d’acceptation

- la position est comparée aux zones configurées
- si une correspondance est trouvée → mise à jour du slot
- si aucune correspondance → aucune modification

---

## US-7.4 — Mettre à jour automatiquement l’horloge

### Description

**En tant que système**  
Je veux mettre à jour la position d’un membre sur l’horloge  
Afin que l’aiguille reflète sa localisation réelle.

### Critères d’acceptation

- la position du membre est mise à jour
- l’horloge physique reçoit la nouvelle position
- le servo se déplace vers le slot correspondant

---

## US-7.5 — Préserver la confidentialité

### Description

**En tant que parent**  
Je veux que l’horloge n’affiche qu’un lieu simplifié  
Afin de protéger la vie privée des membres.

### Critères d’acceptation

- aucune coordonnée GPS n’est affichée
- seule l’information du lieu est utilisée
- l’enfant ne voit que le lieu final (Maison, École, etc.)