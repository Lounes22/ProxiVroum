# Identification des Bounded Contexts

## 1. Bounded Context : Ride Management (Gestion des Trajets)
*   **Type :** Core Domain (Cœur de métier)
*   **Description :** Gère le cycle de vie des offres de transport, de la publication à la recherche par les passagers.
*   **Concepts Clés :** Trajet, Destination, Publication, Disponibilité.
*   **Exigences (US1, US2) :** 
    *   Publication immédiate et visibilité dans les recherches.
    *   Performance : 95% des requêtes en < 2 secondes.

## 2. Bounded Context : Payment (Paiement)
*   **Type :** Generic Subdomain (Sous-domaine générique)
*   **Description :** Gère la sécurisation des flux financiers via un tiers de confiance.
*   **Concepts Clés :** Transaction, Conformité PCI-DSS, Prestataire externe.
*   **Décision Stratégique (ADR-001) :** Externalisation totale (ex: Stripe, Adyen) pour garantir la sécurité et réduire la complexité interne.

## 3. Bounded Context : Booking (Réservation)
*   **Type :** Core/Supporting (Pivot transactionnel)
*   **Description :** Coordonne la relation entre un trajet disponible et un paiement validé pour confirmer une place.
*   **Concepts Clés :** Réservation, Confirmation, Place réservée.
*   **Flux (US3) :** Validation de la place uniquement après confirmation du paiement sécurisé.

## 4. Bounded Context : Identity & Compliance (Identité et Conformité)
*   **Type :** Supporting Subdomain (Sous-domaine de support)
*   **Description :** Gère les profils utilisateurs et l'application des règles légales transverses.
*   **Concepts Clés :** Utilisateur, RGPD, Suppression de données (droit à l'oubli).
*   **Contrainte légale :** Suppression des données personnelles sous 30 jours sur demande.

---

### Context Map (Résumé des Interactions)

| Source | Cible | Type de Relation | Description |
| :--- | :--- | :--- | :--- |
| Booking | Ride Management | Dependancy | Le Booking a besoin des détails du Trajet. |
| Booking | Payment | Customer-Supplier | Le Booking délègue la transaction au BC Payment (via ACL). |
| All BCs | Identity | Shared Kernel / Support | Tous les contextes utilisent l'identité de l'Utilisateur. |