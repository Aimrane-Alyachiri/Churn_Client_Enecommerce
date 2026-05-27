# ChurnPredict - Prediction du churn en e-commerce

Projet de Machine Learning visant a predire le churn client dans un contexte e-commerce et a analyser les facteurs qui influencent la fidelisation.

## Structure du projet

```text
ChurnPredict/
|-- data/
|   `-- ecommerce_churn.csv
|-- notebooks/
|   `-- churn_prediction.ipynb
|-- models/
|   `-- best_churn_model.joblib
|-- README.md
`-- requirements.txt
```

## Objectifs

- Charger automatiquement le dataset depuis `data/ecommerce_churn.csv`.
- Explorer et nettoyer les donnees.
- Visualiser la distribution du churn, les correlations et les variables importantes.
- Entrainer plusieurs modeles de classification.
- Comparer les performances avec Accuracy, Precision, Recall, F1-score, ROC-AUC et matrice de confusion.
- Sauvegarder le meilleur modele dans `models/best_churn_model.joblib`.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Installation

```bash
pip install -r requirements.txt
```

## Utilisation

Lancer Jupyter puis ouvrir le notebook :

```bash
jupyter notebook notebooks/churn_prediction.ipynb
```

Le notebook detecte automatiquement la racine du projet et charge le fichier `data/ecommerce_churn.csv`.

## Publication GitHub / Kaggle

Ce projet est suffisamment leger pour GitHub :

- `models/best_churn_model.joblib` fait environ 1 MB.
- `data/ecommerce_churn.csv` fait environ 59 KB.
- Le notebook et les fichiers de configuration sont petits.

GitHub convient donc pour publier le code, le notebook, le dataset et le modele actuel. Si le dataset ou les modeles deviennent volumineux plus tard, il vaut mieux publier le code sur GitHub et heberger les gros fichiers sur Kaggle Dataset, GitHub Releases ou Git LFS.

## Remarque sur les variables metier

Le dataset disponible contient des variables comme `Tenure`, `MonthlyCharges`, `TotalCharges`, `TechSupport`, `ContractType` et `InternetService`. Il ne contient pas de colonnes explicites pour la frequence d'achat ou la satisfaction client. Le notebook documente cette limite et utilise des proxys raisonnables pour l'analyse :

- `Tenure` pour l'anciennete.
- `TotalCharges` pour le montant total depense.
- `MonthlyCharges` et `AverageMonthlySpend` pour le niveau de depense.
- `TechSupport` comme indicateur partiel de relation support/client.
