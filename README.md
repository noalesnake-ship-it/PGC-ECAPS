# PGC ECAPS v4.4

Générateur de **Plan Général de Coordination en matière de Sécurité et de Protection de la Santé (PGC SPS)**, structuré selon l'article R.4532-44 du Code du travail, avec les documents de la mission du coordonnateur SPS. Application web autonome : un seul fichier `index.html`, sans serveur ni installation.

## Nouveautés de la version 4.4

- Le **planning multi-projets (Gantt)** est désormais tout en haut du tableau de bord.
- Le **logo ECAPS** remplace l'ancien pictogramme dans l'en-tête de l'application et sert d'icône d'onglet.

## Icône sur l'écran d'accueil

Ouvrez l'adresse GitHub Pages dans **Safari** (iPhone/iPad) → bouton Partager → **Sur l'écran d'accueil**. Sous Android/Chrome : menu ⋮ → **Ajouter à l'écran d'accueil**. L'icône est le logo ECAPS (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png`). Ces fichiers doivent rester à côté de `index.html`. Si une ancienne icône apparaît, supprimez le raccourci et recréez-le.

## Fonctions

- PGC en 7 rubriques, indices A/B/C, export Word.
- Registre-journal à entrées indépendantes (recherche, export par entrée ou global), DIUO, notes de visite, harmonisation des PPSPS, entreprises et contacts.
- Photos dans les visites, le DIUO, les comptes rendus et sur la page de garde du PGC.
- Planning multi-projets avec changement de projet en un clic.
- Import d'un ancien PGC (PDF ou Word) pour créer un nouveau dossier.
- Sauvegarde et restauration de tous les projets en un fichier.

## Publier sur GitHub Pages

1. Créez un dépôt, puis déposez `index.html`, `README.md` et `.nojekyll` à la racine.
2. *Settings → Pages* : **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Adresse : `https://<votre-compte>.github.io/<dépôt>/`.

> Un dépôt public rend l'application visible de tous. Les données saisies restent dans le navigateur de l'utilisateur et ne sont pas envoyées au dépôt. Ne déposez jamais de fichiers de projet (`.json`) ni de sauvegarde.

## Données

Les données sont stockées dans le navigateur, par appareil et par adresse web. Changer d'adresse donne un espace vide : faites d'abord « Sauvegarde complète » dans la version actuelle, puis « Restaurer » sur la nouvelle adresse. La lecture des PDF (import) charge une bibliothèque depuis internet (cdnjs).

© ECAPS
