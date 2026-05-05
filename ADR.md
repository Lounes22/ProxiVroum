# ADR-00001

# ADR-001 : Externalisation du paiement via un prestataire PCI-DSS

## Statut

Accepté 05/05/2026

## Contexte

Le système doit gérer des paiements en ligne avec une contrainte forte de conformité PCI-DSS.
Implémenter cette conformité en interne est complexe, coûteux et risqué.

## Décision

Nous choisissons d’externaliser le paiement via un prestataire spécialisé (ex : Stripe, Adyen).

## Conséquences

### Positives

* Conformité PCI-DSS assurée
* Réduction du risque de faille de sécurité
* Mise en œuvre rapide

### Négatives

* Dépendance à un prestataire externe
* Coût par transaction
* Moins de contrôle sur le processus de paiement

## Alternatives considérées

* Développement interne : rejeté (complexité + risque élevé)
* Solution open source : rejetée (maintenance et conformité incertaines)

## Critères

* Sécurité
* Coût
* Scalabilité en cas de pic de charge
