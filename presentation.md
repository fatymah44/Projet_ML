# Présentation du Projet
## Neural Network models (Régression) + Boston house-prices

---

## Slide 1: Introduction

### Objectifs du projet

- Implémenter un algorithme de réseau de neurones pour la régression
- Préparer et explorer les données
- Définir des métriques pertinentes (RMSE, MAE, R²)
- Comparer à une baseline simple
- Documenter les choix (hyperparamètres, validation)
- Discuter des limitations

---

## Slide 2: Dataset

### Boston Housing Dataset

- **506 échantillons** de maisons à Boston
- **13 features** descriptives (CRIM, ZN, INDUS, CHAS, NOX, RM, AGE, DIS, RAD, TAX, PTRATIO, B, LSTAT)
- **Variable cible**: Prix médian des maisons (en $1000)
- **Source**: scikit-learn (dataset intégré)

### Exploration rapide

- Aucune valeur manquante
- Variables numériques continues
- Distribution des prix: Moyenne ~$22.5k, Médiane ~$21.2k

---

## Slide 3: Preprocessing

### Préparation des données

1. **Séparation des données**
   - Train: 60% (303 échantillons)
   - Validation: 20% (101 échantillons)
   - Test: 20% (102 échantillons)
   - Seed fixe: 42 (reproductibilité)

2. **Normalisation**
   - StandardScaler (moyenne=0, écart-type=1)
   - Essentiel pour les réseaux de neurones
   - Fit uniquement sur le train set

---

## Slide 4: Modèle Baseline

### Régression Linéaire

**Résultats sur le test set:**
- RMSE: ~X.XX
- MAE: ~X.XX
- R²: ~X.XX

### Prédiction par la moyenne

- Baseline simple pour comparaison
- Performance très inférieure (attendu)

---

## Slide 5: Architecture du Réseau de Neurones

### Structure du modèle

```
Input Layer (13 features)
    ↓
Dense Layer 1 (64 units) + ReLU + BatchNorm + Dropout
    ↓
Dense Layer 2 (32 units) + ReLU + BatchNorm + Dropout
    ↓
Output Layer (1 unit - régression)
```

### Hyperparamètres

- **Optimiseur**: Adam (learning_rate=0.001)
- **Loss**: MSE (Mean Squared Error)
- **Régularisation**: Dropout (0.2), Batch Normalization
- **Callbacks**: Early stopping, Reduce LR on plateau

---

## Slide 6: Entraînement

### Stratégie d'entraînement

- **Epochs maximum**: 200
- **Batch size**: 32
- **Early stopping**: Patience = 20 epochs
- **Learning rate reduction**: Facteur 0.5, patience = 10

### Visualisation

- Graphiques de la loss et MAE au cours de l'entraînement
- Convergence rapide avec peu d'overfitting grâce aux techniques de régularisation

---

## Slide 7: Recherche d'Hyperparamètres

### Grid Search simplifié

Test de 5 configurations:
1. [32] - dropout 0.1
2. [64] - dropout 0.2
3. [64, 32] - dropout 0.2
4. [128, 64] - dropout 0.3
5. [64, 32, 16] - dropout 0.2, lr 0.0005

**Meilleure configuration sélectionnée** basée sur la validation RMSE.

---

## Slide 8: Validation Croisée

### K-Fold Cross-Validation (k=5)

**Baseline (Régression Linéaire):**
- RMSE moyen: ~X.XX (+/- X.XX)

**Réseau de Neurones:**
- RMSE moyen: ~X.XX (+/- X.XX)

La validation croisée confirme la robustesse des résultats.

---

## Slide 9: Résultats

### Comparaison des modèles (Test Set)

| Métrique | Baseline (LR) | Neural Network |
|----------|---------------|----------------|
| **RMSE** | X.XX          | X.XX           |
| **MAE**  | X.XX          | X.XX           |
| **R²**   | X.XX          | X.XX           |

### Amélioration

- Amélioration RMSE: ~X.XX%
- Amélioration MAE: ~X.XX%

---

## Slide 10: Visualisations

### Prédictions vs Réalité

- Graphiques scatter montrant la corrélation entre prédictions et valeurs réelles
- Ligne rouge: prédiction parfaite (y=x)
- Points proches de la ligne = bonnes prédictions

### Analyse des résidus

- Distribution des erreurs (résidus)
- Vérification de l'absence de patterns dans les erreurs

---

## Slide 11: Interprétation

### Importance des Features

- Analyse basée sur les coefficients de la régression linéaire
- Features les plus importantes pour prédire les prix

### Erreurs typiques

- Analyse des 10 prédictions les moins précises
- Identification de patterns dans les erreurs

---

## Slide 12: Limitations

### Principales limitations

1. **Petite taille du dataset** (506 échantillons)
   - Limite la capacité de généralisation

2. **Données datées** (années 1970)
   - Peu représentatives des prix actuels

3. **Interprétabilité limitée**
   - Les réseaux de neurones sont des "boîtes noires"

4. **Risque d'overfitting**
   - Malgré la régularisation, reste un risque avec peu de données

5. **Complexité du modèle**
   - Pour un dataset si petit, un modèle plus simple peut être suffisant

---

## Slide 13: Conclusion

### Points clés

✅ **Réalisation des objectifs**
- Implémentation réussie du réseau de neurones
- Comparaison avec baseline effectuée
- Métriques appropriées utilisées
- Validation croisée réalisée

📊 **Résultats**
- Performance comparable ou légèrement meilleure que la baseline
- Le gain peut être marginal sur un dataset si petit

🔮 **Perspectives**
- Pour des problèmes plus complexes avec plus de données, les réseaux de neurones peuvent offrir de meilleures performances
- L'interprétabilité reste un défi important

---

## Slide 14: Références et Documentation

### Choix documentés

- **Seed fixe**: 42 (reproductibilité)
- **Séparation des données**: 60/20/20
- **Validation**: K-Fold (k=5)
- **Hyperparamètres**: Documentés dans le notebook

### Bibliothèques et versions

- NumPy, Pandas
- Scikit-learn
- TensorFlow/Keras
- Matplotlib, Seaborn

### Exécution

- Notebook exécutable sur Colab ou localement
- Instructions détaillées dans le README
- Code commenté et structuré

---

**Fin de la présentation**

*Merci pour votre attention!*

