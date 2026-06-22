# 🏡 Kaggle House Prices : Prédiction Non-Linéaire (Régression Polynomiale)

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Engineering-150458.svg)

## 📝 Description du Projet
Ce projet est une solution complète d'ingénierie des données et de Machine Learning répondant à la célèbre compétition Kaggle "House Prices - Advanced Regression Techniques". 

L'objectif de ce repository est de démontrer que le marché immobilier est intrinsèquement **non-linéaire**. En implémentant une **Régression Polynomiale** ciblée, ce modèle surpasse largement les performances d'une régression linéaire classique, tout en évitant le fléau de la dimensionnalité (surapprentissage) grâce à une sélection de variables stricte.

## 📁 Structure du Repository

- `train.csv` : Le jeu de données d'entraînement officiel contenant les caractéristiques des maisons et leurs prix de vente.
- `test.csv` : Le jeu de données de test officiel de Kaggle (prix cachés) utilisé pour l'inférence finale.
- `main.py` : Le script Python complet (Data Cleaning, Modélisation, Évaluation et Génération de la soumission).
- `submission.csv` : Le fichier de résultats finaux généré par le modèle, prêt à être soumis sur Kaggle.

## 🧠 Stratégie et Architecture du Pipeline

1. **Feature Selection (Signal fort) :** Sur les 80 variables d'origine, seules les 4 variables ayant une corrélation de Pearson > 60% ont été conservées pour éviter le "Bruit" : `OverallQual`, `GrLivArea`, `GarageCars`, `TotalBsmtSF`.
2. **Data Cleaning & Scaling :** Imputation des valeurs manquantes par la médiane et normalisation rigoureuse via `StandardScaler` pour aligner les échelles mathématiques.
3. **Modélisation Linéaire (Baseline) :** Établissement d'un score de référence via une simple ligne droite.
4. **Magie Polynomiale (Feature Engineering) :** Application de `PolynomialFeatures(degree=2)`. Les 4 colonnes d'origine sont transformées en 14 caractéristiques complexes, capturant les effets de palier et les synergies (ex: Qualité × Surface).
5. **Inférence (Mise en Production) :** Application du modèle sur `test.csv` (en mode transform uniquement pour éviter le Data Leakage) et génération automatisée du fichier Kaggle.

## 📊 Résultats (Test Set de validation)
- **Score $R^2$ (Ligne droite) :** 78.9 %
- **Score $R^2$ (Courbe Polynomiale) :** 85.6 %
- **Impact Métier :** Le passage au modèle non-linéaire a permis de réduire l'erreur moyenne de prédiction (RMSE) de près de **6 946 $ par maison**.

## 🚀 Comment exécuter le projet ?

1. Clonez ce repository :
   ```bash
   git clone [https://github.com/ahmedaziz14/Kaggle-House-Prices.git](https://github.com/ahmedaziz14/Kaggle-House-Prices.git)