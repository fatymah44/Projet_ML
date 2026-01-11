# Sujet 7 — Neural Network models (Régression) + Boston house-prices

## Description du projet

Ce projet implémente un modèle de réseau de neurones pour prédire les prix des maisons à Boston en utilisant des caractéristiques du quartier. Le projet compare les performances d'un réseau de neurones avec une baseline (régression linéaire) et évalue les résultats à l'aide de métriques appropriées pour la régression.

## Structure du projet

Projet_ML/
├── boston_housing_neural_network.ipynb  # Notebook principal
├── README.md                            # Ce fichier
└── presentation.md                      # Présentation du projet
```

## Prérequis

### Bibliothèques Python nécessaires

```bash
numpy>=1.21.0
pandas>=1.3.0
matplotlib>=3.4.0
seaborn>=0.11.0
scikit-learn>=1.0.0
tensorflow>=2.8.0
```

### Installation

Pour installer toutes les dépendances, utilisez:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
```

Ou créez un fichier `requirements.txt` avec:

```
numpy>=1.21.0
pandas>=1.3.0
matplotlib>=3.4.0
seaborn>=0.11.0
scikit-learn>=1.0.0
tensorflow>=2.8.0
```

Puis installez avec:
```bash
pip install -r requirements.txt
```

## Instructions d'exécution

### Exécution locale (Jupyter Notebook)

1. Assurez-vous d'avoir installé toutes les dépendances (voir ci-dessus)
2. Ouvrez le fichier `boston_housing_neural_network.ipynb` dans Jupyter Notebook ou JupyterLab
3. Exécutez toutes les cellules séquentiellement (Cell → Run All)

### Exécution sur Google Colab

1. Téléchargez le fichier `boston_housing_neural_network.ipynb`
2. Ouvrez [Google Colab](https://colab.research.google.com/)
3. Allez dans File → Upload notebook
4. Sélectionnez le fichier `boston_housing_neural_network.ipynb`
5. Les bibliothèques nécessaires sont déjà installées sur Colab, mais vous pouvez exécuter la première cellule pour vérifier les versions
6. Exécutez toutes les cellules (Runtime → Run all)

### Paramètres importants

- **RANDOM_SEED = 42**: Seed fixe pour la reproductibilité
- **Train/Validation/Test split**: 60% / 20% / 20%
- **Validation croisée**: K-Fold avec k=5
- **Epochs maximum**: 200 (avec early stopping)
- **Batch size**: 32

## Dataset

### Boston Housing Dataset

- **Source**: Le dataset Boston Housing est intégré dans scikit-learn
- **Note**: `load_boston()` est déprécié dans les versions récentes de scikit-learn. Le notebook gère automatiquement ce cas en utilisant une alternative si nécessaire.
- **Description**: 
  - 506 échantillons
  - 13 features (CRIM, ZN, INDUS, CHAS, NOX, RM, AGE, DIS, RAD, TAX, PTRATIO, B, LSTAT)
  - Variable cible: Prix médian des maisons (en $1000)
- **Référence**: Harrison, D. and Rubinfeld, D.L. (1978) Hedonic prices and the demand for clean air. J. Environ. Economics and Management 5, 81-102.

### Alternative si load_boston() n'est pas disponible

Le notebook utilise automatiquement `fetch_california_housing()` si `load_boston()` n'est pas disponible. Ce dataset est plus récent et plus volumineux.

## Métriques utilisées

Pour la tâche de régression, nous utilisons:

- **RMSE** (Root Mean Squared Error): Mesure l'erreur quadratique moyenne
- **MAE** (Mean Absolute Error): Mesure l'erreur absolue moyenne
- **R²** (Coefficient of détermination): Mesure la proportion de variance expliquée

## Résultats attendus

Le notebook génère:
1. Exploration des données (statistiques, visualisations, corrélations)
2. Résultats de la baseline (régression linéaire)
3. Résultats du réseau de neurones
4. Comparaison des modèles
5. Validation croisée (k=5)
6. Visualisations (prédictions vs réalité, résidus, historique d'entraînement)
7. Analyse des erreurs et importance des features

## Documentation des choix

### Architecture du réseau de neurones

- **Couches cachées**: Architecture testée avec 1 à 3 couches cachées
- **Activations**: ReLU pour les couches cachées
- **Régularisation**: 
  - Dropout (0.1-0.3)
  - Batch Normalization
- **Optimiseur**: Adam avec learning rate adaptatif
- **Callbacks**: Early stopping et réduction du learning rate

### Hyperparamètres testés

Le notebook effectue une recherche d'hyperparamètres simplifiée testant:
- Différentes architectures (nombre et taille des couches)
- Différents taux de dropout
- Différents learning rates

### Validation

- **Train/Validation/Test split**: 60/20/20 avec seed fixe
- **Validation croisée**: K-Fold (k=5) pour évaluer la robustesse
- **Early stopping**: Surveillance de la loss de validation

## Limitations

Voir la section "Discussion des Limites" dans le notebook pour une analyse détaillée.

Principales limitations:
- Petite taille du dataset (506 échantillons)
- Données datées (années 1970)
- Interprétabilité limitée des réseaux de neurones
- Risque d'overfitting

## Auteur

Projet réalisé dans le cadre d'un cours de Machine Learning.

## License

Ce projet est fourni à des fins éducatives.

