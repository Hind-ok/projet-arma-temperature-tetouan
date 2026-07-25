# 📊 Modélisation ARMA(2,3) — Température mensuelle de Tétouan

Projet de séries temporelles appliquant la méthodologie **Box-Jenkins** à la modélisation des températures moyennes mensuelles de Tétouan (Maroc), sur la période **2015–2024**.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![statsmodels](https://img.shields.io/badge/statsmodels-time--series-orange)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 🎯 Objectif du projet

1. Choisir une donnée réelle qui suit un processus **ARMA(2,3)**
2. Vérifier la **stationnarité** de la série (test ADF)
3. Déterminer les ordres **p et q** à l'aide des graphiques **ACF / PACF**
4. Estimer les coefficients AR par la méthode de **Yule-Walker** (forme matricielle)
5. Calculer les critères de sélection **AIC** et **BIC**
6. Réaliser les tests diagnostiques de la méthode **Box-Jenkins** (Ljung-Box, Jarque-Bera)
7. Construire le **modèle final** et effectuer la **prévision** à 12 mois
8. Optimiser l'estimation des paramètres avec l'algorithme **ADAM**

---

## 📥 Données

- **Source** : [Open-Meteo Archive API](https://archive-api.open-meteo.com) (API météo publique et gratuite)
- **Localisation** : Tétouan, Maroc (35.57°N, 5.37°O)
- **Variable** : température moyenne mensuelle (°C)
- **Période** : janvier 2015 — décembre 2024 (n = 120 observations)

Les données sont récupérées automatiquement par le script via une requête HTTP.

---

## ⚙️ Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/<ton-nom-utilisateur>/arma-temperature-tetouan.git
cd projet-arma-temperature-tetouan

# 2. Installer les dépendances
pip install -r requirements.txt
```
---

## 🧩 Méthodologie

### 1. Stationnarité (test ADF)
| Série | Statistique ADF | p-value | Conclusion |
|---|---|---|---|
| Brute | −1.49 | 0.537 | Non stationnaire |
| Différenciée (ordre 12) | −3.54 | 0.007 | **Stationnaire** ✅ |

La série brute présente une forte saisonnalité annuelle (été/hiver). Une différenciation saisonnière `y(t) − y(t−12)` retire ce cycle et rend la série stationnaire.

### 2. Identification (ACF / PACF)
Les fonctions ACF et PACF décroissent progressivement sans coupure nette, confirmant une structure **ARMA mixte**, cohérente avec l'ordre demandé (p=2, q=3).

### 3. Estimation Yule-Walker (forme matricielle)
```
φ = R⁻¹ · ρ
```
où R est la matrice de Toeplitz des autocorrélations. Cette méthode donne les coefficients AR initiaux (φ₁, φ₂).

### 4. Optimisation par l'algorithme ADAM
En complément de l'estimation classique, les paramètres complets du modèle (AR + MA + constante + variance) sont estimés par **maximisation de la log-vraisemblance**, optimisée via l'algorithme **ADAM** (Kingma & Ba, 2015) — implémenté manuellement avec un gradient numérique par différence finie.

### 5. Sélection du modèle (AIC / BIC)
Comparaison de plusieurs combinaisons (p, q) ; le modèle **ARMA(2,3)** est retenu conformément à l'objectif du projet.

### 6. Tests diagnostiques (Box-Jenkins)
- **Ljung-Box** : résidus ≈ bruit blanc
- **Jarque-Bera** : résidus ≈ normaux

### 7. Prévision
Prévision à 12 mois sur la série différenciée, puis reconstruction de la température réelle via `y(t) = y(t−12) + Δ₁₂y(t)`.

---

## 📈 Résultats

Le modèle final estimé (paramètres ADAM) :

| Paramètre | Valeur |
|---|---|
| const | −0.0053 |
| φ₁ (ar.L1) | 0.2793 |
| φ₂ (ar.L2) | 0.4342 |
| θ₁ (ma.L1) | −0.1625 |
| θ₂ (ma.L2) | −0.4188 |
| θ₃ (ma.L3) | 0.0914 |
| σ² | 1.1608 |

**AIC = 336.33** · **BIC = 355.10**

![Prévision finale](images/06_prevision_finale.png)

---

## 🛠️ Technologies utilisées

- Python 3.10+
- [statsmodels](https://www.statsmodels.org/) — modélisation ARMA, tests statistiques
- pandas / numpy — manipulation de données
- matplotlib — visualisation
- requests — récupération des données via l'API Open-Meteo

---

## 📚 Références

- Box, G.E.P. et Jenkins, G.M. (1970). *Time Series Analysis: Forecasting and Control*. Holden-Day.
- Brockwell, P.J. et Davis, R.A. (2002). *Introduction to Time Series and Forecasting*. Springer.
- Kingma, D.P. et Ba, J. (2015). *Adam: A Method for Stochastic Optimization*. ICLR.
- Ljung, G.M. et Box, G.E.P. (1978). On a measure of lack of fit in time series models. *Biometrika*, 65(2), 297-303.

---

## 👤 Auteur

Projet réalisé dans le cadre du cours de Séries Temporelles — Master 1 Data Science, ENS Tétouan.

## 📄 Licence

Ce projet est distribué sous licence MIT — voir le fichier [LICENSE](LICENSE) pour plus de détails.
