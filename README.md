# crevasse-map

Détection de crevasses sur images aériennes de glaciers (projet étudiant).

> **Attention : projet expérimental.** Cette carte peut manquer des crevasses. L'absence de crevasse affichée ne veut pas dire que la zone est sûre. Ne pas utiliser pour choisir un itinéraire.

## Le but

Repérer les crevasses visibles en été sur des photos aériennes, puis afficher les zones où elles sont probables sur une carte. Les crevasses cachées sous la neige ne sont pas détectées.

## Avancement

- [x] `01_exploration.ipynb` : découvrir les données
- [x] `02_methode_simple.ipynb` : première détection sans IA, qui sert de score à battre
- [ ] `03_unet.ipynb` : modèle U-Net avec PyTorch (notebook prêt, entraînement à lancer)
- [ ] Évaluation finale sur les photos de test
- [ ] Carte interactive

## Premiers résultats

Scores sur les photos de validation, avec une tolérance de 3 pixels (60 cm).

| Méthode | Rappel | Précision | F1 |
|---|---|---|---|
| Méthode simple, seuil 60 | environ 0,85 | environ 0,71 | environ 0,77 |
| U-Net | à venir | à venir | à venir |

## Lancer le projet

Ouvrir un notebook, cliquer sur **Open in Colab**, puis *Exécution > Tout exécuter*. Les données (3,2 Go) sont téléchargées automatiquement et ne sont pas stockées dans ce dépôt.

## Données

Fei, X., Zhu, Q., Wu, Z., Chen, Z., & Zhang, L. (2026). *Gorner Glacier Crevasse Dataset (2017, 2020, 2023)*, version v1.1. Zenodo. https://doi.org/10.5281/zenodo.24672935

- Tracés et métadonnées : CC BY 4.0
- Images : SWISSIMAGE © swisstopo

## Aide utilisée

Projet réalisé avec l'aide de Claude (Anthropic) pour le code et les explications.
