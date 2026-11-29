<h1 align="center">🗺️ Feuille de route – DocsPROJECTS</h1>
<p align="center">Le Recueil de Documentation · <code>v1.0 Stable</code> → <code>v1.1.0-rc.1</code></p>

<div align="center">

[![Version](https://img.shields.io/badge/stable-v1.0-2ea44f.svg)]()
[![Prochaine](https://img.shields.io/badge/next-v1.1.0--rc.1-FF8C00.svg)]()
[![Licence](https://img.shields.io/badge/licence-CC0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

</div>

---

## 🧭 Sommaire

- [📌 Légende](#légende)
- [📊 Vue d'ensemble](#vue-densemble)
- [✅ v1.0 Stable](#v10-stable--terminée)
- [🚧 v1.1 Release Candidate](#v11-release-candidate--proposée)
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

| Version | Statut | Date cible | Milestone |
|---------|--------|------------|-----------|
| `v1.0` | ✅ Stable | 2026-11-30 | v1.0 – Recueil de Documentation |
| `v1.1.0-rc.1` | 🚧 Proposée | 2026-12-20 | v1.1 – Release Candidate |
| `v1.1.0` | 🔭 Prévue | 2027-01-10 | v1.1 – Stable |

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

### 🤖 Automatisation et gestion
- [x] 🟠 `FUNDING.yml` (bouton « Sponsor »)
- [x] 🟠 `dependabot.yml` (mise à jour hebdomadaire des GitHub Actions)
- [x] 🔴 Milestone `v1.0 – Recueil de Documentation`
- [x] 🔴 Issue de suivi de la v1.0
- [x] 🔴 Release `v1.0` publiée avec ses notes

### 📝 Notes de la v1.0
- Le contenu est en français, sous licence CC0.
- Les ancres ont été conservées pour que les liens internes fonctionnent.
- Trois points ont été signalés pour correction (voir la v1.1) : `docs//CODEBASE_STRUCTURE.md`, `.github/ISSUE_TEMPLATES.md` et `#deployment`.

---

## 🚧 v1.1 Release Candidate – Proposée

> 🏷️ Tag proposé : `v1.1.0-rc.1` (suffixe de pré-version du Versionnage sémantique).
> 🎯 Objectif : corriger les points connus, enrichir les modèles et valider la version avant la `v1.1.0`.

### 🐛 Corrections (PATCH)
- [ ] 🔴 Corriger le lien `docs//CODEBASE_STRUCTURE.md` (double slash)
- [ ] 🔴 Renommer ou lier correctement `.github/ISSUE_TEMPLATES.md` vers `.github/ISSUE_TEMPLATE/`
- [ ] 🟠 Ajouter la section `deployment` manquante dans les modèles concernés
- [ ] 🟠 Remplacer les liens du badge d'origine (`race2infinity`) par ceux de `teremuhamblin/DocsPROJECTS`
- [ ] 🟢 Vérifier tous les liens externes (script ou action de contrôle)

### ✨ Nouveautés (MINOR)
- [ ] 🔴 Ajouter `CONTRIBUTING.md` et `CODE_OF_CONDUCT.md` complets en français
- [ ] 🔴 Ajouter `PULL_REQUEST_TEMPLATE.md`
- [ ] 🟠 Boutons de partage social (X, Facebook, LinkedIn, Reddit) dans le README
- [ ] 🟠 Dossier `docs/templates/` structuré avec un index
- [ ] 🟠 Modèle de `SECURITY.md` et de `SUPPORT.md`
- [ ] 🟢 Page `docs/GLOSSAIRE.md` des termes de documentation

### 🤖 Automatisation
- [ ] 🟠 GitHub Action de vérification des liens Markdown
- [ ] 🟠 GitHub Action de lint Markdown (`markdownlint`)
- [ ] 🟢 Génération automatique des notes de release
- [ ] 🟢 Labels standardisés (`documentation`, `bug`, `enhancement`, `dependencies`)

### 🎨 Qualité et présentation
- [ ] 🟠 Logo adapté aux modes clair et sombre (`<picture>`)
- [ ] 🟢 Schémas Mermaid pour l'architecture et le flux de contribution
- [ ] 🟢 Version anglaise du README (`README.en.md`)

### 🧪 Critères de validation de la release candidate
- [ ] Tous les liens internes et externes fonctionnent
- [ ] Aucune alerte `markdownlint` bloquante
- [ ] `CHANGELOG.md` mis à jour avec la section `[1.1.0-rc.1]`
- [ ] Issues du milestone v1.1 closes ou reportées
- [ ] Relecture par au moins une personne extérieure
- [ ] Release publiée en **pré-version** (case « Set as a pre-release »)

### 📅 Calendrier proposé

| Date | Étape |
|------|-------|
| 2026-12-06 | Corrections (PATCH) terminées |
| 2026-12-13 | Nouveautés (MINOR) et automatisation intégrées |
| 2026-12-20 | Publication de `v1.1.0-rc.1` |
| 2026-12-20 → 2027-01-05 | Période de retours et corrections |
| 2027-01-10 | Publication de `v1.1.0` stable |

### 📝 Mise à jour proposée du CHANGELOG

```markdown
## [1.1.0-rc.1] - 2026-12-20

### Ajouté
- MINOR Fichiers CONTRIBUTING, CODE_OF_CONDUCT et PULL_REQUEST_TEMPLATE en français
- MINOR Boutons de partage social dans le README
- MINOR Actions GitHub de vérification des liens et de lint Markdown

### Modifié
- MINOR Logo adapté aux modes clair et sombre

### Corrigé
- PATCH Lien `docs//CODEBASE_STRUCTURE.md`
- PATCH Lien vers le dossier `.github/ISSUE_TEMPLATE/`
- PATCH Ancre `#deployment` manquante dans les modèles
```

---

## 🔭 Au-delà de la v1.1

- [ ] 🟢 Site de documentation (GitHub Pages ou MkDocs)
- [ ] 🟢 Modèles supplémentaires : API, bibliothèque, application mobile
- [ ] 🟢 Traductions complémentaires (anglais, espagnol)
- [ ] 🟢 Guide vidéo ou tutoriel pas à pas

## 🤝 Participer

- 🎫 Ouvrez une [issue](https://github.com/teremuhamblin/DocsPROJECTS/issues/new/choose) pour proposer une idée.
- 🔀 Soumettez une Pull Request liée à une tâche de cette feuille de route.
- 🏷️ Consultez le [milestone en cours](https://github.com/teremuhamblin/DocsPROJECTS/milestones).

---

<p align="center"><sub>📅 Dernière mise à jour : 2026-11-29 · ✍️ DocsPROJECTS</sub></p>
