# PriceFinder – Automated Price Monitoring System

PriceFinder est une automatisation de veille prix construite avec Make.com.

Le système permet à un utilisateur de rechercher un produit depuis une landing page et de recevoir automatiquement une alerte email contenant les résultats détectés sur plusieurs marketplaces.

## Fonctionnalités

- Recherche automatisée de produits
- Analyse des prix en temps réel
- Stockage des données dans Airtable (n'est absolument pas fini, le ce qui va suivre n'est donc que ce qui été prévu)
- Comparaison des offres
- Alertes email automatiques
- Architecture scalable et modulaire

## Stack utilisée

- Make.com
- Google Shopping API / Scraper
- Airtable
- Gmail
- Webhooks

## Fonctionnement de l’automatisation

1. Un utilisateur soumet un formulaire depuis le site web
2. Le webhook déclenche le scénario Make
3. Une recherche produit est effectuée via Google Shopping
4. Les résultats sont stockés dans Airtable
5. Les données sont nettoyées et analysées
6. Le routeur applique les conditions métier
7. Un email est envoyé automatiquement à l’utilisateur

## Architecture du workflow

### Modules utilisés

| Étape | Module | Description |
|------|------|-------------|
| 1 | Webhook | Réception des données du formulaire |
| 2 | Google Shopping Search | Recherche des offres produit |
| 3 | Airtable | Sauvegarde et historique des résultats |
| 4 | Tools Aggregator | Nettoyage et agrégation des données |
| 5 | Router | Conditions et logique métier |
| 6 | Gmail | Envoi des alertes email |

## Cas d’usage

- Comparaison de prix e-commerce
- Alertes de baisse de prix
- Surveillance de marketplaces
- Arbitrage produit
- Veille concurrentielle

## Structure du repository

```text
.
├── scenarios/
│   └── pricefinder-blueprint.json
├── docs/
│   └── workflow-explanation.md
└── README.md