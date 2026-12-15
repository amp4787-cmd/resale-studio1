# Resale Studio V3.1 — application installable (PWA)

## Installation sur Android
1. Téléversez **tout le contenu** de ce dossier sur un hébergement HTTPS (Netlify, GitHub Pages ou votre serveur).
2. Ouvrez l'adresse du site dans Google Chrome sur Android.
3. Appuyez sur **Installer** si le bouton apparaît, ou ouvrez le menu ⋮ puis **Installer l'application** / **Ajouter à l'écran d'accueil**.

L'installation PWA nécessite HTTPS (sauf sur `localhost`). Ne déplacez pas séparément les fichiers : conservez les dossiers `icons` et tous les fichiers à la même structure.

## Test sur ordinateur
Dans ce dossier, lancez `python -m http.server 8000`, puis ouvrez `http://localhost:8000`.

## Fonctionnalités
- Tableau de bord, chiffres clés et graphique de ventes.
- Catalogue de sourcing de démonstration et filtres.
- Calculateur d'achat, de bénéfice, de marge et de ROI.
- Alertes/trackers enregistrés localement.
- Inventaire, statuts, édition, suppression et export CSV.
- Checklist d'achat, suivi des ventes et statistiques.
- Export/import de sauvegarde JSON et fonctionnement hors ligne après le premier chargement.

## Limites
C'est une application locale : les données restent dans le navigateur de l'appareil. Les exemples de sourcing sont fictifs. Il n'y a pas de connexion réelle à Vinted, de recherche automatique, de synchronisation cloud, ni de notifications serveur. Les achats doivent être effectués manuellement sur les plateformes officielles. N'entrez jamais vos mots de passe Vinted dans cette application.
