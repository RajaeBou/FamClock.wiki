# EPIC 6 — Configuration locale sur l’horloge (Optionnel)

## Objectif

Permettre une configuration basique directement sur l’horloge familiale, sans passer par l’interface web, grâce à des **boutons poussoirs situés à l’arrière de l’horloge** et un **petit écran LCD**.

Cette fonctionnalité est optionnelle mais permet d’offrir une **configuration simple et rapide**, même lorsque l’utilisateur ne dispose pas d’un ordinateur ou d’un téléphone.

Elle répond également à la suggestion du client d’envisager une **configuration minimale sans objet connecté**.

---

## Principe de fonctionnement

L’horloge possède :

- plusieurs **boutons poussoirs**
- un **petit écran LCD**

Ces éléments permettent d’accéder à un **menu simple de configuration**.

Exemple de menu :
1. Menu principal

1. Choisir un membre

1. Modifier un emplacement

1. Forcer une position

1. Quitter


L’objectif est de permettre uniquement **des réglages simples**, tandis que les configurations avancées restent accessibles via l’interface web.

---

# User Stories

---

## US-5.1 — Naviguer dans le menu de configuration

### Description

**En tant que parent**  
Je veux utiliser les boutons situés à l’arrière de l’horloge  
Afin d’accéder au menu de configuration locale.

### Critères d’acceptation

- les boutons permettent de naviguer dans le menu
- l’écran LCD affiche les options disponibles
- les commandes principales sont :
  - suivant
  - précédent
  - valider
  - retour

---

## US-5.2 — Afficher les options sur l’écran LCD

### Description

**En tant que parent**  
Je veux voir les options de configuration sur un écran LCD  
Afin de comprendre facilement les actions disponibles.

### Critères d’acceptation

- le menu est lisible sur l’écran
- les textes sont courts et compréhensibles
- les informations importantes sont clairement affichées

---

## US-5.3 — Modifier un paramètre simple localement

### Description

**En tant que parent**  
Je veux pouvoir modifier un paramètre simple directement sur l’horloge  
Afin d’effectuer un réglage rapide sans passer par le site web.

### Exemples de paramètres modifiables

- sélectionner un membre
- modifier temporairement son emplacement
- activer ou désactiver un mode automatique

### Critères d’acceptation

- la modification est enregistrée dans le système
- la modification est visible sur l’horloge
- le changement est synchronisé avec la configuration existante

---

## US-5.4 — Limiter la configuration locale aux fonctions simples

### Description

**En tant que système**  
Je veux limiter la configuration locale aux fonctions essentielles  
Afin d’éviter une interface trop complexe sur l’horloge.

### Critères d’acceptation

- les réglages avancés restent accessibles via l’interface web
- le menu local contient un nombre limité d’options
- l’interface reste intuitive pour l’utilisateur

---

## US-5.5 — Quitter le mode configuration

### Description

**En tant que parent**  
Je veux pouvoir quitter le menu de configuration  
Afin de revenir au fonctionnement normal de l’horloge.

### Critères d’acceptation

- un bouton permet de quitter le menu
- l’écran revient à l’affichage normal
- l’horloge continue de fonctionner normalement


