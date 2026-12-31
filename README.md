# ma-carte

Ma carte personnelle de points d'intérêt : cafés, restaurants, brunchs et pâtisseries, avec leur adresse et ce qu'on y mange.

## Le projet

Cette carte est alimentée par un agent OpenBot. Quand je partage une page Instagram, le site d'un lieu ou une capture d'écran, l'agent en extrait le nom, l'adresse, ce qu'on y mange et des tags. Il ajoute ensuite le lieu à `data/lieux.json` et enregistre la mise à jour par un commit. GitHub Pages republie la carte automatiquement.

Le dépôt ne contient que les points d'intérêt. Aucune donnée personnelle n'y est stockée.

## Consulter la carte

La carte est publiée sur GitHub Pages : https://jordanjix.github.io/ma-carte/

Elle permet de filtrer les lieux par tag et d'afficher ceux qui sont proches de vous (bouton « Près de moi », après autorisation de votre navigateur).

## Fichiers

- `data/lieux.json` : la liste des lieux. Un objet par lieu :
  - `nom` : nom du lieu
  - `adresse` : adresse postale
  - `lat`, `lng` : coordonnées GPS (nombres décimaux)
  - `tags` : liste de catégories, par exemple `["coffee shop"]`
  - `a_manger` : ce qu'on y mange
  - `source` : lien d'origine (optionnel)
- `index.html` : la page de carte. Elle lit `data/lieux.json`.
- `README.md` : cette notice.

## Mise à jour

Chaque ajout ou modification de lieux donne un commit. GitHub Pages republie la page automatiquement, en une à deux minutes environ.

Les tags de départ sont « coffee shop », « restaurant » et « pâtisserie ». D'autres peuvent être ajoutés au fil de l'eau.
