## User Stories

### US1 – Publication d’un trajet (Conducteur)

**En tant que** conducteur, **je veux** publier un trajet avec date, heure et destination **afin de** proposer des places à des passagers.

**Critère d’acceptation :**

Le trajet est visible dans les résultats de recherche après publication.

### US2 : Recherche de trajet (Passager)

**En tant** que passager, **je veux** rechercher un trajet selon une destination et une date **afin de** trouver un transport adapté.

**Critère d’acceptation :**

Une liste de trajets correspondant aux critères s’affiche en moins de 2 secondes.

### US3 : Paiement sécurisé (Passager)

**En tant que** passager, **je veux** payer ma réservation en ligne de manière sécurisée **afin de** confirmer ma place.

**Critère d’acceptation :**

Le paiement est validé uniquement si conforme aux exigences PCI-DSS.

## Critères de qualité mesurables

**Performance :**

95% des recherches retournent un résultat en moins de 2 secondes (même en pic vendredi/dimanche)

**Disponibilité :**

Taux de disponibilité ≥ 99,5% sur un mois

**Sécurité / conformité :**
- 100% des paiements passent par un système conforme PCI-DSS
- données personnelles conformes au RGPD (ex : suppression sur demande en < 30 jours)