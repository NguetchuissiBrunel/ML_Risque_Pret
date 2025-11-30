# ML Risque Prêt - Système de Prédiction du Risque de Crédit

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.2%2B-green)

## 📋 Description

Ce projet implémente un système de machine learning pour prédire le risque de défaut de paiement sur les prêts bancaires. Le modèle utilise diverses techniques de prétraitement des données et plusieurs algorithmes de classification.

## 🚀 Fonctionnalités

- **Nettoyage des données** avancé avec gestion des valeurs manquantes et aberrantes
- **Feature Engineering** pour améliorer les performances du modèle
- **Multiple algorithmes** : Random Forest, Logistic Regression, Gradient Boosting, SVM
- **Optimisation** des hyperparamètres avec GridSearchCV
- **Validation croisée** pour une évaluation robuste
- **Sauvegarde** et chargement des modèles entraînés

## 📊 Dataset

Le projet utilise un dataset simulé contenant les caractéristiques suivantes :
- Âge du demandeur
- Salaire annuel
- Expérience professionnelle
- Durée du prêt
- Montant du prêt
- Défaut de paiement (variable cible)

## 🛠️ Installation

### Prérequis
- Python 3.8+
- pip

### Installation des dépendances

```bash
git clone https://github.com/NguetchuissiBrunel/ML_Risque_Pret.git
cd ML_Risque_Pret
pip install -r requirements.txt