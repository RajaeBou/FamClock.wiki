# EPIC 0 — Initialisation simple sécurisée par PIN

## Objectif

Permettre la mise en route de l’horloge familiale **sans compte email**, tout en gardant un minimum de sécurité grâce à un code PIN partagé entre les parents.

Cette EPIC crée l’**espace famille** qui servira de conteneur à tous les membres (Papa, Maman, Enfants), leurs réglages et leurs aiguilles.

---

##  Périmètre

- Création d’une famille (nom + PIN)
- Connexion à une famille (PIN)
- Session locale (rester connecté)
- Déconnexion

---

#  US-0.1 — Créer une famille (initialisation)

## Description

**En tant que parent (admin)**  
Je veux créer une famille avec un nom et un PIN  
Afin d’initialiser l’horloge et sécuriser l’accès à la configuration.

---

## Données d’entrée

- `familyName` (obligatoire)
- `pin` (obligatoire, 4 chiffres)

---

## Données créées

- `familyId` (généré automatiquement, unique)
- `pinHash` (PIN stocké de manière sécurisée)
- `createdAt` (date de création)

---

## Critères d’acceptation

- Le champ **Nom de famille** est obligatoire
- Le PIN doit être composé de **4 chiffres**
- Le système génère un `familyId` unique
- Le PIN est enregistré sous forme **hashée** (pas en clair)
- Après création, l’utilisateur arrive sur l’écran suivant (EPIC 1 : ajout des membres)

---

## Scénario de test (manuel)

1. Entrer `Dupont` + `4829`
2. Cliquer sur **Valider**
3. Vérifier qu’une famille est créée en base avec un `familyId`
4. Vérifier que le PIN n’apparaît pas en clair
5. Vérifier la redirection vers l’écran **Ajouter des membres**

---

# US-0.2 — Se connecter à une famille (accès sécurisé)

## Description

**En tant que parent**  
Je veux entrer le PIN de la famille  
Afin d’accéder aux fonctionnalités de configuration et de pilotage.

---

## Données d’entrée

- `pin`

---

## Critères d’acceptation

- Si PIN correct → accès accordé
- Si PIN incorrect → message d’erreur clair
- Aucun accès aux données sans PIN valide
- Après connexion, l’utilisateur reste connecté (session locale) jusqu’à déconnexion

---

## Scénario de test

1. Ouvrir l’application
2. Entrer un PIN incorrect → afficher un message d’erreur
3. Entrer le bon PIN → accès accordé
4. Relancer l’application → l’utilisateur est toujours connecté (session active)

---

# US-0.3 — Maintenir une session locale (“rester connecté”)

## Description

**En tant que parent**  
Je veux rester connecté après authentification par PIN  
Afin de ne pas devoir saisir le PIN à chaque fois.

---

## Critères d’acceptation

- La session est sauvegardée localement (ex: LocalStorage / Secure Storage)
- Au redémarrage de l’application, si la session est valide → accès direct
- Si une déconnexion est effectuée → suppression de la session

---

# US-0.4 — Se déconnecter

## Description

**En tant que parent**  
Je veux me déconnecter  
Afin de sécuriser l’accès à l’application.

---

## Critères d’acceptation

- Un bouton **Déconnexion** est visible dans les paramètres
- Après déconnexion → retour à l’écran PIN
- Les données ne sont plus accessibles tant que le PIN n’est pas revalidé

---

## Résultat attendu à la fin de l’EPIC 0

- Une famille est créée et stockée en base
- L’accès est sécurisé par PIN
- Une session locale fonctionne correctement
- L’application est prête pour **EPIC 1 — Gestion des membres**