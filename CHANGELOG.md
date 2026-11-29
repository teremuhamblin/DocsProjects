# Journal des modifications
Toutes les modifications notables apportées à ce projet seront documentées dans ce fichier.

Le format est basé sur [Keep a Changelog](http://keepachangelog.com/)
et ce projet adhère au [Versionnage sémantique](http://semver.org/).

## [Non publié] - aaaa-mm-jj

Les modifications à venir après la v1.1.0-rc.1 sont notées ici avant leur publication.

### Ajouté

### Modifié

### Corrigé

## [1.1.0-rc.1] - 2026-12-20

Pré-version (release candidate) de la v1.1, publiée pour validation avant la v1.1.0 stable.
Aucune action de mise à niveau n'est requise : la documentation est rétrocompatible avec la v1.0.

### Ajouté

- [Issue de suivi v1.1](https://github.com/teremuhamblin/DocsPROJECTS/issues)
  MINOR `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` et `PULL_REQUEST_TEMPLATE.md` en français.
- MINOR `SECURITY.md` et `SUPPORT.md`.
- MINOR Boutons de partage social (X, Facebook, LinkedIn, Reddit) dans le README.
- MINOR Dossier `docs/templates/` avec un index des modèles.
- MINOR Actions GitHub de vérification des liens et de lint Markdown (`markdownlint`).

### Modifié

- MINOR Logo adapté aux modes clair et sombre.
- MINOR Liens du badge d'origine remplacés par ceux de `teremuhamblin/DocsPROJECTS`.

### Corrigé

- PATCH Lien `docs//CODEBASE_STRUCTURE.md` (double slash).
- PATCH Lien vers `.github/ISSUE_TEMPLATE/` (anciennement `ISSUE_TEMPLATES.md`).
- PATCH Ancre `#deployment` manquante dans les modèles concernés.

## [1.0] - 2026-11-30

Première version stable et globale du Recueil de Documentation.

### Ajouté

- MAJOR README principal en français : pourquoi documenter, bonnes pratiques, sources et programmes de rédaction technique.
- MINOR Modèles README : projet, hackathon, bot Reddit et IoT.
- MINOR Modèle de journal des modifications (`CHANGELOG.md`) et `TODO.md`.
- MINOR Modèle d'issue en français (`issue.md`).
- MINOR `docs/ARCHITECTURE.md` et `docs/STRUCTURE.md`.
- MINOR `ROADMAP.md` avec la feuille de route v1.0 et la proposition v1.1.
- MINOR `FUNDING.yml` et `dependabot.yml` (mise à jour hebdomadaire des GitHub Actions).
- MINOR Milestone `v1.0 – Recueil de Documentation`, issue de suivi et release `v1.0`.

### Modifié

### Corrigé

[Non publié]: https://github.com/teremuhamblin/DocsPROJECTS/compare/v1.1.0-rc.1...HEAD
[1.1.0-rc.1]: https://github.com/teremuhamblin/DocsPROJECTS/compare/v1.0...v1.1.0-rc.1
[1.0]: https://github.com/teremuhamblin/DocsPROJECTS/releases/tag/v1.0
