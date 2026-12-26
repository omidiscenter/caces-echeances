# Carnet d’échéances CACES

Petit projet libre et local pour classer des dates saisies d'après les justificatifs de formation. Il permet de visualiser les dates passées et de préparer les échéances dans un délai choisi.

## Démarrage
- Ouvrir `index.html` dans un navigateur moderne.
- Télécharger le modèle CSV, remplir les colonnes `reference`, `categorie` et `echeance` (format ISO AAAA-MM-JJ), puis l'importer.
- La colonne « référence » peut être un identifiant interne pseudonymisé. Ne publiez jamais de fichier nominatif sur ce dépôt.
- Les données sont traitées uniquement en mémoire dans le navigateur, sans serveur, sans compte ni traceur.

Exemple : `DEMO-01;R489-3;2027-01-30`.

Le classement utilise la date indiquée, pas une durée réglementaire déduite automatiquement. Il ne vérifie ni la validité juridique d'un document, ni l'aptitude, ni l'autorisation de conduite.

## Ressources
Ce projet est édité par [CACES.fr](https://www.caces.fr/). Consultez le [suivi des échéances](https://www.caces.fr/suivi-validite-caces.html) pour d'autres outils.

## Licence
MIT. Les données fictives et le code peuvent être réutilisés ; le nom CACES.fr désigne uniquement l'éditeur de ce projet.
