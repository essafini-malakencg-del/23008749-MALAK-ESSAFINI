# Projet CI13 — Marchés exportateurs à fort potentiel

**Étudiante :** Essafini Malak — **Code Apogée :** 23008749
**Filière :** S7 Commerce international, ENCG Settat — **Enseignant :** A. Larhlimi
**Année universitaire :** 2026–2027

## Sujet et problématique

Un exportateur dispose de ressources limitées et doit choisir les pays à prospecter. Ce projet teste si les indicateurs d'un pays à l'année *t* permettent de prédire s'il fera partie du tiers des pays à plus forte croissance du PIB sur les trois années suivantes, mieux qu'une règle simple fondée sur sa croissance passée.

- **Tâche :** classification binaire supervisée (forêt aléatoire, comparée à une régression logistique et à une référence naïve).
- **Métrique principale :** F1-score de la classe « fort potentiel ».
- **Objectif fixé avant l'expérience :** F1 de test supérieur d'au moins 0,10 à celui de la référence naïve. Il n'est pas atteint.

## Données

- **Source :** Banque mondiale, World Development Indicators — https://databank.worldbank.org/source/world-development-indicators
- **Copie utilisée :** `world_bank_development_indicators.csv` (Kaggle, N. A. González Muñoz), date d'extraction 19/11/2026.
- **Licence :** CC BY 4.0 pour les données de la Banque mondiale (licence de la copie Kaggle non vérifiée).
- **Contenu :** 16 780 lignes brutes et 50 variables (1960–2022) ; 5 101 observations pour 215 pays après nettoyage, 11 variables explicatives.
- **Limite principale :** le fichier ne contient pas d'importations ; le PIB en dollars courants sert de mesure de la demande.

## Résultats (test 2014–2019, graine 42)

| Modèle | F1 | Précision | Rappel |
|---|---|---|---|
| Référence naïve (croissance passée) | 0,422 | 0,422 | 0,422 |
| Forêt aléatoire | 0,414 | 0,415 | 0,412 |
| Régression logistique | 0,328 | 0,429 | 0,266 |

AUC de la forêt : 0,605. L'objectif de +0,10 n'est pas atteint : la forêt ne fait pas mieux que la référence.

Remarque : le rapport remis le 26/11/2026 indique un F1 de 0,436 pour la forêt. L'écart vient de l'aléa de la forêt (le F1 varie selon la graine) ; la conclusion est la même.

## Structure du dépôt

```
README.md
requirements.txt
.gitignore
DECLARATION_IA.md
data/raw/world_bank_development_indicators.csv
docs/references.md
notebooks/projet_CI13.ipynb
figures/                 graphiques en couleurs (4 PNG)
rapport/rapport.pdf
presentation/presentation.pdf et presentation.pptx
video/LISEZMOI.md        lien de la vidéo de démonstration
```

## Exécution

**En local**
```
pip install -r requirements.txt
jupyter notebook notebooks/projet_CI13.ipynb
```
Le notebook trouve tout seul le fichier de données dans `data/raw/` et enregistre les graphiques dans `figures/`. Il suffit d'exécuter toutes les cellules dans l'ordre.

**Sous Google Colab**
1. Ouvrir `notebooks/projet_CI13.ipynb` dans Colab.
2. Téléverser `world_bank_development_indicators.csv` dans l'environnement Colab (dossier `/content`).
3. Exécuter toutes les cellules dans l'ordre.
