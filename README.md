# Dépenses Transport CFF — Power BI Dashboard

> Tableau de bord Power BI personnel analysant **2 ans de voyages en train** sur le réseau **SBB CFF FFS** (Chemins de fer fédéraux suisses), période 2024 – 2026.

---

## Démo

[![Voir la démo](Images/Image1d.png)](Images/Demo.mp4)

> Cliquez sur l'image pour voir la démo, ou [téléchargez la vidéo directement](Images/Demo.mp4).

---

## Aperçu

Ce projet regroupe l'ensemble de mes données de transport personnel sur le réseau CFF sous forme d'un rapport Power BI interactif. L'objectif : comprendre mes habitudes de déplacement, suivre mes dépenses et identifier les trajets les plus fréquents.

**Période couverte :** Janvier 2024 – Avril 2026  
**Source des données :** Export personnel de billets CFF (CSV)  
**Outil :** Microsoft Power BI Desktop  

---

## Pages du rapport

### 01 · Vue d'ensemble

![Vue d'ensemble](Vue%20d'ensemble.png)

KPIs globaux du tableau de bord :
- Dépense totale cumulée (CHF)
- Nombre de trajets effectués
- Répartition des types de billets (aller simple, abonnement, demi-tarif)
- Courbe de dépense cumulative dans le temps

---

### 02 · Évolution dans le temps

![Évolution dans le temps](Images/%C3%89volution%20dans%20le%20temps.png)

Analyse temporelle des voyages :
- Tendances mensuelles et saisonnalité
- Comparaison annuelle 2024 vs 2025
- Activité par jour de la semaine et heure de départ
- Heatmap des périodes de voyage les plus actives

---

### 03 · Analyse des tarifs

![Analyse des tarifs](Images/Analyse%20des%20tarifs.png)

Répartition des coûts et types de billets :
- Catégories de tarifs (plein tarif, demi-tarif, AG, etc.)
- Prix moyen par trajet
- Distribution des montants dépensés
- Classe de voyage (1ère vs 2ème classe)

---

### 04 · Destinations & Trajets

![Destinations et trajets](Images/Destinations%20%26%20trajets.png)

Cartographie et classement des destinations :
- Top gares de départ et d'arrivée
- Trajets les plus fréquents (OD pairs)
- Distances parcourues
- Analyse des trajets domicile-travail vs loisirs

---

## Page d'accueil HTML

Le rapport intègre une page d'accueil animée développée en HTML/CSS, intégrée dans Power BI via une mesure DAX. Cette page présente :
- Un fond vidéo animé (réseau ferroviaire suisse)
- Un titre avec animation d'entrée
- Les 4 cartes de navigation vers les dashboards
- Le branding SBB CFF FFS

Les fichiers sources sont disponibles dans ce dépôt :
- [`accueil_cff_arthur.html`](accueil_cff_arthur.html) — page HTML standalone
- [`HTML_Accueil_PowerBI.dax`](HTML_Accueil_PowerBI.dax) — mesure DAX à insérer dans Power BI

---

## Structure du projet

```
cfc_transport_powerbi/
│
├── Cff_tableau.pbix              # Fichier Power BI principal
├── cfc_transport_powerbi.csv     # Données brutes (export CFF)
├── accueil_cff_arthur.html       # Page d'accueil HTML standalone
├── HTML_Accueil_PowerBI.dax      # Mesure DAX pour la page d'accueil
│
├── Vue d'ensemble.png            # Capture — page Vue d'ensemble
│
└── Images/
    ├── Demo.mp4                  # Vidéo démo du tableau de bord
    ├── vid.mp4                   # Vidéo de fond (page d'accueil)
    ├── Image1d.png               # Visuel de couverture
    ├── Analyse des tarifs.png    # Capture — page Tarifs
    ├── Destinations & trajets.png # Capture — page Destinations
    └── Évolution dans le temps.png # Capture — page Évolution
```

---

## Données

Le fichier [`cfc_transport_powerbi.csv`](cfc_transport_powerbi.csv) contient les données brutes exportées depuis l'historique personnel CFF. Les colonnes principales :

| Colonne | Description |
|--------|-------------|
| Date | Date du voyage |
| Départ | Gare de départ |
| Arrivée | Gare d'arrivée |
| Montant (CHF) | Prix du billet |
| Tarif | Catégorie tarifaire |
| Classe | 1ère ou 2ème classe |

> Les données sont anonymisées et issues d'un usage strictement personnel.

---

## Stack technique

| Outil | Usage |
|-------|-------|
| **Power BI Desktop** | Visualisation et modélisation des données |
| **DAX** | Mesures calculées, KPIs, page d'accueil HTML |
| **HTML / CSS** | Page d'accueil interactive intégrée dans Power BI |
| **CSV** | Format de données source |

---

## Auteur

**Arthur Nguekeu**  
Rapport personnel de mobilité — données CFF 2024–2026

---

*Données personnelles — usage non commercial.*
