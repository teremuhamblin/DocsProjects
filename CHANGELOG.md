# Journal des modifications

Toutes les modifications notables apportées à ce projet seront documentées dans ce fichier.

Le format est basé sur [Keep a Changelog](http://keepachangelog.com/)
et ce projet adhère au [Versionnage sémantique](http://semver.org/).

## [Non publié]

## [1.1.0] - 2026-12-29

Version stable promue depuis la v1.1.0-rc.1 après validation.

### Ajouté

### Modifié

- Refonte de la page d'accueil et harmonisation des guides, modèles et métadonnées du dépôt.
- Alignement des mentions de licence sur le fichier `LICENSE` (GPL-3.0).

### Corrigé

- Dates de publication et liens internes incohérents dans la documentation.

## [1.1.0-rc.1] - 2026-11-29

Pré-version (release candidate) de la v1.1, publiée pour validation avant la v1.1.0 stable.
Aucune action de mise à niveau n'est requise : cette version contient de la documentation et des modèles.

### Ajouté

- [Issues du projet](https://github.com/teremuhamblin/DocsProjects/issues)
  MINOR `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` et `PULL_REQUEST_TEMPLATE.md` en français.
- MINOR `SECURITY.md`.
- MINOR Boutons de partage social (X, Facebook, LinkedIn, Reddit) dans le README.
- MINOR Dossier `templates/` avec un index des modèles.
- MINOR Actions GitHub de vérification des liens et de lint Markdown (`markdownlint`).

### Modifié

- MINOR Logo adapté aux modes clair et sombre.
- MINOR Liens des badges remplacés par ceux de `teremuhamblin/DocsProjects`.

### Corrigé

- PATCH Lien `docs//CODEBASE_STRUCTURE.md` (double slash).
- PATCH Lien vers `.github/ISSUE_TEMPLATE/` (anciennement `ISSUE_TEMPLATES.md`).
- PATCH Ancre `#deployment` manquante dans les modèles concernés.

## [1.0] - 2026-11-29

Première version stable et globale du Recueil de Documentation.

### Ajouté

- MAJOR README principal en français : pourquoi documenter, bonnes pratiques, sources et programmes de rédaction technique.
- MINOR Modèles README : projet, hackathon, bot Reddit et IoT.
- MINOR Modèle de journal des modifications (`CHANGELOG.md`) et `docs/TODO.md`.
- MINOR Modèle d'issue en français (`issue.md`).
- MINOR Guides `docs/architecture.md` et `docs/structure.md`.
- MINOR `ROADMAP.md` avec la feuille de route v1.0 et la proposition v1.1.
- MINOR `FUNDING.yml` et `dependabot.yml` (mise à jour hebdomadaire des GitHub Actions).
- MINOR Milestone `v1.0 – Recueil de Documentation`, issue de suivi et release `v1.0`.

### Modifié

### Corrigé

[Non publié]: https://github.com/teremuhamblin/DocsProjects/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/teremuhamblin/DocsProjects/compare/v1.1.0-rc.1...v1.1.0
[1.1.0-rc.1]: https://github.com/teremuhamblin/DocsProjects/compare/v1.0...v1.1.0-rc.1
[1.0]: https://github.com/teremuhamblin/DocsProjects/releases/tag/v1.0
