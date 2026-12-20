# PGC ECAPS v4.3

Générateur de **Plan Général de Coordination en matière de Sécurité et de Protection de la Santé (PGC SPS)**, structuré selon l'article R.4532-44 du Code du travail, avec les documents de la mission du coordonnateur SPS.

Application web **autonome** : un seul fichier `index.html`, sans serveur ni installation.

## Fonctions

- PGC en 7 rubriques (administratif, organisation, coordination, sujétions et risques, salubrité, secours, coopération), textes standard modifiables, indices A/B/C, export Word.
- Documents de mission : registre-journal (recherche, export par entrée ou global), DIUO, comptes rendus de visite, harmonisation des PPSPS, entreprises et contacts.
- Photos dans les visites, le DIUO et les réunions ; photo du projet sur la page de garde.
- Planning multi-projets (Gantt) avec changement de projet en un clic.
- Import d'un ancien PGC (PDF ou Word) pour créer un nouveau dossier.
- Sauvegarde / restauration de tous les projets en un fichier.

## Publier sur GitHub Pages

1. Créez un dépôt (par exemple `pgc-ecaps`), puis déposez `index.html` et `README.md` à la racine (fichier `.nojekyll` facultatif).
2. *Settings → Pages* : source **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Adresse : `https://<votre-compte>.github.io/pgc-ecaps/`.

> ⚠️ Un dépôt public rend l'application visible de tous. Les données saisies restent dans le navigateur de l'utilisateur et ne sont pas envoyées au dépôt, mais n'y déposez jamais de fichiers de projet (`.pgc.json`, sauvegardes) ni de documents de chantier.

## Données et limites

- Les données sont stockées dans le navigateur (`localStorage`), par appareil et par adresse web. Utilisez **Enregistrer le projet** ou **Sauvegarde complète** régulièrement.
- Changer d'adresse web (par ex. passer d'un fichier local à GitHub Pages) donne un nouvel espace de stockage vide : restaurez alors une sauvegarde complète.
- La lecture des PDF (import d'un ancien PGC) charge une bibliothèque depuis internet (cdnjs).

© ECAPS — usage interne.
