### Objectif

Permettre aux parents de gérer les membres de la famille et d’associer chaque membre à une aiguille physique unique de l’horloge.

Cette EPIC répond directement à la demande du prof :
chaque membre doit être associé à une aiguille, avec un nombre d’aiguilles suffisant, de préférence fixe dans le prototype.

Le prototype prévoit un nombre fixe d’aiguilles correspondant au nombre maximal de membres supportés par l’horloge.

### Fonctionalité : 

* ajouter un membre

* modifier un membre

* supprimer un membre

* associer un membre à une aiguille/servo

* empêcher les doublons

* sauvegarder l’association

### US-1.1 — Ajouter un membre

En tant que parent
Je veux ajouter un membre à la famille
Afin qu’il puisse être représenté sur l’horloge.

### Données d’entrée

* name

* role (Parent / Enfant)

* photoUrl (optionnel)

### Données générées

* memberId

* familyId

* needleId ou servoChannel

* createdAt

### Critères d’acceptation

* le nom est obligatoire

* le rôle est obligatoire

* le membre est rattaché à la famille active

* une aiguille disponible lui est attribuée

* le membre apparaît dans la liste

### US-1.2 — Associer une aiguille unique à un membre

En tant que système
Je veux attribuer une aiguille unique à chaque membre
Afin que chaque personne soit représentée indépendamment sur l’horloge.

Critères d’acceptation

* une aiguille ne peut être attribuée qu’à un seul membre

* l’attribution est persistante

* si toutes les aiguilles sont déjà utilisées → message d’erreur clair

* l’association membre ↔ aiguille est visible dans l’interface

### US-1.3 — Modifier un membre

En tant que parent
Je veux modifier les informations d’un membre
Afin de garder sa fiche à jour.

Critères d’acceptation

* nom, rôle, photo modifiables

* les modifications sont sauvegardées

* l’aiguille associée ne change pas automatiquement

### US-1.4 — Supprimer un membre

En tant que parent
Je veux supprimer un membre
Afin de le retirer de l’horloge.

Critères d’acceptation

* confirmation avant suppression

* suppression en base

* l’aiguille redevient disponible

* le membre n’apparaît plus dans la liste

### US-1.5 — Visualiser les membres et leur aiguille

En tant que parent
Je veux voir la liste des membres avec leur aiguille associée
Afin de comprendre rapidement la configuration actuelle.

Critères d’acceptation

* chaque membre affiche son nom, son rôle et son aiguille

* l’affichage est clair et compréhensible

* les conflits matériels sont impossibles