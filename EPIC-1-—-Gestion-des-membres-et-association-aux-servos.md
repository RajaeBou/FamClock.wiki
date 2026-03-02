#  EPIC 1 — Gestion des membres et association aux servos

##  Objectif

Permettre l’ajout et la gestion des membres de la famille (Papa, Maman, Enfants)  
et associer à chacun une aiguille physique contrôlée par un servo moteur.

Chaque membre doit :

- Être rattaché à une famille
- Posséder un servo unique
- Avoir une aiguille indépendante sur l’horloge

Cette EPIC constitue le lien direct entre la partie logicielle (application)
et la partie matérielle (Raspberry + servos).

---

##  Périmètre

- Ajouter un membre
- Modifier un membre
- Supprimer un membre
- Associer automatiquement un servo unique
- Empêcher les doublons de servo
- Persister l’association en base de données

---

# US-1.1 — Ajouter un membre

## Description

**En tant que parent**  
Je veux ajouter un membre à la famille  
Afin qu’il apparaisse sur l’horloge avec sa propre aiguille.

---

## Données d’entrée

- `name` (obligatoire)
- `role` (Parent / Enfant)
- `photoUrl` (optionnel)

---

## Données générées

- `memberId` (unique)
- `familyId` (référence à la famille active)
- `servoChannel` (attribué automatiquement)
- `createdAt`

---

## Critères d’acceptation

- Le nom est obligatoire
- Le rôle doit être sélectionné
- Un servo disponible est automatiquement attribué
- Aucun servo ne peut être attribué à deux membres
- Le membre apparaît dans la liste des membres
- Les données sont sauvegardées en base

---

## Scénario de test

1. Cliquer sur **Ajouter un membre**
2. Entrer "Léa", rôle = Enfant
3. Valider
4. Vérifier qu’un `servoChannel` unique est attribué
5. Vérifier que Léa apparaît dans la liste

---

#  US-1.2 — Associer automatiquement un servo unique

## Description

**En tant que système**  
Je veux attribuer un servo unique à chaque membre  
Afin que chaque aiguille soit indépendante.

---

## Critères d’acceptation

- Le système vérifie les servos déjà utilisés
- Il attribue le premier servo disponible
- Si tous les servos sont utilisés → message d’erreur
- L’association est persistante après redémarrage

---

## Exemple logique

Servos disponibles : 1,2,3,4,5  

Si Papa = 1  
Si Maman = 2  
Si Léa = 3  

Alors le prochain membre recevra automatiquement 4.

---

#  US-1.3 — Modifier un membre

## Description

**En tant que parent**  
Je veux modifier les informations d’un membre  
Afin de mettre à jour son affichage.

---

## Modifications possibles

- Nom
- Photo
- Rôle

---

## Critères d’acceptation

- Les modifications sont sauvegardées en base
- Le `servoChannel` ne change pas automatiquement
- Les modifications sont visibles immédiatement

---

#  US-1.4 — Supprimer un membre

## Description

**En tant que parent**  
Je veux supprimer un membre  
Afin de retirer son aiguille de l’horloge.

---

## Critères d’acceptation

- Confirmation avant suppression
- Suppression en base de données
- Le `servoChannel` devient disponible
- Le Raspberry arrête de piloter ce servo

---

#  US-1.5 — Synchronisation avec le Raspberry

## Description

**En tant que système**  
Je veux synchroniser la liste des membres avec le Raspberry  
Afin que les servos soient correctement initialisés.

---

## Critères d’acceptation

- Le Raspberry récupère la liste des membres
- Il initialise chaque servo selon `servoChannel`
- Aucun conflit matériel
- En cas d’erreur → log système

---

