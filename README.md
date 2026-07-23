# Backtester Momentum sur le S&P 500

Backtest d'une stratégie de **momentum 12-1** sur les composants du S&P 500 :
long sur les titres les plus performants des 12 derniers mois (mois courant exclu),
short sur les moins performants, avec **rebalancing mensuel** et coûts de transaction.

## Contenu

- `momentum-backtester.ipynb` — le notebook complet : téléchargement des données,
  construction des scores de momentum, backtest, métriques de performance et
  comparaison à un benchmark buy & hold du S&P 500.

## Stratégie

- **Score** : `Prix(t - skip) / Prix(t - lookback) − 1` (rendement 12-1, `lookback=252`, `skip=21`).
  Le mois le plus récent est exclu pour éviter l'effet de *short-term reversal*.
- **Positions** : équipondérées, long sur les `n_long` meilleurs scores, short sur les
  `n_short` pires (portefeuille *dollar-neutral* si `long_short=True`).
- **Backtest** : rebalancing mensuel, dérive des poids entre deux rebalancings, coûts de
  transaction proportionnels au turnover, anti *look-ahead*.
- **Métriques** : rendement annualisé, volatilité, Sharpe, max drawdown, Calmar, turnover.
- **Comparaison** : tableau côte-à-côte, courbe de performance relative et courbe de valeur
  de portefeuille (Momentum vs Buy & Hold S&P 500).

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib yfinance requests lxml jupyter
```

## Utilisation

```bash
jupyter notebook momentum-backtester.ipynb
```

Puis exécuter les cellules dans l'ordre. Un accès internet est requis
(Yahoo Finance pour les prix, Wikipedia pour la composition de l'indice).

## Limites connues

- **Biais de survivance** : composition *actuelle* du S&P 500 appliquée rétroactivement.
- **Univers réduit** : sous-échantillon des 60 premiers tickers pour limiter le temps de téléchargement.
- **Coûts simplifiés** : coût linéaire en points de base, sans impact de marché ni slippage.
- **Short idéalisé** : pas de frais de borrow ni de contrainte de levier.
- Hyperparamètres (`lookback`, `skip`, `n_long`, `n_short`) sensibles au surapprentissage.

## Avertissement

Projet éducatif. Ceci n'est pas un conseil en investissement.
