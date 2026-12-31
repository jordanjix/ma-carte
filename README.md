# Carnet de lieux

Carte personnelle de points d'intérêt (cafés, restaurants, pâtisseries). Aucune donnée personnelle.

## Fichiers

- `data/lieux.json` : la liste des lieux. Un objet par lieu :
  - `nom` : nom du lieu
  - `adresse` : adresse postale
  - `lat`, `lng` : coordonnées GPS (nombres décimaux)
  - `tags` : liste de catégories, par exemple `["coffee shop"]`
  - `a_manger` : ce qu'on y mange
  - `source` : lien d'origine (optionnel)
- `index.html` : la page de carte. Elle lit `data/lieux.json`.

## Mise à jour

Chaque ajout ou modification de lieux donne un commit. GitHub Pages republie la page automatiquement.
