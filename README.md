# **Prédiction du churn - test technique Data Scientist**

Ce dossier contient le travail réalisé pour le test technique : analyse de la qualité des données, analyse de la campagne de rétention, étude du temps d'attente au support, modélisation et prédictions sur `data/test.csv`.

## Contenu

- `churn_analysis.ipynb` : notebook principal, exécuté de bout en bout.
- `data/` : fichiers fournis (`train.csv`, `test.csv`, `data_descriptions.csv`).
- `predictions.csv` : prédictions pour les 6 000 clients du test (`CustomerID`, `predicted_probability`).
- `synthese.md` : note de synthèse destinée à un public non technique.
- `DOCUMENTATION.md` : détail des choix de nettoyage, des tests statistiques et des résultats.
- `roc_pr.png`, `calibration.png`, `feature_importance.png` : figures obtenues dans le notebook.
- `requirements.txt` : dépendances Python.

## Installation

Environnement de développement : Python 3.10 ou plus récent (testé avec Python 3.14).

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Exécution

```
jupyter notebook churn_analysis.ipynb
```

Exécuter les cellules dans l'ordre. Le notebook nettoie les données, réalise les analyses et l'évaluation, puis réécrit `predictions.csv` et les figures.

Exécution complète en ligne de commande :

```
jupyter nbconvert --to notebook --execute --inplace churn_analysis.ipynb
```
