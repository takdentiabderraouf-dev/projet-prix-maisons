# Prédiction du prix des maisons en Californie

Projet de machine learning (régression) : prédire le prix médian des
maisons d'un quartier de Californie à partir de ses caractéristiques.

## Problème
À partir d'informations sur un quartier (revenu médian, âge des maisons,
nombre de pièces, localisation...), prédire le prix médian des maisons.

## Données
- Dataset **California Housing** (fourni par scikit-learn)
- 20 640 lignes, 8 variables, aucune valeur manquante
- Variable cible : `MedHouseVal` (prix médian, en centaines de milliers de dollars)

## Méthode
1. Exploration des données (distributions, matrice de corrélation)
2. Séparation train / test (80 % / 20 %)
3. Comparaison de 3 modèles : Régression linéaire, Random Forest,
   Gradient Boosting
4. Évaluation avec RMSE et R², puis validation croisée (5 folds)

## Résultats
| Modèle | RMSE | R² |
|--------|------|----|
| Gradient Boosting | ~0.50 | ~0.81 |
| Random Forest | ~0.51 | ~0.80 |
| Régression linéaire | ~0.75 | ~0.58 |

## Conclusion
Les modèles à base d'arbres (Random Forest et Gradient Boosting) sont
nettement meilleurs que la régression linéaire : ils capturent des
relations non linéaires entre les variables et le prix, que la
régression linéaire ne peut pas modéliser.

La variable la plus importante est le **revenu médian du quartier**
(`MedInc`), suivie de la localisation (latitude et longitude).

## Technologies
Python, pandas, numpy, matplotlib, seaborn, scikit-learn, Jupyter

## Lancer le projet
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```