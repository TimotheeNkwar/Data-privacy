# DASC482 – Projet A4 : Audit d'équité d'un modèle de revenu

Audit d'équité femmes/hommes d'une régression logistique qui prédit `income_class` (`>=30K`) sur le jeu de données synthétique `census_synthetic.csv`.

## Contenu du dossier

| Fichier / dossier | Rôle |
|---|---|
| `DASC482_A4_Fairness_Audit.ipynb` | Notebook complet : chargement, EDA, modèle, métriques d'équité, règle des 4/5, post-traitement, modèle sans `sex` |
| `DASC482_A4_Fairness_Audit_Report.tex` | Source LaTeX du rapport |
| `DASC482_A4_Fairness_Audit_Report.pdf` | Rapport compilé |
| `census_synthetic.csv` | Jeu de données fourni (10 000 lignes, synthétique) |
| `figures/` | Graphiques produits par le notebook + logo CIU (utilisés par le rapport) |
| `results/` | Tableaux CSV et `key_results.json` produits par le notebook (chiffres repris dans le rapport) |
| `.venv/` | Environnement Python local (déjà installé) |

## 1. Exécuter le notebook

### Option A — en local (environnement déjà prêt)

```bash
cd ~/My-Projects/Data-privacy

# Ouvrir et exécuter dans le navigateur
.venv/bin/jupyter lab DASC482_A4_Fairness_Audit.ipynb
# puis : menu Run > Run All Cells

# OU exécuter en ligne de commande (sans ouvrir le navigateur)
.venv/bin/jupyter nbconvert --to notebook --execute --inplace DASC482_A4_Fairness_Audit.ipynb
```

`census_synthetic.csv` doit être dans le même dossier que le notebook.

### Option B — recréer l'environnement (autre machine)

```bash
python3 -m venv .venv
.venv/bin/pip install pandas numpy matplotlib seaborn scikit-learn jupyterlab nbconvert ipykernel
.venv/bin/jupyter lab DASC482_A4_Fairness_Audit.ipynb
```

Versions utilisées : Python 3.14, pandas 3.0.3, NumPy 2.4.6, scikit-learn 1.9.1, matplotlib 3.10, seaborn 0.13.2.

### Option C — Google Colab

1. Aller sur <https://colab.research.google.com> → *Fichier > Importer un notebook* → choisir le `.ipynb`.
2. *Exécution > Tout exécuter*. Si le CSV est absent, une fenêtre d'upload s'ouvre : choisir `census_synthetic.csv`.
3. Les dossiers `figures/` et `results/` sont créés dans Colab ; les télécharger si besoin (icône dossier à gauche).

L'exécution complète prend environ 1 minute. Elle **régénère** `figures/` et `results/` (graine fixée : `random_state=1`, résultats identiques à chaque exécution).

## 2. Compiler le rapport LaTeX

```bash
cd ~/My-Projects/Data-privacy
pdflatex DASC482_A4_Fairness_Audit_Report.tex
pdflatex DASC482_A4_Fairness_Audit_Report.tex   # 2e passe pour la table des matières
rm -f *.aux *.log *.out *.toc                    # nettoyage (optionnel)
```

**Overleaf :** créer un projet, téléverser le `.tex` **et tout le dossier `figures/`** (logo compris), puis compiler avec pdfLaTeX.

## 3. Ordre recommandé

1. Exécuter le notebook (régénère figures et résultats).
2. Compiler le rapport.
3. Si un chiffre change dans `results/key_results.json`, mettre à jour le texte du `.tex` correspondant (les chiffres du rapport sont écrits à la main à partir de ces fichiers).

## 4. À compléter avant la remise

- Page de titre : numéro de groupe, noms, numéros d'étudiant, date.
- Annexe C (tableau de contribution) et annexe D (déclaration d'usage de l'IA).
- Renommer le PDF : `Group##_A4_Report.pdf`.
- Préparer les diapositives (`Group##_A4_Slides.pdf`, 8–12 slides) — les graphiques de `figures/` peuvent être réutilisés.
