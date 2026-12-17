# Conventions de rédaction et de Markdown

Ce dépôt contient principalement du Markdown et des fichiers de configuration. Les changements doivent rester faciles à lire, à relire et à maintenir.

## Rédaction

- Commencez par l'information utile et adressez-vous directement à la personne qui lit.
- Utilisez des titres descriptifs et une hiérarchie régulière (`#`, puis `##`, puis `###`).
- Préférez des paragraphes courts, des listes sobres et des termes cohérents.
- Distinguez les exemples des instructions à suivre et signalez clairement les valeurs à remplacer.
- N'inventez pas de fonctionnalités, de résultats, de dates, de contacts ou d'engagements.

## Markdown et liens

- Utilisez des clôtures de code avec le langage approprié, par exemple `bash`, `yaml` ou `markdown`.
- Préférez les liens relatifs pour les fichiers du dépôt et vérifiez leur casse.
- Utilisez des destinations HTTPS lorsque le service les prend en charge.
- Ajoutez un texte alternatif descriptif aux images informatives ; évitez les images décoratives qui n'apportent pas de valeur.
- Vérifiez que les ancres internes existent après tout changement de titre.

## Vérifications

Les pull requests exécutent les contrôles configurés dans `.github/workflows/`. Avant l'envoi, prévisualisez les changements, vérifiez les liens modifiés et lancez les contrôles pertinents si les outils sont disponibles localement.
