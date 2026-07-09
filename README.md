# Gestion d'une flotte de véhicules en location

Projet de fin de semestre — Module POO & Persistance des données
ISI Dakar — L2 Réseaux Informatiques — Année universitaire 2025-2026
Formateur : M. HAMANE — Sujet **D**

## 1. Description du projet

Application en ligne de commande simulant la gestion d'une société de
location de véhicules : flotte hétérogène (voitures, utilitaires, motos),
clients, contrats de location (réservation → départ → retour), suivi
d'entretien, et persistance des données sous trois formes (JSON, CSV,
SQLite).

### Ce qui est démontré

- **Architecture orientée objet** : classe abstraite `VehiculeBase` avec
  deux méthodes abstraites (`calculer_tarif_jour`, `necessite_entretien`),
  trois sous-classes concrètes (`Voiture`, `Utilitaire`, `Moto`) avec
  surcharge, cinq `Enum` (`StatutVehicule`, `CategorieClient`,
  `TypeVehicule`, `TypeEntretien`, `StatutLocation`).
- **Agrégation** : `Flotte` contient des `VehiculeBase` créés indépendamment
  et ajoutés via `ajouter_vehicule()`.
- **Composition** : chaque `VehiculeBase` crée et possède son propre
  historique d'`Entretien` (cycle de vie lié au véhicule).
- **Persistance** : export/import JSON de l'état complet de la flotte,
  export CSV des contrats de location, base SQLite (tables `vehicules` et
  `locations` liées par clé étrangère) avec 4 requêtes métier.
- **Bonnes pratiques** : exceptions personnalisées, validation des entrées,
  `with` systématique pour fichiers/connexions, type hints, docstrings,
  logging, PEP 8, séparation métier / persistance / affichage.

## 2. Justification des choix d'architecture

### Agrégation : `Flotte` ↔ `VehiculeBase`

Un véhicule existe indépendamment de la flotte : il peut être créé,
transféré d'une agence à une autre, ou exister en dehors de toute flotte
(par exemple lors des tests unitaires). La `Flotte` se contente de le
référencer via `ajouter_vehicule()` / `retirer_vehicule()`, sans jamais
l'instancier elle-même. Supprimer une `Flotte` ne détruit pas ses
véhicules : c'est la définition même de l'agrégation.

### Composition : `VehiculeBase` ↔ `Entretien`

Un `Entretien` n'a aucun sens hors du contexte du véhicule qui l'a subi
(kilométrage au moment de l'intervention, historique propre au véhicule).
Il est créé exclusivement via `VehiculeBase.ajouter_entretien()` et son
cycle de vie est totalement lié à celui du véhicule : c'est une
composition, pas une agrégation.

### Pourquoi `StatutVehicule` ne contient pas d'état "réservé"

L'énoncé impose exactement les valeurs `DISPONIBLE, LOUE, EN_MAINTENANCE,
HORS_SERVICE`. Pour éviter toute double réservation sans ajouter d'état, le
véhicule passe directement à `LOUE` dès la réservation
(`LocationService.reserver_vehicule`) ; le détail fin du cycle (réservée /
en cours / clôturée / annulée) est porté par `StatutLocation`, propre au
contrat de location.

## 3. Structure du projet

```
flotte_location/
├── README.md
├── CONTRIBUTIONS.md
├── requirements.txt
├── src/
│   ├── enums.py                  # Enum du domaine
│   ├── exceptions.py             # Exceptions métier personnalisées
│   ├── main.py                   # Script de démonstration
│   ├── models/
│   │   ├── vehicule.py           # VehiculeBase (ABC)
│   │   ├── voiture.py            # Voiture (héritage)
│   │   ├── utilitaire.py         # Utilitaire (héritage)
│   │   ├── moto.py               # Moto (héritage)
│   │   ├── entretien.py          # Entretien (composition)
│   │   ├── client.py             # Client
│   │   ├── location.py           # Location (contrat de location)
│   │   └── flotte.py             # Flotte (agrégation)
│   ├── persistence/
│   │   ├── json_manager.py       # Export/import JSON
│   │   ├── csv_manager.py        # Export CSV
│   │   └── db_manager.py         # SQLite : schéma + requêtes métier
│   └── services/
│       └── location_service.py   # Logique métier (couche service)
├── tests/
│   └── test_flotte.py            # Tests unitaires (pytest)
├── data/                         # Fichiers générés (JSON/CSV/DB) — ignorés par git
└── logs/                         # Fichier de log applicatif — ignoré par git
```

## 4. Installation

Prérequis : Python 3.10 ou supérieur.

```bash
git clone <url-du-depot>
cd flotte_location
python3 -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

Le projet ne dépend d'aucune bibliothèque externe pour son fonctionnement
(uniquement la bibliothèque standard) ; `pytest` n'est nécessaire que pour
exécuter les tests.

## 5. Utilisation

### Lancer la démonstration complète

Depuis la racine du projet :

```bash
python3 -m src.main
```

Ce script :
1. crée une flotte de 8 véhicules (4 voitures, 2 utilitaires, 2 motos) ;
2. enregistre 3 clients (un par catégorie) ;
3. exécute plusieurs cycles complets de location (réservation → départ →
   retour), dont un retour tardif illustrant le calcul de pénalité, et une
   réservation annulée ;
4. enregistre un entretien manuel ;
5. exporte l'état de la flotte en JSON (`data/flotte.json`) puis le
   recharge pour vérification ;
6. exporte les locations clôturées en CSV
   (`data/locations_cloturees.csv`) ;
7. synchronise les données dans une base SQLite (`data/flotte.db`) et
   exécute les 4 requêtes métier ;
8. affiche un rapport de disponibilité, la liste des véhicules à
   entretenir et la répartition de la flotte par type.

Les logs applicatifs (niveau INFO et plus) sont écrits simultanément dans
la console et dans `logs/app.log`.

### Lancer les tests

```bash
pip install pytest
pytest tests/ -v
```

## 6. Note technique — SQLite sur systèmes de fichiers réseau

Sur certains environnements où le dossier de travail est monté via un
système de fichiers réseau/partagé, SQLite peut renvoyer une erreur
`disk I/O error` lors de l'écriture directe (le verrouillage de fichier
requis par SQLite n'y est pas toujours supporté). `src/main.py` contourne
ce cas en construisant la base dans un répertoire temporaire local puis en
copiant le fichier final vers `data/flotte.db`. Sur un poste de
développement classique (disque local), ce contournement est inoffensif.

## 7. Auteurs

Voir [CONTRIBUTIONS.md](CONTRIBUTIONS.md) pour la répartition détaillée du
travail entre les membres du groupe.
