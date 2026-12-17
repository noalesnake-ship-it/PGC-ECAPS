# 📐 Métré — quantités de chantier

Application web **autonome** (un seul fichier `index.html`, sans serveur ni installation) pour établir un métré : surfaces, longueurs, volumes, nombres, avec déductions et chiffrage.

## Utilisation

- **Lots** : regroupez vos postes par lot (gros œuvre, plâtrerie, peinture…).
- **Lignes** : `Désignation`, `Localisation`, puis `Nb × L × l × h` — laissez vide ce qui ne sert pas.
  - Surface : `Nb × L × l` ; volume : `Nb × L × l × h` ; linéaire : `Nb × L`.
- **Calculs dans les cases** : `2,5+1,2`, `(3-0,9)*2`, virgule ou point décimal.
- **Déduction** : cochez « Déd. » pour retrancher une ouverture ou un vide.
- **Prix unitaire** (facultatif) : calcule le montant HT par lot et au total.
- **Exports** : CSV (ouvrable dans Excel, séparateur `;`), sauvegarde `.json` (à rouvrir avec « Ouvrir »), impression / PDF.

Les données sont enregistrées dans le navigateur (`localStorage`) : faites une **sauvegarde .json** régulière.

## Publier sur GitHub Pages

1. Créez un dépôt GitHub (par ex. `metre`) et déposez `index.html` et `README.md` à la racine.
2. *Settings → Pages → Build and deployment* : source **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. L'application est accessible à `https://<votre-compte>.github.io/metre/`.

## Limites

- Données stockées par navigateur et par appareil (pas de synchronisation) : utilisez la sauvegarde `.json` pour passer d'un appareil à l'autre.
- Pas de plans ni de relevés photo : saisie manuelle des cotes.
