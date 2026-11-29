<h1 align="center">🗺️ Feuille de route – DocsPROJECTS</h1>
<p align="center">Le Recueil de Documentation · <code>v1.0 Stable</code> → <code>v1.1.0-rc.1</code> → <code>v1.1.0</code></p>

<div align="center">

[![Version](https://img.shields.io/badge/stable-v1.0-2ea44f.svg)](https://github.com/teremuhamblin/DocsPROJECTS/releases/tag/v1.0)
[![Prochaine](https://img.shields.io/badge/pre--release-v1.1.0--rc.1-FF8C00.svg)](https://github.com/teremuhamblin/DocsPROJECTS/milestones)
[![Licence](https://img.shields.io/badge/licence-CC0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

</div>

---

## 🧭 Sommaire

- [📌 Légende](#légende)
- [📊 Vue d'ensemble](#vue-densemble)
- [✅ v1.0 Stable](#v10-stable--terminée)
- [🚧 v1.1.0-rc.1](#v110-rc1--en-préparation)
- [🔖 v1.1.0 Stable](#v110-stable--prévue)
- [🔭 Au-delà de la v1.1](#au-delà-de-la-v11)
- [🤝 Participer](#participer)

---

## 📌 Légende

| Symbole | Signification |
|---------|---------------|
| ✅ / `[x]` | Terminé |
| 🚧 / `[ ]` | À faire ou en cours |
| 🔴 | Priorité haute |
| 🟠 | Priorité moyenne |
| 🟢 | Priorité basse |

## 📊 Vue d'ensemble

| Version | Statut | Date cible | Milestone | Changelog |
|---------|--------|------------|-----------|-----------|
| `v1.0` | ✅ Stable | 2026-11-30 | v1.0 – Recueil de Documentation | [1.0](CHANGELOG.md) |
| `v1.1.0-rc.1` | 🚧 En préparation (pré-version) | 2026-12-20 | v1.1 – Release Candidate | [1.1.0-rc.1](CHANGELOG.md) |
| `v1.1.0` | 🔭 Prévue | 2027-01-10 | v1.1 – Stable | [Non publié](CHANGELOG.md) |

---

## ✅ v1.0 Stable – Terminée

### 📚 Contenu principal
- [x] 🔴 README principal rédigé et traduit en français
- [x] 🔴 Section « Pourquoi documenter votre projet »
- [x] 🔴 Section « Bonnes pratiques » (à retenir et à éviter)
- [x] 🟠 Sources de rédaction technique et programmes (Google Season of Docs, etc.)
- [x] 🟠 Section « Obtenir des retours » et remerciements

### 🧩 Modèles
- [x] 🔴 Modèle README projet
- [x] 🔴 Modèle README hackathon
- [x] 🔴 Modèle README bot Reddit
- [x] 🟠 Modèle README IoT
- [x] 🟠 Modèle de journal des modifications (CHANGELOG)
- [x] 🟠 Modèle d'issue en français (`issue.md`)

### 🏛️ Documentation du dépôt
- [x] 🔴 `docs/ARCHITECTURE.md`
- [x] 🔴 `docs/STRUCTURE.md`
- [x] 🟠 Directives de codage et structure de la base de code
- [x] 🟠 `TODO.md`
- [x] 🟠 `ROADMAP.md`

### 🤖 Automatisation et gestion
- [x] 🟠 `FUNDING.yml` (bouton « Sponsor »)
- [x] 🟠 `dependabot.yml` (mise à jour hebdomadaire des GitHub Actions)
- [x] 🔴 Milestone `v1.0 – Recueil de Documentation`
- [x] 🔴 Issue de suivi de la v1.0
- [x] 🔴 Release `v1.0` publiée avec ses notes
- [x] 🔴 `CHANGELOG.md` mis à jour avec la section `[1.0]`

### 📝 Notes de la v1.0
- Le contenu est en français, sous licence CC0.
- Les ancres ont été conservées pour que les liens internes fonctionnent.
- Trois points ont été signalés pour correction dans la v1.1 : `docs//CODEBASE_STRUCTURE.md`, `.github/ISSUE_TEMPLATES.md` et `#deployment`.
- Le tag `v1.0` n'est pas une version SemVer complète (`MAJOR.MINOR.PATCH`). À partir de la v1.1, les tags suivent le format `vX.Y.Z`.

---

## 🚧 v1.1.0-rc.1 – En préparation

> 🏷️ Tag : `v1.1.0-rc.1` (pré-version du Versionnage sémantique, publiée avec « Set as a pre-release »)
> 🎯 Objectif : corriger les points connus, enrichir le dépôt et valider la version avant la `v1.1.0`.
> 📝 Détail des modifications : section `[1.1.0-rc.1]` du [CHANGELOG](CHANGELOG.md).

### 🗂️ Préparation de la release
- [x] 🔴 `CHANGELOG.md` mis à jour (sections `[1.0]` et `[1.1.0-rc.1]`)
- [x] 🔴 `ROADMAP.md` mis à jour
- [x] 🟠 Contenus du milestone, de l'issue et des notes de release rédigés
- [ ] 🔴 Milestone `v1.1 – Release Candidate` créé sur GitHub
- [ ] 🔴 Issue de suivi `[Docs] Préparer la release candidate v1.1.0-rc.1` créée
- [ ] 🔴 Release `v1.1.0-rc.1` publiée en pré-version

### 🐛 Corrections (PATCH)
- [ ] 🔴 Corriger le lien `docs//CODEBASE_STRUCTURE.md` (double slash)
- [ ] 🔴 Lier correctement `.github/ISSUE_TEMPLATES.md` vers `.github/ISSUE_TEMPLATE/`
- [ ] 🟠 Ajouter l'ancre `#deployment` manquante dans les modèles concernés

### ✨ Nouveautés (MINOR)
- [ ] 🔴 `CONTRIBUTING.md` et `CODE_OF_CONDUCT.md` complets en français
- [ ] 🔴 `PULL_REQUEST_TEMPLATE.md`
- [ ] 🟠 `SECURITY.md` et `SUPPORT.md`
- [ ] 🟠 Boutons de partage social (X, Facebook, LinkedIn, Reddit) dans le README
- [ ] 🟠 Dossier `docs/templates/` avec un index des modèles

### 🔄 Modifications (MINOR)
- [ ] 🟠 Logo adapté aux modes clair et sombre (`<picture>`)
- [ ] 🟠 Liens du badge d'origine (`race2infinity`) remplacés par `teremuhamblin/DocsPROJECTS`

### 🤖 Automatisation
- [ ] 🟠 GitHub Action de vérification des liens Markdown
- [ ] 🟠 GitHub Action de lint Markdown (`markdownlint`)

### 🧪 Critères de validation de la release candidate
- [ ] Tous les liens internes et externes fonctionnent
- [ ] Aucune alerte `markdownlint` bloquante
- [ ] Issues du milestone v1.1 closes ou reportées
- [ ] Relecture par au moins une personne extérieure
- [ ] Release publiée en **pré-version**

### 📅 Calendrier

| Date | Étape |
|------|-------|
| 2026-12-06 | Corrections (PATCH) terminées |
| 2026-12-13 | Nouveautés (MINOR) et automatisation intégrées |
| 2026-12-20 | Publication de `v1.1.0-rc.1` |
| 2026-12-20 → 2027-01-05 | Période de retours et corrections |
| 2027-01-10 | Publication de `v1.1.0` stable |

---

## 🔖 v1.1.0 Stable – Prévue

Éléments reportés de la release candidate, à intégrer après les retours :

- [ ] 🟠 Page `docs/GLOSSAIRE.md` des termes de documentation
- [ ] 🟠 Labels standardisés (`documentation`, `bug`, `enhancement`, `dependencies`)
- [ ] 🟢 Génération automatique des notes de release
- [ ] 🟢 Schémas Mermaid pour l'architecture et le flux de contribution
- [ ] 🟢 Version anglaise du README (`README.en.md`)
- [ ] 🔴 Corrections issues des retours de la rc.1
- [ ] 🔴 `CHANGELOG.md` : section `[1.1.0]` et mise à jour des liens de comparaison
- [ ] 🔴 Release `v1.1.0` publiée comme dernière version (« latest »)

---

## 🔭 Au-delà de la v1.1

- [ ] 🟢 Site de documentation (GitHub Pages ou MkDocs)
- [ ] 🟢 Modèles supplémentaires : API, bibliothèque, application mobile
- [ ] 🟢 Traductions complémentaires (espagnol, etc.)
- [ ] 🟢 Guide vidéo ou tutoriel pas à pas

## 🤝 Participer

- 🎫 Ouvrez une [issue](https://github.com/teremuhamblin/DocsPROJECTS/issues/new/choose) pour proposer une idée.
- 🔀 Soumettez une Pull Request liée à une tâche de cette feuille de route.
- 🏷️ Consultez le [milestone en cours](https://github.com/teremuhamblin/DocsPROJECTS/milestones).

---

<p align="center"><sub>📅 Dernière mise à jour : 2026-11-29 · ✍️ DocsPROJECTS</sub></p>
