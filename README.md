# Dar Insight - Analyse du Marche Immobilier au Maroc

## Description

Dar Insight est un projet complet de data science applique au marche immobilier marocain.
Il collecte automatiquement les annonces immobilieres depuis Avito.ma, les nettoie, les analyse
et predit les prix via un modele de Machine Learning, le tout accessible via une interface Streamlit.

---

## Pipeline du projet

```
Scraping → Nettoyage → Feature Engineering → EDA → Modele ML → Dashboard Streamlit
```

---

## Structure du projet

```
dar-insight/
├── data/
│   ├── raw/                        # Donnees brutes scrappees
│   │   ├── avito_annonces_multipages.csv
│   │   ├── avito_debug.html
│   │   └── avito_next_data.json
│   └── processed/                  # Donnees nettoyees et transformees
│       └── clean_data.csv
├── models/                         # Modeles ML sauvegardes
│   ├── model_prix.pkl
│   └── features.pkl
├── notebooks/                      # Notebooks Jupyter
│   ├── clean_avito.ipynb           # Nettoyage des donnees
│   ├── eda.ipynb                   # Analyse exploratoire
│   └── model.ipynb                 # Entrainement du modele
├── src/
│   ├── scraping/
│   │   └── avito_scraper.py        # Scraper principal
│   ├── cleaning/
│   │   └── clean_avito.ipynb       # Nettoyage
│   └── dashboard/
│       └── app.py                  # Application Streamlit
├── requirements.txt
└── README.md
```

---

## Etapes du projet

### 1. Scraping

On collecte les annonces immobilieres depuis Avito.ma en exploitant le bloc JSON `__NEXT_DATA__`
injecte par Next.js dans le HTML de la page. Cette methode est plus fiable et plus rapide que
le parsing HTML classique.

- Source : Avito.ma - Appartements a vendre
- Methode : extraction du JSON Next.js via requests
- Pages scrappees : 50 pages
- Annonces collectees : 1900 annonces brutes

Chaque annonce contient :
- Titre
- Prix (DH)
- Surface (m2)
- Nombre de chambres
- Nombre de salles de bain
- Etage
- Localisation
- Vendeur et type de vendeur
- Lien vers l'annonce

### 2. Nettoyage des donnees

- Suppression des doublons
- Correction des types de donnees
- Suppression des valeurs manquantes
- Suppression des valeurs aberrantes :
  - Prix inferieur a 100 000 DH
  - Surface inferieure a 20 m2
  - Prix au m2 superieur a 100 000 DH
- Resultat : 1634 annonces propres

### 3. Feature Engineering

Creation de nouvelles variables a partir des variables existantes :

- `prix_par_m2` : prix divise par la surface
- `categorie_prix` : Tres bas / Bas / Moyen / Eleve / Tres eleve
- `categorie_surface` : Studio / Petit / Moyen / Grand / Tres grand
- `type_etage` : Rez de chaussee / Bas / Moyen / Haut
- `ville` : extraite depuis la colonne localisation

### 4. Analyse Exploratoire (EDA)

Visualisations produites :
- Distribution des prix
- Prix moyen par ville (Top 10)
- Correlation entre surface et prix
- Repartition par categorie de prix
- Prix au m2 par ville (Top 10)

### 5. Modele de Machine Learning

- Algorithme : Random Forest Regressor
- Variables : surface, chambres, salles de bain, etage, ville
- Entrainement : 80% des donnees
- Test : 20% des donnees
- Resultats :
  - MAE : 386 849 DH
  - R2 Score : 0.462

### 6. Dashboard Streamlit

Interface web interactive avec :
- Filtres par ville et par prix
- Graphiques interactifs
- Tableau des annonces filtrées
- Telechargement du CSV filtre
- Section de prediction de prix

---

## Technologies utilisees

- Python 3.12
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Requests

---

## Installation

```bash
# Cloner le repo
git clone https://github.com/ton_username/dar-insight.git
cd dar-insight

# Creer et activer le venv
python3 -m venv venv
source venv/bin/activate

# Installer les dependances
pip install -r requirements.txt
```

---

## Lancer le projet

```bash
# 1. Scraper les donnees
python3 src/scraping/avito_scraper.py

# 2. Nettoyer et entrainer le modele
# Ouvrir et executer les notebooks dans l'ordre :
# notebooks/clean_avito.ipynb
# notebooks/model.ipynb

# 3. Lancer le dashboard
streamlit run src/dashboard/app.py
```

---

## Limitations et ameliorations possibles

- Le dataset est limite a 1634 annonces, plus de donnees amelioreraient le modele
- Le modele atteint un R2 de 0.46, il peut etre ameliore avec plus de donnees et de features
- On pourrait ajouter d'autres villes et types de biens (villas, terrains...)
- On pourrait automatiser le scraping avec Apache Airflow

---

## Auteur

Projet realise dans le cadre d'un projet d'ecole de data science.
