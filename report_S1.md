# Rapport Semestre 1 — PGE 3 Machine Learning
**Équipe : Arthur — Dataset : Buy Now Pay Later (BNPL) Credit Risk — Cible : `default_flag`**

## 1. Problème
Une ligne = une demande BNPL. `default_flag=1` = défaut de l'emprunteur. Décision métier : accepter ou refuser/escalader une demande selon le risque de défaut. Taux de positifs : 39 % dans le train.

## 2. Données
10 345 lignes, 17 colonnes. 4 colonnes retirées pour fuite : `risk_score`, `customer_segment`, `repayment_delay_days`, `missed_payments`. 11 features retenues (7 numériques, 3 catégorielles, date éclatée en 3). Split 80/20 stratifié, seed 2026 ; `test.csv` non lu avant le brick 8.

## 3. Protocole
Pipeline complet (scaling/encodage dans le pipeline), CV stratifiée sur le train uniquement, seuils choisis sur OOF, test ouvert une seule fois. Métriques : ROC AUC et average precision.

## 4. Résultats (table complète dans `results/results_table.csv`)
- Baseline logistique : AUC 0.7024 ± 0.0140 (5-fold), 0.7009 ± 0.0120 (repeated 5x3).
- Arbre profondeur 5 : 0.7008 ± 0.0192 (5-fold), 0.6966 ± 0.0124 (repeated).
- Forêt 200 : 0.6937 ± 0.0155 (5-fold), 0.6926 ± 0.0131 (repeated), OOB 0.6984.
- HGB natif catégories : 0.7038 ± 0.0153 (5-fold), 0.7007 ± 0.0130 (repeated).
- Forêt tunée (20 trials, nested 0.7044) : 0.7070 ± 0.0168 (5-fold), 0.7051 ± 0.0139 (repeated).
- **HGB tuné (20 trials, nested 0.7071) : 0.7098 ± 0.0199 (5-fold), 0.7074 ± 0.0153 (repeated).**

Comparaison appariée (15 folds) : aucun IC 95 % ne s'éloigne de 0. `hgb_tuned` gagne 14/15 folds vs arbre/forêt 200, 13/15 vs HGB natif, 11/15 vs logreg, mais seulement 10/15 vs `forest_tuned` (p=0.208) → les deux modèles tunés sont équivalents, les autres différences sont dans le bruit.

## 5. Modèle final
**`hgb_tuned`, seuil 0.14.** Choisi pour son AUC (0.7098), sa nested CV (0.7071), son coût OOF (159 €/demande vs 718 € au seuil 0.5, -78 %), son temps de fit (~0.5 s/fold) et son explicabilité (brick 7 : `credit_score` Δ AUC 0.27, PDP net, SHAP locaux). Calibration déjà bonne (Brier 0.2018 → 0.2015 après isotonic).

## 6. Test (lu une seule fois au brick 8)
- **AUC test = 0.6935** (IC 95 % bootstrap [0.6707, 0.7161]) vs estimation nested CV 0.7071 → écart **-0.0136**, dans l'IC bootstrap.
- AP test = 0.5495, Brier test = 0.2063 (vs 0.2018 OOF).
- Décision au seuil 0.14 : 79.2 % de demandes refusées, recall 96.4 %, precision 47.6 %, **coût 167 €/demande** (vs 699 € au seuil 0.5, -76 %). Le coût test (167 €) est très proche du coût OOF (159 €) : le seuil généralise bien.

## 7. Limites
- `credit_score` et `monthly_income` corrélées à 0.92 (Spearman) : importances à lire groupées.
- PDP/SHAP décrivent le modèle, pas des relations causales.
- Taux de base 39 %.
- `credit_score` porte l'essentiel du signal (Δ AUC 0.27) : une erreur sur ce champ a un impact démesuré.
- Matrice de coûts hypothétique (C_FN ≈ 3 000 €, C_FP ≈ 300 €) à valider par le métier ; seuil sensible à C_FN (0.03 à 0.16 quand C_FN varie d'un facteur 4), mais coût toujours < 200 €.
- Slice faible : `Unemployed` (AUC 0.556) et `Student` (AUC 0.558) — le modèle ne discrimine pas ces groupes.
- Les 3 FN les plus coûteux sont des dossiers à score élevé (664–724), revenu élevé (71k–90k), achat 5 000 € : imprévisibles avec les features actuelles.

## 8. Next steps semestre 2
- Valider la matrice de coûts avec l'équipe risque/crédit.
- Explorer les features qui manquent pour `Unemployed`/`Student` et les FN à score élevé (historique de paiement, signaux comportementaux).
- Recherche d'hyperparamètres plus fine (Optuna, 30+ trials) et modèles qui exploitent `credit_score` × `monthly_income`.
- Monitoring : dérive de `credit_score`, taux de refus (79.2 % au seuil 0.14 sur le test).

---
*Table : `results/results_table.csv`. Figures : `results/figures/`.*
