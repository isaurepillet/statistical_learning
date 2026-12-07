# Projet de statistical learning

- `Data/1year.arff` à `Data/5year.arff` sont cinq fichiers de données au format
  ARFF. Chaque ligne est une entreprise, les
  colonnes `Attr1` à `Attr64` sont des ratios financiers et `class` indique la
  faillite (`1`) ou non (`0`). Les fichiers correspondent à des horizons de
  prédiction différents.
- Dans ces fichiers, `?` représente une valeur manquante. Pandas la charge
  comme `NaN`.
