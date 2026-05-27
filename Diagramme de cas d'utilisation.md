```mermaid
usecaseDiagram
actor Conducteur
actor Passager


rectangle "Système de covoiturage" {

  Conducteur --> (Publier un trajet)
  (Publier un trajet) --> (Saisir date, heure, destination)

  Passager --> (Rechercher un trajet)
  (Rechercher un trajet) --> (Filtrer par destination et date)

  Passager --> (Réserver un trajet)

  Passager --> (Payer réservation)
  (Payer réservation) --> (Paiement sécurisé PCI-DSS)

}
```