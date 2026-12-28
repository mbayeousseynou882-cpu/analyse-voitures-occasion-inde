# Analyse d'annonces de voitures d'occasion en Inde

Projet d'analyse de données en **R Markdown** réalisé en Master 1 ISIFAR (Université Paris Cité) par Thierno Ibrahima Bah et Ousseynou Mbaye.

## Objectif

Comprendre **quels facteurs expliquent le prix d'une voiture d'occasion** en Inde : âge, kilométrage, puissance, boîte de vitesses, carburant. Chaque méthode du rapport apporte une réponse partielle à cette question.

## Données

- Source : jeu de données Kaggle « Vehicle dataset from CarDekho » (fichier `car details v4.csv`, renommé `voitures.csv` sans modification) : https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho
- Contenu : annonces de voitures d'occasion vendues en Inde, en partie sur le site CarDekho. Une ligne = une annonce. Prix en roupies indiennes (INR).
- Taille : 2 059 annonces et 20 variables au départ ; 1 870 voitures après nettoyage (185 lignes à valeurs manquantes et 4 voitures aux valeurs incohérentes supprimées).
- Les données appartiennent à leurs auteurs : consulter les conditions d'utilisation sur la page Kaggle avant toute réutilisation.

## Méthodes

- Analyse univariée du prix (indicateurs, histogramme, boîte à moustaches, valeurs atypiques, transformation logarithmique) et du carburant (variable qualitative).
- Régression linéaire simple du log-prix sur la puissance, avec analyse complète des résidus.
- Lien entre deux variables qualitatives (tableau de contingence, mosaic plot, test du khi-deux) et entre une variable qualitative et une quantitative (rapport de corrélation, tests de Fisher et de Wilcoxon).
- Régression linéaire multiple, facteurs d'inflation de la variance (VIF), diagnostics.
- Analyse en composantes principales (ACP).
- Classification non supervisée : classification ascendante hiérarchique (critère de Ward) et k-means, avec comparaison des deux méthodes.

## Résultats principaux

- Le prix est très asymétrique à droite (voitures de luxe) ; le logarithme le rend beaucoup plus symétrique.
- La puissance seule explique 68 % de la variance du log-prix, mais le modèle simple n'est pas valide pour les voitures les plus puissantes.
- Le modèle multiple (âge, kilométrage, puissance, boîte, carburant) explique 90 % de la variance du log-prix. Toutes choses égales par ailleurs : environ -11 % de prix par année d'âge, +43 % pour une boîte automatique, -31 % pour l'essence par rapport au diesel.
- L'ACP résume dix variables par deux axes (77 % de la variance) : taille-puissance-prix et usure.
- CAH et k-means (k = 4) identifient les mêmes voitures courantes et haut de gamme ; 82,7 % des voitures sont classées de la même façon par les deux méthodes.

## Limites

1. Les résultats sont des associations, pas des causes.
2. Le choix de k = 4 est un compromis.
3. La qualité des modèles n'est mesurée que sur les données d'ajustement.
4. Ce sont des prix d'annonce, pas des prix de vente effectifs, et l'échantillon ne représente pas tout le marché indien.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `projet_voitures_occasion.Rmd` | Code commenté et texte du rapport |
| `voitures.csv` | Jeu de données |
| `rapport/projet_voitures_occasion.html` | Rapport compilé (HTML) |
| `rapport/projet_voitures_occasion.pdf` | Rapport compilé (PDF) |

## Reproduire le rapport

1. Cloner le dépôt ou télécharger `projet_voitures_occasion.Rmd` et `voitures.csv` dans un même dossier.
2. Ouvrir le `.Rmd` dans RStudio et lancer « Knit ». Les packages se chargent automatiquement avec `pacman::p_load()` (dplyr, tidyr, readr, forcats, stringr, knitr, ggplot2, ggrepel).
3. Le rendu PDF utilise XeLaTeX ; le rendu HTML ne demande rien de plus. Les graphiques et tableaux sont aussi enregistrés dans un dossier `exports/` créé à la compilation.
